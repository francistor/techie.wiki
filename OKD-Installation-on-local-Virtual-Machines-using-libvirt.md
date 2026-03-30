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

TODO: Check if the hostname is relevant for the installation.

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

## Installation of the bastion host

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

The bastion host will use bind. It is installed using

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





