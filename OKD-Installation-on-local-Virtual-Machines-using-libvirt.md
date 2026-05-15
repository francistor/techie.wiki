# OKD Installation on local Virtual Machines using libvirt

This document describes the procedure to install a local OKD Kubernetes cluster on top of virtual machines created with libvirt.

The full scripts are located in the (private) `francistor/okd github` repository.

## Context

OKD is the uptream project for Red Hat Openshift. It can be installed in many different ways. Here we are following the procedure in `https://docs.okd.io/latest/installing/installing_bare_metal/upi/installing-bare-metal.html`, which describes the steps to follow when using bare metal machines (as opposed to using cloud resources) and provisioned by the user (as opposed to being created by the OKD installer). The purpose of this document is to have a simpler version of the procedure, targeted at a specific use case: a local environment with some virtual machines created using Linux Virtualization (libvirrt).

## High level summary

The virtual machines are created using libvirt.

We use the utility `openshift-installer` to get the name of the base image to download for the virtual machines on top of which OKD will operate. In latest versions, it is some Centos Stream.

First, a machine to host DNS and HAProxy is created. Then `openshift-installer` is used to create the ignition files for a bootstrap machine, three control nodes and one worker. This requires the specification of some cluster parameters in an `install-config.yaml` file. The machines are created with those ignition files and the software is autoinstalled on each one of them after rebooting. The process can be monitored with `openshift-installer` and, when the bootstrap is finished, the bootstrap machine can be deleted.

## Preparation of the host

We are assuming here that the host is a laptop with some Linux as the operating system. The code samples have been tested with Ubuntu. 64MB of RAM are required.

The packages for Linux virtualization are required

```bash
# Install packages
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager

# Make current user member of the kvm group
sudo adduser $(whoami) kvm
# Make it apply in the current session for convenience
newgrp kvm
```

As well as utilities for creation of virtual machines

```bash
sudo apt -y install libguestfs-tools
```

A libvirt network different than the default one is used, using the following definition which uses the `192.168.123.0/24 network and assigns fixed IP addresses and hostnames to the machines based on its MAC address.

Notice that the hostnames assigned have to match what is specified in `install-config.yaml` (as well as the DNS entries).

```xml
<network connections='10'>
  <name>openshift</name>
  <forward mode='open'>
  </forward>
  <bridge name='virbr2' stp='on' delay='0'/>
  <ip address='192.168.123.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.123.2' end='192.168.123.100'/>
      <host mac='be:be:ca:fe:00:02' name='bastion' ip='192.168.123.2'/>
      <host mac='be:be:ca:fe:00:03' name='bootstrap' ip='192.168.123.3'/>
      <host mac='be:be:ca:fe:00:04' name='control0' ip='192.168.123.4'/>
      <host mac='be:be:ca:fe:00:05' name='control1' ip='192.168.123.5'/>
      <host mac='be:be:ca:fe:00:06' name='control2' ip='192.168.123.6'/>
      <host mac='be:be:ca:fe:00:07' name='worker0' ip='192.168.123.7'/>
      <host mac='be:be:ca:fe:00:08' name='worker1' ip='192.168.123.8'/>
    </dhcp>
  </ip>
</network>
```

The machines are:
* `bastion` is the server hosting DNS and HAProxy
* `boostrap` is a temporary machine for the installation process and can be removed at the end
* `controlX` is the name for the Kubernetes control plane machines, where X can be 0, 1 or 2
* `workerX` is the name for the Kubernetes workers, where X can be anything starting with 0

Create the network using `virsh net-define openshift-network.xml` followed by `virsh net-autostart openshift` and `virsh net-start openshift`.

## Installation of the bastion virtual machine

A machine out of the Kubernetes cluster is needed for DNS and a load balancer.

The DNS is used by the Kubernetes installer to assign the role to each machine. Some normalized names (see below) must be mapped to the assigned IP addresses, and reverse resolution must also work, so that each machine can know its role. This is the way Red Hat has wanted to do it, and that is all. 

The load balancer is used to serve the Kubernetes API and an Openshift specific API know as Machine config. The load balancer pool for both includes first the bootstrap machine, and when only that machine is available all requests are directed to it. HAProxy is used.

### Creation of the virtual machine for the bastion host

We are using a rocky 9 instance. The qcow2 image can be downloaded using

```
curl -L -o $HOME/images/rocky9.qcow2 https://dl.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud-Base.latest.x86_64.qcow2
```

The instance is created using `virt-install` with some cloud-init data for configuration of the network and a non-root user. The creation script is located in `management-host/deploy-management-host.sh` (private) TODO: Test.

### DNS installation

The bastion host will use Bind as DNS server. It is installed using

```bash
sudo yum -y install bind
```

The configuration of bind is as follows. First, the global configuration file in `/etc/named.conf` in the default installation must be modified to:
* In the `options` section
  * Listen on all interfaces, instead of only the loopback, with `listen-on port 53 { any; };`
  * Avoid dnssec validation, using `dnssec-validation no`;
  * Optionally, forward requests for domains for which it is not authoritative with `forwarders { 8.8.8.8;}`. With the proposed integration with the `resolved` daemon (see later) this is not necessary, but will not hurt.
* Include an additional file with the zone definitions for our domain, which will be `franciscocardosogil.me`, adding at the end of the file `
include "/etc/named/named.conf.local";`

In the `/etc/named/named.conf.local`, the files with the zone entries are defined, one for the A records and another for the reverse resolution (PTR records)

```
zone "franciscocardosogil.me" {
	type master;
	file "/var/named/zones/db.franciscocardosogil.me";
};

