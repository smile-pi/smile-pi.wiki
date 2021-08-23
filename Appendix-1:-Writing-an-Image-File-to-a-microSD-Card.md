## Download the latest image file.

The latest image file is stored here: 

[https://s3.amazonaws.com/smile-pi-images/smile_pi_gold_master_061818.img](https://s3.amazonaws.com/smile-pi-images/smile_pi_gold_master_061818.img)

## Find the name of your microSD card on your system.

Type `sudo diskutil list` to see something like this (It will look slightly different).

```
/dev/disk1
#:                       TYPE NAME                  SIZE       IDENTIFIER
0:     FDisk_partition_scheme                        *31.4 GB  disk1
1:             Windows_FAT_32                        104.9 MB  disk1s1
2:                      Linux                         31.3 GB  disk1s2
```
You're looking for the SD card /dev/disk[x]. It should be about the size of your SD card.

> If any of the partitions say "Macintosh" or "Apple" it's definitely __not__ that one. **Choosing the wrong disk can result in data loss!**

If you're using the SD card reader built into the Mac, then it's likely `dev/disk1`

Make sure you unmount the disk: `sudo diskutil unmountDisk /dev/disk[x]`

## Write image.

Change `~/Downloads/smile_pi_gold_master_[x].img` below to the path and name of the image file.

`sudo dd if=~/Downloads/smile_pi_gold_master_[x].img bs=4m | pv -s 128G | sudo dd of=/dev/rdisk[disk number from command above] bs=4m`

This usually takes about an hour. The `pv` command above will give you a progress bar. If you don't have `pv` already, you can install it using Homebrew. (see: http://ashleyangell.com/2013/11/pipe-viewer-pv-in-mac-osx/)

If you don't want to install `pv`, and just make the image without a progress bar, then just use the following command:

`sudo dd if=[path and name of image file] of=/dev/rdisk[disk number from command above] bs=4m`

For example:
`sudo dd if=~/Downloads/smile_pi_gold_master_061818.img bs=4m of=/dev/rdisk1 bs=4m`
