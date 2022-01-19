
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

    kubectl apply -f empms-es.yaml 

* Verify it by listing pod

    kubectl get pods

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
             image: opstree/empms-employee:1.0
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

    kubectl apply -f empms-employee.yaml 

* Verify it by listing pod

    kubectl get pods
  


