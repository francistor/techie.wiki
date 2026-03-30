# OKD Installation on local Virtual Machines using libvirt

This document describes the procedure to install a local OKD Kubernetes cluster on top of virtual machines created with libvirt.

The full scripts are located in the (private) `francistor/okd github` repository.

## Context

OKD is the uptream project for Red Hat Openshift. It can be installed in many different ways. Here we are following the procedure in `https://docs.okd.io/latest/installing/installing_bare_metal/upi/installing-bare-metal.html`, which describes the steps to follow when using bare metal machines (as opposed to using cloud resources) and provisioned by the user (as opposed to being created by the OKD installer). The purpose of this document is to have a simpler version of the procedure, targeted at a specific use case: a local environment with some virtual machines created using Linux Virtualization (libvirrt).

