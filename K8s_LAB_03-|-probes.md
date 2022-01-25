
**K8s Lab 03**
***


**In this section of the lab, we'll be starting with probes.**

* using yml

* configuring liveness Probe

* configuring readiness Probe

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
![](OT-MicroServices-Training/image/lab03/tr01) 

* Verify it by listing pod

     kubectl get pods

### Push image to Docker hub repo
* Create a account on [docker hub](https://hub.docker.com/) to push the images  

* Run a command docker login

      docker login

* Clone the repo 

      git clone git@github.com:OT-TRAINING/OT-MicroServices-Training.git

* open the file OT-Microservices-Training/employee/config.yaml and paste the ip of elastic search pod for communication b/w two pods

      vim OT-Microservices-Training/employee/config.yaml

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
  


