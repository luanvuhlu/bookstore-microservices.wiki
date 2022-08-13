## 1. Kind
[Kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)  
### Install
Window
```bash
choco install kind
```
MacOs
```bash
brew install kind
```
Linux
```bash
sudo port selfupdate && sudo port install kind
```

### Create a Cluster
```bash
kind create cluster # Default cluster context name is `kind`.
...
kind create cluster --name kind-2
```
List clusters
```bash
kind get clusters
kubectl cluster-info --context kind-kind
```

## 2. Helm
### Install
Window
```bash
choco install kubernetes-helm
```
MacOS
```bash
brew install helm
```
Linux
```bash
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```
## 3. Kafka - TODO
[https://www.magalix.com/blog/kafka-on-kubernetes-and-deploying-best-practice](https://www.magalix.com/blog/kafka-on-kubernetes-and-deploying-best-practice)  
[https://platform9.com/blog/how-to-set-up-and-run-kafka-on-kubernetes/](https://platform9.com/blog/how-to-set-up-and-run-kafka-on-kubernetes/)

## 4. Kubernetes with Kind

```bash
cd deployment
```

Create resources
```bash
kubectl apply -f k8s
```

Run proxy
```bash
kubectl proxy
```

Access
* Gateway: http://localhost:8001/api/v1/namespaces/default/services/http:gateway:/proxy/
* Zipkin: http://localhost:8001/api/v1/namespaces/default/services/http:zipkin:/proxy/
