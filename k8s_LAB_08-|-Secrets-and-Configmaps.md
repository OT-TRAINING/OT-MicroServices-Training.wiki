 **K8s Lab 08**
***


**In this section of the lab, we'll be starting with Secrets and ConfigMaps**

* Some theory about secret and configmap

* Creating secrets for ElasticSearch Credentials

* Creating configmap for Employee's config file


## Before You Begin

### Prerequisites 
 
* Deployment

## Theory
```
Both, ConfigMaps and Secrets store data as a key value pair. The major difference is, Secrets store data in base64 format meanwhile ConfigMaps store data in a plain text.

If you have some critical data like, keys, passwords, service accounts credentials, db connection string, etc then you should always go for Secrets rather than Configs.

And if you want to do some application configuration using environment variables which you don't want to keep secret/hidden like, app theme, base platform url, etc then you can go for ConfigMaps.
```
## Note
```
Difference in the implementation is that kubectl apply -f:

ConfigMaps are "unchanged" if the data hasn't changed.
Secrets are always "configured" - even if the file hasn't changed.
```
## Instructions 

### Create a secret for the environment variables of Elasticsearch

Before making the manifest file for secret, decode your environment variables values in base64 format.

```
echo -n "elastic" | base64 
ZWxhc3RpYw==

echo -n "-Xms512m -Xmx512m" | base64
LVhtczUxMm0gLVhteDUxMm0=
```
Manifest file for secret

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

### Now create a deployment for Elasticsearch

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: empms-es
  labels:
    app: empms-es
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
      - name: empms-es
        image: opstree/empms-es:latest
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
    
```
Save the file as es-deployment.yaml

Run the following command to create the deployment
```bash
kubectl apply -f es-deployment.yaml
```


### Create Configmap for Employee
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: employee-configmap
data:
  CONFIG_FILE: /app/config.yaml
  config.yaml: |
    elasticsearch:
      enabled: true
      host: http://empms-es:9200
      username: elastic
      password: elastic

    employee:
       api_port: "8083"

```
Save the above file as emp-cm.yaml

Run the following command to create the configmap
```bash
kubectl apply -f emp-cm.yaml
```


### Create a deployment for employee
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: empms-em
  labels:
    app: empms-em
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-em
  template:
    metadata:
      labels:
        app: empms-em
    spec:
      containers:
      - name: empms-em
        image: opstree/empms-employee:1.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8083
        env:
        - name: CONFIG_FILE
          valueFrom:
            configMapKeyRef:
              name: employee-configmap
              key: CONFIG_FILE
        volumeMounts:
            - name: emp-vol
              mountPath: /app/config.yaml
              subPath: config.yaml     
      volumes:
        - name: emp-vol
          configMap:
            name: employee-configmap
```
Save the file as emp-deploy.yaml

Run the following command to create the deployment
```bash
kubectl apply -f emp-deploy.yaml
```

### Good To Do
***
Create secrets and Configmaps for attendance and Mysql.
