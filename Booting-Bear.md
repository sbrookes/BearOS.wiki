Note: Bear is intended to be booted as a Ramdisk using memdisk. It does not have a disk driver and cannot boot from a hard drive.

The Bear kernel can be booted on qemu. Here's how:

1. Make sure you are running a tftp server. See for example: https://askubuntu.com/questions/201505/how-do-i-install-and-run-a-tftp-server

2. Download a syslinux distribution to get memdisk. Version 4.04 has been tested to work: https://mirrors.edge.kernel.org/pub/linux/utils/boot/syslinux/

3. Copy `syslinux-4.04/memdisk/memdisk` and `syslinux-4.04/core/pxelinux.0` into the tftp server directory (e.g. /tftpboot)

4. Make the file `/tftpboot/pxelinux.cfg/default` and set the following parameters:

``` 
DEFAULT bear

LABEL bear
  LINUX memdisk
  INITRD bear_hdd
  APPEND raw pause
```

5. Download and/or build the a suitable qemu version. We have tested with version 2.12.0

6. Build bear. Note that to boot the kernel alone you need to make sure the appropriate lines are commented out in `tools/fdisk/partition.sh.standalone`: 

```
# these two lines for booting bear kernel AND hypervisor
#sudo cp $BEAR_BIN/hypv partition/binaryte
#sudo cp $BEAR_BIN/kernel partition/kernel

# this line for booting bear kernel WITHOUT hypervisor.
sudo cp $BEAR_BIN/kernel partition/binaryte
```

7. Run qemu: 

```
qemu-2.12.0/x86_64-softmmu/qemu-system-x86_64 -cpu host -accel kvm -netdev user,id=net0,net=192.168.88.0/24,tftp=/tftpboot/,bootfile=pxelinux.0 -device virtio-net-pci,netdev=net0 -serial stdio -m 4096 -smp 8
```