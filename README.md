@'
# 2048 Game Deployment on AWS EKS with Fargate

## Overview

This project demonstrates how to deploy a containerized 2048 game application on Amazon EKS using AWS Fargate and Kubernetes. The application is exposed externally using an AWS Application Load Balancer.

## Technologies Used

- AWS
- Amazon EKS
- AWS Fargate
- Kubernetes
- Docker
- kubectl
- eksctl
- Helm
- AWS Load Balancer Controller

## Architecture

1. Create an Amazon EKS cluster.
2. Configure a Fargate profile.
3. Create a Kubernetes namespace.
4. Deploy the 2048 application using Kubernetes Deployment.
5. Expose the application using a Kubernetes Service.
6. Configure Ingress and AWS Load Balancer Controller.
7. Access the application through the ALB endpoint.

## Project Structure

```text
.
├── deployment.yaml
├── service.yaml
├── namespace.yaml
├── ingress.yaml
├── eks-2048-steps.md
└── README.md
```

## Kubernetes Resources

| File | Description |
|---|---|
| namespace.yaml | Creates the application namespace |
| deployment.yaml | Deploys application Pods |
| service.yaml | Exposes the application |
| ingress.yaml | Configures external access |

## Deployment Guide

Prerequisites:
- AWS CLI
- kubectl
- eksctl
- Helm
- AWS account with required permissions

For complete setup and deployment commands, follow the [Deployment Guide](eks-2048-steps.md).

## Access Application

After successful deployment, get the ALB endpoint using:

```bash
kubectl get ingress -n game-2048
```

Open the generated ALB address in your browser to access the 2048 game.

## Cleanup

Delete the AWS and Kubernetes resources after completing the project to avoid unnecessary charges. Follow the cleanup commands in the deployment guide.

## Author

Ayaan Shaikh

GitHub:https://github.com/Ayaan-shaikh22

LinkedIn:https://www.linkedin.com/in/ayaan-shaikh-bba627368
'@ | Set-Content -Encoding UTF8 README.md