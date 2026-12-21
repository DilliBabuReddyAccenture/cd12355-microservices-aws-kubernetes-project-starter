# Coworking Space Analytics Service

## Overview
The Coworking Space Analytics Service is a Python Flask application that provides REST APIs for coworking space usage and user activity, using PostgreSQL for persistent storage.

## Technology Stack
- **Application:** Python 3.10, Flask and SQLAlchemy.
- **Database:** PostgreSQL, Helm and Amazon EBS.
- **Containerization:** Docker.
- **Image Registry:** Amazon ECR.
- **Build Automation:** AWS CodeBuild and GitHub webhooks.
- **Orchestration:** Amazon EKS and Kubernetes.
- **Configuration:** Kubernetes ConfigMaps and Secrets.
- **Monitoring:** CloudWatch Container Insights and Fluent Bit.

## Build and Release Process
The `coworking-build` CodeBuild project uses `buildspec.yaml` to build Docker images when changes are pushed to the GitHub `main` branch. Images are tagged using the `1.0.<build number>` convention and published to the `coworking` ECR repository.

To release changes, update the application code in `analytics/`, commit and push to `main`, and verify the successful CodeBuild execution and published ECR image. Update the image reference in `deployment/coworking.yaml`, apply the manifest using `kubectl apply -f deployment/coworking.yaml`, and verify the rollout using `kubectl rollout status deployment/coworking`.

## Kubernetes Deployment
The application runs on the `coworking-cluster` EKS cluster in `us-east-1` and is exposed through a LoadBalancer Service on port `5153`. PostgreSQL is deployed using Helm and accessed internally through the `coworking-db-postgresql` ClusterIP Service. ConfigMaps provide application settings, while Kubernetes Secrets store database credentials. The application Deployment uses CPU requests and limits of `100m` and `500m`, and memory requests and limits of `128Mi` and `512Mi`, with readiness and liveness probes.

## Monitoring
CloudWatch Container Insights collects Kubernetes monitoring data and container logs through Fluent Bit. Application logs are available in `/aws/containerinsights/coworking-cluster/application`, where developers can filter events by container name and inspect reports, health checks and errors.

## Standout Improvements

- **Resource sizing:** CPU requests of `100m` and limits of `500m`, with memory requests of `128Mi` and limits of `512Mi`, provide an initial configuration that should be validated through workload testing.
- **Instance selection:** A `t3.medium` worker is a reasonable starting point for a small, low-traffic workload because it balances compute capacity and cost.
- **Cost optimization:** Use appropriately sized worker nodes, monitor resource utilization, remove unused container images and infrastructure, and retain database backups before removing persistent storage.
