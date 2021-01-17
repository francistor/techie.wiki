## Caveats

Before installing lxd with snap, remove the dpkg version. Otherwise two versions are installed side by side

```
sudo dpkg --remove lxd
sudo dpkg --remove lxd-client
```

Change some kernel parameters. Otherwise the kubelet continuously restarts

```
# Edit /etc/sysctl.conf to add
kernel.panic = 10
kernel.panic_on_oops = 1
vm.overcommit_memory = 1
```

This parameter is needed by elasticsearch
```
vm.max_map_count=262144
```

Apply the changes with `sysctl --system`