Welcome to the OT-MicroServices-Training wiki!


## Before You Begin

### Prerequisites

* Kubectl

### Installing Kubectl 

<p> Allows us to run commands against Kubernetes clusters to deploy applications, inspect and manage cluster resources, and view logs. </p>

We can follow the instructions from [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/). We'll install kubectl binary with curl:

* Download the latest release with the command:
```bash
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
```
* Make the kubectl binary executable.
```bash
$ chmod +x ./kubectl
```
* Move the binary in to your PATH.
```bash
$ sudo mv ./kubectl /usr/local/bin/kubectl
```
* Test to ensure the version you installed is up-to-date
```bash
$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.4", 
GitCommit:"d360454c9bcd1634cf4cc52d1867af5491dc9c5f", GitTreeState:"clean", 
BuildDate:"2020-11-11T13:17:17Z", GoVersion:"go1.15.2", Compiler:"gc", Platform:"linux/amd64"}
```


## Deploying app on Kubernetes

**Before starting, let's take a quick look**

<p> You can create and manage a Deployment by using the Kubernetes command-line interface, Kubectl. Kubectl uses the Kubernetes API to interact with the cluster. In this module, you'll learn the most common Kubectl commands needed to create Deployments that run your applications on a Kubernetes cluster. </p>

OK, so now that we've got the basics out of the way, let's look at putting this to use. We're going to first create the first Pod of Elastic search , then a Deployment, using YAML.
## Create Kube Config file
Create kubernetes config file in your home directory ~/.kube/testconfig
```bash
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkakNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdGMyVnkKZG1WeUxXTmhRREUyTWprNU1EazRNVFF3SGhjTk1qRXdPREkxTVRZME16TTBXaGNOTXpFd09ESXpNVFkwTXpNMApXakFqTVNFd0h3WURWUVFEREJock0zTXRjMlZ5ZG1WeUxXTmhRREUyTWprNU1EazRNVFF3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFTeU03SDdWY2krb2tmY2tqMTJaeWhhREh4V2ZDMDBhdk5zcytPV1J0OWcKS0ZxUW5JQWxKNWRHTk9qOU5sd00wSlJ3VzlvcmVmN085QWlKUG8yUVdMZWVvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVWV3bjI1SE9FM1lZWURXUUlFeGJuCjMzbXpOSlV3Q2dZSUtvWkl6ajBFQXdJRFJ3QXdSQUlnSDMxWWlzYTNOTWlVd2E2OWRxMXBrcGk1dDlrS3BVdlUKb2d2bXY1ZDNDZTBDSUFDckczVFhmaEc0MWJOS0dqaktBOGo4cllodHJBN2Y0b3FRaVZGL0xkUEwKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=
    server: https://212.2.245.220:6443
  name: salesforce
contexts:
- context:
    cluster: salesforce
    namespace: sandy
    user: salesforce
  name: salesforce
current-context: salesforce
kind: Config
preferences: {}
users:
- name: salesforce
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJrVENDQVRlZ0F3SUJBZ0lJT0ErSzFMYXpLLzh3Q2dZSUtvWkl6ajBFQXdJd0l6RWhNQjhHQTFVRUF3d1kKYXpOekxXTnNhV1Z1ZEMxallVQXhOakk1T1RBNU9ERTBNQjRYRFRJeE1EZ3lOVEUyTkRNek5Gb1hEVEl5TURneQpOVEUyTkRNek5Gb3dNREVYTUJVR0ExVUVDaE1PYzNsemRHVnRPbTFoYzNSbGNuTXhGVEFUQmdOVkJBTVRESE41CmMzUmxiVHBoWkcxcGJqQlpNQk1HQnlxR1NNNDlBZ0VHQ0NxR1NNNDlBd0VIQTBJQUJOUXcrQW1yMlE5MEFya3UKc0p5K3VTMTAxTmxDVHJPSVlSRjlGQ0RRa1Y3emZndFRLdjV0eE9TUENscmNiQVFLa2hBSW9vcXdITEZIaGdQbQo1NVRqTnJxalNEQkdNQTRHQTFVZER3RUIvd1FFQXdJRm9EQVRCZ05WSFNVRUREQUtCZ2dyQmdFRkJRY0RBakFmCkJnTlZIU01FR0RBV2dCVEFSNU9QVjg4OTFiVWNWQzVoVWlmSG9OdDhLekFLQmdncWhrak9QUVFEQWdOSUFEQkYKQWlFQTVRV0ZGYm4vSCs0QWtzK1VJRGdlOTlzdmxXbU0xZVJRSnRsK1RiZkFrbnNDSURTaEZZZWYzWXQ2STdkTApkRVN4T0pBTGo0YWdUa1lPd2dWUEQydVF6R00vCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0KLS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkakNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdFkyeHAKWlc1MExXTmhRREUyTWprNU1EazRNVFF3SGhjTk1qRXdPREkxTVRZME16TTBXaGNOTXpFd09ESXpNVFkwTXpNMApXakFqTVNFd0h3WURWUVFEREJock0zTXRZMnhwWlc1MExXTmhRREUyTWprNU1EazRNVFF3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFReFAwWFlZVjFRRmZlZWRoN3JPK09hUDBZZ1ZxQ1ZLVGRteldkMGdnOUUKL0hGMlVjL3RxTHNYbXRicDlDRHgvT3kyT243bisxSEJrSGtKMVEycTQyMTBvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVXdFZVRqMWZQUGRXMUhGUXVZVkluCng2RGJmQ3N3Q2dZSUtvWkl6ajBFQXdJRFJ3QXdSQUlnYVgxSTNCUlBxWTdlUjJGbmhiQ3RxUldET3c0UnYzQlUKU05CZmtBbTJ2NklDSURCeWg5UE8zT01JcHlDMlRtdmRXOGFXVUhqbTFzWUl6S3lJTHNScWdGc2gKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=
    client-key-data: LS0tLS1CRUdJTiBFQyBQUklWQVRFIEtFWS0tLS0tCk1IY0NBUUVFSUJuYnRjbUxFUGQydjllNnREYlBSK2hMWWNJQ0lYL3g0VHE5YjhsTjdpNzRvQW9HQ0NxR1NNNDkKQXdFSG9VUURRZ0FFMURENENhdlpEM1FDdVM2d25MNjVMWFRVMlVKT3M0aGhFWDBVSU5DUlh2TitDMU1xL20zRQo1SThLV3R4c0JBcVNFQWlpaXJBY3NVZUdBK2JubE9NMnVnPT0KLS0tLS1FTkQgRUMgUFJJVkFURSBLRVktLS0tLQo=
```
Export and validate if connectivity with kubernetes cluster is in place or not
```bash
$ export KUBECONFIG=~/.kube/testconfig
$ kubectl config current-context
$ kubectl cluster-info
Kubernetes control plane is running at https://212.2.244.93:6443
CoreDNS is running at https://212.2.244.93:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://212.2.244.93:6443/api/v1/namespaces/kube-system/services/https:metrics-server:/proxy


To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```