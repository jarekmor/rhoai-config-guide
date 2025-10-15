# RHOAI Deployment Architecture Analysis

## Overview

This document provides a comprehensive analysis of the deployment manifests for Red Hat OpenShift AI (RHOAI) and its dependencies. The deployment consists of multiple operators that must be installed in a specific order to ensure proper functionality of AI model serving capabilities.

## Deployment Layers

The deployment is organized into three main layers:

### Layer 1: GPU Support Foundation (manifests/01/)
### Layer 2: KServe Dependencies (manifests/02/)
### Layer 3: RHOAI Core (manifests/03/)

---

## Layer 1: GPU Support Foundation

### 1.1 Node Feature Discovery (NFD) Operator

**Files:** `manifests/01/nfd-operator.yaml`, `manifests/01/nfd-instance.yaml`

**Purpose:** Detects and labels nodes based on hardware capabilities, essential for GPU workload scheduling.

**Resources Deployed:**

1. **Namespace:** `openshift-nfd`
   - Display Name: "Node Feature Discovery Operator"
   - Cluster Monitoring: Enabled (`openshift.io/cluster-monitoring: 'true'`)

2. **OperatorGroup:** `nfd`
   - Scoped to: `openshift-nfd` namespace
   - Allows operator to manage resources in its namespace

3. **Subscription:** `nfd`
   - Channel: `stable`
   - Source: `redhat-operators` (Red Hat official catalog)
   - Install Plan: Automatic
   - Auto-updates within the stable channel

4. **NFD Instance:** `nfd-instance`
   - API: `nfd.openshift.io/v1`
   - Image: `registry.redhat.io/openshift4/ose-node-feature-discovery-rhel9:v4.16`
   - Service Port: 12000
   - Sleep Interval: 60s
   - Device Detection:
     - Network devices (class 0200)
     - Display devices (class 03)
     - Processing devices (class 12)
   - Labels vendor information for detected devices

**Dependencies:** None (foundation layer)

**Installation Order:** Install first

---

### 1.2 NVIDIA GPU Operator

**Files:** `manifests/01/nvidia-gpu-operator.yaml`

**Purpose:** Automates deployment of GPU drivers, CUDA libraries, and GPU-related components.

**Resources Deployed:**

1. **Namespace:** `nvidia-gpu-operator`
   - Display Name: "NVIDIA GPU Operator"
   - Cluster Monitoring: Enabled

2. **OperatorGroup:** `gpu-operator-certified`
   - Scoped to: `nvidia-gpu-operator` namespace

3. **Subscription:** `gpu-operator-certified`
   - Source: `certified-operators` (Red Hat certified catalog)
   - Install Plan: Automatic
   - No channel specified (uses default)

**Additional Configuration Required:**

After operator installation, a ClusterPolicy must be created:
```bash
oc get csv -n nvidia-gpu-operator \
  -l operators.coreos.com/gpu-operator-certified.nvidia-gpu-operator \
  -ojsonpath='{.items[0].metadata.annotations.alm-examples}' | jq '.[0]' \
  > scratch/nvidia-gpu-clusterpolicy.json

oc apply -f scratch/nvidia-gpu-clusterpolicy.json
```

**Dependencies:** 
- NFD Operator (must be installed and running first)

**Installation Order:** Install after NFD

---

### 1.3 GPU Sample Application (Optional)

**File:** `manifests/01/nvidia-gpu-sample-app.yaml`

**Purpose:** Test GPU functionality after operator installation.

**Resources Deployed:**

1. **Pod:** `cuda-vectoradd`
   - Namespace: `sandbox`
   - Image: `nvidia/samples:vectoradd-cuda11.2.1`
   - GPU Request: 1 GPU (`nvidia.com/gpu: 1`)
   - Restart Policy: OnFailure
   - Tolerations: Configured for GPU nodes

**Purpose:** Validation workload to verify GPU support is functioning correctly.

**Installation Order:** Deploy after ClusterPolicy is applied

---

## Layer 2: KServe Dependencies

KServe provides scalable model serving capabilities and requires three supporting operators for secure, scalable operation.

### 2.1 OpenShift Service Mesh Operator

**File:** `manifests/02/servicemesh-subscription.yaml`

**Purpose:** Provides Istio for managing secure communication between model serving components.

**Resources Deployed:**

