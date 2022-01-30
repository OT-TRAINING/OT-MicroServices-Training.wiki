**K8s Lab 07**
***


**In this lab we will deploy a few of our microservices in the Kubernetes cluster using Service:**

* Elastic search

* Employee

## Before You Begin

### Prerequisites 

* Kubectl
* Replica set
* Deployment
## Instructions

### Elastic search Deployment

Create a Elastic Search Deployment Resource. Take a refrence from k8s_LAB_05 Deployment[k8s_LAB_05 Deployment](https://github.com/OT-TRAINING/OT-MicroServices-Training/wiki/k8s_LAB_05-Deployment)

### Elastic Search Service

Create a  Elastic Search service  manifest file  with name empms-es-service.yaml
   
     apiVersion: v1
     kind: Service
     metadata:
       name: empms-es
     spec:
       selector:
         app: empms-es
       ports:
         - protocol: TCP
           port: 9200
      
Create the service from this manifest.

        kubectl apply -f empms-es-service.yml

Now let's verify the service

