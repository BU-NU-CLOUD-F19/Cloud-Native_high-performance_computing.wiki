# Steps to install Lustre Filesystem on Kubernetes

### Infrastructure setup:
1. Tutorial for setting up CentOS instances on MOC: https://massopen.cloud/openstack-video-tutorial
2. Install Docker (v18.09): https://docs.docker.com/v17.09/engine/installation/linux/docker-ce/centos/#install-docker-ce
3. Install Kubernetes (v1.16.3) and it's components: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
4. Create 3 node Kubernetes Cluster: https://docs.projectcalico.org/v3.9/getting-started/kubernetes
5. Install KubeVirt (v0.23.0) on the Kubernetes Cluster: https://kubevirt.io/user-guide/docs/latest/administration/intro.html

**Note:** Name the instances as below for the Persistent Volumes to be assigned according to YAML configuration in the project:
- kubernetes-master 
- kubernetes-node1
- kubernetes-node2

### Lustre components installation order
1. MGS
2. MDS
3. OSS
4. Client

### Demo steps for creating Lustre's MGS component on K8s
#### Step 1. Create K8s secret for Lustre's MGS component from it's startup script
```
kubectl create secret generic vmi-lustre-mgs-secret --from-file=userdata=lustre-mgs-startup.sh
```
#### Step 2. Create Persistent Volume for Lustre's MGS component
```
kubectl create -f pv-mgs.yaml
```
#### Step 3. Create Persistent Volume Claim for Lustre's MGS component
```
kubectl create -f pvc-mgs.yaml
```
#### Step 4. Create Lustre's MGS Virtual Machine
```
kubectl create -f centos7-lustre-mgs.yaml
```
#### Step 5. Validate Lustre's MGS Virtual Machine is up and running
```
kubectl get vmis
```
### Follow the above steps 1 - 5 using YAML configuration files for MDS, OSS

### Final step is to create Lustre client
```
kubectl create -f centos7-lustre-client.yaml
```

### Lustre Filesystem check
#### Step 1. Obtain the IP address of the client
```
kubectl get vmis
```
#### Step 2. SSH onto the Client VM
```
ssh <IP>
```
#### Step 3. Check Lustre components' connections status
```
sudo lctl dl
```
#### Step 4. Validate the mounted Lustre Filesystem
```
df -h /lustrefs
```
#### Step 5. Check Lustre Filesystem utilization status
```
sudo lfs df -h
```
#### Step 5. Write any content to the Lustre Filesystem (as root):
```
cd /lustrefs
echo "Hi! From Client1" > demo.txt
```