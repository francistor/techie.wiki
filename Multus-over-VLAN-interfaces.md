In this setup, Kubernetes hosts have VLAN tagged interfaces, which are then used to attach Multus secondary pod interfaces using MACVLAN.
The hosts are prepared as in the script for vm creation in this project. They include a couple of VLAN tagged interfaces, using a netplan configuration such as the following (Notice that the vlan interfaces have not IP addresses assigned - this was not tested).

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

This will create a couple of interfaces that appear as `vlan101@ens3` and `vlan102@ens3` in `ip link show`, but the names to be used in Kubernetes are `vlan101` and `vlan102`

If not already done, install Multus

```
git clone https://github.com/k8snetworkplumbingwg/multus-cni.git && cd multus-cni
cat ./deployments/multus-daemonset-thick-plugin.yml | kubectl apply -f -
```

Create a couple of Network Attachment Definitions, using fixed IP addresses

```
cat << EOF | kubectl apply -f -
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: mynad1
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "macvlan",
      "master": "vlan101",
      "mode": "bridge",
      "ipam": {
        "type": "static",
        "addresses": [
           {
             "address": "10.10.0.1/24"
           }
         ]
      }'
EOF

cat << EOF | kubectl apply -f -
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: mynad2
spec:
  config: '{
      "cniVersion": "0.3.0",
      "type": "macvlan",
      "master": "vlan101",
      "mode": "bridge",
      "ipam": {
        "type": "static",
        "addresses": [
           {
             "address": "10.10.0.2/24"
           }
         ]
      }'
EOF
```

And create a couple of pods, each one using one of those network attachment definition

```
cat << EOF| kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: samplepod1
  annotations:
    k8s.v1.cni.cncf.io/networks: mynad1 
spec:
  containers:
  - name: samplepod
    command: ["/bin/ash", "-c", "trap : TERM INT; sleep infinity & wait"]
    image: alpine
EOF

cat << EOF| kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: samplepod2
  annotations:
    k8s.v1.cni.cncf.io/networks: mynad2 
spec:
  containers:
  - name: samplepod
    command: ["/bin/ash", "-c", "trap : TERM INT; sleep infinity & wait"]
    image: alpine
EOF
```
The two pods may ping each other using the secondary interface

