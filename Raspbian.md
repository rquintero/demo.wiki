# Flashing SD Card(Mac)

* Disk Utility
* sudo newfs_msdos -F 16 /dev/disk2s1
* diskutil list
* diskutil unmountdisk /dev/disk2
* sudo dd if=2020-02-13-raspbian-buster.img of=/dev/disk2 bs=2m
* touch ssh /SD-Card
* sudo vi ~/.ssh/known_hosts (Where SSH host keys live)

# On raspbian host

Hostname
* sudo raspi-config
## Installing Docker

(https://dev.to/rohansawant/installing-docker-and-docker-compose-on-the-raspberry-pi-in-5-simple-steps-3mgl)
* curl -sSL https://get.docker.com | sh
* sudo usermod -aG docker pi

## Installing Kubernetes





