# Coworking Space Analytics Service

## Overview
The Coworking Space Analytics Service provides REST APIs for reporting user activity and coworking space usage. It is a Python Flask application deployed on Amazon EKS, backed by PostgreSQL.
##-
## Technology Stack
The application uses Python 3.10, Flask, SQLAlchemy, and PostgreSQL. Docker packages the application into a portable container image, Amazon ECR stores versioned images, and AWS CodeBuild automates image builds and publishing. Amazon EKS manages application deployment, Kubernetes Services provide network access, ConfigMaps manage non-sensitive configuration, and Secrets store database credentials. AWS CloudWatch Container Insights and Fluent Bit provide container monitoring and log collection.

## Build and Release Process
The CodeBuild project `coworking-build` is connected to the GitHub repository and uses `buildspec.yaml`. A push to the `main` branch triggers the configured webhook and starts the build pipeline. CodeBuild builds the Docker image from the `analytics/` directory and pushes the tagged image to the `coworking` ECR repository. The currently deployed image version is `1.0.1`. To release a change, update the application code, increment the image version using semantic versioning (`MAJOR.MINOR.PATCH`), update the image tag in the build configuration, and push the changes to `main`. After the image is published, update the Kubernetes Deployment image reference and apply the deployment manifest to roll out the new version.

## Kubernetes Deployment
The application runs in the `coworking-cluster` EKS cluster in AWS region `us-east-1`. PostgreSQL is deployed using a Helm chart with persistent EBS storage. The application is exposed through a Kubernetes LoadBalancer Service on port `5153`. The Deployment uses readiness and liveness probes to monitor application health. CPU requests and limits are configured at `100m` and `500m`, while memory requests and limits are `128Mi` and `512Mi`, respectively. Configuration is maintained in `deployment/configmap.yaml`, `deployment/secret.yaml`, and `deployment/coworking.yaml`.

## Monitoring and Resource Recommendations
CloudWatch Container Insights collects cluster monitoring data and application container logs. A small general-purpose instance such as `t3.medium` is a reasonable starting point for a low-traffic workload because it balances cost and compute capacity, subject to load testing. Costs can be reduced by using a small worker-node group, scaling capacity when demand increases, selecting appropriate EBS storage, and removing unused resources while retaining required database backups and persistent data.
