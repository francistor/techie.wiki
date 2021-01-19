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

Apply the changes with `sysctl --system`*

* Error in main screen about "Deflector alias". Solved by stopping graylog (it is a service), deleting the index, configuring for auto creation of indices = false, and restarting again

`https://docs.graylog.org/en/4.0/pages/faq.html?highlight=deflector%20alias#how-do-i-fix-the-deflector-exists-as-an-index-and-is-not-an-alias-error-message`

* Graylog no receiving the logs from kubernetes workers. I needed to start manually the filebeats service in the workers

