 **K8s Lab 01**
***


**In this section of the lab, we'll be starting with kubectl.**

* using Imperative commands

* Creating Pod for Elastic search

* Creating Pod for Employee

* checking logs of pods

* delete pods 

## Before You Begin

### Prerequisites 

* Kubectl


**Run a pod of the Elasticsearch image on our local machines.**

 EX- kubectl run <pod_name> --port=<port_number> --image=<image_name>

    kubectl run empms-es --port=9200 --image=opstree/empms-es:0.1
In the above command, we are using --port for mapping the  port of pod to host system & --image for image name

* Validate if Elasticsearch pod is running fine via logs.

   EX- kubectl logs <pod_name>

       kubectl logs empms-es
* Try to access Elasticsearch from the host system.
 
       curl -u elastic:elastic http://localhost:9200

**Run a pod of the Employee image on our local machines.**

    kubectl run empms-employee --port=8083  --image=opstree/empms-employee:1.0

* Validate if Employee pod is running fine via logs.

       kubectl logs empms-employee
* Try to check health of  employee pod from the host system.
 
       curl localhost:8083/employee/healthz

**Delete Pods**
***
EX- kubectl delete pod <pod_name>

     kubectl delete pod  empms-employee
   
     kubectl delete pod  empms-es

**Good To Do**
***
Create pods & connectivity between Attendance & MySQL

