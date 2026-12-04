# NGINX Deployment CI/CD Pipeline

This project installs NGINX in the Kubernetes namespace `nginx-demo` using a GitHub Actions CI/CD pipeline.

## Prerequisites

- A Kubernetes cluster (local or cloud-hosted)
- `kubectl` access to the cluster
- A GitHub account
- A GitHub repository for this project
- Cluster permissions to create namespaces, deployments, and services

## Repository setup

1. Create a GitHub repository.
2. From a terminal in this project directory, initialize and publish it:

   ```powershell
   git init
   git add .
   git commit -m "Add NGINX CI/CD pipeline"
   git branch -M main
   git remote add origin https://github.com/<your-user>/<your-repository>.git
   git push -u origin main
   ```

3. In the GitHub repository, open **Settings > Secrets and variables > Actions**.
4. Create an action secret named `KUBECONFIG` containing the base64-encoded kubeconfig:

   ```powershell
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\.kube\config"))
   ```

   Paste the resulting one-line string as the secret value.

5. Add the cluster account used by this kubeconfig to the `nginx-demo` namespace permissions if namespace-specific RBAC is used.

## Kubernetes resources

The pipeline applies these resources:

- `k8s/namespace.yaml`: creates the `nginx-demo` namespace.
- `k8s/deployment.yaml`: creates two NGINX replicas.
- `k8s/service.yaml`: exposes NGINX inside the cluster on port 80.

The deployment uses `nginx:1.27.4` and waits for the rollout to complete.

## Deployment

Push a commit to `main` or run the workflow manually from **Actions > Deploy NGINX**:

```powershell
git add .
git commit -m "Deploy NGINX"
git push origin main
```

The workflow validates the manifests, installs kubectl, decodes `KUBECONFIG`, applies the manifests, and verifies the deployment.

## Verify locally

```powershell
kubectl get namespace nginx-demo
kubectl get all -n nginx-demo
kubectl rollout status deployment/nginx -n nginx-demo
```

To test the service temporarily:

```powershell
kubectl port-forward service/nginx -n nginx-demo 8080:80
```

Open `http://localhost:8080` and verify that the NGINX welcome page appears.
