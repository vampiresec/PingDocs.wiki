# My Kubernetes Notes

## kubernetes softwares

1. Local
    - KinD (Kubernetes in Docker container) (LightWeight)
    - Minikube (Heavy)
    - K3s
2. Cloud
    - EKS (AWS Elastic Kubernetes Service)
    - GKE (Google Kubernetes Engine)
    - AKS (Azure Kubernetes Service)
  
**Note**: Used local softwares KinD & MiniKube for learning pusposes

## Reference links

- [KinD Documetation](https://kind.sigs.k8s.io/)
- [kubectl cheatsheet](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [MiniKube Documentation](https://minikube.sigs.k8s.io/docs/)

## Create cluster

- `kind create` # Create single node consists of control-panel and acts as worker node as well
- `kind create cluster --name=my-first-cluster`  # Creates cluster with name
- `kubectl get nodes` # to get nodes list
- `kind create cluster --config config.yaml` # with config file

_**config.yaml**_:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
# Creates 1 control plane and 2 worker nodes
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

## Pods

- Smallest Deployable unit in the cluster
- It represents a single instance of a running process in your cluster.
  
_**Commands:**_

- `kubectl run --image=nginx nginx-pod` # Starts nginx pods
- `kubectl logs nginx-pod` # to get the logs of the pod
- `kubectl logs -f nginx-pod` # tail the logs
- `kubectl edit pod <pod name>` # edit pods in runtime
- `kubectl apply -f <yaml file>` # to update existing pod values from file or create a new
- `kubectl exec -it <pod-name> -- COMMAND` # Run comands in pod

_**config.yaml**_:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod1
  labels:
    app: version1
    env: test
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
```

## kubernetes Deployment

Deployment is a higher-level resource object that provides declarative updates for Pods and ReplicaSets. It allows you to define the desired state of your application, including the container image, the number of replicas (instances) to run, and how updates should be rolled out.
_**Commands:**_

- `kubectl create deployment <name> --image=<image> --replicas=4` # to create deployment with 4
- `kubectl scale deployment <name> --replicas=<number>` #  to scale up or down replicas
- `kubectl create deployment sample --image=nginx --dry-run=client -o yaml` # to dry run the deployment
- `kubectl rollout restart deployment <name>` # restart the deployment
- `kubectl rollout undo deployment <name>` # to rollback the changes
- `kubectl get deloyment --watch` # tail deployment status

_**config.yaml**_:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: sample80
  name: nginx80deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sample80
  template:
    metadata:
      labels:
        app: sample80
    spec:
      containers:
      - image: nginx
        name: nginx
        ports:
        - containerPort: 80
```

## kubernetes Services

Service is an abstract way to expose an application running on a set of Pods as a network service. It defines a logical set of Pods and a policy by which to access them.

_**types**_:

1. **clusterIp** : Exposes the Service on an internal IP address within the cluster, making it only reachable from within the cluster.
2. **nodePort** : Exposes the Service on a static port on each Node in the cluster, making it accessible from outside the cluster using the Node's IP address and the NodePort.
3. **loadBalancer** : Exposes the Service externally using a cloud provider's load balancer, providing a dedicated external IP address and often advanced load balancing features.
4. **externalName** : Maps the Service to an arbitrary DNS name, useful for connecting to external services.

_**Commands:**_

- `kubectl expose <po|deploy|rc|svc|rs> --port=80` # expose port 80 on resources

_**config.yaml**_:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-clusterip-service
spec:
  selector:
    app: sample80
  ports:
  - protocol: TCP
    port: 80
```

## ENV/ Config maps

In Kubernetes, both environment variables and ConfigMaps are used to provide configuration to applications running in Pods, but they serve different purposes and offer distinct advantages.

### Environment Variables

- **Directly set within Pod definition:** Environment variables are defined directly within the container specification of a Pod or Deployment YAML.
- **Simple for small, static values:** They are straightforward to use for a few, relatively static configuration parameters that don't change frequently
- **Tied to the container:** If an environment variable needs to be changed, the Pod or Deployment usually needs to be updated and potentially restarted to apply the changes.
- **Limited scope:** Environment variables are specific to the container they are defined in.

example:

![img](images/2025-12-09-14-55-15.png)

### ConfigMaps

- **Separate Kubernetes object:** ConfigMaps are distinct Kubernetes API objects that store non-sensitive configuration data as key-value pairs or entire configuration files.
- **Decoupling configuration:** They allow you to separate configuration details from your application code and container images, promoting reusability and easier management across different environments.
- **Dynamic updates:** ConfigMaps can be updated independently of the Pods consuming them. When a ConfigMap is updated, Pods that are configured to consume it (e.g., by mounting it as a volume) can automatically reflect these changes without requiring a restart, depending on how they consume the ConfigMap.
- **Multiple consumption methods:** ConfigMaps can be consumed in several ways:
  - **As environment variables:** Specific keys from a ConfigMap can be injected into containers as environment variables.
  - **As mounted volumes:** Entire ConfigMaps or specific keys can be mounted as files within a Pod's filesystem, making them suitable for complex configuration files (e.g., Nginx configuration, database connection strings).
- **Centralized management:** ConfigMaps offer a centralized way to manage configuration data, especially when multiple Pods or applications require the same configuration.

```yaml
apiVersion: v1
data:
  com1: added through config map
  com2: Hello, Config Map!
kind: ConfigMap
metadata:
  name: app-configmap
```

_deployment exmaple:_
![img](images/2025-12-09-15-22-42.png)
![img](images/2025-12-09-15-32-35.png)

## Kubernetes Secrets

Kubernetes Secrets are objects used to store and manage sensitive information within a Kubernetes cluster, such as passwords, OAuth tokens, SSH keys, and TLS certificates. They provide a mechanism to decouple sensitive data from application code and configurations, enhancing security and manageability.

### How Kubernetes Secrets work
  
- **Creation**: Secrets are created as Kubernetes objects, typically defined in YAML files or using kubectl. The sensitive data is encoded (commonly Base64 encoded) before being stored in the Secret object
- **Storage:** By default, Secrets are stored in etcd, the distributed key-value store that serves as Kubernetes' backing store. While this provides a central location, it's important to note that Secrets are not encrypted at rest in etcd by default, requiring additional measures like etcd encryption or external secret management solutions for enhanced security.
- **Access by Pods**: Pods can access Secrets in a few ways:
  - **Volume Mounts**: Secrets can be mounted as volumes within a Pod, making the sensitive data available as files in a specified directory. This is generally considered a more secure method as it allows for fine-grained control over file permissions and access.
  - **Environment Variables:** Secret data can be exposed as environment variables within a container. While convenient, this method can be less secure as environment variables are often easily inspectable.
  - **Image Pull Secrets:** Secrets of type dockerconfigjson can be used to provide credentials for pulling images from private container registries.

### Key Benefits of using Kubernetes Secrets

- **Security:** Separates sensitive data from application code, reducing the risk of accidental exposure and making it easier to manage and rotate credentials.
- **Flexibility**: Allows different applications or environments to use different credentials without modifying application code.
- **Centralized Management:** Provides a consistent way to manage sensitive data across the cluster.
  
### Important Considerations and Best Practices

- **Encryption:** Implement encryption at rest for etcd or use external secret management solutions (e.g., HashiCorp Vault, cloud-provider secret managers) for stronger security.
- **Role-Based Access Control (RBAC):** Use RBAC to restrict access to Secrets, ensuring only authorized users and applications can view or modify them.
- **Least Privilege:** Grant pods and users the minimum necessary permissions to access Secrets.
- **Secret Rotation:** Regularly rotate sensitive credentials stored in Secrets.
- **Avoid Storing in Git:** Never commit sensitive data or unencrypted Secret YAMLs directly into version control systems.
- **Auditing:** Monitor access to Secrets and log any suspicious activity.

_yaml example:_

```yaml
apiVersion: v1
data:
  .dockerconfigjson: <b64 encoded secret>
kind: Secret
metadata:
  name: my-first-secret
type: kubernetes.io/dockerconfigjson
```

for deployment add below fields to access private repository:

```yaml
      imagePullSecrets:
      - name: regcred
```

## Kubernetes Scaling

Kubernetes offers a variety of scaling strategies to ensure applications are performant, resilient, and cost-efficient by dynamically adjusting resources based on demand. These strategies can be broadly categorized into scaling at the pod level and scaling at the cluster level.

![img](images/2025-12-09-16-52-52.png)

### Core Scaling Strategies and Tools

The primary tools for autoscaling in Kubernetes are:

- **Horizontal Pod Autoscaler (HPA)**: This is the most common and native Kubernetes scaling method, which automatically adjusts the number of pod replicas in a Deployment, ReplicaSet, or StatefulSet.
  - **Triggers**: Typically uses resource metrics like CPU or memory utilization, or can be configured with custom application metrics (e.g., requests per second, queue length) using tools like the Metrics Server or Prometheus.
  - **Best For**: Stateless applications and web APIs with variable traffic that can be easily distributed across multiple instances.
![img](images/2025-12-09-18-40-40.png)
- **Vertical Pod Autoscaler (VPA)**: This tool automatically adjusts the CPU and memory requests and limits for individual containers within a pod.
  - **Triggers**: Observes historical and real-time resource usage to provide recommendations or automatically apply optimized resource settings.
  - **Best For**: Stateful applications, batch jobs, or workloads where adding more replicas is inefficient, but existing pods need more powerful resources. VPA can often run in "recommendation mode" first to gather data before making automatic changes.

![img](images/2025-12-09-16-51-56.png)

- **Cluster Autoscaler (CA)**: This operates at the infrastructure level, dynamically adjusting the number of worker nodes in your Kubernetes cluster.
  - **Triggers**: Responds when pods are marked as Pending because the existing nodes do not have enough available resources to schedule them. It works with cloud providers (AWS, GCP, Azure, etc.) to provision or de-provision nodes.
  - **Best For**: Complementing HPA to ensure that as more pods are needed, there is sufficient underlying infrastructure to host them.

### Advanced and Specialized Strategies

- **Kubernetes Event-Driven Autoscaling (KEDA)**: A flexible, open-source project that allows workloads to scale based on external event sources beyond standard CPU/memory metrics.
  - **Triggers**: Supports a wide range of triggers like messages in a Kafka or RabbitMQ queue, SQS, or even cron schedules.
  - **Best For**: Event-driven microservices or applications that can scale to zero replicas when idle, enabling significant cost savings and a serverless-like experience within Kubernetes.
  
- **Predictive Autoscaling**: This advanced strategy uses machine learning and historical data analysis to anticipate future load and proactively scale resources before a traffic spike actually occurs.
  - **Best For**: Workloads with highly predictable traffic patterns (e.g., a daily lunch rush or Black Friday sale events) where the latency of reactive scaling (HPA/CA) is unacceptable.

### Key Best Practices

- **Combine Autoscaler**s: HPA and CA work hand-in-hand to manage application load and underlying infrastructure capacity. VPA can optimize resource requests for the pods themselves.
- **Define Requests and Limits**: Accurate resource requests and limits for your pods are crucial. The Kubernetes scheduler uses these values to decide where to place pods and when to trigger the Cluster Autoscaler.
- **Monitor Thoroughly**: Use monitoring tools like Prometheus and Grafana to gain visibility into your cluster's performance and identify bottlenecks or misconfigurations in your scaling strategy.
- **Overprovisioning (Optional Trade-off)**: For latency-sensitive applications, you can intentionally overprovision nodes using "pause pods" with low priority. This ensures an empty, ready node is usually available immediately, trading off some cost for faster scaling speed.

## Kubernetes Metric Server

![img](images/2025-12-09-17-48-55.png)

- Installing metric-server via minikube: `minikube addons enable metrics-server`
- Intalling via kubectl: `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`

## Kubernetes resources requests

Kubernetes resource requests and limits for CPU and memory are defined within the resources field of a container specification in a Pod or Deployment YAML manifest.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: my-container
    image: nginx
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "256Mi"
        cpu: "200m"
```

**Explanation of the fields:**

- **resources**: This is the top-level key under which resource requests and limits are defined for a container.
- **requests**: This section specifies the minimum amount of resources that Kubernetes guarantees to allocate to the container.
  - **memory**: The amount of memory requested. Common units include Mi (Mebibytes) and Gi (Gibibytes).
  - **cpu**: The amount of CPU requested. Units are expressed in "milliCPU" (e.g., 100m means 0.1 CPU core) or as whole numbers (e.g., 1 for 1 CPU core).
- **limits**: This section specifies the maximum amount of resources that the container is allowed to consume. If a container exceeds its memory limit, it will be terminated. If it exceeds its CPU limit, it will be throttled.
  - **memory**: The maximum amount of memory the container can use.
  - **cpu**: The maximum amount of CPU the container can use.

**Important Considerations:**

- **Units**: Be consistent with the units used for memory (e.g., Mi, Gi) and CPU (e.g., m, whole numbers)  
- **Requests vs. Limits**: Requests are for scheduling and guaranteed resources, while limits are for runtime enforcement and preventing resource exhaustion.
- **Default Values**: If requests and limits are not explicitly set, Kubernetes might apply default values configured at the namespace level via LimitRange objects.
- **Impact**: Properly configuring requests and limits is crucial for cluster stability, efficient resource utilization, and preventing resource starvation or excessive resource consumption by individual containers.
