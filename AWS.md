## Clusters
Amazon EKS is a service used to create Kubernetes clusters hosted on AWS. Clusters can be created by signing into the EKS management console online or through through the awscli (aws command line) using 'eksctl' commands.

<img width="877" alt="Screenshot 2024-05-06 at 11 25 09 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/98e678ac-7d42-41c3-8fa9-4f87060debe6">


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

## Security and Permissions
Security groups configure rules for inbound and outbound traffic for our networks and essentially act as firewalls. These can be created through the aws cli or through the AWS VPC management console online. Security groups are attached to our VPC and load balancers. Security groups defining proper traffic must be created for all services, including communication between AWS services such as our EKS cluster and our EFS file system, EBS file system, etc. Security groups for load balancers define what internet traffic is allowed inbound and outbound through the load balancer.

<img width="936" alt="Screenshot 2024-05-06 at 11 32 00 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/d59f1472-ab11-4b10-8cf7-0b14e30aeb93">


<img width="1157" alt="Screenshot 2024-05-06 at 11 31 50 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/acbb73c1-6d6e-4925-bf0d-cb5259ebfc41">


In order to enable AWS services to perform many of the functions we need, we need to give them the proper permissions to do so. This is done by creating roles in the IAM management console. Roles are like profiles that can be assigned to AWS entities. Each role contains 1 or more policies that define what an entity that has this role is allowed to do. The screenshots below show the IAM console where the roles can be viewed, created, and deleted, and an example of a role and what policies it contains what permissions those policies enable.

<img width="909" alt="Screenshot 2024-05-06 at 11 34 09 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/83991ab1-6291-4329-a1ff-ccb82f63329b">

<img width="911" alt="Screenshot 2024-05-06 at 11 35 37 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/340ddab1-6c1a-4933-be20-c3b90c325b71">

<img width="887" alt="Screenshot 2024-05-06 at 11 39 48 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/c403f5e4-0345-4a43-9f28-1c8819db423d">

## Container Storage
Our Docker containers that our pods run are stored on AWS Elastic Container Registry. When pods are created in your cluster, the initial step involves pulling the proper image from ECR. This image needs to be defined in the pods yaml file, and the proper permissions for pulling from ECR must be given to the cluster through roles and policies.

<img width="898" alt="Screenshot 2024-05-06 at 11 43 20 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/25e72773-124a-4c9c-8f86-276290750efe">

## DNS and Certificates
For our network configuration and getting a website name for our services, we needed to register a domain and create a hosted zone through Amazon Route 53. Once we register a domain, the hosted zone and records we create in the hosted zone provide configurations for routing traffic for our domain.

<img width="873" alt="Screenshot 2024-05-06 at 11 46 06 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/9f95257a-22da-48c8-aee9-30e02fb6a728">


<img width="560" alt="Screenshot 2024-05-06 at 11 48 15 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/ae8d4ea2-8b85-4607-b65d-aafd2dea3801">


Through Amazon Certificate Manager, we were able to get an ssl certificate for our domain and attach this to our load balancers to enable https traffic on our website.

<img width="883" alt="Screenshot 2024-05-06 at 11 50 02 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/fb8eea9c-24e0-423a-a5e1-6d7d1b299dba">


<img width="924" alt="Screenshot 2024-05-06 at 11 54 32 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/226b0f3b-451b-4614-b3b4-446fdee75bc2">



