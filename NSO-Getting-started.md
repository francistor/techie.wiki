## Running the Cisco NSO examples

### Housekeeping

Start NSO `ncs`
Stop NSO `ncs --stop`
Check the NSO status `ncs --status|grep status`

Start network simulator `ncs-netsim start`
Stop network simulator `ncs-netsim stop`

Normally, the example directories may be cleaned with `make clean all`

### Setup

Source the ncsrc file in the home of the NSO installation.

```
ncs-netsim create-network $NCS_DIR/packages/neds/<name-of-ned> <instances> <prefix>
```

For instance

```
ncs-netsim create-network $NCS_DIR/packages/neds/cisco-ios-cli-3.0 3 c
```

Start the simulator

```
ncs-netsim start

# Connect to one of the devices
ncs-netsim cli-i c1
```

Create NSO instance
```
ncs-setup --netsim-dir ./netsim --dest .
```

Start NSO

```
ncs

# Connect to the NSO console with a Cisco like command line and user "admin"
ncs_cli -C -u admin
```

### Viewing and changing configuration

Viewing configuration
```
show running-config devices device <device-name> config <configuration-part>
```

Writting configuration

```
# Move to configuration mode
config

# Excecute command
devices device <name-of-device> config <section> <command>
```

At this stage, nothing has been commited to the CDB or the devices. To see what are the changes

```
show configuration

# To see what would be done exactly
commit dry-run outformat native
```

Commit

```
commit
```

There is a rollback file for each commit

```
do file show logs/rollback<commit-id>


# To execute the rollback
rollback configuration <commit-id>
```

To create a trace of what is happening between NSO and the devices

```
devices global-settings trace raw trace-dir logs
commit

# Reconnect, because this will only apply after that
devices disconnect
```

### Syncronization

If a configuration change is done manually, no commits are allowed.

To check the configuration state, use `devices check-sync`

To show the configuration changes, use `devices device c0 compare-config`

To force synchronization use, `devices sync-to` to overwrite from NSO or `devices sync-from` to use the device configuration

If a device is unavailable, the commit fails but stays in the commit queue, and is applied when the device is again online.

### Setup a new device using CLI

Start with a fresh instance of NSO, not yet pointing to a netsim directory

```
ncs-setup --dest . --ned-package ${NCS_DIR}/packages/neds/cisco-ios-cli-3.0

# Start ncs
ncs
```

Start network simulator, for instance with the setup of example 1. The device c0 is listening in 127.0.0.1 and port 10022

Create an authorization group that will use admin:admin as credentials.

```
devices authgroups group mygroup
default-map remote-name admin
default-map remote-password admin
top
```

Add the device

```
devices device myrouter0
address 127.0.0.1
port 10022
authgroup mygroup
device-type cli ned-id cisco-ios-cli-3.0
state admin-state unlocked
```

The `ssh fetch-host-keys` should work, but it does not for me, so we'll disable the checking of the host keys

```
devices device myrouter0 ssh host-key-verification none
```

Sync the configuration and verify the result

```
sync-config

# Exit configuration mode
devices check-sync
```

### Setup new device using netconf

Make sure to stop netsim and ncs

```
ncs --stop

# In the dir where netsim was running
ncs-netsim stop
```

Create a new netsim setup with a Juniper device

```
ncs-netsim create-network $NCS_DIR/packages/neds/juniper-junos-nc-3.0 1 j
ncs-netsim start
```

Create a NSO instance having the target package

```
ncs-setup --dest . --ned-package juniper-junos

# Start NSO
ncs
```

NSO detects the netsim directory and creates the configuration. Delete it

```
no devices device j0
```

Setup the authorizaton group. We need the password for admin in cdb/aaa_init.xml

```
devices authgroups group junipers
umap admin remote-name admin remote-password $0$admin
```

Setup the device in NSO. We need the port where netconf is listening, in `start.sh`

All the commands below must be in the same commit. If admin-state is in a different commit, it will fail.

```
devices device myjuniper0
 address   127.0.0.1
 port      12022
 authgroup junipers
 device-type netconf ned-id juniper-junos-nc-3.0
 state admin-state unlocked
```

Same problem as above, need to disable host key verification

For checking the communication with the devices, set the trace level and look at the log files

```
show full-configuration devices global-settings
<will show the location of the log files>
devices device <device-name> trace raw
commit
# Disconnect and connect again for settings to take effect
devices device <device-name> disconnect
devices device <device-name> connect
```
