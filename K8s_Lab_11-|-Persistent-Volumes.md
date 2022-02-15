**K8s Lab 11**
***


**In this lab we will deploy a few of our microservices in the Kubernetes cluster and attach a persistent volume to it:**

* Elastic search

* Employee

## Before You Begin

### General Understanding

* Persistent Volume 

  PV is the way to define the storage data, such as storage classes or storage implementations. Unlike ordinary volumes, PV is a resource object in a Kubernetes cluster; creating a PV is equivalent to creating a storage resource object.

* Persistent Volume Claim

  A PVC volume is a request for storage, which is used to mount a PV into a Pod. The cluster administrator can map different classes to different service levels and different backend policies.

* Types of Persistent Volumes

  PersistentVolume types are implemented as plugins. Kubernetes currently supports the following plugins:

   * awsElasticBlockStore - AWS Elastic Block Store (EBS)
   * azureDisk - Azure Disk
   * azureFile - Azure File
   * cephfs - CephFS volume
   * csi - Container Storage Interface (CSI)
   * fc - Fibre Channel (FC) storage
   * gcePersistentDisk - GCE Persistent Disk
   * glusterfs - Glusterfs volume
   * hostPath - HostPath volume (for single node testing only; WILL NOT WORK in a multi-node cluster; consider using local volume instead)
   * iscsi - iSCSI (SCSI over IP) storage
   * local - local storage devices mounted on nodes.
   * nfs - Network File System (NFS) storage
   * portworxVolume - Portworx volume
   * rbd - Rados Block Device (RBD) volume
   * vsphereVolume - vSphere VMDK volume
<br/><br/>

  The following types of PersistentVolume are deprecated. This means that support is still available but will be removed in a future Kubernetes release.

   * cinder - Cinder (OpenStack block storage) (deprecated in v1.18)
   * flexVolume - FlexVolume (deprecated in v1.23)
   * flocker - Flocker storage (deprecated in v1.22)
   * quobyte - Quobyte volume (deprecated in v1.22)
   * storageos - StorageOS volume (deprecated in v1.22)
<br/><br/>

  Older versions of Kubernetes also supported the following in-tree PersistentVolume types:

   * photonPersistentDisk - Photon controller persistent disk. (not available after v1.15)
   * scaleIO - ScaleIO volume (not available after v1.21)
<br/><br/>


* Access Modes

  A volume can only be mounted using one access mode at a time, even if it supports many access modes.

  * ReadOnlyMany(ROX) allows being mounted by multiple nodes in read-only mode.
  * ReadWriteOnce(RWO) allows being mounted by a single node in read-write mode.
  * ReadWriteMany(RWX) allows multiple nodes to be mounted in read-write mode.
<br/><br/>

* Lifecycle Stages of a Persistent Volume and Claim

  PVs and PVCs follow a lifecycle that starts with provisioning, moves on to binding, which is followed by using, and then can shift to reclaiming, retaining, and finally deletion.
  
  * Provisioning 
  * Binding 
  * Using 
  * Reclaiming
  * Retain
  * Delete 
  * Recycle (depricated)

## Instructions

### Kubernetes Cluster Prelimilary Check

Execute the below command to check if the Kubernetes cluster is working fine.

          kubectl get nodes
          kubectl get cluster-info
          kubectl version --short
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr01.png)


### Create a directory to mount the Persistent Volume

          sudo mkdir /mnt/data
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr02.png)

### Persistent Volume

Create a  Persistent Volume  manifest file  with name pv.yml

          #PersistentVolume
          ---
          apiVersion: v1
          kind: PersistentVolume
          metadata:
            name: pv-hostpath
            labels:
            type: local
          spec:
            storageClassName: manual
            capacity:
              storage: 1Gi
          accessModes:
            - ReadWriteOnce
          persistentVolumeReclaimPolicy: Delete
          hostPath:
            path: "/mnt/data/"

Create a persistent volume resource from this manifest.

          kubectl apply -f pv.yml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr03.png)

### Persistent Volume Claim

Create a  Persistent Volume Claim manifest file  with name pvc.yml

          #PersistentVolumeClaim
          ---
          apiVersion: v1
          kind: PersistentVolumeClaim
          metadata:
            name: pvc-hostpath
          spec:
            storageClassName: manual
            accessModes:
              - ReadWriteOnce
            resources:
              requests:
                storage: 100Mi

Create a persistent volume claim resource from this manifest.

          kubectl apply -f pvc.yml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr04.png)

### Elasticsearch Deployment

Create a  Elasticsearch deployment manifest file as created in earlier labs with the name empms-es-deployment.yml.

          #Elasticsearch Deployment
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
                volumes:
                - name: shared-storage
                  persistentVolumeClaim:
                    claimName: pvc-hostpath
                containers:
                - image: opstree/empms-es:1.0
                  imagePullPolicy: Always
                  name: empms-es
                  ports:
                  - containerPort: 9200
                  resources:
                    limits:
                      cpu: "1"
                      memory: 1500Mi
                    requests:
                      cpu: "1"
                      memory: 1500Mi
                  volumeMounts:
                      - name: shared-storage
                        mountPath: /usr/share/elasticsearch/data/

Create a deployment resource from this manifest.

          kubectl apply -f empms-es-deployment.yml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr05.png)

### Elasticsearch Service

Create a Elasticsearch nodeport service manifest file with name empms-np-es-svc.yml

         #Elasticsearch Nodeport Service
         ---
         apiVersion: v1
         kind: Service
         metadata:  
           name: empms-np-es
         spec:
           type: NodePort
           selector:
              app: empms-es
           ports:  
           - name: http
             port: 9200
             targetPort: 9200
             nodePort: 30036
             protocol: TCP


Create a service resource from this manifest.

          kubectl apply -f empms-np-es-svc.yml
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr06.png)


### Verify Elasticsearch Service

Verify that the Elasticsearch pods & nodeport service is up and running from the external url.

## Elasticserach Pods 

          kubectl get pods
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr07.png)

## Elasticserach Service

          kubectl get svc
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr08.png)

## Browser Access

Hit the service externally from the browser via Minikube IP and nodeport service port

          minikube ip
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr09.png)

On Browser
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr10.png)

Use password and login name as elastic to access
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr11.png)

### Persistent Data Check

Now we need to check if the data is persistent when the pod restart or there is a data loss.

## Add a custom dummy file inside the pod
          
          kubectl get pods
          kubectl exec -it empms-es-7b799c9cb8-2r5wp bash
          
          syntax:
          kubectl exec -it <pod_name> bash

          touch dummyfile.txt
          echo "data" >> dummyfile.txt
          cat dummy.txt
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr12.png)


## Delete the old pod and check if the dummy file created still exists in the new pod

          kubectl get pods
          kubectl delete pods empms-es-7b799c9cb8-2r5wp

          kubectl get pods 
          kubectl exec -it empms-es-7b799c9cb8-2p6rd bash
          cd /usr/share/elasticsearch/data/
          ls  --->> file exixts
          cat dummyfile.txt
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr13.png)
![](https://github.com/OT-TRAINING/OT-MicroServices-Training/blob/image/image/lab11/tr14.png)


