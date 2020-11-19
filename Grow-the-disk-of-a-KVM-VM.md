sources

```
https://computingforgeeks.com/how-to-extend-increase-kvm-virtual-machine-disk-size/
https://computingforgeeks.com/extending-root-filesystem-using-lvm-linux/

```

Shutdown the VM.

Get the image disk and resize it with `sudo qemu-img resize <image file> +10G`

Check the result with `sudo qemu-img info <image file>`

Notice that the file may be smaller than reported by qemu-img

Install utilities if necessary with `sudo apt -y install cloud-guest-utils`

Get the partition to be grown with `lsblk`, and then `sudo growpart /dev/vda 2`