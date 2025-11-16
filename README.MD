# deploying mysql and wordpress in kubernetes

using tutorial [deploying mysql and wordpress using kubernetes](https://here2serveyou.medium.com/deploying-mysql-and-wordpress-using-kubernetes-9323d905c614)

The next instructions should be run in mysql-wordpress-kubernetes

## Deployment

### Apply the Secrets

``kubectl apply -f mysql/mysql-secret.yaml``

### Create persistent Volume Claims

``
kubectl apply -f mysql/mysql-pvc.yaml
kubectl apply -f wordpress/wordpress-pvc.yaml
``

### Deploy MySQL

``kubectl apply -f mysql/mysql-deployment.yaml
kubectl apply -f mysql/mysql-service.yaml
``

### Deploy WordPress

``
kubectl apply -f wordpress/wordpress-deployment.yaml
kubectl apply -f wordpress/wordpress-service.yaml
``

## Test and Verify

### Check status of Pods

``kubectl get pods
kubectl get svc
``

### access wordpress

when using minikube to get ip
``minikube service wordpress --url``

## Clean Up

### Delete Wordpress Deployment and Service

``kubectl delete -f wordpress/wordpress-deployment.yaml
kubectl delete -f wordpress/wordpress-service.yaml
``

### Delete MySQL deployment and service

``kubectl delete -f mysql/mysql-deployment.yaml
kubectl delete -f mysql/mysql-service.yaml
``

### Delete Persistencd Volume Claims for Wordpress and MySQL

``kubectl delete -f wordpress/wordpress-pvc.yaml
kubectl delete -f mysql/mysql-pvc.yaml
``

### Delete MySQL Secret:

``kubectl delete -f mysql/mysql-secret.yaml``

## verify Cleanup

``kubectl get pods
kubectl get svc
kubectl get pvc
kubectl get pv
kubectl get secrects``

all no resources foun in default mainspace only the kubernetes is there

