# End-to-End Flask App Deployment on AWS EKS Using Jenkins, Helm & Argo CD

**CI/CD + GitOps Workflow**

## 🔗 Project Repository

**GitHub:** [https://github.com/nasirbloch323/Flask-AWS-ESK-FULL-PROJECT](https://github.com/nasirbloch323/Flask-AWS-ESK-FULL-PROJECT)

```bash
git clone https://github.com/nasirbloch323/Flask-AWS-ESK-FULL-PROJECT.git
cd Flask-AWS-ESK-FULL-PROJECT
```

> Is repo mein Flask app source code, Dockerfile, Helm chart, Argo CD manifests, aur Jenkinsfile hoga. Neeche di gayi commands isi repo path se chalani hain.

---

## 📘 Objective

This project demonstrates how to build, containerize, and deploy a Flask web application on AWS EKS using a full DevOps automation pipeline:

- **Jenkins** → Builds, tests, and pushes Docker images to Docker Hub
- **Helm** → Packages Kubernetes manifests for reusable deployments
- **Argo CD** → Automatically deploys updates to EKS using GitOps
- **Argo CD Image Updater** → Automatically updates image tags and syncs changes via GitOps

By the end, you'll have a complete automated pipeline from code commit to production deployment.

---

## 🏢 Industry Use Case (DevOps Engineer Role)

In a production environment, DevOps engineers build CI/CD pipelines where:

1. Developers push code to GitHub → Jenkins builds & pushes a new Docker image
2. Argo CD Image Updater updates Helm chart values (new image tag) in GitHub
3. Argo CD automatically syncs that change to AWS EKS

This ensures a fully automated, consistent, and version-controlled delivery process used by global tech companies.

**Example:** Miseacademy launches new updates to its Flask-based backend. Jenkins automatically builds the new Docker image and updates Helm values in GitHub. Argo CD detects the change and updates the live app in EKS — all without manual steps.

---

## 🧩 Problem Statement

Traditional deployment workflows often involve manual steps, inconsistent configurations, and high operational overhead:

- Delays in deployment due to manual testing and image publishing
- Inconsistent environments across dev, staging, and production
- Lack of visibility and traceability of deployments
- Difficulty maintaining version control for infrastructure changes
- Slow rollback processes in case of deployment failures

---

## 💡 Proposed Solution

A fully automated CI/CD + GitOps workflow using:

- **Jenkins** for Continuous Integration (CI)
- **Docker & Docker Hub** for image containerization and storage
- **Helm** for packaging Kubernetes manifests into reusable charts
- **Argo CD** for Continuous Deployment (CD) and GitOps-based synchronization

### How It Works

1. **Code Commit** — Developers push code changes to the GitHub repo (Flask App)
2. **Continuous Integration (Jenkins)** — Jenkins triggers a build, builds the Docker image, pushes it to Docker Hub, and the Image Updater updates `values.yaml` in GitHub with the new tag
3. **GitOps Deployment (Argo CD)** — Argo CD watches the GitHub repo for Helm value changes and auto-syncs the latest version to EKS
4. **Helm** — Provides structured, reusable, parameterized Kubernetes deployments

### Outcome

- ✅ Zero manual deployment steps
- ✅ Version-controlled, auditable infrastructure and application updates
- ✅ Faster release cycles and reduced human error
- ✅ Seamless CI (Jenkins) + CD (Argo CD) integration
- ✅ Scalable, production-ready deployment on AWS EKS

---

## 📚 Core Concepts

### EKS (Elastic Kubernetes Service)

EKS is Amazon's managed Kubernetes service. It handles the control plane, scaling, and high availability, letting you focus on your applications instead of Kubernetes infrastructure.

**Importance:**
- **Managed Service** — AWS handles upgrades, patching, availability
- **Integration** — Works smoothly with EC2, IAM, VPC, CloudWatch
- **Scalability & Security** — Auto-scales nodes, integrates with IAM
- **Production-grade** — Ideal for enterprise/large-scale workloads

### EKS vs KIND

| Feature | EKS | KIND (Kubernetes IN Docker) |
|---|---|---|
| Purpose | Run Kubernetes on AWS (cloud) | Run Kubernetes locally (in Docker) |
| Type | Managed Cloud Service | Local Testing Tool |
| Setup Time | Medium (needs AWS setup) | Very Fast (one command) |
| Use Case | Production / staging | Local development & testing |
| Scalability | High (auto-scaling on AWS) | Limited (local resources) |
| Cost | Paid (AWS resources) | Free (runs on your machine) |

✅ Use **KIND** for local testing/learning, **EKS** for production.

### 1️⃣ EKS Managed Node Groups (Traditional Managed Mode)

EC2 worker nodes managed by AWS. You configure node group sizes, instance types, and scaling policies; AWS handles patching, scaling, and version updates.

**Pros:** Simplifies node management, AWS handles upgrades/patches, works out-of-the-box.
**Cons:** Limited flexibility (custom AMIs harder), scaling requires manual setup, some operational overhead.
**Use case:** Standard workloads needing some control over instance types/scaling.

### 2️⃣ EKS Auto Mode (Fully Automated Node Management)

AWS fully automates node provisioning, scaling, patching, and lifecycle. Uses NodeClasses/NodePools for customization. Nodes rotate automatically (~21 days).

**Pros:** Fully hands-off, cost-optimized (Spot + right-sizing), enforced security (Bottlerocket, encrypted volumes, SELinux), no manual autoscaling needed.
**Cons:** Less granular control, newer feature with fewer integrations.
**Use case:** Dynamic workloads needing zero operational overhead.

### 🔑 Key Differences

| Feature | Managed Node Groups | EKS Auto Mode |
|---|---|---|
| Node provisioning | AWS-managed, predefined | Fully automated based on workloads |
| Scaling | Manual or Cluster Autoscaler | Fully automatic, demand-driven |
| Patching & upgrades | AWS-managed | Fully automated, nodes replaced periodically |
| Customization | Limited (custom AMIs possible) | NodeClasses/NodePools |
| Security | Standard AWS defaults | Enforced best practices |
| Operational overhead | Medium | Very low |
| Cost optimization | Manual | Automatic |
| Best for | Standard workloads | Dynamic, minimal-ops workloads |

💡 **Rule of Thumb:** Managed Node Groups for teams wanting some control; Auto Mode for teams wanting fully managed, self-scaling clusters.

### Pull-Based Mechanism

A pull-based system actively requests updates from another system, rather than having updates pushed to it.

- **Pull** = "I go and get the data myself"
- **Push** = "Data is sent to me automatically"

**GitOps / Kubernetes:** GitOps uses a pull-based approach — Argo CD watches the Git repo, and the Kubernetes cluster pulls updates from Git rather than a CI/CD server pushing them.

```
Kubernetes cluster --> Pull --> Git repository
```

✅ Advantages: cluster stays in sync with Git (source of truth); safer and easier recovery.

**Configuration Management:** Tools like Ansible Pull mode let each node pull its config from a central repo (opposite of push mode).

### Argo CD Image Updater

Automatically updates container image versions in your Git repo so Argo CD can deploy the latest version.

**How it works:**
1. Monitors container registries for new image versions
2. Updates the Kubernetes YAML manifests in Git
3. Argo CD detects the change and deploys the new image automatically

**Benefits:** No manual YAML edits, fully GitOps-friendly, supports versioning policies (latest, semver).

---

## ⚙️ Step-by-Step Implementation

### Step 1: Install AWS CLI

```bash
# Update packages
sudo apt update

# Install dependencies
sudo apt install unzip curl -y

# Download the AWS CLI v2 bundle
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

# Unzip the installer
unzip awscliv2.zip

# Run the installer
sudo ./aws/install

# Verify installation
aws --version
```

### Step 2: Get AWS Credentials

You'll need an **Access Key ID** and **Secret Access Key**.

1. Go to AWS Console
2. Open **IAM > Users** > click your username
3. Go to **Security credentials**
4. Click **Create access key**
5. Copy the Access Key ID and Secret Access Key

### Step 3: Run AWS Configure

```bash
aws configure
```

You'll be prompted for:

```
AWS Access Key ID [None]: AKIAxxxxxxxxxxxxxxxx
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYzEXAMPLEKEY
Default region name [None]: us-east-1
Default output format [None]: json
```

### Step 4: Install Docker

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

### Step 5: Install kubectl and eksctl

**kubectl:**
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
kubectl version --client
```

**eksctl:**
```bash
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz"
tar -xzf eksctl_$(uname -s)_amd64.tar.gz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

> **Note:** `eksctl` will create the IAM roles, VPC subnets, and nodegroup for you. Refer to the official eksctl docs for custom networking configs.

### Step 6: Create the EKS Cluster

```bash
eksctl create cluster \
  --name my-eks-cluster \
  --region us-east-1 \
  --version 1.34 \
  --nodegroup-name worker-nodes \
  --node-type t2.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 2 \
  --managed
```

#### ✅ With `--managed` (recommended)

Creates a **Managed Node Group** — AWS manages node lifecycle, AMI updates, Cluster Autoscaler integration, and simplified scaling/security. Appears under **EKS → Node Groups** in the console.

#### ❌ Without `--managed`

Creates a **Self-Managed Node Group** — nodes run via a Launch Configuration/ASG, and you must manually update AMIs, replace failed nodes, and handle upgrades. Not recommended for new clusters.

| Feature | Managed Node Group (`--managed`) | Self-Managed (no flag) |
|---|---|---|
| Created by | EKS service | Auto Scaling Group manually |
| Updates & upgrades | Automated (via EKS) | Manual |
| Auto-replacement of unhealthy nodes | ✅ Yes | ❌ No |
| Supports Bottlerocket, Graviton, etc. | ✅ Yes | Partial |
| Best practice | ✅ Recommended | 🟡 Advanced users only |

💡 **Best Practice:** Always use `--managed` unless you need a specific custom AMI or special hardware.

### Step 7: Clone Repo and Install Helm

**Application repo:** https://github.com/nasirbloch323/Flask-AWS-ESK-FULL-PROJECT.git

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version

# Clone the Helm/Argo CD repo (use your own repository)
git clone https://github.com/nasirbloch323/Flask-AWS-EKS-FULL-PROJECT.git

helm create flask-app
helm install flask-app . --namespace dev --create-namespace

# If needed
helm uninstall flask-stack --namespace default
```

> ⚠️ **Fixed mistake:** original notes had `--create-namepsace` (typo) with an en-dash `–` instead of `--`. Correct flag is `--create-namespace`.

### Step 8: Install and Configure Argo CD

**a. Create namespace:**
```bash
kubectl create namespace argocd
```

**b. Install Argo CD:**
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Download CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64

# Make it executable and move to /usr/local/bin
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd

# Verify
argocd version
```

**c. Expose Argo CD UI:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address 0.0.0.0
```

**d. Get login credentials:**
```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d
```
```
Username: admin
Password: <decoded password>
```

**e. Login via CLI:**
```bash
argocd login localhost:8080 --username admin --password <ARGOCD_ADMIN_PASSWORD> --insecure
```

### Step 9: Install Argo CD Image Updater

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-image-updater/stable/manifests/install.yaml
```

**OR**

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-image-updater/stable/config/install.yaml --namespace=argocd-image-updater-system
```

**OR (via Helm)**

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd-image-updater argo/argocd-image-updater -n argocd
```

**Verify it's running:**
```bash
kubectl get pods -n argocd | grep image
# OR
kubectl -n argocd get pods -l app.kubernetes.io/name=argocd-image-updater
```

Expected output:
```
argocd-image-updater-xxxxx   1/1   Running
```

### Step 10: Create the Argo CD Application

Create `argocd-application.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: flask-todo
  namespace: argocd
  annotations:
    argocd-image-updater.argoproj.io/image-list: "flask-todo=nasirbloch323/flask-todo"
    argocd-image-updater.argoproj.io/flask-todo.update-strategy: "semver"
    argocd-image-updater.argoproj.io/flask-todo.allow-tags: "regexp:^v?\\d+\\.\\d+\\.\\d+$"
    argocd-image-updater.argoproj.io/write-back-method: git
    argocd-image-updater.argoproj.io/git-branch: main
spec:
  project: default
  source:
    repoURL: https://github.com/nasirbloch323/Flask-AWS-ESK-FULL-PROJECT.git
    path: .
    targetRevision: main
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply it:
```bash
kubectl apply -f argocd-application.yaml
```

### Step 11: Configure Argo CD Image Updater for Auto Git Commits

**1. Create a GitHub Personal Access Token**

- Go to https://github.com/settings/tokens
- Generate a token with scopes: `repo`, `read:packages`, `write:packages`
- Copy the token (starts with `ghp_...`)

**2. Create a Kubernetes secret**

```bash
kubectl -n argocd create secret generic github-creds \
  --from-literal=username=<your-github-username> \
  --from-literal=password=<your-github-personal-access-token>
```

> ⚠️ **Fixed mistake:** original notes created a secret named `git-creds` but the ConfigMap below references `secret:github-creds`. Names must match exactly — using `github-creds` consistently here.

**Add the repo to Argo CD with credentials:**

```bash
argocd repo add https://github.com/nasirbloch323/flask-todo-argo.git \
  --username <your-username> --password <your-personal-access-token>
```

**3. Update the Argo CD Image Updater ConfigMap**

Create `argocd-image-updater-configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-image-updater-config
  namespace: argocd
data:
  registries.conf: |
    registries:
      - name: Docker Hub
        api_url: https://registry-1.docker.io
        prefix: docker.io
        default: true
        credentials: secret:dockerhub-creds   # optional, for private repos
  git.commit.message.template: |
    [ArgoCD Image Updater] Updated {{.AppName}} image to {{.ImageUpdated}}
  git.write-back.method: git
  git.creds: secret:github-creds
```

Apply it:
```bash
kubectl apply -f argocd-image-updater-configmap.yaml
```

### Step 12: Update the Image Updater Custom Resource

Create `image-updater-cr.yaml`:

```yaml
apiVersion: argocd-image-updater.argoproj.io/v1alpha1
kind: ImageUpdater
metadata:
  name: default
  namespace: argocd
spec:
  # Namespace where your Argo CD Applications exist
  namespace: argocd
  # Which Argo CD apps to watch
  applicationRefs:
    - namePattern: "*"   # Watch all apps in the argocd namespace
  images:
    - alias: flask-todo
      # Track any tag starting with "v" (v1.0.0, v1.0.1, v1.1.0, etc.)
      imageName: misacademy/flask-todo:v*
```

Apply it:
```bash
kubectl apply -f image-updater-cr.yaml
```

### Step 13: Restart Image Updater & Verify

```bash
# Restart
kubectl -n argocd rollout restart deployment argocd-image-updater
# OR
kubectl -n argocd rollout restart deployment argocd-image-updater-controller

# Check pods
kubectl -n argocd get pods | grep image-updater

# Check logs
kubectl -n argocd logs argocd-image-updater-686c496576-7j2lc
kubectl -n argocd logs deployment/argocd-image-updater -f
kubectl logs -n argocd deployment/argocd-image-updater-controller -f

# Check application health
kubectl get applications -n argocd
```

### Step 14: Build & Push the Docker Image

```bash
docker build -t flask-eks-demo .
docker tag flask-eks-demo yourusername/flask-eks-demo:v1
docker push yourusername/flask-eks-demo:v1
```

### Step 15: Jenkins — Complete Setup (Step by Step)

#### 15.1 Launch an EC2 instance for Jenkins

- AMI: Ubuntu 22.04/24.04 LTS
- Instance type: `t2.medium` or larger (Jenkins + Docker builds need at least 2 vCPU / 4GB RAM)
- Security Group inbound rules:
  - `22` (SSH) — your IP
  - `8080` (Jenkins UI) — your IP or `0.0.0.0/0` for testing
  - `50000` (Jenkins agent port) — only if using remote agents

#### 15.2 SSH into the instance

```bash
ssh -i my-key.pem ubuntu@<EC2_PUBLIC_IP>
```

#### 15.3 Install Java (Jenkins requirement)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install openjdk-17-jdk -y
java -version
```

#### 15.4 Install Jenkins

```bash
# Add Jenkins repo key and source
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install Jenkins
sudo apt update
sudo apt install jenkins -y
```

#### 15.5 Start and enable Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

#### 15.6 Install Docker on the Jenkins server (needed to build images)

```bash
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker

# Allow Jenkins user to run docker commands
sudo usermod -aG docker jenkins
sudo usermod -aG docker ubuntu

# Restart Jenkins so the group change takes effect
sudo systemctl restart jenkins
```

> ⚠️ **Common mistake:** forgetting to add the `jenkins` user to the `docker` group causes `permission denied while trying to connect to the Docker daemon socket` errors during the build stage.

#### 15.7 Open Jenkins in the browser

```
http://<EC2_PUBLIC_IP>:8080
```

#### 15.8 Get the initial admin password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Paste it into the Jenkins setup screen → click **Install suggested plugins** → create your first admin user.

#### 15.9 Install additional required plugins

Go to **Manage Jenkins → Plugins → Available plugins**, install:

- **Docker Pipeline**
- **Git**
- **Pipeline**
- **Credentials Binding**

#### 15.10 Add Docker Hub credentials in Jenkins

1. **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**
2. Kind: **Username with password**
3. Username: your Docker Hub username
4. Password: your Docker Hub password (or access token)
5. ID: `dockerhub-cred` (must match the `credentialsId` used in the Jenkinsfile)

#### 15.11 Add GitHub credentials in Jenkins (if repo is private)

1. **Manage Jenkins → Credentials → Add Credentials**
2. Kind: **Username with password** (use a GitHub Personal Access Token as the password)
3. ID: `github-cred`

#### 15.12 Create the Pipeline job

1. **New Item → Pipeline** → name it (e.g., `flask-eks-pipeline`)
2. Under **Pipeline**, choose **Pipeline script from SCM**
3. SCM: **Git**
4. Repository URL: your GitHub repo URL
5. Branch: `main` (or `*/main`)
6. Script Path: `Jenkinsfile`
7. Save

#### 15.13 Create the `Jenkinsfile` — Full CI Pipeline

Ye pipeline pura **Continuous Integration (CI)** flow cover karta hai: code checkout → dependencies install → lint → unit tests → Docker build → image scan → push to Docker Hub. CD (deployment) part Argo CD Image Updater handle karta hai (Step 9-13).

```groovy
pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-cred')
        DOCKER_IMAGE          = "yourusername/flask-todo"
        IMAGE_TAG             = "v1.0.${BUILD_NUMBER}"   // semver format required by Argo CD Image Updater
        REPO_URL              = "https://github.com/nasirbloch323/Flask-AWS-ESK-FULL-PROJECT.git"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo "🔽 Cloning repository..."
                git branch: 'main', url: "${REPO_URL}"
            }
        }

        stage('2. Install Dependencies') {
            steps {
                echo "📦 Installing Python dependencies..."
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('3. Lint Code') {
            steps {
                echo "🔍 Running flake8 lint checks..."
                sh '''
                    . venv/bin/activate
                    pip install flake8
                    flake8 . --max-line-length=120 --exit-zero
                '''
            }
        }

        stage('4. Run Unit Tests') {
            steps {
                echo "🧪 Running unit tests..."
                sh '''
                    . venv/bin/activate
                    pip install pytest
                    pytest --junitxml=test-results.xml || true
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'test-results.xml'
                }
            }
        }

        stage('5. Build Docker Image') {
            steps {
                echo "🐳 Building Docker image: ${DOCKER_IMAGE}:${IMAGE_TAG}"
                sh 'docker build -t $DOCKER_IMAGE:$IMAGE_TAG .'
            }
        }

        stage('6. Scan Docker Image (optional)') {
            steps {
                echo "🛡️ Scanning image for vulnerabilities..."
                sh '''
                    which trivy || echo "Trivy not installed, skipping scan"
                    trivy image --exit-code 0 --severity HIGH,CRITICAL $DOCKER_IMAGE:$IMAGE_TAG || true
                '''
            }
        }

        stage('7. Push Image to Docker Hub') {
            steps {
                echo "⬆️ Pushing image to Docker Hub..."
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh 'docker push $DOCKER_IMAGE:$IMAGE_TAG'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh 'docker image prune -f || true'
            cleanWs()
        }
        success {
            echo "✅ CI pipeline successful: ${DOCKER_IMAGE}:${IMAGE_TAG}"
            echo "➡️  Argo CD Image Updater will now detect this tag and trigger deployment to EKS."
        }
        failure {
            echo "❌ Build failed. Check console output for details."
        }
    }
}
```

**CI stages ka breakdown:**

| Stage | Kya karta hai |
|---|---|
| Checkout Code | GitHub repo se latest code pull karta hai |
| Install Dependencies | `requirements.txt` se Python packages install karta hai |
| Lint Code | Code style/quality check (`flake8`) — errors par build fail nahi hota, sirf warn karta hai |
| Run Unit Tests | `pytest` se tests chalata hai aur results Jenkins UI mein show karta hai |
| Build Docker Image | Semver-tagged Docker image banata hai |
| Scan Docker Image | Trivy se image mein known vulnerabilities check karta hai (optional, install karna hoga) |
| Push Image to Docker Hub | Final image ko registry mein push karta hai — yahan se Argo CD Image Updater le leta hai |

> ⚠️ **Fixed mistake (important):** the original Jenkinsfile pushed images tagged with plain `${BUILD_NUMBER}` (e.g. `47`), but the Argo CD Image Updater annotation in Step 10 uses a **semver strategy** with regex `^v?\d+\.\d+\.\d+$` (e.g. `v1.0.0`). A plain build number will **never match** that pattern, so Image Updater will never detect a new version. The fix above tags images as `v1.0.<BUILD_NUMBER>` so the format is always valid semver.
>
> Also make sure the **Docker image repo name** in the Jenkinsfile (`DOCKER_IMAGE`) matches **exactly** the image name used in the Argo CD Application annotation (Step 10: `argocd-image-updater.argoproj.io/image-list`), otherwise Image Updater will watch the wrong image and nothing will sync.

#### 15.14 Run the pipeline

Click **Build Now** in Jenkins. Watch **Console Output** for errors.

✅ This pipeline:
1. Checks out code from GitHub
2. Builds a Docker image with a semver-compatible tag
3. Pushes it to Docker Hub
4. Argo CD Image Updater detects the new tag → updates `values.yaml` in Git → Argo CD auto-syncs → deploys to EKS

#### 15.15 (Optional) Trigger builds automatically on every Git push

1. In GitHub repo → **Settings → Webhooks → Add webhook**
2. Payload URL: `http://<EC2_PUBLIC_IP>:8080/github-webhook/`
3. Content type: `application/json`
4. Events: **Just the push event**
5. In Jenkins job config → **Build Triggers** → check **GitHub hook trigger for GITScm polling**

### Step 17: Delete the EKS Cluster (Cleanup)

```bash
eksctl delete cluster --name my-eks-cluster --region us-east-1
```

Replace `my-eks-cluster` and `us-east-1` with your cluster name and region.

This command will:
1. Delete the EKS control plane
2. Delete all managed node groups
3. Clean up CloudFormation stacks created by eksctl (VPC, subnets, security groups if created by eksctl)

⚠️ **Warning:** All workloads, config maps, and persistent volumes will be lost.

---

## 🔁 CI/CD + GitOps Flow (Summary)

**End-to-End Workflow:**

1. Developer pushes code → GitHub
2. Jenkins triggers a build:
   - Builds the Docker image
   - Pushes the image to Docker Hub
3. Argo CD detects the Helm update → syncs → deploys the new version to EKS

This results in zero manual deployment and instant production updates.

---

## 🧩 Real-World Outcome

- ✅ **CI/CD Integration:** Jenkins automates the build & versioning process
- ✅ **GitOps Deployment:** Argo CD ensures EKS always matches the GitHub state
- ✅ **Scalability:** EKS provides dynamic scaling for traffic
- ✅ **Maintainability:** Helm simplifies updates, rollbacks, and multi-environment setups

---

## 🏁 Conclusion

This complete project demonstrates how a DevOps Engineer automates the full lifecycle of application delivery using **Jenkins (CI)**, **Helm (packaging)**, and **Argo CD (CD)** on **AWS EKS**.

You've learned how to:
- Containerize and build applications with Docker
- Use Jenkins pipelines for automation
- Deploy Kubernetes workloads using Helm
- Configure Argo CD Image Updater to update Helm chart values (new image tag) in GitHub
- Continuously sync deployments with Argo CD

This represents the modern DevOps stack used in production environments, delivering high scalability, reliability, and speed.
