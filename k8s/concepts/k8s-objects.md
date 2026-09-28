## K8s Objects

In Kubernetes terminology, constructs generally refer to two distinct concepts depending on the context: `the core API objects` used to define cluster state, or the `composable code units` used in Infrastructure-as-Code tools like cdk8s

### Core k8s API Objects

These are the fundamental blocks that developers use to manage the workloads around the services. These key constructs include

| Construct          | Objective                                                                                                                                                               | Further reading                                  |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Pod                | The smallest deployable unit in Kubernetes; one or more containers sharing network and storage resources. Pods are ephemeral and may be recreated by the control plane. | [Read more](./construct/pod.md)                  |
| Deployment         | Manages the creation, scaling, and replacement of Pods to maintain the desired application state.                                                                       | [Read more](./construct/deployment.md)           |
| Service            | Provides stable networking, including an IP address and DNS name, for accessing Pods.                                                                                   | [Read more](./construct/service.md)              |
| ConfigMap & Secret | Externalizes configuration and sensitive information so it does not need to be embedded in container images.                                                            | [Read more](./construct/secrets.md)              |
| Namespace          | Organizes resources and helps restrict access to them through Kubernetes authorization policies.                                                                        | [Read more](./construct/namespace.md)            |
| Ingress            | Manages external incoming traffic, typically HTTP or HTTPS, to services in the cluster.                                                                                 | [Read more](./construct/ingress.md)              |
| Helm chart         | Packages Kubernetes resources and configuration templates so an application can be deployed as a single unit.                                                           | [Read more](https://helm.sh/docs/topics/charts/) |
