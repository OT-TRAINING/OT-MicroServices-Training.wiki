**K8s Lab 05**
***


**In this lab we will deploy a few of our microservices in the Kubernetes cluster using Kubernetes Deployment:**

* Elastic search

* Employee

## Before You Begin

### Prerequisites 

* Kubectl
* Replica set
## Instructions

### Elastic search Deployment

Create a Elastic Search Deployment manifest with name empms-es-deployment.yaml

    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: empms-es
      name: empms-es
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: empms-es
      template:
        metadata:
          labels:
            app: empms-es
        spec:
          containers:
          - image: opstree/empms-es:1.0
            imagePullPolicy: Always
            name: empms-es
            ports:
            - containerPort: 9200

* Create a resource from this manifest.

      kubectl apply -f empms-es-deployment.yaml

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab05/tr01.png) 

* Validate the Deployment
  
      kubectl get deployments

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab05/tr02.png) 


### Employee Deployment

* Clone the repo 

      git clone https://github.com/OT-TRAINING/OT-MicroServices-Training.git
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr04.png) 

* open the file OT-Microservices-Training/employee/config.yaml and paste the ip of elastic search pod for communication b/w two pods

      vim OT-Microservices-Training/employee/config.yaml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr2.png) 

* Build a image from docker file in the directory OT-Microservices-Training/employee

  Ex- docker build -t <image tag> .
      
      cd OT-Microservices-Training/employee

      docker build -t empms-employee .

* create a tag to push the image on docker hub

 EX- docker tag <image_tag>  <docker_Account_id/image_tag>

      docker tag empms-employee:latest <your_dockerhub_username>/empms-employee

* push image to docker hub

 Ex- docker push <docker_Account_id/image_tag>

      docker push aashutosh19/empms-employee
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr03.png) 

*Create a Elastic Search Deployment manifest with name empms-employee-deployment.yaml

    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: empms-employee
      name: empms-employee
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: empms-employee
      template:
        metadata:
          labels:
            app: empms-employee
        spec:
          containers:
          - image: aashutosh19/empms-employee
            imagePullPolicy: Always
            name: empms-employee
            ports:
            - containerPort: 8083
    ---        

* Create a resource from this manifest.

      kubectl apply -f empms-employee-deployment.yaml

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab05/tr03.png) 

* Validate the Deployment
  
      kubectl get deployments

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab05/tr04.png) 

*  Listing pods

       kubectl get pods

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr06.png) 

* Now check the health of employee pod 

Ex- kubectl exec -it <pod_name> /bin/sh

     kubectl exec -it empms-employee-gjjq4 /bin/sh
          
     curl localhost:8083/employee/healthz

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr1.png)

**Health check message must be :_"Elastic search is running,status:up"_**

### Cleanup

EX- kubectl delete -f <file_name>

     kubectl delete -f  empms-employee-deployment.yaml
   
     kubectl delete -f  empms-es-deployment.yaml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr08.png)



## Good To Do

### Run Attendance app with MySQL as a DB




