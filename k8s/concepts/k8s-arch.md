## K8s architechture

K8s is a container orchestration tool. It controls the way your container run up and spin and ultimately help you automate those rather than a manual person controlling things.

In k8s you have containers running on seperate machines which we refer to as Nodes. A node can be classified into 2 major entities, a `control-plane` and a `worker`.

### The control plane

![control-plane-arch](/assets/arch.png)

The control page consist of quite a few components that help kubernetes manage the application as it is.
The first component being the

`kube-apiserver` - kube api server is the part of the kubernetes control plane that exposes the kubernetes HTTP Api-server for tools like kubectl to interact with and create kubernetes object. You can also programatically interact with your kubernetes cluster using the kube-apiserver

`etcd` - it is a highly consistent and highly available key-value store that k8s store inorder to store its config , state and metadata.

`kube control manager` - it is like the daemon that embeds the core control loops responsible for maintaining the cluster's desired state. it constantly runs a loop to monitor the cluster's current state, runs re-concilation algorithms and make correctness steps like auto-scaling the cluster.

`kube-scheduler` - Control plane component that watches for newly created Pods with no assigned node, and selects a node for them to run on. It is reponsible for spinning up a new pod into the desired node based on pre-defined k8s factors.

`cloud control manager` - it is yet another optional component. As you might know there are different platforms on which kubernetes can be run like AWS, GCP etc. CCM is the one responsible for making sure that the same config works the same with any of the cloud of your choice (cloud-native). Since we are working locally it is optional.

### The worker node

![worker-arch](/assets/worker.png)

The worker node also consist of multiple different components.

`container-runtime` - the runtime enviornment responsible for running of containers on the node

`kublet` - the part of the worker responsible for running of the container continously and monitoring them. They act as a bridge between the control plane and container runtime.

`kube-proxy` - it is a network proxy that is used to route the network traffic to appropriate pod and services.
