## Kind

Kind or commonly refered to as kubernetes inside docker is the one that can be used inorder to start a local kubernetes cluster. There are many other tools as well that can be utitilized for it like `minikube`.

---

### Pre-requisites

- Docker
- container

---

### Starting a cluster using commands

For every task that can be done there are commands and there are configuration files. Now the configuration files are usually written as `.yaml`. YAML or YAML ain't a markup language is just a way of writing and converying your syntax just like JSON. It's better to have a quick read about the way of writing YAML before diving into k8s.

A simple k8s cluster can be run up using the command

```bash
kind create cluster
```

Many flag options are available here like the

- `--name` - for naming your cluster incase you have multiple clusters
- `--config` - for path to the kind config file

---

### Starting a cluster using the config files

usually running commands is avoided as a good practice for Devops. Suppose you ran a kind command in your cluster to spin up a new `POD` (assume like a container for now) and some other developer need to run the same command again how do you know what's the current state of your k8s cluster that's why we store it in YAML config files so that each developer knows whats happening in a declarative manner.

The config written is as follows

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
```

This is the minimum configuration you need to spin up a cluster. Other than that your cluster can have multiple other options for IPV4 and IPV6, default CDNs and what not which you can study from the kind configurations.

However this file yet doesn't explain the architecture of k8s which you can read here [architechture](./k8s-arch.md).

The way to control how big your cluster is for containers to be orchestrated is by defining a more precise config like this

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

This setup is what can be used inorder to spin up a cluster with 1 control-plane and 2 worker nodes. Which is usually perfered.

with this config written you can start your cluster using the following startup command

```bash
kind create cluster --name local-cluster --config ./config/cluster.yml
```

this pull down the `kindest/node` image and run the output the following logs

```bash
Creating cluster "local-k8s-cluster" ...
 ✓ Ensuring node image (kindest/node:v1.35.0) 🖼
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-local-k8s-cluster"
You can now use your cluster with:

kubectl cluster-info --context kind-local-k8s-cluster

Not sure what to do next? 😅  Check out https://kind.sigs.k8s.io/docs/user/quick-start/
```

After this run the command `kubectl cluster-info --context kind-local-cluster` inorder for the kubectl to know which cluster you want to refer to incase you have multiple clusters. This info is usually fetched from `~/.kube/config`

### Deleting a K8s cluster

To shut down the cluster you can use the following command

```bash
kind delete cluster --name local-cluster
```
