In all the machines, create a privileged user

```
# Create the user 
sudo adduser cephuser
  [Answer the questions, using 'cephuser' as password for simplicity]

# Make it a sudoer without password required
echo "cephuser ALL = (ALL) NOPASSWD:ALL" |sudo tee /etc/sudoers.d/cephuser
sudo chmod 0440 /etc/sudoers.d/cephuser
```

Allow passwordless ssh access from n1, which will be used as the installer node, to itself, `n2` and `n3`. In order to do that, in n1 using `cephuser`

```
# Use the defaults. Do not set a passphrase
ssh-keygen
# You will be asked for the cephuser password, which is 'cephuser'
ssh-copy-id cephuser@n2
ssh-copy-id@cephuser@n3
```