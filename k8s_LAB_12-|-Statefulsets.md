**K8s Lab 12**
***


**In this lab we will deploy our microservice in the Kubernetes cluster using Kubernetes Statefulset:**

* Elastic search


## Before You Begin

### Prerequisites 

* Kubectl
* Deployment
* Secret

## Theory
```
StatefulSets are valuable for applications that require one or more of the following.
  Stable, unique network identifiers.
  Stable, persistent storage.
  Ordered, graceful deployment and scaling.
  Ordered, automated rolling updates.

```
## Note
```
Deleting and/or scaling a StatefulSet down will not delete the volumes associated with the StatefulSet. This is done to ensure data safety, which is generally more valuable than an automatic purge of all related StatefulSet resources.

```
## Instructions 

### Manifest file for secret

```
apiVersion: v1
kind: Secret
metadata:
  name: elasticsearch-secret
type: Opaque
data:
  ELASTIC_PASSWORD: ZWxhc3RpYw==
  ES_JAVA_OPTS: LVhtczUxMm0gLVhteDUxMm0=

```
 Save the above file with name of es-secret.yaml

 Run the following command to create the secret
 
```bash
 kubectl apply -f es-secret.yaml
```

### Now deploy the Elasticsearch as the Statefulset

Create a Elastic Search Statefulset manifest with name es-sts.yaml

```
apiVersion: apps/v1 
kind: StatefulSet
metadata:
  name: empms-es
  labels:
     app: empms-es
spec:
  selector:
    matchLabels:
      app: empms-es
  serviceName: empms-es
  replicas: 2
  template:
    metadata:
      labels:
        app: empms-es
    spec:
      spec:
      containers:
      - name: empms-es
        image: opstree/empms-es:1.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 9200
        env:
        - name: ELASTIC_PASSWORD
          valueFrom:
            secretKeyRef:
              name: elasticsearch-secret
              key: ELASTIC_PASSWORD
        - name: ES_JAVA_OPTS
          valueFrom:
            secretKeyRef:
              name: elasticsearch-secret
              key: ES_JAVA_OPTS
        volumeMounts:
        - name: data
          mountPath: /data

  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: standard
      resources:
        requests:
          storage: 1Gi
```
Save the above file with name of es-sts.yaml

 Run the following command to create the statefulset
 
```bash
 kubectl apply -f es-sts.yaml
```
## Validate the Secret, Statefulset

![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab12/sts_2.png) 


## Good To Do

### Deploy Mysql DB as statefulset




