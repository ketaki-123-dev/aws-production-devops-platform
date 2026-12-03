# AWS Production DevOps Platform

## About the Project

This is a hands-on AWS DevOps practice project. I created cloud
infrastructure, deployed a sample application on Amazon EKS, and set up
monitoring and logging.

## Tools Used

-   AWS: VPC, EC2, EKS, ECR, IAM, CloudWatch
-   Terraform
-   Docker
-   Kubernetes
-   Helm
-   Git and GitHub
-   GitHub Actions

## What I Implemented

-   Created AWS infrastructure using Terraform.
-   Set up an EKS cluster and a worker node.
-   Built a Docker image for the sample application.
-   Stored the application image in Amazon ECR.
-   Deployed the application on Kubernetes.
-   Exposed the application using a Kubernetes NodePort service.
-   Configured a GitHub Actions workflow using AWS OIDC for AWS
    authentication.

## Monitoring and Logging

-   Enabled EKS control plane logs in CloudWatch.
-   Installed the Amazon CloudWatch Observability add-on.
-   Enabled Container Insights metrics for the EKS cluster.
-   Installed Fluent Bit to collect application container logs and send
    them to CloudWatch Logs.
-   Used IAM Roles for Service Accounts (IRSA) for Fluent Bit.
-   Used EKS Pod Identity for the CloudWatch Observability workload.
-   Created a CloudWatch dashboard to view EKS metrics.

## Project Structure

aws-production-devops-platform/
├── .github/
│   └── workflows/
│       └── github-actions-ecr-eks.yml
├── app/
│   ├── tests/
│   ├── app.py
│   └── requirements.txt
├── docker/
├── docs/
├── k8s/
├── terraform/
├── .dockerignore
└── .gitignore

## Useful Kubernetes Commands

Check the cluster nodes:
kubectl get nodes

Check pods in all namespaces:
kubectl get pods -A


Check the application service:
kubectl get svc


Check Fluent Bit pods:
kubectl get pods -n amazon-cloudwatch


## What I Learned

-   Creating AWS infrastructure with Terraform.
-   Deploying an application on Amazon EKS.
-   Working with Docker images and Amazon ECR.
-   Using Kubernetes Deployments and Services.
-   Configuring GitHub Actions with AWS OIDC.
-   Sending application logs to CloudWatch using Fluent Bit and IRSA.
-   Using EKS Pod Identity for AWS permissions.
-   Monitoring an EKS cluster with CloudWatch Container Insights.

## Project Status

This project is being built and tested as a hands-on learning project.
The GitHub Actions workflow is configured for AWS authentication and the
ECR/EKS workflow. Deployment from a GitHub-hosted runner may need
further network configuration because the EKS API endpoint is restricted
to approved IP addresses.

## Note

AWS resources can incur charges while they are running. Check the
resources in your AWS account and remove them when they are no longer
needed.
