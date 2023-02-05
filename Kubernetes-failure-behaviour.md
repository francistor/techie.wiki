## Deployment status during node failure

Summary: Pods are recreated

Create a deployment with the contents in `simple-deployment.yaml`.

It will spin up three replicas. Now, stop one of the virtual machines for worker. For instance, `vm4`.

Almost immediately, the node will show a status as `NotReady`, but the deployment will still show 3 replicas, one of them in `vm4`.

If the pods are monitored with `--watch`, you can see that after a few minutes (around five), the pod is moved to `Terminating` state and another instance is created in another worker. The pod stays in `Terminating` state until the old worker node is up again.

```
francisco@h2:~/techie/k8s-installer$ kubectl get pods -o wide --watch
NAME                                     READY   STATUS    RESTARTS   AGE     IP               NODE   NOMINATED NODE   READINESS GATES
test-simple-deployment-ccd5f9d6b-2qpcw   1/1     Running   0          5m3s    10.251.64.210    vm4    <none>           <none>
test-simple-deployment-ccd5f9d6b-jwvvf   1/1     Running   0          5m3s    10.251.162.84    vm3    <none>           <none>
test-simple-deployment-ccd5f9d6b-kwpnp   1/1     Running   0          4m29s   10.251.185.204   vm2    <none>           <none>


test-simple-deployment-ccd5f9d6b-2qpcw   1/1     Running   0          8m2s    10.251.64.210    vm4    <none>           <none>
test-simple-deployment-ccd5f9d6b-2qpcw   1/1     Terminating   0          8m2s    10.251.64.210    vm4    <none>           <none>
test-simple-deployment-ccd5f9d6b-k7cxm   0/1     Pending       0          0s      <none>           <none>   <none>           <none>
test-simple-deployment-ccd5f9d6b-k7cxm   0/1     Pending       0          0s      <none>           vm3      <none>           <none>
test-simple-deployment-ccd5f9d6b-k7cxm   0/1     ContainerCreating   0          0s      <none>           vm3      <none>           <none>
test-simple-deployment-ccd5f9d6b-k7cxm   0/1     ContainerCreating   0          1s      <none>           vm3      <none>           <none>
test-simple-deployment-ccd5f9d6b-k7cxm   1/1     Running             0          2s      10.251.162.86    vm3      <none>           <none>
```

## Statefulset status during node failure

Summary: Pods are NOT recreated

Create a statefulset using `simple-statefulset.yaml`.

It will also spin up three replicas. Let's stop one of the virtual machines. After a few minutes, the status of the affected pod is `Terminating`, but no other pod will be created.

```
francisco@h2:~/techie/k8s-fault-tolerance$ kubectl get pods -o wide --watch
NAME                   READY   STATUS    RESTARTS   AGE   IP               NODE   NOMINATED NODE   READINESS GATES
simple-statefulset-0   1/1     Running   0          97s   10.251.64.224    vm4    <none>           <none>
simple-statefulset-1   1/1     Running   0          97s   10.251.162.111   vm3    <none>           <none>
simple-statefulset-2   1/1     Running   0          95s   10.251.185.224   vm2    <none>           <none>

simple-statefulset-1   1/1     Running   0          2m32s   10.251.162.111   vm3    <none>           <none>
simple-statefulset-1   1/1     Running   0          7m38s   10.251.162.111   vm3    <none>           <none>
simple-statefulset-1   1/1     Terminating   0          7m38s   10.251.162.111   vm3    <none>           <none>

```

The DNS names of the pods are `<name-of-pod>.<name-of-governing-service>.<namespace>.svc.cluster.local`. Also, the DNS name `<name-of-governing-service>.<namespace>.svc.cluster.local` points to all available instances. The one that is terminating is not present

```
/ # nslookup simple-statefulset.default.svc.cluster.local
Server:		10.252.0.10
Address:	10.252.0.10:53


Name:	simple-statefulset.default.svc.cluster.local
Address: 10.251.185.224
Name:	simple-statefulset.default.svc.cluster.local
Address: 10.251.64.224
```

