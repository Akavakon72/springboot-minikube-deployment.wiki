** Deployment steps

*Create Deployment for image and expose port 8080*

```
kubectl create deployment <Deployment> --image=<Docker image tag>
kubectl expose deployment <Deployment> --type=NodePort --port=8080
```

Can see value of deployment 

```
kubectl get deployments
```
After sometime deployment will be there

```
kubectl get services <Deployment>

```
launch in web browser from minikube (docker or M1 Mac doesn't support)
````
minikube service hello-minikube
```
for M1 Mac and docker minikube driver you can use port forwarding to see application:

```
kubectl port-forward service/<Deployment> 9080:8080

```

You can access your application at http://localhost:9080/
