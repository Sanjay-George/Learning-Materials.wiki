Understand the steps involved in setting up a kubernetes cluster on a cloud provider. 

## Steps 🪜

### Provision Compute Resources 🧑‍💻
**1. Create VPC, Subnets, Firewall rules**
* Ensure subnet is large enough for the number of nodes in cluster
* Create multiple subnets for multi-zone cluster
* Firewall rules should allow 
* * Internal communication across all ports
* * External communication for SSH (TCP:22), HTTPS (TCP:6443), ICMP

**2. Create Static IP for the Load Balancer in front of Kube API servers**

**3. Create 3 nodes for hosting the control plane**

Assign private IP for each node from the subnet created.

**4. Create 3 worker nodes**

Each worker instance requires a pod subnet allocation from the Kubernetes cluster CIDR range, for configuring container networking.

**5. Test SSH Access**

SSH access will be required for further configuration of each node (controllers and workers). Test if SSH login is working from local machine.

***

### Provision CA & Generate TLS Certificates 📜
TLS certificates are required for following components: etcd, kube-apiserver, kube-controller-manager, kube-scheduler, kubelet, and kube-proxy.

Read more here: https://kubernetes.io/docs/setup/best-practices/certificates/ 

**1. Provision a custom CA**

This CA will be used to generate TLS certificates for nodes.

**2. Generate and Distribute TLS Certificates for each component**

***

### Generate kube config Files for Authentication ⚙️
Kube config files enable the worker nodes to discover and authenticate the api servers. Need to generate kubeconfig files for 
* controller manager
* kubelet 
* kube-proxy
* scheduler 
* admin (user)

Example: Generating config for kubelet (worker) 
```
for instance in worker-0 worker-1 worker-2; do
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.pem \
    --embed-certs=true \
    --server=https://${KUBERNETES_PUBLIC_ADDRESS}:6443 \
    --kubeconfig=${instance}.kubeconfig

  kubectl config set-credentials system:node:${instance} \
    --client-certificate=${instance}.pem \
    --client-key=${instance}-key.pem \
    --embed-certs=true \
    --kubeconfig=${instance}.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:node:${instance} \
    --kubeconfig=${instance}.kubeconfig

  kubectl config use-context default --kubeconfig=${instance}.kubeconfig
done
```

**2. Distribute generated kube config files to appropriate nodes (worker or controller)**


<! TODO: Rest of the stuff... >


## References 📚
1. GitHub Tutorial - Kubernetes the Hard Way
* GCP - https://github.com/kelseyhightower/kubernetes-the-hard-way (For GCP)
* AWS - https://github.com/prabhatsharma/kubernetes-the-hard-way-aws
* Azure - https://github.com/ivanfioravanti/kubernetes-the-hard-way-on-azure

2. About certificate management
* https://kubernetes.io/docs/tasks/administer-cluster/certificates/
* https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/
* https://kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/