1. **Subscription:** `servicemeshoperator`
   - Namespace: `openshift-operators` (cluster-wide)
   - Channel: `stable`
   - Source: `redhat-operators`
   - Install Plan: Automatic

**Key Features:**
- Service mesh networking
- Traffic management
- Security policies
- Observability

**Dependencies:** None within this deployment

**Installation Order:** Can be installed in parallel with other Layer 2 operators

---

### 2.2 Red Hat OpenShift Serverless Operator

**File:** `manifests/02/serverless-operator.yaml`

**Purpose:** Provides Knative Serving for serverless model deployment capabilities.

**Resources Deployed:**

1. **Namespace:** `openshift-serverless`
   - Display Name: "Red Hat OpenShift Serverless"
   - Cluster Monitoring: Enabled

2. **OperatorGroup:** `serverless-operator`
   - Cluster-scoped (`spec: {}`)

3. **Subscription:** `serverless-operator`
   - Channel: `stable`
   - Source: `redhat-operators`
   - Install Plan: Automatic

**Key Features:**
- Knative Serving
- Auto-scaling (scale-to-zero)
- Event-driven architecture
- Request-based scaling

**Dependencies:** None within this deployment

**Installation Order:** Can be installed in parallel with other Layer 2 operators

---

### 2.3 Red Hat Authorino Operator

**File:** `manifests/02/authorino-subscription.yaml`

**Purpose:** Provides authentication and authorization for secure API access.

**Resources Deployed:**

1. **Subscription:** `authorino-operator`
   - Namespace: `openshift-operators` (cluster-wide)
   - Channel: `tech-preview-v1`
   - Source: `redhat-operators`
   - Install Plan: Automatic

**Key Features:**
- API authentication
- Authorization policies
- Token validation
- Identity verification

**Note:** This operator is in tech-preview, indicating it may not be production-ready.

**Dependencies:** None within this deployment

**Installation Order:** Can be installed in parallel with other Layer 2 operators

---

## Layer 3: RHOAI Core

### 3.1 Red Hat OpenShift AI Operator

**Files:** `manifests/03/rhoai-operator.yaml`, `manifests/03/rhoai-operator-dsc.yaml`

**Purpose:** Main operator managing all AI components and services within OpenShift.

**Resources Deployed:**

1. **Namespace:** `redhat-ods-operator`
   - Display Name: "Red Hat OpenShift AI"
   - Cluster Monitoring: Enabled

2. **OperatorGroup:** `rhods-operator`
   - Scoped to: `redhat-ods-operator` namespace

3. **Subscription:** `rhods-operator`
   - Channel: `stable-2.13` (version-specific)
   - Source: `redhat-operators`
   - No explicit install plan approval (uses default)

4. **DataScienceCluster:** `default-dsc`
   - API: `datasciencecluster.opendatahub.io/v1`

**DataScienceCluster Components:**

| Component | Management State | Purpose |
|-----------|-----------------|---------|
| codeflare | Managed | Distributed workload execution framework |
| kserve | Managed | Model serving platform |
| ray | Managed | Distributed computing framework |
| kueue | Managed | Job queueing system |
| workbenches | Managed | Development environments |
| dashboard | Managed | Web UI for RHOAI |
| modelmeshserving | Managed | Alternative model serving option |
| datasciencepipelines | Managed | ML pipeline orchestration |
| trainingoperator | Removed | Not used in this configuration |

**KServe Configuration:**
- Serving Management State: Managed
- Serving Name: `knative-serving`
- Ingress Gateway Certificate: SelfSigned
- Ingress Gateway Management State: Managed

**Dependencies:** 
- All Layer 1 operators (GPU support)
- All Layer 2 operators (KServe dependencies)

**Installation Order:** Must be installed last

---

## Namespace Organization

The deployment uses the following namespace strategy:

| Namespace | Purpose | Monitoring |
|-----------|---------|------------|
| `openshift-nfd` | NFD operator and components | Enabled |
| `nvidia-gpu-operator` | NVIDIA GPU operator and drivers | Enabled |
| `openshift-operators` | Cluster-wide operators (Service Mesh, Authorino) | Default |
| `openshift-serverless` | Serverless operator and Knative | Enabled |
| `redhat-ods-operator` | RHOAI operator | Enabled |
| `sandbox` | Testing/sample workloads | N/A |