zone "123.168.192.in-addr.arpa" {
	type master;
	file "/var/named/zones/db.192.168.123";
};
```

In the forward resolution zone file, in `/var/named/zones/db.franciscocardosogil.me`, the following entries are required. The names `controlX` and `workerX` must match the specification in the `install-config.yaml` file that will be described later, as well as the name of the cluster, which in our case is `mycluster`.

```
$TTL    604800
@       IN      SOA     bastion.franciscocardosogil.me. admin.franciscocardosogil.me. (
                  1     ; Serial
             604800     ; Refresh
              86400     ; Retry
            2419200     ; Expire
             604800     ; Negative Cache TTL
)

; name servers - NS records
  IN      NS     bastion 

; name servers - A records
bastion.franciscocardosogil.me.     IN      A       192.168.123.2
bootstrap.franciscocardosogil.me.   IN	    A	    192.168.123.3	 
control0.franciscocardosogil.me.    IN      A       192.168.123.4
control1.franciscocardosogil.me.    IN      A       192.168.123.5
control2.franciscocardosogil.me.    IN      A       192.168.123.6
worker0.franciscocardosogil.me.     IN      A       192.168.123.7
worker1.franciscocardosogil.me.     IN      A       192.168.123.8

api.mycluster.franciscocardosogil.me.				 IN    A   192.168.123.2 
api-int.mycluster.franciscocardosogil.me.			 IN    A   192.168.123.2 
*.apps.mycluster.franciscocardosogil.me.    			 IN    A   192.168.123.2 
etcd-0.mycluster.franciscocardosogil.me.    			 IN    A   192.168.123.4
etcd-1.mycluster.franciscocardosogil.me.    			 IN    A   192.168.123.5 
etcd-2.mycluster.franciscocardosogil.me.    			 IN    A   192.168.123.6 
console-openshift-console.apps.mycluster.franciscocardosogil.me. IN    A   192.168.123.2 
oauth-openshift.apps.mycluster.franciscocardosogil.me.     	 IN    A   192.168.123.2 
```
To take the changes, use `sudo systemctl restart named`.

The working of the DNS server may be checked with `dig`, both for forward and reverse resolution

```bash
# Forward
dig +noall +answer @bastion bootstrap.franciscocardosogil.me

# Reverse
dig +noall +answer @bastion -x 192.168.123.3
```

### DNS resolution in the virtual machines

The created virtual machines will use the DNS of the host (via the dnsmasq instance of the virtual network). In order to avoid making changes in the simple launch VM configuration, what we do is to force the host DNS resolved daemon in the host to forward the requests to our domain `franciscocardosogil.me` to our Bind server in the bastion host. To do that, create the file `/etc/systemd/resolved.conf.d/internal.conf` with the contents as follows (notice the `~`)

```ini
[Resolve]
DNS=192.168.123.2
Domains=~franciscocardosogil.me,~mycluster.franciscocardosogil.me
```

And restart the service with `systemctl restart systemd-resolved`

Check that the forwarding works using dig without specifying a different DNS server

```
dig +noall +answer bootstrap.franciscocardosogil.me
```

### Load balancer

The bastion host will use HAProxy as a Load Balancer. It is installed using

```bash
sudo yum -y install haproxy
```

The configuration file is located in `/etc/haproxy/haproxy.cfg`, and will define three load balancing instances, one for the Kubernetes API, another one for the machine configuration API, and another for the ports 80 and 443 of the workers. The contents are as follows

```
# Global settings
# 
# sudo setsebool -P haproxy_connect_any on
# Check configuration with  /usr/sbin/haproxy -c -V -f /etc/haproxy/haproxy.cfg
# Check detailed status with http://192.168.123.2:9000/stats
#---------------------------------------------------------------------
global
    maxconn     20000
    log         /dev/log local0 info
    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          300s
    timeout server          300s
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 20000

