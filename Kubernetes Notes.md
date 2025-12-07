# My Kubernetes Notes

## kubernates softwares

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
