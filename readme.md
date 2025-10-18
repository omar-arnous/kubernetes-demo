# 1. Install kubectl

- windows: `bash winget install -e --id Kubernetes.kubectl`
- mac and linux: [Kubernetes tools website](https://kubernetes.io/docs/tasks/tools/)

# 2. check kubectl version

`bash  kubectl version --client`

# 3. Insatll minikube (local kuberenetes)

- windows: winget install Kubernetes.minikube
- mac and linux: [minikube website](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download)

### check using minikube version

# 4. build the docker file

docker compose up --build

### search for horizontal and vertical scaling

# 5. deploy the containerized kube

- minikube start
- kubectl get nodes

### check if cluster is running

- kubectl cluster-info

### deploy the k8s files

- kubectl apply -f k8s/deployment.yaml
- kubectl apply -f k8s/service.yaml

or

- kubectl apply -f k8s/

### get the status of the kube

- kubectl get pods -w

### access the services

- kubectl get services

### test the application

minikube service my-app-service

# 6. Create a bash script for deployment

deploy.sh

### stop the minikube

1. minikube stop
2. delete all old docker desktop instances
3. minikube start
4. npm run deploy
5. minikube service [service_name]
