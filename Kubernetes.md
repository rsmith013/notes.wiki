# Kubernetes

## Secrets

### [Mounting secrets as a file](https://www.jeffgeerling.com/blog/2019/mounting-kubernetes-secret-single-file-inside-pod)

## Kubectl Commands

## General
- `kubectl {verb (get|describe)} {object (pods|secrets|deployments|services...)}`

#### Use JSON Path to extract a single element
- `kubectl get {object (pods|secrets|deployments|services...)} {object name} --output jsonpath="{.path.to.object}"`

#### View the resource manifest
- `kubectl get {object (pods|secrets|deployments|services...)} {object name} --output yaml`

### Container Logs
Without fancy interfaces like rancher, how to view the logs from a running or recently exited container

- `kubectl logs {POD_NAME}`
- `kubectl logs {POD_NAME} --previous`

### Entering a running container

You can get the container name:
1. `kubectl get pods`
2. Find the pod you need `kubectl describe pods {POD_NAME}`
3. Look for the keys under "Containers"
- `kubectl exec -it {POD_NAME} -c {CONTAINER_NAME} -- bash`