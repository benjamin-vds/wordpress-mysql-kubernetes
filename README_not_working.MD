# Example: Deploying WordPress and MySQL with Persistent Volumes

[source](https://kubernetes.io/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/#visit-your-new-wordpress-blog)

## Objectives

1. Create PersistentVolumeClaims and PersistentVolumes
2. Create a kustomization.yaml with a Secret generator
3. MySQL resource configs
4. WordPress resource configs
5. Apply the kustomization directory by kubectl apply -k ./
6. Clean up

## Create PersistentVolumeClaims and PersistentVolumes

Observation in localhost the data is not persistend it gets lost when pod restart and is not chared between pods

## Create a kustomizaton.yaml

get the kustomization.yaml in manifest

## Add resource configs for mysql and Wordpress

using mysql-deployment.yaml
using wordpress-deployment.yaml

## Apply and Verifiy

apply the complete directory manifest

``kubectl apply -k ./``

1. Verify that the Secret exists:
```kubectl get secrets``
should show the mysql-pass-xxxxx

2. Verify that a PersistencVolume go dynamically provided
``kubectl get pvc``
should show two drives

3. Verify pods running
``kubectl get pods``
Should show two results wordpress-xxx and wordpress-mysql-xx

4. Verify is the service is running
``minikube service wordpress --url``

check url should work
in my case i did not work so going to another tutorial

5. cleanup
````