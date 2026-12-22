# Christmas Café — GitOps Helm Chart

This repository contains the **Kubernetes Helm chart** for the **Christmas Café** application. It serves as the declarative GitOps source of truth monitored by **Argo CD**.

- **Main Application & CI Pipeline Repository:** [Prabhu2802/christmas-cafe](https://github.com/Prabhu2802/christmas-cafe)

## How Automated Updates Work

1. When the Jenkins CI pipeline is triggered, it pulls the latest code from the main application repository, builds a new Docker image (`prabhu2829/christmas-cafe:<BUILD_NUMBER>`), and pushes it to Docker Hub.
2. Jenkins automatically clones this repository, updates `image.tag` inside `values.yaml`, and commits the change to `main`.
3. Argo CD detects the commit in `values.yaml` and automatically syncs the updated deployment to the Kubernetes cluster.
