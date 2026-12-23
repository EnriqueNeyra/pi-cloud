# pi-cloud

Scripts that turn a Raspberry Pi 5 with an NVMe drive into private cloud storage, using
[Nextcloud](https://nextcloud.com) for the files and [Tailscale](https://tailscale.com) for access away from home.

They go with this video: [Access Your Files ANYWHERE You Go](https://www.youtube.com/watch?v=jOYG10CvZZA)

## Before you start

- `prep.sh` **erases the NVMe drive**, then copies your system onto it.
- Keep a second copy of anything important. One drive in one Pi is not a backup.

## Setup

```bash
git clone https://github.com/EnriqueNeyra/pi-cloud.git
cd pi-cloud
sudo bash prep.sh
```

Shut the Pi down, take out the SD card, and start it again from the NVMe drive. Then:

```bash
cd pi-cloud
sudo bash install.sh
```

The script asks you to create a Nextcloud login and sign in to Tailscale, then prints your cloud's address.