**Cluster Monitoring:** Most namespaces have cluster monitoring enabled to integrate with OpenShift's monitoring stack.

---

## Resource Requirements

### Operator Subscriptions

All operators use automatic install plan approval, enabling hands-off updates within their respective channels.

### GPU Resources

- NFD Instance runs as DaemonSet on all nodes
- GPU drivers deployed to GPU-enabled nodes only
- Sample workload requires 1 GPU

### Network Resources

- Service Mesh requires ingress/egress configuration
- KServe uses Istio for traffic management
- Knative Serving creates routes for model endpoints

---

## Installation Dependencies Graph

```
1. NFD Operator
   └─> NFD Instance
       └─> NVIDIA GPU Operator
           └─> NVIDIA ClusterPolicy
               └─> (Optional) GPU Sample App

2. Service Mesh Operator ─┐
   Serverless Operator ───┼─> RHOAI Operator
   Authorino Operator ────┘    └─> DataScienceCluster
```

**Critical Path:**
1. Layer 1 must be fully deployed before Layer 3
2. Layer 2 must be deployed before Layer 3
3. Layer 2 components can be deployed in parallel
4. RHOAI Operator must be running before applying DataScienceCluster

---

## Security Considerations

### Certificate Management
- KServe uses self-signed certificates (production deployments should use proper CA)
- Service Mesh provides mTLS between services

### Authentication
- Authorino provides API authentication
- Service Mesh provides service-to-service authentication

### Authorization
- OperatorGroups limit operator scope to specific namespaces
- RBAC controlled by OpenShift

### Image Sources
- All operators from Red Hat catalogs (`redhat-operators`, `certified-operators`)
- NFD instance uses official Red Hat registry image
- Sample workload uses NVIDIA official image

---

## Monitoring and Observability

### Enabled Monitoring
- All primary namespaces have cluster monitoring enabled
- Integrates with OpenShift monitoring stack
- Prometheus metrics available

### Service Mesh Observability
- Distributed tracing via Jaeger
- Service graph visualization
- Request metrics and logs

---

## Configuration Patterns

### Common Patterns
1. **Namespace + OperatorGroup + Subscription:** Standard operator installation
2. **Automatic Install Plans:** Hands-off operator management
3. **Stable Channels:** Production-ready releases (except Authorino)
4. **Red Hat Operators Source:** Official, supported operators

### Custom Resource Instances
- NFD Instance: Hardware detection configuration
- ClusterPolicy: GPU driver configuration
- DataScienceCluster: RHOAI component management

---

## Deployment Validation

### NFD Validation
```bash
oc get pods -n openshift-nfd -w
```

### GPU Operator Validation
```bash
oc get pods -n nvidia-gpu-operator
oc get nodes -l nvidia.com/gpu.present=true
```

### GPU Functionality Test
```bash
oc logs cuda-vectoradd -n sandbox
```

### RHOAI Validation
- Verify operator pods are running
- Check DataScienceCluster status
- Access RHOAI dashboard

---

## Deployment Recommendations

### Best Practices
1. **Sequential Installation:** Follow the layer-based approach strictly
2. **Validation Between Layers:** Verify each layer before proceeding
3. **GPU Node Preparation:** Ensure GPU nodes are available and labeled
4. **Resource Planning:** Adequate cluster resources for all components
5. **Production Certificates:** Replace self-signed certificates in production

### Troubleshooting
1. Check operator pod logs in respective namespaces
2. Verify ClusterServiceVersion (CSV) status
3. Review InstallPlan status for blocked installations
4. Check node labels for GPU detection
5. Validate network connectivity between components

### Scaling Considerations
- GPU resources are node-constrained
- Model serving scales based on Knative configuration
- Consider node autoscaling for dynamic workloads

---

## Summary

This deployment creates a complete RHOAI environment with:
- **6 operators** across 3 functional layers
- **5 dedicated namespaces** with cluster monitoring
- **Full GPU support** for AI workloads
- **Scalable model serving** via KServe and Knative
- **Secure communication** via Service Mesh and Authorino
- **8 managed AI components** in the DataScienceCluster

The architecture follows OpenShift operator patterns and integrates tightly with cluster monitoring, networking, and security features. The deployment is designed for running GPU-accelerated AI models with the vLLM ServingRuntime for KServe.
