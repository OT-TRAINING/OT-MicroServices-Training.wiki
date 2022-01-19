

**Run a pod of the Elasticsearch image on our local machines.**

 EX- kubectl run <pod_name> --port=<port_number> --image=<image_name>

    kubectl run empms-es --port=9200 --image=opstree/empms-es:0.1
In the above command, we are using --port for mapping the  port of pod to host system & --image for image name

* Validate if Elasticsearch pod is running fine via logs.

   EX- kubectl logs <pod_name>

       kubectl logs empms-es
* Try to access Elasticsearch from the host system.
 
       curl -u elastic:elastic http://localhost:9200