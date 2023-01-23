## Deployment status during node failure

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