
**LINUX/UNIX only**

In case you  want to manually update dreamos kernel into grub.img file. 

1. Create a loop device:

`losetup /dev/loop0 boot/grub.img`

(you must be root)

2. If you want to be able to mount/umount grub.img file from username you must edit your fstab file adding the following line: 

`/dev/loop0	/media/dreamos	rw,user	0	0`

Replace /media/dreamos with your mountpoint (the folder must be created if it doesn't exists)
(you must be root)
3. Now you can mount/umount simply typing:

`mount /media/dreamos` 

to mount, or
`umount /media/dreamos`

to umount.

To copy the kernel, once mounted you must copy the file dreamos img into /media/dreamos/boot/grub:
`cp dreamos.img /media/dreamos/boot/grup`