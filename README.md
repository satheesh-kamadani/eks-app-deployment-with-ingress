# 🎯 EKS Fargate Deployment with AWS Load Balancer Controller

This project demonstrates how to deploy a **serverless Kubernetes application** on **Amazon EKS with AWS Fargate** using the **AWS Load Balancer Controller**.  
The popular **2048 web game** is deployed as a sample application and exposed via an **Application Load Balancer (ALB)**.

---

## Screenshot
- Application running on EKS which is accessed using load balancer dns url - screenshot/Application_Running.png

## 🧠 Overview

This setup provisions:
- An **EKS cluster** running on **AWS Fargate** (no EC2 nodes needed).
- **OIDC identity provider** for IAM authentication.
- **AWS Load Balancer Controller** using Helm.
- **2048 sample web app** exposed through an **Ingress ALB**.

The final result:  
You can access the deployed app through the **public ALB DNS name** automatically provisioned by the controller.

## ⚙️ Tech Stack

| Component | Description |
|------------|--------------|
| **AWS EKS (Fargate)** | Managed Kubernetes cluster running pods serverlessly |
| **AWS Load Balancer Controller** | Manages ALB for ingress traffic |
| **Helm** | Deploys the controller |
| **OIDC & IAM Roles** | Secure AWS integration |
| **2048 Sample App** | Example workload deployed on Kubernetes |

---

## 🧩 Prerequisites

Before running the commands, make sure you have:
- AWS CLI configured (`aws configure`)
- `kubectl` installed and connected to your cluster
- `eksctl` installed
- `helm` installed
- IAM permissions to create roles, policies, and clusters

---

## 🚀 Deployment Steps

### Create an EKS Fargate Cluster

```bash
eksctl create cluster --name demo-cluster --region us-east-1 --fargate
```
### Associate OIDC Provider with Cluster
``` bash
export cluster_name=demo-cluster

oidc_id=$(aws eks describe-cluster \
  --name $cluster_name \
  --query "cluster.identity.oidc.issuer" \
  --output text | cut -d '/' -f 5)

eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve
```
### Create IAM Policy for Load Balancer Controller
``` bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```
### Create IAM Service Account for ALB Controller
``` bash
eksctl create iamserviceaccount \
  --cluster=demo-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
  ```
  ### Install AWS Load Balancer Controller via Helm
  ``` bash
  helm repo add eks https://aws.github.io/eks-charts
helm repo update eks

helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=demo-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=<your-vpc-id>
  ```
  ### Verify the Controller Deployment
  ``` bash
  kubectl get deployment -n kube-system aws-load-balancer-controller
  ```
  ### Create Fargate Profile for Sample App
  ``` bash
  eksctl create fargateprofile \
  --cluster demo-cluster \
  --region us-east-1 \
  --name alb-sample-app \
  --namespace game-2048
  ```
  ### Deploy the 2048 Game App
  ``` bash
  kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```
### Verify the Ingress and Access the App
``` bash
kubectl get ingress -n game-2048
```


