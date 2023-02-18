# THIS PAGE IS DEPRECATED

# SD card Installation

This guide assumes you're using a linux machine to run all these commands. You'll have to adapt these instructions if you're on another OS.

## From an SD card backup

### Loading a backup

[Based on this guide](https://www.jetsonhacks.com/2020/08/08/clone-sd-card-jetson-nano-and-xavier-nx/)

- [Download Jetson SD card image](https://i.kym-cdn.com/photos/images/newsfeed/002/203/505/797.png) WARNING this link doesn't work yet.
- Find disk path
- Run all commands as root: `sudo su`
- `parted -l`
  - GUI version: open "Disks"
- `umount /dev/sdd1`
  - Replace /dev/sdd1 with the partition that the OS auto mounts.
- `gunzip -c ./tj2-porygon.img.gz | dd of=/dev/sdd bs=64K status=progress`
  - Replace /dev/sdd with the top level disk name
  - WARNING: you can very easily destroy your disk if you select the wrong one. Please use caution here.


### Creating a backup

- `sudo dd if=/dev/sdd conv=sync,noerror bs=64K status=progress | gzip -c > ./tj2-porygon.img.gz`
  - Replace `/dev/sdd` with the top level disk name
  - WARNING: you can very easily destroy your disk if you select the wrong one. Please use caution here.
