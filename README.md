# Exercise 16: Build a Production EKS Platform

This repository contains the Infrastructure as Code (IaC) to deploy a production-ready Amazon Elastic Kubernetes Service (EKS) cluster using **Terraform** and **Terragrunt**.

## Objective
Create a production-ready EKS cluster that includes:
- An AWS EKS Cluster
- Managed Node Groups (using `t3.micro` instances for AWS Free Tier compatibility)
- Separate `dev` and `prod` Kubernetes Namespaces
- Cluster Autoscaler installed via Helm
- Metrics Server installed via Helm

## Demo Video
A full demonstration of the deployment and validation process can be viewed here:
[**Watch the Demo Video**](https://drive.google.com/file/d/172NIZ6zBko-hZmR4g8ShdXTyJ8eOlXfS/view?usp=sharing)

## Architecture Overview
- **VPC Configuration**: Creates a VPC with both public and private subnets, including NAT Gateways.
- **EKS Control Plane**: Managed EKS cluster with public endpoint access.
- **Node Groups**: EC2 instances managed by AWS EKS Node Groups running in private subnets.
- **IAM Roles for Service Accounts (IRSA)**: Configured for the Cluster Autoscaler to securely interact with the AWS Auto Scaling API.

## Requirements
To deploy this infrastructure, you need:
- AWS CLI configured with valid credentials
- Terraform (`v1.x+`)
- Terragrunt
- `kubectl`
- AWS IAM permissions to create EKS clusters, VPCs, and IAM roles.

## Deployment Instructions

1. **Initialize and Apply**:
   From the root of this project, run Terragrunt to deploy all resources:
   ```bash
   terragrunt apply -auto-approve
   ```

2. **Configure `kubectl`**:
   Once the deployment is complete, update your local kubeconfig to connect to the cluster:
   ```bash
   aws eks update-kubeconfig --region us-east-1 --name production-eks-cluster
   ```

3. **Validation**:
   Run the following commands to verify the cluster components:
   
   Check that the nodes are ready:
   ```bash
   kubectl get nodes
   ```
   
   Check the metrics server is successfully gathering data:
   ```bash
   kubectl top nodes
   ```
   
   Verify the custom namespaces exist:
   ```bash
   kubectl get ns
   ```

## Cleanup
To destroy the cluster and all associated resources, run:
```bash
terragrunt destroy -auto-approve
```