You can query for the member of the set asking for a SRV record, which will again show only the pods that are up

```
/ # nslookup -type=SRV simple-statefulset.default.svc.cluster.local
Server:		10.252.0.10
Address:	10.252.0.10:53

simple-statefulset.default.svc.cluster.local	service = 0 50 80 simple-statefulset-0.simple-statefulset.default.svc.cluster.local
simple-statefulset.default.svc.cluster.local	service = 0 50 80 simple-statefulset-2.simple-statefulset.default.svc.cluster.local
```

DNS reacts to pods being available as soon as the node is down, not when the pod state is `Terminating`.

## Stopping and starting a node

After the node is back, it will have a taint preventing the scheduling of pods

```
Taints:             node.kubernetes.io/unschedulable:NoSchedule
```

It has to be removed with `kubectl uncordon <node-name>`

This prevents a Ceph three node cluster to recover gracefully from a node shutdown. 

## Recovering the contents of a Persistent Volume with `Retain` reclaim policy

The default storage class created by Rook has `Delete` reclaim policy. So, the persistent volumes created also have that policy and are removed along with the PVC that created them.

To create a new storage class with the `Retain` policy, use a modification of the default Storage Class, but changing the value of the `reclaimPolicy`, as in the `rook-ceph-block-retain-sc.yaml` example under the `storage` folder

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rook-ceph-block-retain
# Change "rook-ceph" provisioner prefix to match the operator namespace if needed
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  # clusterID is the namespace where the rook cluster is running
  # If you change this namespace, also change the namespace below where the secret namespaces are defined
  clusterID: rook-ceph # namespace:cluster

  pool: replicapool
  imageFormat: "2"
  imageFeatures: layering

  # The secrets contain Ceph admin credentials. These are generated automatically by the operator
  # in the same namespace as the cluster.
  csi.storage.k8s.io/provisioner-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph # namespace:cluster
  csi.storage.k8s.io/controller-expand-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph # namespace:cluster
  csi.storage.k8s.io/node-stage-secret-name: rook-csi-rbd-node
  csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph # namespace:cluster

  csi.storage.k8s.io/fstype: ext4

allowVolumeExpansion: true
reclaimPolicy: Retain
```

Then, create a pvc and a pod that uses it

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: mypvc
spec:
 storageClassName: rook-ceph-block-retain
 accessModes:
 - ReadWriteOnce
 resources:
   requests:
     storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: pvc-test-pod
spec:
  volumes:
    - name: pvc-volume
      persistentVolumeClaim:
        claimName: mypvc
  containers:
    - name: pvc-test
      image: alpine:3.17
      command: ["/bin/sh"]
      args: ["-c", "sleep 3600"]
      volumeMounts:
        - mountPath: "/tmp/pvc-volume"
          name: pvc-volume
```

Create a file in /tmp/pvc-volume and then delete first the pod and then the PVC.

The PV will report, even after the PVC is deleted, that is has an associated claim pointing to the old one

```
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM           STORAGECLASS             REASON   AGE
pvc-9b970bdd-cead-4c63-920b-523041033546   1Gi        RWO            Retain           Released   default/mypvc   rook-ceph-block-retain            16m
```

It is necessary to remove the claimRef in order to allow the PV to be rebound again

```
kubectl patch pv pvc-9b970bdd-cead-4c63-920b-523041033546 -p '{"spec":{"claimRef":null}}'
```

Now you can create a PVC that points directly to that volume, using the `volumeName` property. The `storageClassName` must match also the one in the original volume.

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: mypvc
spec:
 storageClassName: rook-ceph-block-retain
 volumeName: pvc-9b970bdd-cead-4c63-920b-523041033546
 accessModes:
 - ReadWriteOnce
 resources:
   requests:
     storage: 1Gi
```

If you create a pod that used the PVC, it will have access to the original contents of the volume.





