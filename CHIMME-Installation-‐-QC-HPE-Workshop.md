# Introduction - Session Objectives

- Do a demonstration of a full deployment step by step following the guide that they have shared with us:

[This document.pdf](https://github.com/alfonsogastalverllamas/documentation/files/14081580/Qualcomm.Edgewise.HPE.Deployment.AC.pdf)

- Provide a new configuration file to avoid manual copy paste steps during future installations

- Provide some guidelines and understand the entire deployment and some extra installation files

- They will start

# Installation guidelines & prerequisites & Deployment guide overview

First of all we will need our own git with all the required files in our repository. 

## Argo Setup

1. Connect your workstation kubectl context to your cluster.
2. Create namespaces **argocd** and **edgewise **under your cluster, as shown below:

```
kubectl create namespace argocd 
kubectl create namespace edgewise
kubectl get ns
```

3. Create a file named cred-secrets.yaml and add the following input to the file (use your GitHub, Docker registry, and helm repository credentials) - This is for an open environment!

```
--- 
apiVersion: v1 
data: 
 password: <base64 helm-repo password> 
 username: <base64 helm-repo username> 
kind: Secret 
metadata: 
 name: jfrog-creds 
 namespace: argocd 
 type: kubernetes.io/basic-auth 

--- 
apiVersion: v1 
data: 
 password: <base64 docker-registry password> 
 username: <base64 docker-registry username> 
kind: Secret 
metadata: 
 name: regcred
```

4. Apply the secrets using the following command

```
kubectl apply -f cred-secrets.yaml
```

5. Run the next command to see those 2 When you type "kubectl get secrets -A" you should see those 3 secrets.

6. Clone your empty GitHub repo and “cd” into it.

7. Create a folder for ArgoCD using the following command:

```
mkdir argocd && cd argocd
```

8. Create the files requires: values.yaml, Chart.yaml and chart-orchestrator.yaml

```
touch values.yaml
touch Chart.yaml
touch chart-orchestrator.yaml
```

Fill the files with the content of the files that they shared with us:

![image](https://github.com/alfonsogastalverllamas/documentation/assets/9273904/f922ee69-6bd4-4715-aae9-41103c6aa90f)

9. Change the values needed:

**NOTE**: In these files there are certain configuration item placeholder values (appearing in UPPER-CASE letters) that must be replaced with values that suit the user’s own environment (make sure not to use any UPPER-CASE letters). These include the following:

 - NODE_MANAGEMENT_NAME – The management node pool name (see Node Pools prerequisite section above)
 - YOUR-DNS – The domain mentioned in the Cloud Prerequisites section above.
 - YOUR_GITHUB_REPO – The URL of the "edgewise-deploy" GitHub repository.

10. Commit and push the changes to the GitHub repository by performing the following commands: git status git add . git commit -m "Argocd app added on cluster" git push

```
git status 
git add . 
git commit -m "Argocd app added on cluster" 
git push
```

11. Add the ArgoCD helm repository to your local helm installation and install the ArgoCD chart, by performing the following commands: 

```
helm repo add argocd https://argoproj.github.io/argo-helm 
helm repo update 
helm upgrade --install argocd argocd/argo-cd -n argocd --version 5.28.2 -f values.yaml
```

12. Verify that the ArgoCD is up and running by performing the following command: 

```
kubectl get pods -n argocd
kubectl get ing -n argocd
kubectl get svc -n argocd
kubectl ...
```

ARGO CD provides a UI to manage and control the applications.


## Git Repository Tree

In this section you will create some files and folders in the git repository. To provide some context, the final repository directory tree will look similar to this:

![image](https://github.com/alfonsogastalverllamas/documentation/assets/9273904/d7338dad-4f27-42b4-8e80-a49a31f0416f)

For this part the important thing is to deploy the chart-orchestrator.yaml app which is called "cluster-apps" when it is ready, when it is installed we need to check in the ARGO CD UI (its like something openshift) the cluster-apps Healthy & Synced then we can delete the chart-orchestrator.yaml.

In this part we will need to follow the installation pdf but taking all the files from the folder zip that they shared with us. And executring all the kubectl commands:

```
kubectl delete -f ...
kubectl apply -f ...
helm install -f ...


## IMPORTANT: ORDER TO DEPLOY THE APPS IS RECOMMENDED TO FOLLOW THE DOCUMENTATION (mysql > mongodb > cert-manager > prom-stack > loki > ingress-nginx > edgewise > activemq. IN THIS DEMO THEY ARE NOT FOLLOW ANY ORDER


## Installing DB 


1. Move to db folder, open mysql ang change namespace and authrootPassword and password:

```
namespace: edgewise
server: nosequedefault que lo coge del sumari CLUSTER in-cluster del cluster-apps dentro del ARGO CD
...
auth
  rootPassword: test
  password: test
```

2. Git push

```
git commit -m deployment db...
git push
```

3. In ArgoCD we will see a new application called mysql but is not synced

If we run

``` 
kubectl get pods -n edgewise
```

We wont see anything now.

After we go ARGOCD and click on Sync 


## ActiveMQ

Create the new file under apps copying from the zip sharede.
* modify spec.destination.namespace (edgewise) & spec.destination.server (incluster)
* modify helm.values.ingress.enabled: true, helm.values.ingress.enabled

```
spec.destination.namespace: 
spec.destination.server

helm.values.ingress.enabled: true
helm.values.ingress.host: amq.test.cluster
helm.values.ingress.tls.hosts: amq.test.cluster

source.helm.tolerations...
```

Upload it to git
```
git add .
git commit -m "added amq to argocd"
git pull
git push 
```

In ArgoCD we can se the activemq now --> Click Sync --> Up & Running

```
kubectl get pods -n edgewise
kubectl get secrets -n edgewise
```

## INGRESS-NGNIX 

Move to cluster and open ingress-ngnix .yaml. It will create the load balancer and firewall configurations.

Copy and paster the file and you have not to modify anything in this file.

then upload to git

```
git add .
git commit -m "added ingress-nginx to argocd"
git pull
git push 
```

Now we should see the ingress app in the cluster after a refresh --> we need to click on Sync to upload to kubernetes

It will deploy a replicaset

we can check that.
# Demonstration: Version deployment & installtion from scratch (part 1)
# DB (Mongo, Mysql & Vertica)
# Demonstration: Version deployment & installation from scratch (part 2)
# Pods & services
# Session Summary & Next Steps