listen stats
    bind :9000
    mode http
    stats enable
    stats uri /

frontend ocp4_k8s_api_fe
    bind :6443
    default_backend ocp4_k8s_api_be
    mode tcp
    option tcplog

backend ocp4_k8s_api_be
    balance roundrobin
    mode tcp
    server      bootstrap 192.168.123.3:6443 check
    server      master0 192.168.123.4:6443 check
    server      master1 192.168.123.5:6443 check
    server      master2 192.168.123.6:6443 check

frontend ocp4_machine_config_server_fe
    bind :22623
    default_backend ocp4_machine_config_server_be
    mode tcp
    option tcplog

backend ocp4_machine_config_server_be
    balance roundrobin
    mode tcp
    server      bootstrap 192.168.123.3:22623 check
    server      master0 192.168.123.4:22623 check
    server      master1 192.168.123.5:22623 check
    server      master2 192.168.123.6:22623 check

frontend ocp4_http_ingress_traffic_fe
    bind :80
    default_backend ocp4_http_ingress_traffic_be
    mode tcp
    option tcplog

backend ocp4_http_ingress_traffic_be
    balance roundrobin
    mode tcp
    server      infra0 192.168.123.7:80 check
    server      infra1 192.168.123.8:80 check

frontend ocp4_https_ingress_traffic_fe
    bind :443
    default_backend ocp4_https_ingress_traffic_be
    mode tcp
    option tcplog

backend ocp4_https_ingress_traffic_be
    balance roundrobin
    mode tcp
    server      infra0 192.168.123.7:443 check
    server      infra1 192.168.123.8:443 check
```

The validity of the configuration file may be tested with `/usr/sbin/haproxy -c -V -f /etc/haproxy/haproxy.cfg`.

Reload the configuration with `sudo systemctl restart haproxy`.

The status of the load balancing pools can be checked in the URL `http://bastion:9000/stats`

## Getting the Openshift command line tools

We'll need the Openshift installer and the `oc` command, a replacement for `kubectl`.

### Openshift installer and pull secret

The openshift installer must be downloaded from `https://github.com/openshift/okd/releases`. This will define the version of OKD that will be installed.

For this lab, after untar we'll move the executable (`openshift-install`) to the base directory of the project, so that it is executing using `./openshift-install`. It could be located anywhere, taking into account that some commands need a switch specifying the location of the configuration files, as `--dir`.

This installation program requires a pull secret to retrieve images from a Red Hat repository. It seems that there are some public repos that could be used, but this option is not described here. To get the pull secret you need to be registered in Red Hat, which can be done even with a Google account. The relevant link is `https://console.redhat.com/openshift/install/pull-secret`. The contents of the pull secret will be used in the `install-config.yaml` file.

### oc command line utility

Download from `https://mirror.openshift.com/pub/openshift-v4/clients/oc/latest/`, and untar the file. We'll also assume that the executable is located in the base directory of the project.

## Getting the base image for Kubernetes nodes

The latest versions of OKD require that the nodes run Centos Stream.

The concrete image to use is the one reported by the installation utility

```bash
IMAGE_URL=$($BASE_DIR/openshift-install coreos print-stream-json | jq .architectures.x86_64.artifacts.metal.formats.iso.disk.location -r)
```
That image must be downloaded.

Now, there is a chicken and egg problem. The installation procedure requires to instantiate a virtual machine with the specified image and then run `coreos installer` passing an ignition URL. The problem is that in order to run that command, which eventually inject the specified public key, we need to login into the virtual machine. But the key is not yet injected.

The solution is to create a customized .iso file which includes an ignition file with our public key, and use that image to boot and run `coreos installer`. The procedure to do so requires creating a butane file, converting to json and using the `iso ignition embed` command of the `coreos-installer` image to embed it. The process is described in a companion wiki page.

## Preparing the cluster configuration and ignition files

