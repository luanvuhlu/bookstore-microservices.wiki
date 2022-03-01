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