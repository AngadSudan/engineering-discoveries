## Object metadata

In k8s clusters to identify and manage various constructs of kubernetes you usually have these 3 field values `name`, `labels` and `annotations`.

### Name

Each object in your cluster has a Name that is unique for that type of resource. Every Kubernetes object also has a UID that is unique across your whole cluster.

A name is a client provided string that refers to that object. Names must be uniquely identifiable within a namespace at any given time.

k8s uses these 4 fields to uniquely identify a resource.

- `Api groups`
- `Resource types`
- `namespace`
- `Name`

> Name is for unique user provided attribute, for non unique user provided attribute we have labels and annotations

---

### Labels

Labels are key-value pairs attached to the objects such as pods. Labels are intended to be used to specify identifying attributes of the objects that are relevant to the users.

They can be used to classify an object into subsets. Each object can have a set of key/value labels defined. Each Key must be unique for a given object.

Example labels:

```bash
"release" : "stable", "release" : "canary"
"environment" : "dev", "environment" : "qa", "environment" : "production"
"tier" : "frontend", "tier" : "backend", "tier" : "cache"
"partition" : "customerA", "partition" : "customerB"
"track" : "daily", "track" : "weekly"
```

> Unlike names and UIDs, labels do not provide uniqueness.Via a label selector, the client/user can identify a set of objects. The label selector is the core grouping primitive in k8s.

---

### Annotations

You can use Kubernetes annotations to attach arbitrary non-identifying metadata to objects. Clients such as tools and libraries can retrieve this metadata.

The core differences between annotations and labels are as follows

| Feature             | Labels                          | Annotations                   |
| :------------------ | :------------------------------ | :---------------------------- |
| **Primary Purpose** | Identification and selection    | Non-identifying metadata      |
| **Usage**           | Built-in controllers, selectors | External tools, human context |
| **Indexing**        | Indexed (efficient queries)     | Not indexed                   |
| **Size Limit**      | Max 63 characters               | Max 256 KiB total             |
| **Syntax**          | Strict (alphanumeric, RFC 1123) | Flexible (any string/JSON)    |
| **Queryable?**      | Yes (via `kubectl get -l`)      | No                            |
