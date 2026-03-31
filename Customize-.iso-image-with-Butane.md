# Customize iso image with butane

This document describes a procedure to generate an .iso image that contains a specified ignition file. More specifically, the example shows the creation of an image with embedded public key for ssh and passwords.

The butane file must be translated from yaml to json. The `quay.io/coreos/butane` image has an utility for doing that

```bash
TMP_DIR=$(mktemp -d)
echo using temporary directory $TMP_DIR

# Create the butane file
echo -n "variant: fcos
version: 1.5.0
passwd:
  users:
    - name: root
      password_hash: $(echo $VM_PASSWORD | mkpasswd -s --method=SHA-512 --rounds=4096)
    - name: core
      password_hash: $(echo $VM_PASSWORD | mkpasswd -s --method=SHA-512 --rounds=4096)
      ssh_authorized_keys:
        - $(cat $HOME/.ssh/id_rsa.pub)
" > $TMP_DIR/butane.fcct

# Convert butane file to ignition format
docker run --pull=always --rm -i quay.io/coreos/butane:release --pretty --strict < $TMP_DIR/butane.fcct > $TMP_DIR/inject_key.ign
```
Now, we copy the original .iso to another file 

```bash
IMAGE_NAME_WITH_KEY=$IMAGE_NAME.withkey
cp $HOME/images/$IMAGE_NAME $HOME/images/$IMAGE_NAME_WITH_KEY

# This utility container modifies the original image. The image to modify must be made available to the container in a mount point 
docker run --rm -i -v $HOME/images/$IMAGE_NAME_WITH_KEY:/tmp/$IMAGE_NAME_WITH_KEY quay.io/coreos/coreos-installer:release iso ignition embed /tmp/$IMAGE_NAME_WITH_KEY < $TMP_DIR//inject_key.ign
echo generated iso file with key injection: $IMAGE_NAME_WITH_KEY
```