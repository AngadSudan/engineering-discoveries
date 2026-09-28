## Pod

A pod is the smallest deployable unit in the k8s cluster. it is a collection of one or more containers sharing the same network and storage resources.

### CLI Way to start the pod

Using the base image we have for the container deployment we construct the pod in the following manner using the cli

```bash
    kubectl run <name> --image=<img-name> --port=<container-port>
```

`name` - stands for the name of your pod

`--image` - means the image that you want the container for

`--port` - means in the container the application is listening on this desire port for you to make a request

### Config file to start the pod

The yaml file for starting a pod goes as follows

```yaml
apiVersion: api/v1
Kind: Pod
metadata:
  name: nginx
spec:
  containers:
    - name: pod-name
      image: pod-image
      ports:
        - containerPort: 3000
```

read about the metadata fields for k8s object [here](/concepts/k8s-object-metadata.md)

The spec field in the pod is usually where we define the majority of the specifications of our pods regarding the pod restart policies or the runtimes for the pods. A vast majority of it can be studied [here](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/)

Now inside containers i have the following fields
`name` - the container name
`image` - the container image
`ports/containerPort` - which define the port at which the container is exposed

For our use i have build the local image `daksh-frontend` (feel free to use any of your locally build images for better understanding) so my config looks something like this

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: daksh-pod
  labels:
    environment: production
    app: frontend
spec:
  containers:
    - name: daksh-frontend-container
      image: daksh-frontend
      ports:
        - containerPort: 3000
```

now inorder to further utilize the config file i will be running the command using kubectl as follows

```bash
kubectl apply -f ./pod.yml
```

to see if your pods are running you can check by doing `kubectl get pods`

Incase you are using an image uploaded to the docker registry then your application would be fine but in case you are using a local image then you might be getting this error.

```bash
pal@pal:~$ kubectl get pods
NAME        READY   STATUS             RESTARTS   AGE
daksh-pod   0/1     ImagePullBackOff   0          2m48s
```

if you check the logs of your pods then you will see something like this

```bash
pal@pal:~$ kubectl logs daksh-pod
Error from server (BadRequest): container "daksh-frontend-container" in pod "daksh-pod" is waiting to start: image can't be pulled
```

To fix this you can use the following command and re-apply that config by updating the container to pull from local disk first by adding imagePullPolicy to the container spec.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: daksh-pod
  labels:
    environment: production
    app: frontend
spec:
  containers:
    - name: daksh-frontend-container
      image: daksh-frontend
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 3000
```

```bash
kind load docker-image daksh-frontend --name local-cluster
kubectl apply -f ./pod.yml
```

your output will turn out something like this

```bash
pal@pal:~/coding/learning/engineering-discoveries/k8s$ k get pods
NAME        READY   STATUS    RESTARTS   AGE
daksh-pod   1/1     Running   0          115s
pal@pal:~/coding/learning/engineering-discoveries/k8s$
```

### Creating multi-container pod

In a standard application communication between pods is directly not accessible so sometime you might want to run your backend and frontend in the same pod like this for clear communication

![multi-container-pod](/assets/multi-container-pod.png)

In order to apply this config we need to have the config updated into other to have multiple containers inside of it like this.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: daksh-pod
  labels:
    environment: production
spec:
  containers:
    - name: daksh-frontend-container
      image: daksh-frontend
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 3000
    - name: daksh-backend-container
      image: daksh-backend
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 8000
```

and you will have both the application ports ready to run and communicate directly.
