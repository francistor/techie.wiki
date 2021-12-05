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

Get the partition to be grown with `lsblk`, and then `sudo growpart /dev/vda 3`

Resize to occupy all space with `sudo pvresize /dev/vda3`

Get the name of the volume group `sudo vgs`

Extend the logical volume `sudo lvextend -l +100%FREE /dev/name-of-volume-group/name-of-lv`

Resize the filesystem with `resize2fs /dev/name-of-vg` such as `sudo resize2fs /dev/ubuntu-vg/ubuntu-lv`



