# Flashing SD Card(Mac)

* Disk Utility
* sudo newfs_msdos -F 16 /dev/disk2s1
* diskutil list
* diskutil unmountdisk /dev/disk2
* sudo dd if=2020-02-13-raspbian-buster.img of=/dev/disk2 bs=2m
* touch ssh /SD-Card

Where SSH host keys live:
* sudo vi known_hosts 

On raspbian host

Hostname
* sudo raspi-config




