# Building a Local Kubernetes Cluster

## Docker Desktop

One of the easiest ways to build a local kubernetes environment is by using [docker desktop](https://www.docker.com/products/docker-desktop/).
This comes with a check box option to start a kubernetes cluster. It installs `kubectl` as well as setting up the credentials in `~/.kube/config`

### Enabling ingress
In order to view applications from outside the cluster, you need 3 things:
1. `ClusterIP` service to expose the application pods as a service
2. Ingress resource to route traffic to the service
3. [Ingress controller](https://kubernetes.github.io/ingress-nginx/deploy/#quick-start) to actually perform the routing

### Enabling a local repository

```bash
# Add the repo
helm repo add twuni https://helm.twun.io

# Install the registry using a LoadBalancer Service to expose the registry
helm upgrade --install registry twuni/docker-registry --namespace registry --create-namespace --set service.type=NodePort

export NODE_PORT=$(kubectl get --namespace registry -o jsonpath="{.spec.ports[0].nodePort}" services registry-docker-registry)
export ADDRESS=$(kubectl get --namespace registry services -o jsonpath="{.items[0].status.loadBalancer.ingress[0].hostname}")
echo http://$ADDRESS:$NODE_PORT
```

# Secrets Management

Kubernetes handles secrets using [Secrets](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/secret-v1/) resource.

## [Mounting secrets as a file](https://www.jeffgeerling.com/blog/2019/mounting-kubernetes-secret-single-file-inside-pod)

# Workload Resources

## Limits and Requests
The request is used during scheduling and represents the guaranteed resources available to the workload. Be that CPU or Memory. The workload is allowed to consume more from the available resource pool (Total - Requested) of a node for bursty workloads. It is *not recommended* to set limits for CPU as this may throttle your application. If you are regularly exceeding the requested amount, you likely need higher request and if you find workloads competing, you need a higher request.

Memory limits help to tame badly behaving apps and force them to restart. If Memory usage goes above the limit, the pod will be terminated. If there is resource pressure, k8s will look for pods working outside their requested range and will terminate them to make space. In some cases it might make sense to set the request and limit to be equal so that the pod is guaranteed a certain level or resource.

# Kubectl Commands

## General
- `kubectl {verb (get|describe)} {object (pods|secrets|deployments|services...)}`

## Use JSON Path to extract a single element
- `kubectl get {object (pods|secrets|deployments|services...)} {object name} --output jsonpath="{.path.to.object}"`

## View the resource manifest
- `kubectl get {object (pods|secrets|deployments|services...)} {object name} --output yaml`

## Container Logs
Without fancy interfaces like rancher, how to view the logs from a running or recently exited container

- `kubectl logs {POD_NAME}`
- `kubectl logs {POD_NAME} --previous`

## Entering a running container

You can get the container name:
1. `kubectl get pods`
2. Find the pod you need `kubectl describe pods {POD_NAME}`
3. Look for the keys under "Containers"
- `kubectl exec -it {POD_NAME} -c {CONTAINER_NAME} -- bash`

## Check deployment status
Blocking command which waits for successful rollout.

`kubectl rollout status deployment/{DEPLOYMENT_NAME} -n {NAMESPACE}`

## Starting a debug container within the cluster

`kubectl run -it --rm debug --image busybox --restart=Never -- sh`

`kubectl debug <podname> --image=busybox --attach`
https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/

## Config handling

Once you have more than 1 cluster e.g. Cloud service, local dev service, you will want to switch between them as a target.
The default configuration is in `~/.kube/config`, you can add other configs within the `~/.kube` directory. To have them appear to `kubectl` as a merged document you can use the [`KUBECONFIG` environment variable](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/#the-kubeconfig-environment-variable). A `:` delimited string of config files. Then `kubectl config view` will display the equivalent merge or all the available configs.

### Get available contexts
- `kubectl config get-contexts`

### Switch between them
- `kubectl config use-context {CONTEXT_NAME}`

## Rolling back deployments
Kubernetes store successive deployments as replicaSets. By default the previous 10 replicaSets are stored. If a new update introduces a regression in behaviour, the application can be rolled back to a previous/working replicaSet.

https://learnk8s.io/kubernetes-rollbacks

## Deleting stuck namespaces

Sometimes namespaces can get stuck deleting. Often it is because there is some resource remaining which is preventing deletion. It is best to deal with this first. You can check what this is using.

`kubectl get namespaces ${NAMESPACE}`

Via Lens or other editing interface, edit the stuck resource to set the finalizers to `[]`, this will allow it to be deleted and then the namespace should finish deleting by itself.

If you wish to nuke it you can follow these steps:

1. Download the namespace config in json format `kubectl get namespace ${NAMESPACE} -o json > namespace.json`
2. Remove the finalizers from the finalizers list (vi or whatever editor)
3. Re-upload the resource to the API. `kubectl replace --raw "/api/v1/namespaces/${NAMESPACE}/finalize" -f namespace.json`

This should clear it.
_Instructions from: https://programming.vip/docs/how-to-completely-delete-the-namespace-that-has-been-stuck-in-terminating-in-eks.html_

# Kubernetes Dashboard
- [Octant](https://github.com/vmware-tanzu/octant) - A nice looking dashboard which improves on the standard one and runs outside the cluster using kubeconfig to connect.
- [Lens](https://k8slens.dev/) - Nice looking desktop application. Cleaner UI than Octant but can be less obvious to find some of the debug information.

# Kubernetes Development
[https://github.com/okteto/okteto](https://github.com/okteto/okteto)