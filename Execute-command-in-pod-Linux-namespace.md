Find the pid of the pod, using this command in the host on which that pod is running

Get the container id

```
# The wanted output is the first column
sudo crictl ps
```

It may be necessary to tell crictl where the endpoints are

```
crictl config --set runtime-endpoint=unix:///run/containerd/containerd.sock --set image-endpoint=unix:///run/containerd/containerd.sock
```

```
# Ignoring the standard error, which prints ugly messages
sudo crictl inspect --output go-template --template '{{.info.pid}}' 849bb2582d6e3 2>/dev/null
```

Or, oneliner

```
for pid in $(sudo crictl ps 2>/dev/null|grep <container-name>|awk '{print $1}'); do sudo crictl inspect --output go-template --template '{{.info.pid}}' $pid 2>/dev/null; done
```

Then execute the command

```
sudo nsenter -t <pid of the container> -n /bin/sh
```