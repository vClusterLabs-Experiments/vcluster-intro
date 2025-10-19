# vCluster Introduction Workshop - Local Fallback Guide

> **About this guide**: This README provides a fallback option for running the vCluster introduction workshop locally or in your own Kubernetes environment. It is designed for situations where [Killer Coda](https://killercoda.com/decoder/course/vcluster/vcluster_introduction) is unavailable or when you prefer to run the demo in your own environment.

## Getting Started

### Clone the Repository

First, clone this repository to your local machine:

```bash
git clone https://github.com/Piotr1215/vcluster-intro.git
cd vcluster-intro
```

### What's in This Repository?

This repository contains all the materials you need to run the vCluster introduction workshop locally:

- **README.md** (this file) - Complete step-by-step workshop guide with all commands
- **demo.ipynb** - Interactive Jupyter notebook for VS Code users
- **deployment.yaml** - Sample Kubernetes deployment used in the workshop

### Choose Your Learning Path

You have two options for running this workshop:

**Option 1: Follow the README** (You're here!)
- Copy and paste commands from this README into your terminal
- Best for those who prefer traditional documentation

**Option 2: Use the Interactive Notebook** (Recommended for VS Code users)
- Open `demo.ipynb` in VS Code with the Jupyter extension
- Click "Run" on each cell to execute commands sequentially
- Best for interactive, guided learning

## Prerequisites

This workshop has minimal requirements and can be run on any local Kubernetes cluster:

- **Local Kubernetes cluster**: kind, minikube, k3d, Docker Desktop, or any other Kubernetes distribution
- **kubectl**: Kubernetes command-line tool ([installation guide](https://kubernetes.io/docs/tasks/tools/))
- **Docker**: Required for most local Kubernetes solutions
- **Operating System**: Works on macOS, Linux, or Windows (with WSL2)
- **System Resources**: At least 4GB RAM and 2 CPU cores available
- **curl/wget**: For downloading tools

The scenario is designed for beginners and takes approximately 15 minutes to complete.

## Introduction

Before we start exploring **vcluster**, let's understand what it is and what benefits it provides.

> **Definition**: Virtual clusters are fully functional Kubernetes clusters nested inside a physical host cluster providing better isolation and flexibility to support multi-tenancy. Multiple teams can operate independently within the same physical infrastructure while minimizing conflicts, maximizing autonomy, and reducing costs.

**Source**: https://www.vcluster.com/docs

### What are the main benefits of using vcluster?

- **Full Kubernetes API**: Certified Kubernetes distribution
- **Flexible isolation**: Separate control plane per team
- **Resource efficiency**: Shared infrastructure, isolated workloads
- **Sub-minute provisioning**: Instant test/dev/CI environments

### vCluster Architecture

The architecture of vcluster is very interesting. The central piece is the **syncer** component that is responsible for syncing resources between the virtual and host clusters.

> **vCluster** = Containerized Kubernetes inside a Pod!

## Environment Setup

The Killer Coda scenario automatically sets up several tools. When running locally, you'll need to set these up manually.

### 1. Wait for Kubernetes Cluster to be Ready

First, ensure your Kubernetes cluster is running and all nodes are ready:

```bash
kubectl wait node --all --for condition=ready --timeout=800s
```

### 2. Install Metrics Server

The metrics server provides resource usage metrics for pods and nodes:

```bash
# Install metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch for local development (allows insecure TLS)
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/args/-",
    "value": "--kubelet-insecure-tls"
  }
]'

# Wait for metrics-server to be ready
kubectl wait deployment metrics-server -n kube-system --for=condition=Available --timeout=300s
```

### 3. Install Additional Tools (Optional)

These tools are optional but enhance the workshop experience:

#### Install SQLite3

SQLite is used to explore the vCluster database:

```bash
# Ubuntu/Debian
sudo apt-get update && sudo apt-get install -y sqlite3

# macOS
brew install sqlite3

# Windows (WSL)
sudo apt-get update && sudo apt-get install -y sqlite3
```

#### Install K9s (Optional)

K9s provides a terminal-based UI for Kubernetes:

```bash
# Download and install K9s
wget https://github.com/derailed/k9s/releases/download/v0.32.5/k9s_Linux_amd64.tar.gz
tar -xzvf k9s_Linux_amd64.tar.gz
chmod +x k9s
sudo cp ./k9s /usr/local/bin/
rm -f k9s_Linux_amd64.tar.gz k9s

# Verify installation
k9s version
```

## Workshop Steps

## Step 1: Installation ⚙️

There are 3 ways to install vcluster:

- Using the CLI
- Via Helm chart
- With kubectl applying the manifest directly

We will use the CLI as it provides handy features we'll use throughout the workshop.

### Download vCluster CLI

```bash
curl -L -o vcluster "https://github.com/loft-sh/vcluster/releases/latest/download/vcluster-linux-amd64" \
    && sudo install -c -m 0755 vcluster /usr/local/bin \
    && rm -f vcluster
```

**For macOS**:

```bash
curl -L -o vcluster "https://github.com/loft-sh/vcluster/releases/latest/download/vcluster-darwin-amd64" \
    && sudo install -c -m 0755 vcluster /usr/local/bin \
    && rm -f vcluster
```

### Post Installation

Verify the installation:

```bash
vcluster version
```

Check all available commands:

```bash
vcluster --help
```

Generate autocompletion scripts (optional):

```bash
# For bash
vcluster completion bash | sudo tee /etc/bash_completion.d/vcluster
source ~/.bashrc

# For zsh
vcluster completion zsh > "${fpath[1]}/_vcluster"
```

## Step 2: Namespaces Based Isolation 👤

Let's imagine a scenario where we have multiple teams working on the same Kubernetes cluster. Each team should be able to operate independently without affecting other teams. One obvious way to achieve this is to use namespaces.

### Set up a namespace for team-a

```bash
kubectl create namespace team-a
```

### Create a user for the team-a namespace

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: test-user-a
  namespace: team-a
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: team-a
  name: my-role
rules:
- apiGroups: [""]
  resources: ["pods", "services", "deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-rolebinding
  namespace: team-a
subjects:
- kind: ServiceAccount
  name: test-user-a
  namespace: team-a
roleRef:
  kind: Role
  name: my-role
  apiGroup: rbac.authorization.k8s.io
EOF
```

### Test cluster-scoped operation

Attempt to perform a cluster-scoped operation and observe the failure:

```bash
kubectl auth can-i get nodes --as test-user-a
```

> **⚠️ Key Point**: This would mean that we have to create, manage and maintain a Role and RoleBinding for each user in each namespace. This can be cumbersome and error-prone. This is where vcluster can help.

## Step 3: Creating vCluster 🏗️

Creating a new vcluster is easy using the `vcluster create` command.

### Create your first vCluster

```bash
vcluster create my-vcluster --namespace test-namespace
```

The vCluster CLI will automatically:
- Create the namespace if it doesn't exist
- Deploy the vCluster
- Connect you to the virtual cluster
- Update your kubeconfig

### Verify vCluster Creation

Open a new terminal window/tab and check all vclusters:

```bash
vcluster list
```

In the new terminal (connected to the host cluster), you can see the vCluster is just a StatefulSet running in the namespace:

```bash
kubectl get all -n test-namespace
```

### Explore the Virtual Cluster

Back in your original terminal (connected to the vCluster), check the resources:

```bash
kubectl get all --all-namespaces
```

Notice how the virtual cluster appears as a fresh Kubernetes cluster!

## Step 4: Exploring vCluster 🚀

In this section we will explore various vcluster components and see how resources are created, shared and synchronized.

### Create a deployment in the vCluster

The repository includes a `deployment.yaml` file with a sample nginx deployment. Let's apply it:

Apply the deployment in the virtual cluster:

```bash
kubectl apply -f deployment.yaml
```

Check the resources in the virtual cluster:

```bash
kubectl get all --all-namespaces
```

### Access the Application

Now that the deployment is running, let's access the web page using port-forward:

```bash
kubectl -n team-b port-forward svc/test-service 31234:80 &
```

Open your browser and navigate to: **http://localhost:31234**

You should see the nginx demo application running!

> **Note**: The port-forward runs in the background. To stop it later, run: `pkill -f 'port-forward'`

### Check the Host Cluster

In your second terminal (connected to the host cluster), check what was synchronized:

```bash
kubectl get all -n test-namespace
```

> **Key Observation**: Notice that vcluster didn't create a Deployment object in the host cluster. By default, vcluster only syncs workloads (pods), services, configmaps, and secrets to the host cluster. The Deployment controller runs inside the vcluster.

### Disconnect from vCluster

Return to your first terminal and disconnect:

```bash
vcluster disconnect
```

> Notice how easy it is to connect and disconnect to and from a virtual cluster!

### Observe Naming Convention

Now check the synced resources in the host cluster:

```bash
kubectl get pods -n test-namespace
kubectl get services -n test-namespace
```

Our pod and service are synchronized to the host cluster with vcluster applying a naming convention to avoid name collisions: `<name>-x-<namespace>-x-<vcluster-name>`

## Step 5: Data Storage 📦

Let's explore what's inside a vCluster pod and how it manages data.

### vCluster Architecture: What's Inside?

Examine the containers running in the vCluster pod:

```bash
kubectl get pod -n test-namespace -l app=vcluster -o json | \
  jq -r '.items[0] |
    "INIT CONTAINERS:\n" +
    (.spec.initContainers[] | "  \(.name): \(.image)") +
    "\n\nMAIN CONTAINERS:\n" +
    (.spec.containers[] | "  \(.name): \(.image)")'
```

If you don't have `jq` installed, you can use:

```bash
kubectl describe pod -n test-namespace -l app=vcluster | grep -A 20 "Containers:"
```

### vCluster Components

| **Component** | **Purpose** | **Details** |
|--------------|------------|-------------|
| **Init Container** | Provides Kubernetes binaries | Copies from `ghcr.io/loft-sh/kubernetes` to `/binaries/` |
| **kine** | Lightweight etcd replacement using SQLite | Process in syncer container |
| **kube-apiserver** | Full Kubernetes API server | Process in syncer container |
| **kube-controller-manager** | Manages Kubernetes controllers | Process in syncer container |
| **syncer process** | Bi-directional resource sync with host | Main orchestrator (PID 1) |
| **SQLite Database** | Complete state isolation | `/data/state.db` with WAL |

### Exploring Running Processes

View the control plane components running inside the vCluster pod:

```bash
kubectl exec -n test-namespace my-vcluster-0 -c syncer -- ps aux | grep -E "vcluster|kine|kube-" | grep -v grep
```

This shows the four key processes that make up a complete Kubernetes control plane, all running inside a single container!

### vCluster Data Directory

Examine the data directory structure:

```bash
kubectl exec -n test-namespace my-vcluster-0 -c syncer -- ls -la /data/
```

Key files and directories:
- **state.db**: SQLite database containing all cluster state
- **state.db-wal**: Write-ahead log for database durability
- **state.db-shm**: Shared memory file for concurrent access
- **kine.sock**: Unix socket for etcd-compatible API
- **pki/**: Certificates and keys for secure communication
- **pids/**: Process ID files for running components

### vCluster Resource Footprint

Check resource usage of the vCluster pod:

```bash
kubectl get pod -n test-namespace -l app=vcluster -o custom-columns=NAME:.metadata.name,CPU_REQ:.spec.containers[0].resources.requests.cpu,MEM_REQ:.spec.containers[0].resources.requests.memory,CPU_LIM:.spec.containers[0].resources.limits.cpu,MEM_LIM:.spec.containers[0].resources.limits.memory
```

Get actual resource consumption:

```bash
kubectl top pod -n test-namespace -l app=vcluster
```

### Database Storage Analysis

Now let's explore the actual data storage. First, copy the database file from the vcluster:

```bash
kubectl cp test-namespace/my-vcluster-0:/data/state.db ./state.db -c syncer
```

Check the database size (typically 10-50MB):

```bash
ls -lh state.db
```

### View Database Schema

```bash
sqlite3 state.db ".schema kine"
```

### List All Resource Types

```bash
sqlite3 state.db "SELECT DISTINCT name FROM kine WHERE name LIKE '/registry/%' ORDER BY name;" | awk -F'/' '{print $3}' | sort -u | head -10
```

### vCluster Mappings

vCluster maintains mappings between virtual and host cluster resources:

```bash
sqlite3 state.db "SELECT name FROM kine WHERE name LIKE '/vcluster/mappings/%' LIMIT 10;"
```

> **Note**: The syncer component updates the database approximately every 10 seconds, so recently created resources may take a moment to appear.

## Step 6: How Syncer Works

The syncer is the heart of vCluster, acting as a bidirectional state reconciliation engine between virtual and host clusters.

### View Syncer Logs

```bash
kubectl logs -n test-namespace my-vcluster-0 -c syncer --tail=20
```

### Syncer Operations

The syncer performs several key transformations:

| **Operation** | **Description** | **Example** |
|--------------|-----------------|-------------|
| **Name Rewriting** | Transforms resource names | `nginx` → `nginx-x-default-x-my-vcluster` |
| **Namespace Translation** | Maps virtual to host namespaces | `default` → `test-namespace` |
| **Reference Tracking** | Updates cross-resource references | ConfigMap refs are rewritten |
| **Status Syncing** | Propagates status back to vCluster | Pod conditions from host |

### Resource Transformation in Action

Create a deployment in the vCluster:

```bash
vcluster connect my-vcluster --namespace test-namespace
kubectl create deployment testapp --image=nginx --replicas=2
```

Check how it appears in the host cluster (in a new terminal):

```bash
kubectl get pods -n test-namespace | grep testapp
```

Notice the naming pattern: `<name>-x-<namespace>-x-<vcluster-name>`

### View Managed Resources

```bash
kubectl get pods,services -n test-namespace \
  -l vcluster.loft.sh/managed-by=my-vcluster \
  --show-labels
```

### Annotation Sync Example

The syncer synchronizes certain annotations between virtual and host clusters. Let's add an annotation to see this in action:

```bash
vcluster connect my-vcluster --namespace test-namespace
POD_NAME=$(kubectl get pods -o jsonpath='{.items[0].metadata.name}')
kubectl annotate pod $POD_NAME example.io/team=frontend
kubectl get pods -o custom-columns=NAME:.metadata.name,TEAM:.metadata.annotations.example\\.io/team
vcluster disconnect
```

Check the annotation in the host cluster:

```bash
kubectl get pods -n test-namespace \
  -l vcluster.loft.sh/managed-by=my-vcluster \
  -o custom-columns=NAME:.metadata.name,TEAM:.metadata.annotations.example\\.io/team
```

### Key Syncer Features

| **Feature** | **Benefit** |
|------------|------------|
| **Selective Sync** | Only sync required resources, reducing overhead |
| **Name Translation** | Prevents conflicts between multiple vClusters |
| **Status Reflection** | Real-time status updates from host to vCluster |
| **Reference Rewriting** | Maintains resource relationships across clusters |
| **Bidirectional Updates** | Labels/annotations flow both directions |

> **Note:** The syncer is highly optimized and typically syncs resources within milliseconds, making vCluster feel like a native Kubernetes cluster.

## Step 7: Configure Frontend Team 👨‍💻

The Frontend team needs a specific Kubernetes version. Let's create a new virtual cluster with the required version.

### Create Configuration

```bash
cat <<EOF > vcluster-frontend.yaml
sync:
  toHost:
    endpoints:
      enabled: false
controlPlane:
  distro:
    k8s:
      enabled: true
      version: "v1.32.0"
EOF
```

### Create vCluster

```bash
vcluster create frontend --namespace frontend-team -f vcluster-frontend.yaml --connect=false
```

### Verify Kubernetes Version

Check the host cluster version:

```bash
kubectl version
```

Connect to the frontend vCluster and check its version:

```bash
vcluster connect frontend --namespace frontend-team
kubectl version
```

Notice the different Kubernetes version in the virtual cluster!

### Cleanup

```bash
vcluster disconnect
vcluster delete frontend --delete-namespace
```

## Step 8: Backend Team 👩‍💻

The Backend team needs a newer Kubernetes version and resource quotas.

### Create Configuration with Resource Quotas

```bash
cat <<EOF > vcluster-backend.yaml
controlPlane:
  distro:
    k8s:
      enabled: true
      version: "v1.32.0"
policies:
  resourceQuota:
    enabled: true
    quota:
      cpu: "10"
      memory: 2Gi
      pods: "10"
EOF
```

### Create vCluster

```bash
vcluster create backend --namespace backend-team -f vcluster-backend.yaml --connect=false
```

This creates a ResourceQuota resource on the host cluster:

```bash
kubectl describe resourcequota vc-backend -n backend-team
```

> Now we are sure that the backend team will not consume more resources than allowed.

### Cleanup

```bash
vcluster disconnect
vcluster delete backend --delete-namespace
```

## Step 9: vCluster Snapshots 📸

### Understanding vCluster State Management

vCluster stores all state in a single database (SQLite or etcd). A vCluster snapshot includes:
- Backing store data (etcd or SQLite)
- vCluster Helm release information
- vCluster configuration (vcluster.yaml)

### Create Snapshot

```bash
# Generate random suffix to avoid naming conflicts
RAND=$(openssl rand -hex 3)

# Snapshot my-vcluster to ephemeral docker image registry (ttl.sh)
vcluster snapshot my-vcluster --namespace test-namespace "oci://ttl.sh/vcluster-snapshot-${RAND}:1h"
```

> **Note**: ttl.sh is a free ephemeral registry where images expire after the specified time (1h = 1 hour)

### Supported Snapshot Protocols

| Protocol | Storage Type | Example |
|----------|-------------|---------|
| `oci` | Container registries | `oci://ghcr.io/user/repo:tag` |
| `s3` | S3-compatible buckets | `s3://bucket/key` |
| `container` | Local PVC | `container:///data/backup.tar.gz` |

### Simulate Disaster Recovery

Delete the vCluster to simulate a disaster:

```bash
vcluster delete my-vcluster --namespace test-namespace
```

### Restore from Snapshot

Create a new vCluster from the snapshot:

```bash
vcluster create my-vcluster --namespace test-namespace --restore "oci://ttl.sh/vcluster-snapshot-${RAND}:1h"
```

> **Note**: After restore, vCluster automatically connects you to the restored cluster. You can verify the restoration by checking if the `nginx-test` deployment in the `team-b` namespace was restored.

Verify the restoration:

```bash
kubectl get all -n team-b
```

### Disconnect and Cleanup

```bash
vcluster disconnect
vcluster delete my-vcluster --namespace test-namespace
```

> **Key Points:**
> - Snapshots do NOT include PVs/PVCs
> - Works with both embedded (SQLite/etcd) and external databases
> - Can be used to clone vClusters or migrate configurations

## Step 10: All Teams - Pre-populated Resources 👥

All teams need virtual clusters with pre-populated resources.

### Create Configuration with Pre-populated Resources

```bash
cat <<EOF > vcluster-base.yaml
controlPlane:
  distro:
    k8s:
      enabled: true
      version: "v1.30.0"
experimental:
  deploy:
    vcluster:
      manifests: |-
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: vcluster-test-config
        data:
          TEST_KEY: "test_value"
        ---
        apiVersion: v1
        kind: Secret
        metadata:
          name: vcluster-test-secret
        type: Opaque
        stringData:
          test-credential: "test123"
EOF
```

### Create vCluster

```bash
vcluster create base --namespace base-ns -f vcluster-base.yaml --connect=false
```

### Verify Pre-populated Resources

```bash
vcluster connect base --namespace base-ns
kubectl get secrets,cm -n default
```

You should see the pre-populated ConfigMap and Secret!

### Cleanup

```bash
vcluster disconnect
vcluster delete base --delete-namespace
```

## Step 11: Reuse Host Metrics Server 📊

We can reuse the metrics server from the host cluster within the vCluster.

> **📚 Documentation**: For more details, see the [vCluster Metrics Server Integration docs](https://www.vcluster.com/docs/vcluster/configure/vcluster-yaml/integrations/metricsServer)

### Create Configuration

```bash
cat <<EOF > vcluster-metrics.yaml
integrations:
  metricsServer:
    enabled: true
    nodes: true
    pods: true
EOF
```

### Create vCluster

```bash
vcluster create host-metrics-vcluster --namespace metrics-ns -f vcluster-metrics.yaml --connect=true
```

### Test Metrics API

Now the metrics API should be available within the vCluster:

```bash
kubectl top nodes
kubectl top pods -A
```

> Notice we didn't need to install metrics server on the virtual cluster. We just reused it from the host cluster.

### Cleanup

```bash
vcluster disconnect
vcluster delete host-metrics-vcluster --delete-namespace
```

## Quiz Section

The following quizzes test your knowledge of vCluster concepts and operations.

### Quiz 1: Create vCluster with Custom Kubernetes Version

> **💡 Tip**: Both `kubectl` and `vcluster` commands support tab completion. You can also use `k9s` for interactive cluster management.

First, ensure we're not connected to any vCluster and list existing vClusters:

```bash
vcluster disconnect
vcluster list
```

Create a new vCluster with the following requirements:
- Name: `quiz-k8s`
- Namespace: `quiz-ns`
- Kubernetes version: `v1.31.0`
- Do NOT connect to it after creation

<details>
<summary>Click to see the solution</summary>

First, create the configuration file:

```bash
cat <<EOF > quiz-version.yaml
controlPlane:
  distro:
    k8s:
      enabled: true
      version: "v1.31.0"
EOF
```

Then create the vCluster:

```bash
vcluster create quiz-k8s --namespace quiz-ns -f quiz-version.yaml --connect=false
```

Wait for the vCluster to be ready:

```bash
kubectl wait --for=condition=Ready pod -l app=vcluster -n quiz-ns --timeout=120s
```

</details>

### Quiz 2: Create vCluster with Resource Quotas

> **💡 Tip**: Both `kubectl` and `vcluster` commands support tab completion. You can also use `k9s` for interactive cluster management.

First, ensure we're not connected to any vCluster and list existing vClusters:

```bash
vcluster disconnect
vcluster list
```

Clean up the previous quiz vCluster:

```bash
vcluster delete quiz-k8s --delete-namespace
```

Create a new vCluster with the following requirements:
- Name: `limited-team`
- Namespace: `limited-ns`
- Resource limits:
  - Maximum 4 CPUs
  - Maximum 8Gi memory
  - Maximum 15 pods
- Do NOT connect after creation

**📚 Documentation**: [vCluster Resource Quota Policies](https://www.vcluster.com/docs/vcluster/configure/vcluster-yaml/policies/resource-quota)

<details>
<summary>Click to see the solution</summary>

First, create the configuration file with resource quotas:

```bash
cat <<EOF > quiz-limits.yaml
policies:
  resourceQuota:
    enabled: true
    quota:
      cpu: "4"
      memory: 8Gi
      pods: "15"
EOF
```

Then create the vCluster:

```bash
vcluster create limited-team --namespace limited-ns -f quiz-limits.yaml --connect=false
```

Wait for the vCluster to be ready:

```bash
kubectl wait --for=condition=Ready pod -l app=vcluster -n limited-ns --timeout=120s
```

</details>

### Quiz 3: Upgrade Kubernetes Version

> **💡 Tip**: Both `kubectl` and `vcluster` commands support tab completion. You can also use `k9s` for interactive cluster management.

First, ensure we're not connected to any vCluster and list existing vClusters:

```bash
vcluster disconnect
vcluster list
```

Clean up the previous quiz vCluster:

```bash
vcluster delete limited-team --delete-namespace
```

Perform the following:
1. Create a vCluster named `quiz-version` in namespace `quiz-upgrade`
2. Configure it with Kubernetes version `v1.32.0`
3. Wait for the vCluster to be ready
4. Upgrade the Kubernetes version to `v1.33.0`
5. Verify the upgrade succeeded

**📚 Documentation**: [vCluster K8s Distribution](https://www.vcluster.com/docs/vcluster/configure/vcluster-yaml/control-plane/distro/k8s)

<details>
<summary>Click to see the solution</summary>

Create the configuration file with Kubernetes v1.32.0:

```bash
cat <<EOF > quiz-k8s-132.yaml
controlPlane:
  distro:
    k8s:
      enabled: true
      image:
        tag: v1.32.0
EOF
```

Create the vCluster:

```bash
vcluster create quiz-version --namespace quiz-upgrade -f quiz-k8s-132.yaml --connect=false
```

Wait for the vCluster to be ready:

```bash
kubectl wait --for=condition=Ready pod -l app=vcluster -n quiz-upgrade --timeout=120s
```

Create the upgrade configuration file with Kubernetes v1.33.0:

```bash
cat <<EOF > quiz-k8s-133.yaml
controlPlane:
  distro:
    k8s:
      enabled: true
      image:
        tag: v1.33.0
EOF
```

Upgrade the vCluster:

```bash
vcluster create --upgrade quiz-version --namespace quiz-upgrade -f quiz-k8s-133.yaml --connect=false
```

Wait for the upgrade to complete:

```bash
kubectl wait --for=condition=Ready pod -l app=vcluster -n quiz-upgrade --timeout=120s
```

</details>

### Quiz 4: vCluster Management

> **💡 Tip**: Both `kubectl` and `vcluster` commands support tab completion. You can also use `k9s` for interactive cluster management.

First, ensure we're not connected to any vCluster and list existing vClusters:

```bash
vcluster disconnect
vcluster list
```

Clean up the previous quiz vCluster:

```bash
vcluster delete quiz-version --delete-namespace
```

Complete the following:
1. Create a vCluster named `quiz-mgmt` in namespace `quiz-mgmt-ns`
2. Connect to the vCluster
3. Create a deployment named `quiz-app` with image `nginx:alpine`
4. Verify the deployment was created
5. Disconnect from the vCluster

<details>
<summary>Click to see the solution</summary>

Step 1: Create the vCluster:

```bash
vcluster create quiz-mgmt --namespace quiz-mgmt-ns --connect=false
```

Wait for the vCluster to be ready:

```bash
kubectl wait --for=condition=Ready pod -l app=vcluster -n quiz-mgmt-ns --timeout=120s
```

Step 2: Connect to the vCluster:

```bash
vcluster connect quiz-mgmt --namespace quiz-mgmt-ns
```

Step 3: Create a deployment:

```bash
kubectl create deployment quiz-app --image=nginx:alpine
```

Step 4: Verify the deployment was created:

```bash
kubectl get deployments
```

Step 5: Disconnect:

```bash
vcluster disconnect
```

</details>

### Quiz 5: Create vCluster with Pre-populated Resources

> **💡 Tip**: Both `kubectl` and `vcluster` commands support tab completion. You can also use `k9s` for interactive cluster management.

First, ensure we're not connected to any vCluster and list existing vClusters:

```bash
vcluster disconnect
vcluster list
```

Clean up the previous quiz vCluster:

```bash
vcluster delete quiz-mgmt --delete-namespace
```

Create a vCluster with the following requirements:
- Name: `quiz-prepop`
- Namespace: `quiz-final`
- Pre-populate with:
  - A ConfigMap named `quiz-config` with key `environment` = `production`
  - A Secret named `quiz-secret` with key `api-key` = `secret123`
- Do NOT connect after creation

<details>
<summary>Click to see the solution</summary>

Create the configuration file with pre-populated resources:

```bash
cat <<EOF > quiz-prepop.yaml
experimental:
  deploy:
    vcluster:
      manifests: |-
        apiVersion: v1
        kind: ConfigMap
        metadata:
          name: quiz-config
        data:
          environment: "production"
        ---
        apiVersion: v1
        kind: Secret
        metadata:
          name: quiz-secret
        type: Opaque
        stringData:
          api-key: "secret123"
EOF
```

Create the vCluster:

```bash
vcluster create quiz-prepop --namespace quiz-final -f quiz-prepop.yaml --connect=false
```

Wait for the vCluster to be ready:

```bash
kubectl wait --for=condition=Ready pod -l app=vcluster -n quiz-final --timeout=120s
```

</details>

## Final Cleanup

To clean up all resources created during this workshop, simply delete the KIND cluster:

```bash
kind delete cluster --name vcluster-workshop
```

This will remove the entire cluster including all vClusters, namespaces, and resources.

## Conclusion

Now that you have learned and experimented with vcluster, head over to the official [vcluster website](https://www.vcluster.com/) where you can dive deeper into its features and capabilities.

## Additional Resources

- Read the [vcluster Documentation](https://www.vcluster.com/docs) to learn more about installation, configuration, and use cases.
- Explore the [vcluster GitHub repository](https://github.com/loft-sh/vcluster) to see the source code, report issues, and contribute to the project.
- Watch the [vCluster Tips Playlist](https://www.youtube.com/playlist?list=PL8MSvTvMDqe5oj7aYx9A3W74ef2n1Xrgh) for some inspiration on what can be done with virtual clusters.
- Check out the [vcluster Helm Chart](https://artifacthub.io/packages/helm/loft/vcluster) on Artifact Hub for easy installation.

## Community

If you have any questions regarding vcluster, join the [vcluster Slack channel](https://loft-sh.slack.com) to interact with the community and get support from the developers.

Feel free to explore these resources and try out vcluster in your Kubernetes environment!

## Troubleshooting

### Common Issues

**Issue**: Metrics server not working in local cluster

**Solution**: Make sure you patched the metrics-server deployment with the `--kubelet-insecure-tls` flag as shown in the Environment Setup section.

---

**Issue**: vCluster pod not starting

**Solution**: Check that your cluster has enough resources (at least 2 CPU cores and 4GB RAM available). Use `kubectl describe pod` to see detailed error messages.

---

**Issue**: Cannot connect to vCluster

**Solution**: Ensure your kubeconfig has the correct context. Use `vcluster list` to see all available vclusters and their connection status.

---

**Issue**: SQLite3 commands not working

**Solution**: Make sure you have sqlite3 installed. On Ubuntu/Debian: `sudo apt-get install sqlite3`. On macOS: `brew install sqlite3`.

## VS Code Interactive Option

If you use VS Code, check out the accompanying `demo.ipynb` notebook file which provides an interactive, notebook-style interface for running through this workshop. Simply install the Jupyter extension for VS Code and open the notebook!
