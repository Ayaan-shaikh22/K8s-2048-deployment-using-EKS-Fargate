@'
# 2048 Game Deployment on AWS EKS with Fargate

## Overview

This project demonstrates how to deploy a containerized 2048 game application on Amazon EKS using AWS Fargate and Kubernetes. The application is exposed externally using an AWS Application Load Balancer managed by the AWS Load Balancer Controller.

## Technologies Used

- AWS (`ap-south-1` / Mumbai)
- Amazon EKS
- AWS Fargate
- Kubernetes
- Docker
- `kubectl`
- `eksctl`
- Helm
- AWS Load Balancer Controller

## Architecture

1. Create an Amazon EKS Fargate cluster (`demo-cluster`).
2. Configure a Fargate profile for the `game-2048` namespace.
3. Create the `game-2048` Kubernetes namespace.
4. Deploy 2 replicas of the 2048 container (`public.ecr.aws/l6m2t8p7/docker-2048:latest`) via a Kubernetes Deployment.
5. Expose the Pods internally via a Kubernetes `NodePort` Service (`service-2048`).
6. Configure OIDC, IAM policy/role, Helm controller, and ALB Ingress (`ingress-2048`).
7. Access the game through the generated ALB endpoint.

## Project Structure

```text
.
├── namespace.yaml
├── deployment.yaml
├── service.yaml
├── ingress.yaml
├── eks-2048-steps.md
└── README.md