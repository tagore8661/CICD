# ArgoCD

## Table of Contents
1. [Introduction](#introduction)
2. [Traditional CD vs ArgoCD](#traditional-cd-vs-argocd)
3. [How ArgoCD Works](#how-argocd-works)
4. [Benefits of GitOps with ArgoCD](#benefits-of-gitops-with-argocd)
5. [ArgoCD Architecture](#argocd-architecture)
6. [Multi-Cluster Management](#multi-cluster-management)
7. [Hands-On Demo](#hands-on-demo)
8. [Key Configuration Options](#key-configuration-options)

---

## Introduction

**ArgoCD** is a continuous delivery (CD) tool specifically built for Kubernetes that implements GitOps principles.

### What is ArgoCD?
- A declarative, GitOps continuous delivery tool for Kubernetes
- Purpose-built for Kubernetes with GitOps principles
- Runs as an agent inside the Kubernetes cluster

---

## Traditional CD vs ArgoCD

### Traditional CI/CD Flow (Jenkins/GitLab CI)

**Flow:**
1. Developer commits code changes
2. CI pipeline triggers automatically
3. Tests run, Docker image is built
4. Image is pushed to Docker repository
5. Deployment YAML is updated with new image tag
6. **kubectl/helm** applies changes to Kubernetes (from Jenkins)

**Challenges:**
1. **Tool Setup:** Need to install and configure tools (kubectl, helm) on build automation tools
2. **Credential Management:** Must configure Kubernetes cluster credentials in Jenkins/GitLab
   - For AWS EKS: Need both AWS and Kubernetes credentials
   - For 50 projects: Need 50 sets of credentials
   - For 50 clusters: Need 50 cluster configurations
3. **No Visibility:** Jenkins has no insight into deployment status after kubectl apply
   - Can't see if application is healthy or failing
   - Requires additional test steps

### ArgoCD Approach (Pull Model)

**Flow:**
1. ArgoCD is deployed **inside** the Kubernetes cluster
2. ArgoCD is configured to watch a Git repository
3. Developer commits code → CI pipeline builds image
4. CI pipeline updates deployment YAML in **config repository**
5. ArgoCD detects changes and **pulls** them automatically
6. ArgoCD applies changes to the cluster

**Key Difference:** Instead of **pushing** changes from outside (Jenkins → Cluster), ArgoCD **pulls** changes from inside (Cluster ← Git)

---

## How ArgoCD Works

### Repository Structure - Best Practice

**Separate Repositories:**
- **Application Source Code Repository:** Contains application code
- **Application Configuration Repository:** Contains Kubernetes manifests
  - deployment.yaml
  - service.yaml
  - configmap.yaml
  - ingress.yaml
  - secrets, etc.

**Why Separate?**
- Config changes independently from source code
- Updating service.yaml shouldn't trigger full CI pipeline
- Simplifies build pipeline logic

### GitOps Workflow

```
Git Repository (Desired State) ← ArgoCD → Kubernetes Cluster (Actual State)
```

**ArgoCD's Role:**
- Monitors Git repository for changes
- Monitors Kubernetes cluster for changes
- Compares desired state (Git) with actual state (Cluster)
- Syncs cluster to match Git repository (single source of truth)

### Supported Manifest Formats

ArgoCD supports:
- Plain Kubernetes YAML files
- Helm charts
- Kustomize files
- Other template files (all generate to YAML)

---

## Benefits of GitOps with ArgoCD

### 1. Configuration as Code
- All Kubernetes config defined in Git repository
- Single interface for all team members
- No more untracked kubectl apply commands

### 2. Automatic Sync & Self-Healing
**Scenario:** Someone manually updates the cluster
- ArgoCD detects state divergence
- Automatically reverts manual changes
- Git repository remains single source of truth

**Alternative:** Configure ArgoCD to send alerts instead of auto-reverting

### 3. Full Change History & Audit Trail
- Every change documented in Git
- Version controlled with commit history
- Who changed what, when, and why
- Easy collaboration through pull requests

### 4. Easy Rollback
- Rollback = revert to previous Git commit
- Works across thousands of clusters simultaneously
- No manual cleanup (kubectl delete, helm uninstall)
- Simply declare previous working state

### 5. Cluster Disaster Recovery
**Scenario:** EKS cluster in region 1A crashes
1. Create new cluster
2. Point it to Git repository
3. ArgoCD recreates exact same state
4. Zero manual intervention

### 6. Access Control Management
**Git-based permissions:**
- All team members can propose changes (pull requests)
- Only senior engineers can approve and merge
- No need to create cluster roles/users for each team member
- Indirect cluster access management through Git

### 7. No External Cluster Access Needed
- Jenkins/CI tools don't need cluster credentials
- ArgoCD runs inside cluster
- Only ArgoCD applies changes
- Improved security posture

### 8. Real-Time Visibility
**ArgoCD as Kubernetes Extension:**
- Extends Kubernetes API
- Uses Kubernetes controllers
- Uses etcd for data storage
- Real-time monitoring of application state
- See pod creation, health status, failures immediately

---

## ArgoCD Architecture

### Core Components

**Application CRD (Custom Resource Definition):**
- Main component of ArgoCD
- Defines which Git repo syncs with which Kubernetes cluster
- Can target cluster where ArgoCD runs or external clusters
- Multiple applications can be grouped into **AppProject**

**Configuration Structure:**
```
Git Repository ←→ ArgoCD Application ←→ Kubernetes Cluster
(Source)           (Sync Agent)         (Destination)
```

### ArgoCD vs Other Tools

**Does ArgoCD replace Jenkins/GitLab CI?**
- **NO** - Still need CI pipeline for testing and building
- ArgoCD replaces the **CD pipeline for Kubernetes specifically**
- For other platforms, still need different tools

**Alternatives to ArgoCD:**
- Flux CD (popular GitOps tool)
- Other GitOps CD tools emerging

---

## Multi-Cluster Management

### Scenario 1: Multiple Cluster Replicas (Same Environment)

**Setup:**
- 3 dev clusters in 3 different regions
- 1 ArgoCD instance in one cluster
- ArgoCD configured to deploy to all 3 clusters simultaneously

**Benefits:**
- Single ArgoCD instance manages fleet of clusters
- Works for 3 clusters or 1000 clusters
- Kubernetes admins manage one ArgoCD instance

### Scenario 2: Multiple Environments (Dev, Staging, Prod)

**Setup:**
- Each environment has own ArgoCD instance
- Single Git repository for all environments
- Need to promote changes progressively: Dev → Staging → Prod

**Implementation Options:**

#### Option 1: Multiple Branches
- Dev branch, Staging branch, Production branch
- Not the best practice

#### Option 2: Kustomize Overlays (Recommended)
- Base YAML files reused across environments
- Overlays for environment-specific changes
- Dev CI updates dev overlay
- Staging CI updates staging overlay
- Production CI updates production overlay

---

## Hands-On Demo

### Prerequisites
- Kubernetes cluster (Minikube, EKS, etc.)
- Git repository with Kubernetes manifests
- Docker Hub with application images

### Repository Structure:
   ```
   config-repo/
   └── dev/
       ├── deployment.yaml
       └── service.yaml
   ```
**File: deployment.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
spec:
  selector:
    matchLabels:
      app: myapp
  replicas: 2
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myorg/myapp:1.0
        ports:
        - containerPort: 8080
```

**File: service.yaml**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  ports:
  - port: 8080
    protocol: TCP
    targetPort: 8080
```

### Step 1: Install ArgoCD

```bash
# Create namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Check pods
kubectl get pods -n argocd

# Wait for all pods to be running
```

### Step 2: Access ArgoCD UI

```bash
# Port forward the ArgoCD server
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get initial admin password
kubectl get secret argocd-initial-admin-secret -n argocd -o yaml

# Decode the password (base64 encoded)
echo "<password-value>" | base64 -d
```

**Login Credentials:**
- Username: `admin`
- Password: (decoded value from secret)

### Step 3: Create Application Configuration

**File: application.yaml**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-argo-application
  namespace: argocd
spec:
  project: default

  # Source: Git repository
  source:
    repoURL: https://github.com/your-org/config-repo.git
    targetRevision: HEAD
    path: dev

  # Destination: Kubernetes cluster
  destination:
    server: https://kubernetes.default.svc
    namespace: myapp

  # Sync Policy
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
    automated:
      selfHeal: true
      prune: true
```

**Configuration Breakdown:**

| Field | Description |
|-------|-------------|
| `apiVersion` | Always check docs for current version |
| `kind` | Application (ArgoCD CRD) |
| `metadata.name` | Name of ArgoCD application |
| `metadata.namespace` | argocd (where ArgoCD runs) |
| `spec.project` | default (or custom AppProject) |
| `spec.source.repoURL` | Git repository URL |
| `spec.source.targetRevision` | HEAD (latest commit) |
| `spec.source.path` | Specific path in repo (e.g., dev) |
| `spec.destination.server` | Kubernetes API server address |
| `spec.destination.namespace` | Target namespace for resources |
| `syncOptions.CreateNamespace` | Auto-create namespace if missing |
| `automated.selfHeal` | Revert manual cluster changes |
| `automated.prune` | Delete resources when removed from Git |

### Step 4: Apply Application Configuration

```bash
# Add to Git repository
git add application.yaml
git commit -m "Add ArgoCD application config"
git push

# Apply to cluster (one-time kubectl apply)
kubectl apply -f application.yaml
```

### Step 5: Verify in ArgoCD UI

1. Refresh ArgoCD UI
2. See "my-app-argo-application" appear
3. Click on application to see:
   - Service
   - Deployment
   - ReplicaSet
   - Pods
   - Component relationships

### Step 6: Test Automatic Sync

**Update Image Tag in Git:**

```yaml
# deployment.yaml
spec:
  containers:
  - name: myapp
    image: myorg/myapp:1.2  # Changed from 1.0
```

**Result:**
- ArgoCD detects change within 3 minutes
- Application shows "OutOfSync" briefly
- New ReplicaSet created
- New pods started with v1.2
- Old ReplicaSet scaled down

### Step 7: Test Pruning (Resource Deletion)

**Rename Deployment:**

```yaml
# deployment.yaml
metadata:
  name: myapp  # Changed from myapp-deployment
```

**Result:**
- ArgoCD removes old deployment (myapp-deployment)
- Creates new deployment (myapp)
- Creates new ReplicaSet
- Starts new pods

### Step 8: Test Self-Heal

**Manual Cluster Edit:**

```bash
kubectl edit deployment myapp -n myapp
# Change replicas from 2 to 4
```

**Result:**
- 4 pods created briefly
- ArgoCD detects state divergence
- Reverts back to 2 replicas (Git state)
- Manual change undone automatically

### Step 9: Manual Sync (Optional)

```bash
# In ArgoCD UI:
1. Click "Refresh" - Compare Git vs Cluster
2. Click "Sync" - Apply changes immediately
```

**Use Case:** Don't want to wait for 3-minute interval during testing

---

## Key Configuration Options

### Sync Policy Options

**Automated Sync:**
```yaml
syncPolicy:
  automated: {}
```
- ArgoCD checks Git every 3 minutes
- Auto-applies changes

**Alternative: Webhook Integration**
- Configure webhook between Git and ArgoCD
- Immediate sync on Git push (no 3-minute delay)

**Self-Heal:**
```yaml
syncPolicy:
  automated:
    selfHeal: true
```
- Reverts manual cluster changes
- Maintains Git as single source of truth

**Prune:**
```yaml
syncPolicy:
  automated:
    prune: true
```
- Deletes resources removed from Git
- Handles renamed resources

**Create Namespace:**
```yaml
syncPolicy:
  syncOptions:
    - CreateNamespace=true
```
- Auto-creates target namespace if missing

### Why Are These Disabled by Default?

**Protection Mechanisms:**
- Prevents accidental deletions
- Allows gradual team transition to GitOps
- Teams may need time to adapt workflow

**Enable explicitly** for full automation.

---

## Quick Reference Commands

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get admin password
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d

# Apply application config
kubectl apply -f application.yaml

# Check application status
kubectl get applications -n argocd

# View pods in target namespace
kubectl get pods -n myapp

# Manual edit (will be reverted by self-heal)
kubectl edit deployment myapp -n myapp
```
