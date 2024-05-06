

## Nodes
We used self-managed nodes for our EKS cluster. A node is a VM that provides a working environment for our Kubernetes pods to run in. These nodes are EC2 instances created in AWS EC2. We create a node group in AWS EKS with desired specifications for nodes, including number of nodes, size, etc. These nodes are then created by the cluster.

<img width="789" alt="Screenshot 2024-05-06 at 11 01 47 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/930b1761-8c9a-475a-97f1-8ee2205a1e61">



## File Systems and Volumes
File systems and volumes provide persistent storage for our pods to use.

EFS: EFS provides persistent storage through a file system that our study handler system pods use to share data. EFS is optimal for a storage point that multiple pods use

<img width="219" alt="Screenshot 2024-05-06 at 10 53 28 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/844ac47d-e208-4075-9557-e0a45150a097">

EBS: EBS provides a persistent volume for our postgres database. The configurations can be found on the AWS EC2 service under Elastic Block Store

<img width="203" alt="Screenshot 2024-05-06 at 10 58 08 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/2b6f774b-567a-4495-8c22-50d5adc1b3f8">
