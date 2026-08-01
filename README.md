# DevOps Setup Log — EKS + ArgoCD + Image Updater

Date: 2026-08-01

This log documents the steps taken to fix EKS cluster creation issues, install ArgoCD Image Updater, connect a private Git repo, and configure automatic Docker image updates.

---

## 1. Fixing "Stack already exists" error on `eksctl create cluster`

**Problem:**
```
AlreadyExistsException: Stack [eksctl-my-eks-cluster-cluster] already exists
```

**Diagnosis — check stack status:**
```bash
aws cloudformation describe-stacks \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster \
  --query "Stacks[0].StackStatus"
```

**If `CREATE_COMPLETE`** — cluster already exists successfully. Either use it, or delete and recreate.

**Deleting an existing cluster:**
```bash
eksctl delete cluster --region=us-east-1 --name=my-eks-cluster
```

**If `eksctl delete` fails** (e.g. EKS control plane already gone but CloudFormation stack remains):
```bash
aws cloudformation delete-stack \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster

aws cloudformation wait stack-delete-complete \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster
```

**If delete fails with `TerminationProtection` error:**
```bash
aws cloudformation update-termination-protection \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster \
  --no-enable-termination-protection

aws cloudformation delete-stack \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster

aws cloudformation wait stack-delete-complete \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster
```

**Verify stack is gone, then recreate:**
```bash
aws cloudformation describe-stacks \
  --region us-east-1 \
  --stack-name eksctl-my-eks-cluster-cluster
# Expect: "Stack ... does not exist"

eksctl create cluster --region=us-east-1 --name=my-eks-cluster
```

---

## 2. Cleaning up a second stuck cluster (nodegroup blocking deletion)

**Problem:** Console showed "Cluster has nodegroups attached" even though the Compute tab appeared empty (UI cache issue).

**Verify via CLI:**
```bash
aws eks list-nodegroups --region us-east-1 --cluster-name EKS-NASIR
aws eks list-fargate-profiles --region us-east-1 --cluster-name EKS-NASIR
```

**Delete the nodegroup:**
```bash
aws eks delete-nodegroup \
  --region us-east-1 \
  --cluster-name EKS-NASIR \
  --nodegroup-name nasir-group-eks

aws eks wait nodegroup-deleted \
  --region us-east-1 \
  --cluster-name EKS-NASIR \
  --nodegroup-name nasir-group-eks
```

**Then delete the cluster:**
```bash
eksctl delete cluster --region=us-east-1 --name=EKS-NASIR
```

---

## 3. Fixing `kubectl` credentials error

**Problem:**
```
error: You must be logged in to the server (the server has asked for the client to provide credentials)
```

**Fix — refresh kubeconfig for the correct cluster:**
```bash
aws eks update-kubeconfig --region us-east-1 --name my-eks-cluster
kubectl config current-context
kubectl get nodes
```

**Verify AWS CLI identity if it still fails:**
```bash
aws sts get-caller-identity
```

---

## 4. Installing ArgoCD Image Updater

**Note:** The manifest path changed — `manifests/install.yaml` is outdated. Use `config/install.yaml`.

```bash
kubectl create namespace argocd   # skip if already exists

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-image-updater/stable/config/install.yaml
```

**If ArgoCD core itself isn't installed yet:**
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Verify:**
```bash
kubectl get pods -n argocd
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-image-updater --tail=30
```

---

## 5. Connecting the private Git repo to ArgoCD

**Problem:** `Password authentication is not supported for Git operations` — GitHub requires a Personal Access Token (PAT), not a password.

**Generate a PAT:**
- https://github.com/settings/tokens → Generate new token (classic)
- Scope: `repo`
- Copy immediately (shown once)

**Add repo to ArgoCD (securely — avoids putting the token in shell history or chat):**
```bash
read -s -p "Enter GitHub token: " GH_TOKEN
echo
argocd repo add https://github.com/nasirbloch323/Flask-AWS-EKS-FULL-PROJECT.git \
  --username nasirbloch323 \
  --password "$GH_TOKEN" \
  --upsert
```

**Verify:**
```bash
argocd repo list
# Expect "Successful" connection status
```

> ⚠️ **Security note:** Any token typed directly into a command (or pasted into chat/logs) should be treated as compromised and rotated immediately. Always prefer `read -s` prompts or Kubernetes Secrets over inline `--password` flags.

---

## 6. Setting up automatic image updates (ArgoCD Image Updater v1.2.2, CRD-based)

**Important:** v1.2.2+ uses a CRD-based config (`ImageUpdater` resource), **not** the old annotation-based approach on the `Application` object. Confirmed via log line:
```
"No ImageUpdater CRs to process"
```

**Correct `ImageUpdater` CR (`image-updater-cr.yaml`):**
```yaml
apiVersion: argocd-image-updater.argoproj.io/v1alpha1
kind: ImageUpdater
metadata:
  name: default
  namespace: argocd
spec:
  applicationRefs:
    - namePattern: "*"
      images:
        - alias: helm-app
          imageName: nasirbloch323/helm-app
          commonUpdateSettings:
            updateStrategy: semver
            allowTags: "regexp:^v[0-9]+$"   # adjust to match actual tag format (e.g. ^v[0-9]+\.[0-9]+\.[0-9]+$ for v1.0.0 style tags)
```

**Notes:**
- `spec.namespace` (top-level) is deprecated/removed — the CR's `metadata.namespace` is used automatically. The CR must live in the same namespace as the Applications it manages.
- `imageName` takes only a base image reference — wildcard tags (e.g. `image:v*`) are **not** valid here. Tag filtering belongs in `commonUpdateSettings.allowTags` as a regex.

**Apply:**
```bash
kubectl apply -f image-updater-cr.yaml
kubectl get imageupdaters -n argocd
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-image-updater --tail=50 -f
```

---

## 7. Fixing "no tags found for image ... in registry"

**Problem:** Docker Hub anonymous pulls are rate-limited / private repos require auth, so the updater can't list tags without credentials.

**Generate a Docker Hub access token:**
- https://hub.docker.com/settings/security → New Access Token (Read-only scope is sufficient)

**Create a Kubernetes secret (securely):**
```bash
read -s -p "Enter Docker Hub token: " DH_TOKEN
echo
kubectl create secret generic dockerhub-creds \
  -n argocd \
  --from-literal=username=nasirbloch323 \
  --from-literal=password="$DH_TOKEN"
```

**Configure the registry in `argocd-image-updater-config`:**
```bash
kubectl edit configmap argocd-image-updater-config -n argocd
```
Add:
```yaml
data:
  registries.conf: |
    registries:
      - name: Docker Hub
        api_url: https://registry-1.docker.io
        prefix: docker.io
        credentials: secret:argocd/dockerhub-creds#username:password
        defaultns: library
```

**Restart the controller and verify:**
```bash
kubectl rollout restart deployment argocd-image-updater-controller -n argocd
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-image-updater --tail=50 -f
```

---

## Security reminders (apply going forward)

- Never paste tokens, passwords, or API keys directly into chat, scripts, or shell commands that get logged.
- Use `read -s -p "..." VAR` for interactive secret entry, or Kubernetes Secrets applied from local files.
- Any credential that has been exposed (chat, screenshot, shared terminal, git commit) should be **revoked and regenerated immediately**, even if it still appears to work.
- Prefer scoped tokens (e.g. Docker Hub read-only, GitHub fine-grained tokens limited to the specific repo) over broad/classic tokens where possible.
