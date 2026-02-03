# Amazon EKS Cluster Manual Upgrade Guide

A comprehensive, production-ready guide for safely upgrading Amazon EKS clusters from one Kubernetes version to another with zero downtime.

![EKS](https://img.shields.io/badge/Amazon-EKS-orange?style=for-the-badge&logo=amazon-aws)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Upgrade-blue?style=for-the-badge&logo=kubernetes)
![Production](https://img.shields.io/badge/Production-Ready-green?style=for-the-badge)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [Upgrade Strategy](#-upgrade-strategy)
- [Pre-Upgrade Checklist](#-pre-upgrade-checklist)
- [Upgrade Steps](#-upgrade-steps)
  - [Step 1: Backup](#step-1-backup-cluster-state)
  - [Step 2: Control Plane Upgrade](#step-2-upgrade-control-plane)
  - [Step 3: Add-ons Update](#step-3-update-eks-add-ons)
  - [Step 4: Worker Nodes Upgrade](#step-4-upgrade-worker-nodes)
  - [Step 5: kubectl Update](#step-5-update-kubectl)
- [Post-Upgrade Verification](#-post-upgrade-verification)
- [Rollback Plan](#-rollback-plan)
- [Troubleshooting](#-troubleshooting)
- [Version Compatibility Matrix](#-version-compatibility-matrix)
- [Automated Scripts](#-automated-scripts)

---

## 🎯 Overview

### What This Guide Covers

This guide provides a **step-by-step manual process** for upgrading Amazon EKS clusters with:

✅ **Zero-downtime upgrades** using rolling updates  
✅ **Complete backup procedures** before upgrade  
✅ **Compatibility checks** and validation  
✅ **Add-on updates** (kube-proxy, CoreDNS, VPC CNI)  
✅ **Node group upgrades** (managed and self-managed)  
✅ **Post-upgrade verification** steps  
✅ **Rollback procedures** if issues occur  
✅ **Automated scripts** for common tasks  

### Upgrade Process Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     EKS Upgrade Process                      │
└─────────────────────────────────────────────────────────────┘

1. Pre-Upgrade
   ├── Backup all resources
   ├── Check compatibility
   ├── Review deprecations
   └── Test in non-prod
   
2. Control Plane Upgrade (20-30 minutes)
   ├── Update EKS control plane
   ├── Wait for completion
   └── Verify API server
   
3. Add-ons Update (10-15 minutes)
   ├── Update kube-proxy
   ├── Update CoreDNS
   ├── Update VPC CNI
   └── Update AWS LB Controller
   
4. Worker Nodes Upgrade (30-60 minutes)
   ├── Update node groups
   ├── Drain old nodes
   ├── Launch new nodes
   └── Verify workloads
   
5. Post-Upgrade Verification
   ├── Check cluster version
   ├── Verify all pods running
   ├── Test applications
   └── Update documentation

Total Time: ~1-2 hours per cluster
```

### Important Concepts

| Concept | Description |
|---------|-------------|
| **Control Plane** | EKS managed Kubernetes API server, scheduler, controllers |
| **Worker Nodes** | EC2 instances running your containerized workloads |
| **Add-ons** | Core components (kube-proxy, CoreDNS, VPC CNI) |
| **Minor Version** | Kubernetes versions (1.27, 1.28, 1.29, etc.) |
| **Patch Version** | Bug fixes within a version (1.28.1, 1.28.2, etc.) |

---

## ✅ Prerequisites

### Required Tools

Ensure you have these tools installed:

```bash
# AWS CLI v2 (required)
aws --version
# Required: aws-cli/2.x or higher

# kubectl (required)
kubectl version --client
# Must match your target Kubernetes version

# eksctl (optional but recommended)
eksctl version

# jq (for JSON parsing)
jq --version

# helm (if using Helm charts)
helm version
```

### AWS Permissions Required

Your IAM user/role needs:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "eks:UpdateClusterVersion",
        "eks:DescribeCluster",
        "eks:DescribeUpdate",
        "eks:UpdateNodegroupVersion",
        "eks:ListAddons",
        "eks:UpdateAddon",
        "eks:DescribeAddon",
        "ec2:DescribeInstances",
        "ec2:TerminateInstances",
        "autoscaling:UpdateAutoScalingGroup"
      ],
      "Resource": "*"
    }
  ]
}
```

### Check Current Cluster Version

```bash
# Set your cluster name
export CLUSTER_NAME="my-prod-cluster"
export AWS_REGION="us-east-1"

# Check current Kubernetes version
CURRENT_VERSION=$(aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query 'cluster.version' \
  --output text)

echo "Current EKS Version: $CURRENT_VERSION"
```

### Verify Cluster Health

```bash
# Check cluster status
aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query 'cluster.status' \
  --output text

# Should return: ACTIVE

# Check nodes
kubectl get nodes

# All nodes should be Ready
```

---

## 📊 Upgrade Strategy

### Planning Your Upgrade

#### 1. **Understand Version Skew Policy**

⚠️ **CRITICAL:** You can only upgrade **ONE minor version at a time**

```
✅ Allowed:  1.27 → 1.28 → 1.29
❌ Not Allowed: 1.27 → 1.29 (skip version)
```

#### 2. **Review Kubernetes Deprecations**

Before upgrading, check what APIs are deprecated:

```bash
# Check for deprecated APIs in your cluster
kubectl get apiservices

# Use kubectl-convert plugin
kubectl convert -f your-manifest.yaml --output-version apps/v1
```

**Common Deprecations:**

| Version | Deprecated APIs |
|---------|----------------|
| **1.25** | PodSecurityPolicy removed |
| **1.26** | FlowSchema/PriorityLevelConfiguration (v1beta1) |
| **1.27** | storage.k8s.io/v1beta1 CSIStorageCapacity |
| **1.28** | No major deprecations |
| **1.29** | flowcontrol.apiserver.k8s.io/v1beta2 |

#### 3. **Plan Maintenance Window**

| Environment | Recommended Time |
|-------------|------------------|
| **Dev/Test** | Anytime (test first!) |
| **Staging** | Off-peak hours |
| **Production** | Planned maintenance window (1-2 hours) |

#### 4. **Test in Non-Production First**

```bash
# Always follow this order:
1. Dev cluster upgrade → test
2. Staging cluster upgrade → test
3. Production cluster upgrade
```

---

## 📝 Pre-Upgrade Checklist

### Step 1: Backup All Resources

Run the provided backup script or manually:

```bash
# Create backup directory
mkdir -p eks-upgrade-backup-$(date +%Y%m%d)
cd eks-upgrade-backup-$(date +%Y%m%d)

# Backup all resources
echo "Backing up all Kubernetes resources..."
kubectl get all --all-namespaces -o yaml > all-resources.yaml

# Backup namespaces
kubectl get namespaces -o yaml > namespaces.yaml

# Backup ConfigMaps
kubectl get configmap --all-namespaces -o yaml > configmaps.yaml

# Backup Secrets
kubectl get secret --all-namespaces -o yaml > secrets.yaml

# Backup PersistentVolumes and Claims
kubectl get pv,pvc --all-namespaces -o yaml > persistent-volumes.yaml

# Backup Custom Resources
kubectl get crd -o yaml > custom-resources.yaml

# Backup Ingress rules
kubectl get ingress --all-namespaces -o yaml > ingress.yaml

# Backup Services
kubectl get svc --all-namespaces -o yaml > services.yaml

echo "Backup completed in: $(pwd)"
```

**Or use the automated script:**

```bash
./scripts/backup-cluster.sh --cluster-name $CLUSTER_NAME
```

### Step 2: Document Current State

```bash
# Save cluster configuration
aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION > cluster-config.json

# List all node groups
aws eks list-nodegroups \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION

# List all add-ons
aws eks list-addons \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION

# Document current versions
cat > current-versions.txt <<EOF
Cluster: $CLUSTER_NAME
Current K8s Version: $(kubectl version --short | grep Server)
Node Count: $(kubectl get nodes --no-headers | wc -l)
Pod Count: $(kubectl get pods --all-namespaces --no-headers | wc -l)
Date: $(date)
EOF
```

### Step 3: Review Release Notes

Check AWS documentation for your target version:

```bash
# Example: Upgrading to 1.28
# Read: https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html#kubernetes-1.28
```

### Step 4: Check Add-on Compatibility

```bash
# Check current add-on versions
aws eks describe-addon-versions \
  --kubernetes-version $(kubectl version --short -o json | jq -r '.serverVersion.gitVersion' | cut -d'v' -f2 | cut -d'.' -f1,2)

# List installed add-ons
aws eks list-addons \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION
```

### Step 5: Verify Application Health

```bash
# Check all pods are running
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed

# Should return nothing or only completed jobs

# Check for pending pods
kubectl get pods --all-namespaces --field-selector=status.phase=Pending

# Check recent events for issues
kubectl get events --all-namespaces --sort-by='.lastTimestamp' | tail -20
```

---

## 🚀 Upgrade Steps

---

## Step 1: Backup Cluster State

✅ **Use the automated backup script**

```bash
./scripts/backup-cluster.sh --cluster-name $CLUSTER_NAME --output-dir ./backups
```

This creates a timestamped backup of all cluster resources.

---

## Step 2: Upgrade Control Plane

The control plane upgrade updates the Kubernetes API server, scheduler, and controller manager.

### Option A: AWS Console

1. Navigate to **EKS Console** → **Clusters**
2. Select your cluster
3. Click **Update cluster version**
4. Select target version (e.g., 1.28)
5. Review and click **Update**
6. Monitor progress (takes 20-30 minutes)

### Option B: AWS CLI (Recommended)

```bash
# Set target version
TARGET_VERSION="1.28"

# Start control plane upgrade
UPDATE_ID=$(aws eks update-cluster-version \
  --name $CLUSTER_NAME \
  --kubernetes-version $TARGET_VERSION \
  --region $AWS_REGION \
  --query 'update.id' \
  --output text)

echo "Update ID: $UPDATE_ID"
echo "Upgrade started at $(date)"

# Monitor upgrade status
while true; do
  STATUS=$(aws eks describe-update \
    --name $CLUSTER_NAME \
    --update-id $UPDATE_ID \
    --region $AWS_REGION \
    --query 'update.status' \
    --output text)
  
  echo "$(date): Control plane upgrade status: $STATUS"
  
  if [ "$STATUS" = "Successful" ]; then
    echo "✅ Control plane upgrade completed successfully!"
    break
  elif [ "$STATUS" = "Failed" ]; then
    echo "❌ Control plane upgrade failed!"
    exit 1
  fi
  
  sleep 30
done
```

### Option C: eksctl

```bash
eksctl upgrade cluster \
  --name=$CLUSTER_NAME \
  --region=$AWS_REGION \
  --version=$TARGET_VERSION \
  --approve
```

### Verify Control Plane Upgrade

```bash
# Check new version
NEW_VERSION=$(aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query 'cluster.version' \
  --output text)

echo "Control plane upgraded to: $NEW_VERSION"

# Verify API server is responsive
kubectl cluster-info

# Check API server version
kubectl version --short
```

⚠️ **IMPORTANT:** Wait for control plane upgrade to complete before proceeding!

---

## Step 3: Update EKS Add-ons

After control plane upgrade, update core add-ons to match the new version.

### 3.1 Update kube-proxy

**kube-proxy** handles network routing for services.

```bash
# Get compatible kube-proxy version
KUBE_PROXY_VERSION=$(aws eks describe-addon-versions \
  --addon-name kube-proxy \
  --kubernetes-version $TARGET_VERSION \
  --query 'addons[0].addonVersions[0].addonVersion' \
  --output text)

echo "Updating kube-proxy to: $KUBE_PROXY_VERSION"

# Update kube-proxy
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name kube-proxy \
  --addon-version $KUBE_PROXY_VERSION \
  --resolve-conflicts OVERWRITE \
  --region $AWS_REGION

# Wait for update
aws eks wait addon-active \
  --cluster-name $CLUSTER_NAME \
  --addon-name kube-proxy \
  --region $AWS_REGION

echo "✅ kube-proxy updated"
```

### 3.2 Update CoreDNS

**CoreDNS** provides DNS resolution inside the cluster.

```bash
# Get compatible CoreDNS version
COREDNS_VERSION=$(aws eks describe-addon-versions \
  --addon-name coredns \
  --kubernetes-version $TARGET_VERSION \
  --query 'addons[0].addonVersions[0].addonVersion' \
  --output text)

echo "Updating CoreDNS to: $COREDNS_VERSION"

# Update CoreDNS
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name coredns \
  --addon-version $COREDNS_VERSION \
  --resolve-conflicts OVERWRITE \
  --region $AWS_REGION

# Wait for update
aws eks wait addon-active \
  --cluster-name $CLUSTER_NAME \
  --addon-name coredns \
  --region $AWS_REGION

echo "✅ CoreDNS updated"
```

### 3.3 Update VPC CNI

**VPC CNI** manages pod networking and IP address assignment.

```bash
# Get compatible VPC CNI version
VPC_CNI_VERSION=$(aws eks describe-addon-versions \
  --addon-name vpc-cni \
  --kubernetes-version $TARGET_VERSION \
  --query 'addons[0].addonVersions[0].addonVersion' \
  --output text)

echo "Updating VPC CNI to: $VPC_CNI_VERSION"

# Update VPC CNI
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name vpc-cni \
  --addon-version $VPC_CNI_VERSION \
  --resolve-conflicts OVERWRITE \
  --region $AWS_REGION

# Wait for update
aws eks wait addon-active \
  --cluster-name $CLUSTER_NAME \
  --addon-name vpc-cni \
  --region $AWS_REGION

echo "✅ VPC CNI updated"
```

### 3.4 Update AWS Load Balancer Controller (If Installed)

```bash
# Check if installed
if kubectl get deployment -n kube-system aws-load-balancer-controller &> /dev/null; then
  echo "Updating AWS Load Balancer Controller..."
  
  # Update via Helm
  helm repo update
  helm upgrade aws-load-balancer-controller eks/aws-load-balancer-controller \
    -n kube-system \
    --set clusterName=$CLUSTER_NAME \
    --set serviceAccount.create=false \
    --set serviceAccount.name=aws-load-balancer-controller
  
  echo "✅ AWS Load Balancer Controller updated"
fi
```

### 3.5 Update Other Add-ons (Optional)

```bash
# EBS CSI Driver
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name aws-ebs-csi-driver \
  --resolve-conflicts OVERWRITE \
  --region $AWS_REGION

# EFS CSI Driver
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name aws-efs-csi-driver \
  --resolve-conflicts OVERWRITE \
  --region $AWS_REGION
```

### Verify Add-ons

```bash
# Check all add-ons status
aws eks list-addons \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION

# Describe each add-on
for addon in kube-proxy coredns vpc-cni; do
  echo "Checking $addon..."
  aws eks describe-addon \
    --cluster-name $CLUSTER_NAME \
    --addon-name $addon \
    --region $AWS_REGION \
    --query 'addon.[addonName,addonVersion,status]' \
    --output table
done
```

---

## Step 4: Upgrade Worker Nodes

Worker nodes must be upgraded after the control plane and add-ons.

### Important Notes

⚠️ **Node version must not exceed control plane version**  
⚠️ **Supports up to 2 minor versions behind control plane**  
✅ **Recommended: Keep nodes within 1 minor version of control plane**

### Option A: Managed Node Groups (Recommended)

**Pros:** Automated, zero-downtime, AWS-managed  
**Cons:** Less control over the process

```bash
# List all node groups
aws eks list-nodegroups \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION

# Upgrade each node group
for NODEGROUP in $(aws eks list-nodegroups \
  --cluster-name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query 'nodegroups[*]' \
  --output text); do
  
  echo "Upgrading node group: $NODEGROUP"
  
  # Start upgrade
  aws eks update-nodegroup-version \
    --cluster-name $CLUSTER_NAME \
    --nodegroup-name $NODEGROUP \
    --region $AWS_REGION
  
  # Wait for completion (can take 30-60 minutes)
  aws eks wait nodegroup-active \
    --cluster-name $CLUSTER_NAME \
    --nodegroup-name $NODEGROUP \
    --region $AWS_REGION
  
  echo "✅ Node group $NODEGROUP upgraded"
done
```

**Monitor Node Group Upgrade:**

```bash
# Check node group status
aws eks describe-nodegroup \
  --cluster-name $CLUSTER_NAME \
  --nodegroup-name $NODEGROUP \
  --region $AWS_REGION \
  --query 'nodegroup.[status,version,health.issues[*].message]' \
  --output table
```

### Option B: Self-Managed Nodes

**Manual process using Auto Scaling Groups:**

#### 4.B.1: Prepare New Launch Template

```bash
# Get latest EKS-optimized AMI for your region and K8s version
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/eks/optimized-ami/$TARGET_VERSION/amazon-linux-2/recommended/image_id \
  --region $AWS_REGION \
  --query 'Parameter.Value' \
  --output text)

echo "Latest EKS AMI: $AMI_ID"

# Create new launch template version
aws ec2 create-launch-template-version \
  --launch-template-id <your-lt-id> \
  --source-version 1 \
  --launch-template-data "{\"ImageId\":\"$AMI_ID\"}"
```

#### 4.B.2: Update Auto Scaling Group

```bash
ASG_NAME="your-asg-name"

# Update ASG to use new launch template version
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name $ASG_NAME \
  --launch-template LaunchTemplateId=<lt-id>,Version='$Latest'
```

#### 4.B.3: Rolling Node Replacement

Use the provided script:

```bash
./scripts/rolling-node-upgrade.sh \
  --cluster-name $CLUSTER_NAME \
  --asg-name $ASG_NAME \
  --drain-timeout 300
```

**Or manually:**

```bash
#!/bin/bash
# Get all nodes in ASG
NODES=$(kubectl get nodes -l "eks.amazonaws.com/nodegroup=$ASG_NAME" -o name)

for NODE in $NODES; do
  NODE_NAME=$(echo $NODE | cut -d'/' -f2)
  
  echo "Processing node: $NODE_NAME"
  
  # Drain node (evict pods gracefully)
  kubectl drain $NODE_NAME \
    --ignore-daemonsets \
    --delete-emptydir-data \
    --force \
    --grace-period=300
  
  # Get instance ID
  INSTANCE_ID=$(kubectl get node $NODE_NAME \
    -o jsonpath='{.spec.providerID}' | cut -d'/' -f5)
  
  # Terminate instance (ASG will launch new one)
  aws ec2 terminate-instances --instance-ids $INSTANCE_ID
  
  # Wait for new node to be ready
  echo "Waiting for replacement node..."
  sleep 300
  
  # Verify new node joined
  kubectl get nodes
done
```

### Option C: Blue-Green Node Upgrade

**Create entirely new node group, then delete old one:**

```bash
# 1. Create new node group with new version
eksctl create nodegroup \
  --cluster=$CLUSTER_NAME \
  --region=$AWS_REGION \
  --name=ng-$TARGET_VERSION \
  --node-type=t3.medium \
  --nodes=3 \
  --nodes-min=3 \
  --nodes-max=6

# 2. Verify new nodes are ready
kubectl get nodes

# 3. Cordon old nodes (prevent new pods)
OLD_NODEGROUP="old-ng-name"
kubectl get nodes -l "eks.amazonaws.com/nodegroup=$OLD_NODEGROUP" -o name | \
  xargs -I {} kubectl cordon {}

# 4. Drain old nodes gradually
kubectl get nodes -l "eks.amazonaws.com/nodegroup=$OLD_NODEGROUP" -o name | \
  xargs -I {} kubectl drain {} --ignore-daemonsets --delete-emptydir-data

# 5. Delete old node group
eksctl delete nodegroup \
  --cluster=$CLUSTER_NAME \
  --region=$AWS_REGION \
  --name=$OLD_NODEGROUP
```

### Verify Node Upgrade

```bash
# Check all nodes are on new version
kubectl get nodes -o wide

# Verify node kubelet versions
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.nodeInfo.kubeletVersion}{"\n"}{end}'

# Check pods are redistributed
kubectl get pods --all-namespaces -o wide
```

---

## Step 5: Update kubectl

Update your local kubectl to match the cluster version:

```bash
# Download new kubectl
TARGET_VERSION="1.28.0"

curl -LO "https://dl.k8s.io/release/v${TARGET_VERSION}/bin/linux/amd64/kubectl"

# Verify checksum
curl -LO "https://dl.k8s.io/v${TARGET_VERSION}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# Install
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
```

**For macOS:**

```bash
brew upgrade kubectl
```

---

## ✅ Post-Upgrade Verification

### 1. Verify Cluster Version

```bash
# Check control plane version
echo "Control Plane Version:"
aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query 'cluster.version' \
  --output text

# Check kubectl version
echo "kubectl Version:"
kubectl version --short

# Verify all components
kubectl get componentstatuses
```

### 2. Verify Node Status

```bash
# All nodes should be Ready
kubectl get nodes

# Check node versions match
kubectl get nodes -o custom-columns=\
NAME:.metadata.name,\
VERSION:.status.nodeInfo.kubeletVersion,\
STATUS:.status.conditions[?(@.type==\"Ready\")].status

# Should all show Ready=True and same version
```

### 3. Verify Add-ons

```bash
# Check kube-proxy
kubectl get daemonset kube-proxy -n kube-system

# Check CoreDNS
kubectl get deployment coredns -n kube-system

# Check VPC CNI
kubectl get daemonset aws-node -n kube-system

# All should show READY status
```

### 4. Verify Workloads

```bash
# Check all pods are running
kubectl get pods --all-namespaces

# Count pod statuses
echo "Pod Status Summary:"
kubectl get pods --all-namespaces --no-headers | \
  awk '{print $4}' | sort | uniq -c

# Should mostly show Running

# Check for CrashLoopBackOff or Error
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed
```

### 5. Check Events

```bash
# Look for any errors or warnings
kubectl get events --all-namespaces \
  --sort-by='.lastTimestamp' \
  --field-selector type!=Normal | tail -20
```

### 6. Test Application Endpoints

```bash
# Get service endpoints
kubectl get svc --all-namespaces

# Test a sample application
ENDPOINT=$(kubectl get ingress -n default -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}')

curl -I http://$ENDPOINT
# Should return 200 OK
```

### 7. Verify Persistent Volumes

```bash
# Check PVs and PVCs
kubectl get pv
kubectl get pvc --all-namespaces

# All should be Bound
```

### 8. Run Smoke Tests

```bash
# Deploy test pod
kubectl run test-pod --image=nginx --restart=Never

# Wait for running
kubectl wait --for=condition=ready pod/test-pod

# Test DNS resolution
kubectl exec test-pod -- nslookup kubernetes.default

# Cleanup
kubectl delete pod test-pod
```

### 9. Check Cluster Health

```bash
# Overall health check
kubectl get --raw='/readyz?verbose'

# Should return: ok
```

### 10. Generate Post-Upgrade Report

```bash
cat > upgrade-report-$(date +%Y%m%d).txt <<EOF
EKS Cluster Upgrade Report
==========================
Cluster: $CLUSTER_NAME
Date: $(date)

Control Plane Version: $(aws eks describe-cluster --name $CLUSTER_NAME --query 'cluster.version' --output text)

Node Status:
$(kubectl get nodes)

Add-ons:
$(aws eks list-addons --cluster-name $CLUSTER_NAME)

Pod Summary:
$(kubectl get pods --all-namespaces --no-headers | awk '{print $4}' | sort | uniq -c)

Recent Events:
$(kubectl get events --all-namespaces --sort-by='.lastTimestamp' | tail -10)

Upgrade Successful: YES
EOF

cat upgrade-report-$(date +%Y%m%d).txt
```

---

## 🔄 Rollback Plan

### Control Plane Rollback

⚠️ **CRITICAL:** Control plane upgrades **CANNOT be rolled back**

If issues occur:
1. **Do NOT upgrade worker nodes**
2. **Fix issues at current control plane version**
3. **Keep nodes at previous version (supported for up to 2 minor versions)**

### Node Rollback

Nodes CAN be rolled back:

```bash
# Revert node group to previous version
aws eks update-nodegroup-version \
  --cluster-name $CLUSTER_NAME \
  --nodegroup-name $NODEGROUP \
  --force \
  --region $AWS_REGION
```

### Application Rollback

```bash
# Restore from backup
kubectl apply -f backups/all-resources.yaml

# Rollback specific deployment
kubectl rollout undo deployment/<deployment-name> -n <namespace>

# Check rollout status
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

### Complete Disaster Recovery

```bash
# 1. Restore all resources from backup
cd eks-upgrade-backup-YYYYMMDD/
kubectl apply -f all-resources.yaml

# 2. Verify restoration
kubectl get all --all-namespaces

# 3. Check application health
./scripts/verify-cluster.sh --cluster-name $CLUSTER_NAME
```

---

## 🔧 Troubleshooting

### Issue 1: Pods Not Scheduling After Upgrade

**Symptoms:**
```bash
kubectl get pods --all-namespaces | grep Pending
```

**Diagnosis:**
```bash
# Check node resources
kubectl describe nodes | grep -A 5 "Allocated resources"

# Check pod events
kubectl describe pod <pod-name> -n <namespace>
```

**Solutions:**
- Increase node count
- Scale up node instance types
- Check pod resource requests/limits
- Verify node labels and taints

---

### Issue 2: Add-on Update Fails

**Symptoms:**
```
Error: addon update failed
```

**Solutions:**
```bash
# Force overwrite conflicts
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name <addon> \
  --resolve-conflicts OVERWRITE \
  --region $AWS_REGION

# Check add-on logs
kubectl logs -n kube-system -l k8s-app=<addon-name>
```

---

### Issue 3: Node Not Joining Cluster

**Symptoms:**
- New nodes launch but don't appear in `kubectl get nodes`

**Diagnosis:**
```bash
# Check node logs via SSM
aws ssm start-session --target <instance-id>

# View kubelet logs
sudo journalctl -u kubelet -f

# Check for errors
```

**Common Causes:**
- Security group not allowing node-to-control-plane communication
- IAM role missing permissions
- Wrong cluster name in user data
- VPC CNI issues

**Solutions:**
```bash
# Verify security groups allow:
# - Port 443 (API server)
# - Port 10250 (kubelet)

# Check IAM role has:
# - AmazonEKSWorkerNodePolicy
# - AmazonEC2ContainerRegistryReadOnly
# - AmazonEKS_CNI_Policy
```

---

### Issue 4: CoreDNS Pods CrashLooping

**Symptoms:**
```bash
kubectl get pods -n kube-system | grep coredns
# Shows CrashLoopBackOff
```

**Solutions:**
```bash
# Check CoreDNS logs
kubectl logs -n kube-system deployment/coredns

# Restart CoreDNS
kubectl rollout restart deployment/coredns -n kube-system

# If still failing, reinstall
aws eks update-addon \
  --cluster-name $CLUSTER_NAME \
  --addon-name coredns \
  --resolve-conflicts OVERWRITE
```

---

### Issue 5: Application Performance Degraded

**Diagnosis:**
```bash
# Check pod resource usage
kubectl top pods --all-namespaces

# Check node resource usage
kubectl top nodes

# Check for throttling
kubectl get hpa --all-namespaces
```

**Solutions:**
- Review resource requests/limits
- Scale horizontally (increase replicas)
- Scale vertically (larger instances)

---

## 📊 Version Compatibility Matrix

### Kubernetes Version Support

| Current Version | Direct Upgrade To | Notes |
|----------------|-------------------|-------|
| **1.24** | 1.25 | ✅ Supported |
| **1.25** | 1.26 | ✅ Supported (PSP removed) |
| **1.26** | 1.27 | ✅ Supported |
| **1.27** | 1.28 | ✅ Supported |
| **1.28** | 1.29 | ✅ Supported |
| **1.29** | 1.30 | ✅ Supported |

⚠️ **You can only upgrade ONE minor version at a time**

### Node Version Compatibility

| Control Plane | Supported Node Versions |
|---------------|------------------------|
| **1.28** | 1.28, 1.27, 1.26 |
| **1.27** | 1.27, 1.26, 1.25 |
| **1.26** | 1.26, 1.25, 1.24 |

✅ **Best Practice:** Keep nodes within 1 minor version of control plane

### Add-on Version Matrix

| Kubernetes | kube-proxy | CoreDNS | VPC CNI |
|-----------|-----------|----------|---------|
| **1.28** | v1.28.x | v1.10.1 | v1.15.x |
| **1.27** | v1.27.x | v1.10.1 | v1.14.x |
| **1.26** | v1.26.x | v1.9.3 | v1.13.x |

---

## 🤖 Automated Scripts

### Available Scripts

All scripts are in the `scripts/` directory:

```bash
scripts/
├── backup-cluster.sh              # Backup all cluster resources
├── upgrade-control-plane.sh       # Upgrade control plane
├── upgrade-addons.sh              # Update all add-ons
├── rolling-node-upgrade.sh        # Rolling node replacement
├── verify-cluster.sh              # Post-upgrade verification
├── generate-upgrade-plan.sh       # Create upgrade plan
└── complete-upgrade.sh            # Full end-to-end upgrade
```

### Usage Examples

**Complete automated upgrade:**

```bash
# Full automated upgrade (with prompts)
./scripts/complete-upgrade.sh \
  --cluster-name my-prod-cluster \
  --target-version 1.28 \
  --region us-east-1

# Dry-run mode (no changes)
./scripts/complete-upgrade.sh \
  --cluster-name my-prod-cluster \
  --target-version 1.28 \
  --dry-run
```

**Individual steps:**

```bash
# 1. Backup
./scripts/backup-cluster.sh --cluster-name my-prod-cluster

# 2. Upgrade control plane
./scripts/upgrade-control-plane.sh \
  --cluster-name my-prod-cluster \
  --target-version 1.28

# 3. Upgrade add-ons
./scripts/upgrade-addons.sh --cluster-name my-prod-cluster

# 4. Upgrade nodes
./scripts/rolling-node-upgrade.sh \
  --cluster-name my-prod-cluster \
  --nodegroup-name my-ng

# 5. Verify
./scripts/verify-cluster.sh --cluster-name my-prod-cluster
```

---

## 📋 Upgrade Checklist

### Before Upgrade

- [ ] Review release notes for target version
- [ ] Check API deprecations
- [ ] Backup all cluster resources
- [ ] Test upgrade in non-production environment
- [ ] Schedule maintenance window
- [ ] Notify stakeholders
- [ ] Verify cluster health
- [ ] Document current state

### During Upgrade

- [ ] Upgrade control plane
- [ ] Verify control plane health
- [ ] Update kube-proxy
- [ ] Update CoreDNS
- [ ] Update VPC CNI
- [ ] Update AWS Load Balancer Controller
- [ ] Upgrade worker nodes (one node group at a time)
- [ ] Verify nodes joining cluster
- [ ] Monitor pod redistribution

### After Upgrade

- [ ] Verify cluster version
- [ ] Check all nodes are Ready
- [ ] Verify all pods are Running
- [ ] Test application endpoints
- [ ] Check persistent volumes
- [ ] Review cluster events
- [ ] Run smoke tests
- [ ] Update kubectl locally
- [ ] Update documentation
- [ ] Notify stakeholders of completion

---

## ⚠️ Important Notes

### Critical Reminders

1. **Control plane upgrades CANNOT be rolled back** - Test thoroughly first
2. **Upgrade ONE minor version at a time** - No skipping versions
3. **Always test in non-production first** - Dev → Staging → Prod
4. **Plan for 1-2 hour maintenance window** - Allow extra time
5. **Backup everything before starting** - Better safe than sorry
6. **Monitor closely during upgrade** - Watch for issues immediately
7. **Keep nodes within 2 versions of control plane** - Compatibility requirement
8. **Update add-ons after control plane** - Order matters

### Best Practices

✅ **DO:**
- Backup before upgrade
- Test in non-prod first
- Follow the order: control plane → add-ons → nodes
- Monitor throughout the process
- Keep documentation updated
- Use managed node groups when possible

❌ **DON'T:**
- Skip version upgrades
- Upgrade prod without testing
- Upgrade all environments simultaneously
- Ignore deprecation warnings
- Rush the process

---

## 📚 Additional Resources

### Official Documentation

- [AWS EKS Upgrade Guide](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [Kubernetes Version Skew Policy](https://kubernetes.io/releases/version-skew-policy/)
- [EKS AMI Release Notes](https://github.com/awslabs/amazon-eks-ami/releases)
- [EKS Add-on Versions](https://docs.aws.amazon.com/eks/latest/userguide/managing-add-ons.html)

### Tools

- [kubectl-convert](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-convert-plugin) - Convert manifests to new API versions
- [kubepug](https://github.com/rikatz/kubepug) - Pre-upgrade deprecated API scanner
- [Pluto](https://github.com/FairwindsOps/pluto) - Find deprecated Kubernetes APIs

### Community

- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [Kubernetes Slack #eks](https://kubernetes.slack.com)
- [AWS EKS Workshop](https://www.eksworkshop.com/)

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Test changes thoroughly
4. Submit a pull request

---

## 📄 License

MIT License - See LICENSE file for details

---

## 🎯 Summary

This guide provides a **complete, production-ready process** for upgrading Amazon EKS clusters with:

✅ Detailed step-by-step instructions  
✅ Both manual and automated approaches  
✅ Comprehensive verification procedures  
✅ Troubleshooting guidance  
✅ Rollback procedures  
✅ Automated scripts for common tasks  
✅ Version compatibility matrices  
✅ Best practices and lessons learned  

**Safe upgrading!** 🚀

---

**Author:** DevOps Team  
**Last Updated:** 2024  
**Version:** 2.0

---

For questions or issues, please open a GitHub issue or contact the DevOps team.
