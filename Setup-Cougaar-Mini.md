## Step 1: Setup `kubectl`

* Follow [these](http://kubernetes.io/docs/user-guide/prereqs/) instructions for your environment.

### Verify Kubernetes CLI

`kubectl config view`

## Step 2: Setup [Minikube](https://github.com/kubernetes/minikube/#minikube)

* Follow [these](https://github.com/kubernetes/minikube/releases/) instructions for your environment.

### Start Minikube

```
minikube start

## EXPECTED OUTPUT
Starting local Kubernetes cluster...
Starting VM...
SSH-ing files into VM...
Setting up certs...
Starting cluster components...
Connecting to cluster...
Setting up kubeconfig...
Kubectl is now configured to use the cluster.
```

## Step 3: Setup CougaarIO on Local Minikube