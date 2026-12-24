# Deployment setup

On each push to `dev` (except changes only under `kubernetes/`), GitHub Actions
builds the Docker image, pushes it to Amazon ECR, updates
`kubernetes/deployment.yaml`, and applies the manifests to EKS with `kubectl`.
The manifest update keeps Argo CD's desired state aligned with the direct
deployment.

Add these in **GitHub repository → Settings → Secrets and variables → Actions**:

| Name | Type | Value |
| --- | --- | --- |
| `AWS_ACCESS_KEY_ID` | Secret | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | Secret | AWS secret key |
| `AWS_REGION` | Variable | Region where your ECR repository exists |
| `ECR_REPOSITORY` | Variable | Existing ECR repository name |
| `EKS_CLUSTER` | Variable | Existing EKS cluster name |

The AWS principal needs ECR image-push permissions, permission to describe the
EKS cluster, and Kubernetes authorization to apply resources in the
`development` namespace. Argo CD can continue tracking this repo's `dev` branch
and `kubernetes` path. Allow GitHub Actions to push the updated manifest if the
`dev` branch is protected.

Keep AWS keys in GitHub Secrets, never in the workflow or Kubernetes files.
GitHub OIDC is a safer alternative to long-lived keys.
