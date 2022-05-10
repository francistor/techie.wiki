## How to get the installation file

In my Google drive

## Compile libconfd with the current version of Openssl

Uncompress the `confd-basic-7.3.libconfd.tar.gz` file, where the source code is located

Install confd following the instructions.

Then

```
# Install ssl source code
sudo apt-get install libssl-dev

# Generate and install libconfd
cd ~/confd-basic-7.3.linux.x86_64/confd-basic-7.3/libconfd
make install CONFD_DIR=$HOME/confd install

# Generate and install crypto
make install CONFD_DIR=$HOME/confd crypto
make install CONFD_DIR=$HOME/confd install_crypto
```