**K8s Lab 05**
***


**In this lab we will deploy a few of our microservices in the Kubernetes cluster using Kubernetes Deployment:**

* Elastic search

* Employee

### Deployment

**Elastic search Deployment**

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

Create a resource from this manifest.

      kubectl apply -f empms-es-deployment.yaml

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab05/tr01.png) 

Validate the Deployment
  
      kubectl get deployments

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab03/tr02.png) 

