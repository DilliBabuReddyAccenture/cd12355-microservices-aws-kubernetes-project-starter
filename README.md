# Coworking Space Analytics Service

## Overview

The Coworking Space Analytics Service is a Python Flask application that exposes REST APIs for analyzing coworking space usage and user activity. The application is containerized using Docker, stores its data in PostgreSQL, and is deployed to Amazon Elastic Kubernetes Service (EKS).

The deployment pipeline uses AWS CodeBuild to automate Docker image creation and Amazon Elastic Container Registry (ECR) to store and version application images. Kubernetes manages application deployment, scaling, service discovery, and container health monitoring.

## Architecture and Technology Stack

The deployment architecture consists of the following components:

| Technology | Purpose |
|---|---|
| Python 3.10 and Flask | Application development and REST API implementation |
| SQLAlchemy | Database interaction and ORM |
| PostgreSQL | Persistent relational data storage |
| Docker | Application containerization |
| Amazon ECR | Storage and versioning of Docker images |
| AWS CodeBuild | Automated image building and publishing |
| Amazon EKS | Kubernetes-based container orchestration |
| Kubernetes Deployment | Application deployment and replica management |
| Kubernetes Service | Network access to the application |
| ConfigMaps | Non-sensitive application configuration |
| Kubernetes Secrets | Database credential management |
| Helm | PostgreSQL deployment and configuration |
| Amazon EBS | Persistent database storage |
| Amazon CloudWatch Container Insights | Cluster monitoring and container log collection |
| Fluent Bit | Container log forwarding to CloudWatch |

### Deployment Architecture

The application build and deployment workflow follows this architecture:

1. Developers maintain application source code in GitHub.
2. A push to the `main` branch triggers the AWS CodeBuild webhook.
3. CodeBuild uses `buildspec.yaml` to build the Docker image from the `analytics/` directory.
4. The generated image is tagged and pushed to the Amazon ECR repository.
5. Amazon EKS runs the application container using a Kubernetes Deployment.
6. A Kubernetes LoadBalancer Service exposes the application on port `5153`.
7. The application connects to PostgreSQL using configuration provided through ConfigMaps and Secrets.
8. CloudWatch Container Insights and Fluent Bit support monitoring and log collection.

## Continuous Integration and Image Management

The AWS CodeBuild project is named `coworking-build` and is connected to the GitHub repository.

The build process is defined in `buildspec.yaml`. It automates the following activities:

- Preparing the Docker build environment.
- Authenticating with Amazon ECR.
- Building the application image using the Dockerfile.
- Tagging the image with its release version.
- Pushing the image to the ECR repository.

The ECR repository is:

`121462335749.dkr.ecr.us-east-1.amazonaws.com/coworking`

Versioned image tags allow developers to identify releases and roll back to a previous image when necessary.

## Kubernetes Deployment

The application is deployed to the `coworking-cluster` EKS cluster in the `us-east-1` AWS region.

The Kubernetes configuration is maintained in the `deployment/` directory.

| Manifest | Responsibility |
|---|---|
| `coworking.yaml` | Application Deployment and LoadBalancer Service |
| `configmap.yaml` | Non-sensitive environment configuration |
| `secret.yaml` | Database credential configuration template |
| `postgresql-values.yaml` | PostgreSQL Helm chart configuration |

The application Deployment uses:

- CPU request: `100m`
- CPU limit: `500m`
- Memory request: `128Mi`
- Memory limit: `512Mi`

Readiness and liveness probes are configured to check application health.

PostgreSQL is deployed using Helm with persistent storage provisioned through Amazon EBS. The database uses a PersistentVolumeClaim to retain data independently of the application container lifecycle.

Database credentials should be supplied through a Kubernetes Secret. Actual credentials must not be committed to the Git repository.

## Releasing Application Changes

Developers can release new application versions using the following workflow.

### 1. Update the application

Make the required changes to the Flask application under the `analytics/` directory and test them locally.

### 2. Update the image version

Use semantic versioning in the format:

`MAJOR.MINOR.PATCH`

For example, a new release could use `1.0.3`.

Update the image tag in the build configuration and the Kubernetes Deployment image reference as appropriate.

### 3. Commit and push changes

Commit the changes to the Git repository and push them to the `main` branch.

```bash
git add .
git commit -m "Release updated coworking analytics service"
git push origin main
```

### 4. Build and publish the Docker image

The configured GitHub webhook triggers AWS CodeBuild. CodeBuild executes the build specification, builds the Docker image, and pushes the tagged image to Amazon ECR.

Check the CodeBuild build status and verify that the expected image tag exists in ECR before deployment.

### 5. Deploy the new image to EKS

Update the Kubernetes Deployment to reference the newly published image:

```bash
kubectl set image deployment/coworking \
  coworking=121462335749.dkr.ecr.us-east-1.amazonaws.com/coworking:1.0.3
```

Monitor the rollout:

```bash
kubectl rollout status deployment/coworking
```

Verify the application pods and services:

```bash
kubectl get pods
kubectl get services
```

Alternatively, update the image reference in `deployment/coworking.yaml` and apply the manifest:

```bash
kubectl apply -f deployment/coworking.yaml
```

### 6. Roll back if necessary

If a release introduces problems, Kubernetes supports rolling back to a previous Deployment revision:

```bash
kubectl rollout undo deployment/coworking
```

This helps restore the previous application version without rebuilding the entire environment.

## Monitoring and Logging

AWS CloudWatch Container Insights is configured to collect Kubernetes cluster monitoring data and container logs.

The relevant CloudWatch log groups follow this naming convention:

`/aws/containerinsights/coworking-cluster/`

The configured log groups include:

- `application`
- `dataplane`
- `host`
- `performance`

Fluent Bit forwards container logs to CloudWatch, where developers can inspect log streams and use CloudWatch Logs Insights to investigate application behavior and troubleshoot failures.

## Resource Sizing and Cost Considerations

A `t3.medium` EC2 instance is a reasonable starting point for a low-traffic development workload, subject to performance testing.

Cost optimization recommendations include:

- Use appropriately sized worker nodes based on workload requirements.
- Configure CPU and memory requests and limits to avoid unnecessary resource allocation.
- Select suitable EBS volume sizes and storage types.
- Remove unused infrastructure and container images.
- Monitor CloudWatch usage and AWS resource costs.
- Preserve database backups and persistent storage when required.

## Deployment Status and Operational Notes

The project includes the Docker build pipeline, ECR image repository, Kubernetes manifests, PostgreSQL Helm configuration, and CloudWatch monitoring configuration.

The AWS Academy environment applied explicit permission-denial policies to certain EKS and EC2 operations. Therefore, successful application runtime and application-specific log collection must be verified in an environment where the required AWS permissions are available.

The deployment instructions in this document describe the intended release workflow for developers operating the project in an appropriately authorized AWS environment.
