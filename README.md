EKS Microservices Deployment via Jenkins Pipeline
🚀 Project Overview
This project demonstrates the end-to-end automation of deploying 10 Microservices into an Amazon EKS (Kubernetes) Cluster. The entire workflow is managed through a Jenkins Multibranch Pipeline, which automates the process of fetching code from GitHub, building images, and deploying them to the cloud.

🛠️ Infrastructure & Tools
Base Server: EC2 Instance (Ubuntu 24.04, t2.large, 30GB Storage)

Cloud Provider: AWS (EKS, IAM, CloudFormation)

CI/CD: Jenkins

Containerization: Docker

Orchestration: Kubernetes (EKS)

CLI Tools: AWS CLI v2, eksctl, kubectl

Cmpleted Milestones
Step 1: Base Instance Setup
Launched an Ubuntu 24.04 EC2 instance (t3.large) to act as the DevOps Management Console.

Configured Security Groups to allow traffic on ports:

22 (SSH)
Anywhere (Source)



Established a secure connection via SSH using a .pem key pair.

Step 2: IAM Security & Permissions
Created a dedicated IAM user with the following administrative policies:

AmazonEC2FullAccess

AmazonEKSClusterPolicy

AmazonEKSWorkerNodePolicy

AWSCloudFormationFullAccess

IAMFullAccess

Configured a custom Inline JSON Policy for full EKS management.

Generated and securely stored Access Keys and Secret Access Keys for CLI authentication.

Step 3: Environment Configuration
AWS CLI v2: Installed and configured the CLI using aws configure to link the Base Server to the AWS account.

Kubernetes Tools: Installed eksctl and kubectl to manage cluster creation and resource deployment.

Cluster Initiation: Triggered the creation of the EKS cluster using:

Bash
eksctl create cluster --name=EKS-1 --region=ap-south-1 --zones=ap-south-1a,ap-south-1b --without-nodegroup
Next Steps
[ ] Finalize Jenkins installation and dashboard setup.

[ ] Configure Jenkins Credentials for Docker and AWS.

[ ] Create the Multibranch Pipeline.

[ ] Deploy Microservices and verify LoadBalancer endpoints.
