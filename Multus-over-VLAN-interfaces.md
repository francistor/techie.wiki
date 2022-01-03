In this setup, Kubernetes hosts have VLAN tagged interfaces, which are then used to attach Multus secondary pod interfaces using MACVLAN.
The hosts are prepared as in the script for vm creation in this project. They include a couple of VLAN tagged interfaces, using a netplan configuration such as the following

```
version: 2
ethernets:
  dummy0:
    match: 
      name: ens2
    dhcp4: false
    addresses: 192.168.122.2
    gateway4: 192.168.122.1
    nameservers: 
      addresses: [8.8.8.8]
  ens3: {}
vlans:
  vlan101:
    id: 101
    link: ens3
  vlan102:
    id: 102
    link: ens3
```