Now we must create an `install-config.yaml` configuration file for `openshift-install`, which will generate the ignition files for the Kubernetes nodes.

```yaml
apiVersion: v1
baseDomain: franciscocardosogil.me
compute:
- hyperthreading: Enabled
  # Must match the hostnames
  name: worker
  # Must be set to 0 in UPI
  replicas: 0
controlPlane:
  hyperthreading: Enabled
  # Must match the hostnames
  name: control
  replicas: 3
metadata:
  name: mycluster
networking:
  clusterNetwork:
  - cidr: 10.100.0.0/14
    hostPrefix: 23
  networkType: OVNKubernetes
  serviceNetwork:
  - 172.30.0.0/16
platform:
  none: {}
pullSecret: '{"auths":{"cloud.openshift.com":{"auth":"b3B..}}'
sshKey: 'ssh-rsa AAAA..'
```

The key points to note here are the following:
* The baseDomain must be the same in the DNS server
* `compute.node` and `controlPlane.node` names must be consistent in this file, the hostnames assigned by libvirt and DNS. That is, you cannot use for instance `worker0` in one place and `compute0` in another.
* The `metadata.name`, that is, the name of the cluster, must also be the same one used in DNS
* The `pullSecret` is the one downloaded from the Red Hat portal
* the `sshKey` will be injected to the `core` user of the virtual machines

Copy the file to an empty directory that we'll name `ignition`, and execute the `openshift-install` utility, which will generate the ignition files

```bash
./openshift-install --dir ignition
```

Two important things to note here:
* The directory must be empty, except for the `install-config.yaml` file. If reusing the directory from previous attempts, some of the hidden files will be used and spoil the installation. The utility generates certificates with very short validity that tend to be reused. Start fully empty, taking care of hidden files.
* The utility will remove the `install-config.yaml` file. For this reason, it is important to keep a master copy in some other location.

## Publish the ignition files with an http server

The ignition files created by `openshift-install` have to be available to the virtual machines using http. A simple python server can be run for that purpose. Assuming that we want to use port 8082 and the files are generated in `$HOME/okd/ignition`

```bash
python3 -m http.server 8082 --directory $HOME/okd/ignition
```

## Instantiate the bootstrap machine

All the machines can be instantiated with

```bash
  virt-install --name $NAME --memory $MEMORY --vcpus $CPUS \
    --cdrom $HOME/images/$IMAGE_NAME_WITH_KEY \
    --disk size=30 \
    --os-variant centos-stream9 --virt-type kvm --network network=openshift,model=virtio,mac=be:be:ca:fe:00:$MACBYTE \
    --import --console pty,target_type=serial --noautoconsole
```

The image will get the correct IP address, associated to the specified MAC, if the libvirt openshift network is defined as detailed above.

After booting, execute the install process passing a parameter with the URL where the ignition files reside. That URL will specify a different file for the bootstrap machine, the control nodes and the workers. Since are using a customized iso file for creating the VM, we can ssh into it

```bash
ssh core@$BOOTSTRAP_IP_ADDRESS sudo coreos-installer install --ignition-url=http://192.168.123.1:8082/bootstrap.ign /dev/vda --insecure-ignition
```

Using `--insecure-ignition` relieves us from having to specify a hash of the file. `192.168.123.1` is an address of the host reachable by the virtual machines.

The bootstrap machine will then be restarted. Wait until the exposed API is available, which can be checked by asking for `https://$BOOTSTRAP_IP_ADDRESS:6443/readyz` until 200 is returned.

## Instantiate the control nodes

When the API exposed by the boostrap machine is available, the same process above must be followed for each one of the control nodes, specifying `master.ign` as the ignition file.

## Wait for the installation to be completed

The installation takes a long time, about 30 minutes.

The following command can be used to wait for the installation of the control plane to finish

```bash
.openshift-install wait-for bootstrap-complete --dir <dir-for-ignition-files>
```

You can also check that the three backends for the kubernetes and machine config API are available visiting `http://bastion:9000/stats`.

When the process is finished, the bootstrap machine must be stopped. This will also free some memory for the workers.

## Creating a worker

Follow again the same process for the workers, specifying `worker.ign` as the ignition file.

During the process, some Certificate Signing Requests must be approved. All certificates can be approved using this command

```bash
oc get csr -o go-template='{{range .items}}{{if not .status}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | xargs --no-run-if-empty $BASE_DIR/oc adm certificate approve
```







