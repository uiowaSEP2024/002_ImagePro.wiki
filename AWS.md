## Pods, Services, Stateful Sets, PVCs, and more
Our Kubernetes infrastructure can be viewed on AWS EKS management console. These services are configured in the yaml files in our project and applied or deleted through 'kubectl' commands in the console. Proper permissions for connecting the EKS cluster must be configured before running commands. More on this is inside of the AWS and Kubernetes readme files. Below is a diagram of our EKS cluster at a high level.

<img width="816" alt="Screenshot 2024-05-06 at 11 07 15 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/bb9eecc9-72f1-4614-9b51-8fc107c841e2">

## Networking
A VPC with public and/or private subnets must be created prior to making an EKS cluster. For the sake of simplicity and time constraints, we used public subnets only. 

<img width="1020" alt="Screenshot 2024-05-06 at 11 12 33 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/c05d9797-6feb-40d6-a241-aa25819e93a0">

Load balancers expose your services to the internet. We had two application load balancers, one for the frontend and one for the backend services, and a network load balancer for our internal orthanc server. Load balancers can be configured through the AWS EC2 management console on the web or through ingress resource yaml files in your project.

<img width="335" alt="Screenshot 2024-05-06 at 11 19 49 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/42d3e17d-a6fa-4c4d-83f3-a4d2a602ebd9">



## Nodes
We used self-managed nodes for our EKS cluster. A node is a VM that provides a working environment for our Kubernetes pods to run in. These nodes are EC2 instances created in AWS EC2. We create a node group in AWS EKS with desired specifications for nodes, including number of nodes, size, etc. These nodes are then created by the cluster.

<img width="789" alt="Screenshot 2024-05-06 at 11 01 47 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/930b1761-8c9a-475a-97f1-8ee2205a1e61">



## File Systems and Volumes
File systems and volumes provide persistent storage for our pods to use.

EFS: EFS provides persistent storage through a file system that our study handler system pods use to share data. EFS is optimal for a storage point that multiple pods use

<img width="219" alt="Screenshot 2024-05-06 at 10 53 28 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/844ac47d-e208-4075-9557-e0a45150a097">

EBS: EBS provides a persistent volume for our postgres database. The configurations can be found on the AWS EC2 service under Elastic Block Store

<img width="203" alt="Screenshot 2024-05-06 at 10 58 08 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/2b6f774b-567a-4495-8c22-50d5adc1b3f8">


## Add-ons
We used 7 add-ons in our cluster configuration, these include:
- Amazon EFS CSI Driver 
- Amazon EBS CSI Driver
- Amazon VPC CNI
- CSI Snapshot Controller
- kube-proxy
- Amazon EKS Pod Identity Agent
- CoreDNS
