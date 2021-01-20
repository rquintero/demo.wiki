# Flashing SD Card(Mac)

* Disk Utility
* sudo newfs_msdos -F 16 /dev/disk2s1
* sudo dd if=2020-02-13-raspbian-buster.img of=/dev/disk2 bs=2m
