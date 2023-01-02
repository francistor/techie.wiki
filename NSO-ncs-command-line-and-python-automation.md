## Setup the example environment

We'll use the directory `~/nso-6.0/examples.ncs/getting-started/developing-with-ncs/0-router-network`

Clean up and start new netsim and ncs instances

```
make clean all
# Start the simulator
ncs-netsim start
# Start NSO in this directory. May be stopped later with ncs --stop
ncs
```

## Check the available configuration items using ncs

Enter the ncs client with `ncs_cli -C -u admin`

Enter configuration mode `config`

Navigate to one of the devices `devices device ex1`. Select the configuration with `config`. Press tab and verify that the only non-trivial option is `sys`. Go ahead. Use table completion to discover `dns`, `server`.

To check what is configured (assuming we have not yet typed `sys`, our pwd is `devices device ex1 \ config`), use `show full-configuration sys dns server`, which will render

```
devices device ex1
 config
  sys dns server 10.2.3.4
  !
 !
!
```

The same could have been achieved in non configuration mode with `show running-config devices device ex1 config sys dns`

## Check the available configuration items using the yang model

Go to the directory `packages/router/src/yang`

In the main file, which is `router.yang` there is a main module called `router` that import the other files. In this main module, there is a container called `sys` that includes another container called `dns` and uses a grouping called `dns` which is defined in `router-dns.yang`

```
container sys {
    [...]
    container dns {
      uses dns;
    }
[...]
}
```
The defined grouping looks like the below snippet. 
```
grouping dns {
[...]
   list server {
     key "address";
     max-elements "3";
     ordered-by user;
     leaf address {
       type inet:ip-address;
     }
   }
[...]
```

## Configure a new dns server

Given the above, a new server is added using, in configuration mode

```
devices device ex1 config sys dns server 172.0.0.1 
```
We may go to the root node and check the changes with `show configuration`. If we use instead `show full-configuration` we get everything, not only what we have changed.

## Change using python

```python
import ncs

with ncs.maapi.single_write_trans('admin', 'python') as t:
	root = ncs.maagic.get_root(t)
	ex1_device = root.devices.device['ex1']
	ex1_config = ex1_device.config
	dns_server_list = ex1_config.sys.dns.server
	dns_server_list.create("192.0.2.1")
	t.apply()
```

Instead of directly applying the configuration, do a dry run and then apply

```
with ncs.maapi.single_write_trans('admin', 'python') as t:
	root = ncs.maagic.get_root(t)
	ex1_device = root.devices.device['ex1']
	ex1_config = ex1_device.config
	dns_server_list = ex1_config.sys.dns.server
	dns_server_list.create("1.1.1.1")
	
	# Use the params object for dry running
	params = t.get_params()
	params.dry_run_native()
	result = t.apply_params(True, params)
	
	# Show what will be done
	print(result['device']['ex1'])
	
	# Apply
	t.apply_params(True, t.get_params())
```






 




