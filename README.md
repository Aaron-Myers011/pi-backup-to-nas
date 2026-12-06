# Automatic Raspberry Pi Backups to a NAS

This tutorial outlines a weekly backup of a Raspberry Pi 4B to a QNAP TS-433. The Pi saves two things to a dedicated NAS share: a [Pi-hole](https://pi-hole.net/) Teleporter export of the settings, and a full image of the SD card taken with [RonR's `image-backup`](https://github.com/seamusdemora/RonR-RPi-image-utils) while the Pi is still running. If the card ever dies, you flash that image to a new card of the same size or larger and you are back where you were, including Unbound, Tailscale, and SSH.

A restricted NAS user can reach only that backup share. After the first full image, later runs copy only what changed. On success, the script notifies an [Uptime Kuma](https://github.com/Aaron-Myers011/uptime-kuma-qnap) Push monitor so a missed or failed Sunday backup raises a phone alert.

Commands below follow the image-utils project, ordinary CIFS mounts on Raspberry Pi OS, and QTS shared-folder documentation. Replace placeholders such as `<NAS_IP>`, `<pibackup-password>`, and `<PUSH_URL>` with values from your own network.

This sits alongside [Pi-hole Installation and Configuration](https://github.com/Aaron-Myers011/Pi-Hole) and [Uptime Kuma on a QNAP NAS](https://github.com/Aaron-Myers011/uptime-kuma-qnap).

## Overview

To set up automatic Pi backups, you will need to do the following:

1. Create a `PiBackup` shared folder on the NAS, with the recycle bin off, and a `pibackup` user that can read and write only that share.
2. On the Pi, install `cifs-utils`, store the NAS password in a root-only credentials file, and mount the share from `/etc/fstab`.
3. Install RonR's image-utils, then make the first full image with `image-backup --initial`.
4. Install a script that writes a Teleporter zip (keeping the last 8), updates the image, and curls the Uptime Kuma Push URL on success.
5. Schedule that script for Sundays at 3:00 AM local time, run it once by hand, and confirm the Push monitor turns green.

## Hardware and network

- **Hardware:** Raspberry Pi 4B with a 16 GB microSD card, and a QNAP TS-433 running QTS. The first image on this Pi held a few GB of actual data (around 2.6 GB used on the card). Restoring later works on any card that is 16 GB or larger.
- **Network:** This guide uses `<NAS_IP>` as a placeholder for the NAS LAN address. The share is mounted as `//<NAS_IP>/PiBackup`.
- **Runtime:** The first full copy over the LAN can take 10 to 30 minutes. The Pi-hole stays up the whole time. Later incremental runs on this setup finished in about 20 seconds.

## What you need

- A Raspberry Pi already set up, with SSH access and (for the Teleporter step) Pi-hole v6
- A QNAP NAS with a share you can create, and enough free space for one image plus several Teleporter zips
- A strong, unique password for the `pibackup` NAS user, kept in a password manager
- (Optional, recommended) Uptime Kuma, for a Push monitor that notices a failed backup

## Create the share and the NAS user

Do this first, on the NAS.

Each top-level folder in File Station, such as `Container` or `Public`, is already a shared folder. You need a new one next to them, not a regular folder inside one of them.

1. In File Station, click the **+** (Create) button and choose **Create Shared Folder**, not **Create Folder**. You can also go to **Control Panel > Privilege > Shared Folders > Create**.
2. Name the share `PiBackup` and place it on your data volume.
3. Set **Guest access rights** to **Deny**.
4. Uncheck **Enable recycle bin**. The weekly images are large, and with the recycle bin on, replaced copies would pile up and eat space.
5. (Optional) Check **Hide network drive** so the share does not show up when you browse the network.
6. Leave the other defaults and finish the wizard.

<!-- screenshot: Create Shared Folder options, recycle bin unchecked -->

Then create the user:

1. In **Control Panel > Users**, create a user named `pibackup`.
2. Give it a strong password from your password manager.
3. Grant that user **read/write** on `PiBackup` only, and no access to any other share.

That way the Pi can only reach its own backup folder.

<!-- screenshot: pibackup user permissions, read/write on PiBackup only -->

## Mount the share on the Pi

SSH into the Pi and run these one at a time.

Install the tools for mounting Windows / SMB shares:

```bash
sudo apt install -y cifs-utils
```

Create a private credentials file for the NAS login:

```bash
sudo nano /root/.smb-pibackup
```

Type these two lines with your real password, then save (Ctrl+O, Enter, Ctrl+X):

```text
username=pibackup
password=<pibackup-password>
```

Lock that file down and create the mount point:

```bash
sudo chmod 600 /root/.smb-pibackup && sudo mkdir -p /mnt/pibackup
```

Have the folder mount on its own at every boot. `_netdev`, `nofail`, and `x-systemd.automount` keep the Pi from hanging at boot if the NAS is down:

```bash
echo '//<NAS_IP>/PiBackup /mnt/pibackup cifs credentials=/root/.smb-pibackup,vers=3.0,uid=0,gid=0,file_mode=0600,dir_mode=0700,_netdev,nofail,x-systemd.automount 0 0' | sudo tee -a /etc/fstab
```

Mount it now and check:

```bash
sudo systemctl daemon-reload && sudo mount /mnt/pibackup && df -h /mnt/pibackup
```

If the last command shows `//<NAS_IP>/PiBackup` mounted on `/mnt/pibackup`, with the NAS's free space, the share is connected. A look at the card size is also useful before you make the first image:

```bash
lsblk
```

On this Pi, `lsblk` showed a disk of about 14.9 GB with a 512 MB boot partition and the rest as the root filesystem.

<!-- screenshot: df -h output for /mnt/pibackup, with any identifying capacity cropped if you prefer -->

## Install image-utils and make the first image

[RonR-RPi-image-utils](https://github.com/seamusdemora/RonR-RPi-image-utils) can image the Pi while it is running, then incrementally update that image later.

```bash
sudo apt install -y git rsync && git clone https://github.com/seamusdemora/RonR-RPi-image-utils.git ~/image-utils && sudo install -m 755 ~/image-utils/image-* /usr/local/sbin/
```

Make the first full image:

```bash
sudo image-backup --initial /mnt/pibackup/pihole.img,,2000
```

The blank spot between the two commas tells it to size the image to what is actually on the card. The `2000` adds 2 GB of room for future updates. The first run copies everything over the network. Later runs only copy changes.

When it finishes, you should see `resize2fs` shrink or grow the filesystem in the image, then `e2fsck` run a five-pass check and report a clean `rootfs`. On this Pi, that check passed with no errors.

<!-- screenshot: end of the first image-backup run, with the e2fsck summary -->

## The weekly backup script

This script checks that the share is mounted, writes a Teleporter export into `/mnt/pibackup/teleporter` (keeping the newest 8 zip files), updates the image, and then notifies Uptime Kuma only if every earlier step succeeded.

```bash
sudo tee /usr/local/sbin/pi-backup.sh >/dev/null <<'EOF'
#!/bin/bash
set -e
ls /mnt/pibackup >/dev/null
mkdir -p /mnt/pibackup/teleporter
cd /mnt/pibackup/teleporter && pihole-FTL --teleporter
ls -1t /mnt/pibackup/teleporter/*.zip | tail -n +9 | xargs -r rm --
image-backup /mnt/pibackup/pihole.img
curl -fsS "<PUSH_URL>" >/dev/null
echo "Backup finished $(date)"
EOF
sudo chmod 755 /usr/local/sbin/pi-backup.sh
```

The Push URL comes from an Uptime Kuma monitor of type **Push**, with a heartbeat of `691200` seconds (8 days). Create that monitor first, then put the full URL inside the quotes. The quotes are required: the URL contains `&` characters, and without quotes the shell would split it into separate commands. A correct line looks like this, with your real URL in place of the placeholder:

```bash
curl -fsS "<PUSH_URL>" >/dev/null
```

If you already wrote the script and need to add or fix that line, open it with:

```bash
sudo nano /usr/local/sbin/pi-backup.sh
```

Place the `curl` line immediately above the `echo` line, then save (Ctrl+O, Enter, Ctrl+X).

<!-- screenshot: nano showing the quoted curl line, with the Push token cropped -->

Keep the Push URL private, since anyone with it can mark the monitor as up.

## Schedule it, then test once

Install cron if it is not already present, and add a job for 3:00 AM on Sundays. The container-less Pi uses the system's local time zone. Output is appended to `/var/log/pi-backup.log`:

```bash
sudo apt install -y cron && echo '0 3 * * 0 root /usr/local/sbin/pi-backup.sh >> /var/log/pi-backup.log 2>&1' | sudo tee /etc/cron.d/pi-backup
```

Run the script once by hand. This time it only copies changes, so it should be quick:

```bash
sudo /usr/local/sbin/pi-backup.sh
```

A successful run prints a Teleporter zip name, then a "Backup finished" line with the date. On this Pi, the incremental run took about 20 seconds, and the Uptime Kuma Push monitor turned green after the curl.

```bash
ls -lh /mnt/pibackup/pihole.img /mnt/pibackup/teleporter
```

<!-- screenshot: Uptime Kuma Push monitor green after the manual run, with the URL cropped -->

## Restore

There are two restore paths, and they do different jobs.

### Full card image

If the SD card has failed, or you want the Pi back exactly as it was (OS, Unbound, Tailscale, SSH keys, cron, and Pi-hole):

1. Copy `pihole.img` off the `PiBackup` share onto the computer you use to flash cards.
2. Flash it with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (choose **Use custom image**) or [balenaEtcher](https://etcher.balena.io/).
3. Use a card that is the same size as the original or larger. This image came from a 16 GB card, so a 16 GB or bigger card is the requirement here.
4. Boot the Pi, confirm it comes up on the LAN, and check that `/mnt/pibackup` still mounts before you wait for the next Sunday job.

### Teleporter settings only

If Pi-hole settings are what you need to put back, and the OS itself is fine, use the zip files in `PiBackup/teleporter`:

1. Copy the newest zip you want to restore.
2. In the Pi-hole web UI, open **Settings > Teleporter**.
3. Import the zip.

A Teleporter import brings back lists, groups, and related Pi-hole configuration. It is not a substitute for the full image if the card has died. The script keeps the newest 8 zips and deletes older ones, so you have a couple of months of weekly settings history.

## Security notes

- The `pibackup` user should have no access to any NAS share except `PiBackup`.
- `/root/.smb-pibackup` is readable only by root (`chmod 600`).
- The image contains the live system, including SSH keys and any credentials on the Pi. Treat `pihole.img` and the Teleporter zips as sensitive.
- Keep the Push URL private, since anyone with it can mark the backup monitor as up.

## Troubleshooting

### The share will not mount

- Confirm the share name is `PiBackup` and that you created a **shared folder**, not a regular folder inside another share.
- Confirm the `pibackup` user has read/write on that share and that the password in `/root/.smb-pibackup` matches, with no extra spaces.
- Confirm `vers=3.0` is in the `fstab` line, then run `sudo mount /mnt/pibackup` and read the error. `sudo systemctl daemon-reload` after editing `fstab`.

### Recycle bin is filling the volume

- That happens if **Enable recycle bin** was left on. The incremental `image-backup` replaces data inside the image, but other deleted zips or a replaced image file can still land in the share's recycle bin. Turn the recycle bin off on `PiBackup` and empty it if it already has old copies.

### `image-backup` or the script stops early

- The script starts with `set -e` and `ls /mnt/pibackup`, so a stale mount fails fast instead of writing to an empty local directory. Remount the share and run the script again.
- The first `--initial` run must finish and pass `e2fsck` before incremental `image-backup /mnt/pibackup/pihole.img` will work.
- Keep the trailing `,,2000` on the initial command. The empty field is what sizes the image to used space plus 2 GB of spare room.

### The Push monitor stays down, or curl misbehaves

- The `curl` line must quote the entire URL. A typical Push URL looks like `http://<NAS_IP>:3001/api/push/<token>?status=up&msg=OK&ping=`. Without quotes, `&` is a shell operator.
- The curl is last, and it only runs if Teleporter and `image-backup` both succeeded. A red monitor is the point: something failed, or Sunday never ran.
- After fixing the quotes, run `sudo /usr/local/sbin/pi-backup.sh` once and confirm the monitor turns green.

### The Sunday job did not run

- Check `/etc/cron.d/pi-backup` and `/var/log/pi-backup.log`.
- Confirm the `cron` package is installed and the service is running.
- The job uses the Pi's local time zone. `0 3 * * 0` is 3:00 AM on Sunday in that zone.

## What I learned

- A restricted NAS user and a share with the recycle bin off are worth setting up before you copy a multi-gigabyte image. The recycle bin would have kept old copies and quietly eaten space.
- `image-backup --initial ... ,,2000` sized the image to what was actually on the 16 GB card, with a little room to grow. The first run was the long one; the incremental run took about 20 seconds.
- The weekly script is small on purpose: Teleporter (keep 8), incremental image, then a success-only curl to Uptime Kuma.
- The Push URL has to be quoted because of `&`. Missing those quotes was the easy mistake when adding the line in `nano`.
- A heartbeat of 691200 seconds (8 days) matches a Sunday job with a day of slack. Kuma only hears from the Pi when the backup succeeds.

## Future ideas

- **A second copy of the image**, off the NAS, if you also want to survive a NAS failure. This guide only covers the Pi-to-NAS path.
- **Pin or snapshot image-utils.** A recorded version of the cloned repo would make it easier to see what changed if a later `git pull` behaves differently.
- **The same pattern for other Pi hosts**, each with its own image file and Teleporter folder on the share, and its own Push monitor.
- **Restore drill.** Flashing the image to a spare card once, before you need it, is the only way to be sure the file is complete.

## References

- [RonR Raspberry Pi image utilities](https://github.com/seamusdemora/RonR-RPi-image-utils)
- [Pi-hole Teleporter and the `pihole-FTL` command](https://docs.pi-hole.net/main/pihole-command/)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- [balenaEtcher](https://etcher.balena.io/)
- [How to use Container Station 3](https://www.qnap.com/en-us/how-to/tutorial/article/how-to-use-container-station-3) (for the companion Uptime Kuma application)
- [QNAP TS-433](https://www.qnap.com/en-us/product/ts-433)
- [Pi-hole on a Raspberry Pi](https://github.com/Aaron-Myers011/Pi-Hole)
- [Backup Pi-hole on a QNAP NAS](https://github.com/Aaron-Myers011/pihole-backup-qnap)
- [Uptime Kuma on a QNAP NAS](https://github.com/Aaron-Myers011/uptime-kuma-qnap)
