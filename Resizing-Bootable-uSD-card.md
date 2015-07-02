Here is an example of how one might resize the `root` partition to make the most use of the available space in a uSD card. This is helpful as the default `wic` kickstart file generates a DD-able image that fits into a 2GiB large uDS card. For example, about 6GiB of space would be left unused if your uSD is 8GiB large.

In summary, we will use:

1. `parted` tool to resize the `root` partition. 
3. `resize2fs` to resize the `root` filesystem to fit into the newly resized partition.

## 1. Resize the Root Partition

Launch `parted` utility like below. Make sure to use the correct path to your uSD. Here it is `/dev/sdb`. The `optimal` option aligns partitions for better performance.
```
$ sudo parted /dev/sdb -a optimal
GNU Parted 2.3
Using /dev/sdb
Welcome to GNU Parted! Type 'help' to view a list of commands.
```

Remove the `swap` partition with `rm 3` command. We can't grow the size of the `root` partition if the `swap` partition is located right after it. Then check the partition table with the `p` command. You should only see 2 partitions.

```
(parted) rm 3                                                             
(parted) p                                                                
Model: Generic- SD/MMC (scsi)
Disk /dev/sdb: 8010MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
 
Number  Start   End     Size    Type     File system  Flags
 1      65.5kB  16.8MB  16.8MB  primary  fat16        boot, lba
 2      25.2MB  1421MB  1396MB  primary  ext4
```

Now also remove the `root` partition. Note that removal of the partition does not actually wipe the data.
```
(parted) rm 2
```

Now create a new `root` partition with a larger size with `mkpart` command. The partition type is `primary`, and the start of the partition is `25.2MB`, and the end is `7500MB`. Here the start value is taken from the default partition table that we observed from step 1.
```                                                             
(parted) mkpart primary 25.2MB 7500MB                                     
(parted) p
Model: Generic- SD/MMC (scsi)
Disk /dev/sdb: 8010MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
 
Number  Start   End     Size    Type     File system  Flags
 1      65.5kB  16.8MB  16.8MB  primary  fat16        boot, lba
 2      25.2MB  7500MB  7475MB  primary  ext4
```

Now we can also recreate the `swap` partition. This time, we will fill it up to the end of the disk by specifying `100%`.

```
(parted) mkpart primary 7501MB 100%
(parted) p                                                                
Model: Generic- SD/MMC (scsi)
Disk /dev/sdb: 8010MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
 
Number  Start   End     Size    Type     File system  Flags
 1      65.5kB  16.8MB  16.8MB  primary  fat16        boot, lba
 2      25.2MB  7500MB  7475MB  primary  ext4
 3      7500MB  8010MB  510MB   primary
```

Quit out of `parted` by pressing `q`.

## 2. Resize the Root Filesystem
Now that we have resized the partition, we need to adjust the filesystem to make the use of the newly available space. Run the `resize2fs` tool on the `root` device. It will automatically grow the filesystem to take 100% of the available space.

```
$ sudo resize2fs /dev/sdb2
resize2fs 1.42 (29-Nov-2011)
Resizing the filesystem on /dev/sdb2 to 1825024 (4k) blocks.
The filesystem on /dev/sdb2 is now 1825024 blocks long.
```

Now you can make the swap filesystem with `mkswap` tool:
```
$ sudo mkswap /dev/sdb3
Setting up swapspace version 1, size = 497660 KiB
no label, UUID=aa659e16-54cd-4b56-bd4e-ff20a9cc6adf
```

And you are done!