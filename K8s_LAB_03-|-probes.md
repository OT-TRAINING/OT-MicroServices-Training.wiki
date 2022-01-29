
**K8s Lab 03**
***


**In this section of the lab, we'll be starting with probes.**

* Using yml

* Configuring liveness Probe

* Configuring readiness Probe

## Before You Begin

### Prerequisites 
* Kubectl
* Replica set


## Instructions
### Elastic Search
***
Let's create a elastic search replica set yml file with name empms-es.yml

     apiVersion: apps/v1
     kind: ReplicaSet
     metadata:
       name: empms-es
       labels:
         app: empms-es
     spec:
       replicas: 2
       selector:
         matchLabels:
           app: empms-es
       template:
         metadata:
           labels:
             app: empms-es
         spec:
           containers:
           - name: empms-es
             image: opstree/empms-es:0.1
             ports:
             - containerPort: 9200
        
* Once the manifest is ready let's create a resource from it.

Ex- kubectl apply -f <file_name>

    kubectl apply -f empms-es.yml

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr01.png) 

* Verify it by listing pod

       kubectl get pods
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr05.png) 

### Push image to Docker hub repo
* Create a account on [docker hub](https://hub.docker.com/) to push the images  

* Run a command docker login

      docker login
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr02.png) 

* Clone the repo 

      git clone git@github.com:OT-TRAINING/OT-MicroServices-Training.git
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

      docker tag empms-employee:latest aashutosh19/empms-employee

* push image to docker hub

 Ex- docker push <docker_Account_id/image_tag>

      docker push aashutosh19/empms-employee
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr03.png) 

### Employee

***
Let's create a employee replica set empms-es.yml file with probes  

     apiVersion: apps/v1
     kind: ReplicaSet
     metadata:
       name: empms-employee
       labels:
         app: empms-employee
     spec:
       replicas: 2
       selector:
         matchLabels:
           app: empms-employee
       template:
         metadata:
           labels:
             app: empms-employee
         spec:
           containers:
           - name: empms-employee
             image: aashutosh19/empms-employee
             ports:
             - containerPort: 8083
             livenessProbe:
               httpGet:
                 path: /employee/healthz
                 port: 8083
               initialDelaySeconds: 10
               periodSeconds: 5
               successThreshold: 1
               timeoutSeconds: 10
             readinessProbe:
               httpGet:
                 path: /employee/healthz
                 port: 8083
               initialDelaySeconds: 10
               periodSeconds: 5
               successThreshold: 1
               timeoutSeconds: 10
     
* Once the manifest is ready let's create a resource from it.

Ex- kubectl apply -f <file_name>

    kubectl apply -f empms-employee.yml 

* Verify it by listing pod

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

     kubectl delete -f  empms-employee.yaml
   
     kubectl delete -f  empms-es.yaml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr08.png)



## Good To Do

### Run Attendance app with MySQL as a DB

  


