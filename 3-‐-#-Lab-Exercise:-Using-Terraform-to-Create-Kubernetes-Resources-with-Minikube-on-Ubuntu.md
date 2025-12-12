## Overview
In this lab, you will learn how to use Terraform to manage Kubernetes resources using Minikube on Ubuntu. You'll create a Terraform configuration that deploys a Kubernetes pod and service running an nginx web application.

## Prerequisites
- Ubuntu Linux system (18.04 or later)
- Terraform installed (see lab-terraform-install-guide.md)
- At least 2 CPUs and 2GB of RAM available
- Basic understanding of command line
- Text editor (nano, vim, or VS Code)

## Lab Duration
Approximately 45-60 minutes

---

## Step 1: Install kubectl

kubectl is the Kubernetes command-line tool needed to interact with your cluster.

```bash
# Download the latest kubectl binary
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Make it executable
chmod +x kubectl

# Move it to system path
sudo mv kubectl /usr/local/bin/

# Verify installation
kubectl version --client
```

---

## Step 2: Install Docker

Minikube requires a container runtime. Install Docker:

```bash
# Update package index
sudo apt update

# Install Docker
sudo apt install -y docker.io

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add your user to docker group
sudo usermod -aG docker $USER

# Log out and log back in for group membership to take effect
```

Verify Docker is running:

```bash
docker --version
sudo systemctl status docker
```

---

## Step 3: Install Minikube

Download and install Minikube:

```bash
# Download Minikube binary
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

# Install Minikube
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Verify installation
minikube version
```

---

## Step 4: Start Minikube

Start a local Kubernetes cluster:

```bash
# Start Minikube with Docker driver
minikube start --driver=docker

# This may take 3-5 minutes on first run
```

**Expected Output:**
- Minikube will download the Kubernetes ISO
- Start the cluster
- Configure kubectl to use the minikube cluster

Verify the cluster is running:

```bash
minikube status
kubectl cluster-info
kubectl get nodes
```

---

## Step 5: Create Project Directory

Create a dedicated directory for this lab:

```bash
mkdir ~/terraform-k8s-lab
cd ~/terraform-k8s-lab
```

---

## Step 6: Create Terraform Configuration File

Create the main Terraform configuration file:

```bash
nano main.tf
```

Add the following configuration:

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.23.0"
    }
  }
}

provider "kubernetes" {
  config_path    = "~/.kube/config"
  config_context = "minikube"
}

# Create a namespace
resource "kubernetes_namespace" "terraform_demo" {
  metadata {
    name = "terraform-demo"
  }
}

# Create a deployment with nginx
resource "kubernetes_deployment" "nginx" {
  metadata {
    name      = "nginx-deployment"
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
    labels = {
      app = "nginx"
    }
  }

  spec {
    replicas = 2

    selector {
      match_labels = {
        app = "nginx"
      }
    }

    template {
      metadata {
        labels = {
          app = "nginx"
        }
      }

      spec {
        container {
          image = "nginx:1.25"
          name  = "nginx"

          port {
            container_port = 80
          }

          resources {
            limits = {
              cpu    = "500m"
              memory = "512Mi"
            }
            requests = {
              cpu    = "250m"
              memory = "256Mi"
            }
          }
        }
      }
    }
  }
}

# Create a service to expose the deployment
resource "kubernetes_service" "nginx" {
  metadata {
    name      = "nginx-service"
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
  }

  spec {
    selector = {
      app = kubernetes_deployment.nginx.spec[0].template[0].metadata[0].labels.app
    }

    port {
      port        = 80
      target_port = 80
      node_port   = 30080
    }

    type = "NodePort"
  }
}
```

Save and exit (Ctrl+O, Enter, Ctrl+X in nano).

---

## Step 7: Initialize Terraform

Initialize Terraform to download the Kubernetes provider:

```bash
terraform init
```

**Expected Output:**
- Terraform will download the Kubernetes provider plugin
- You should see "Terraform has been successfully initialized!"

---

## Step 8: Validate the Configuration

Check if your configuration is valid:

```bash
terraform validate
```

**Expected Output:**
```
Success! The configuration is valid.
```

---

## Step 9: Plan the Deployment

Preview what Terraform will create:

```bash
terraform plan
```

**Expected Output:**
- Shows that Terraform will create 3 resources:
  - kubernetes_namespace.terraform_demo
  - kubernetes_deployment.nginx
  - kubernetes_service.nginx

Review the plan carefully.

---

## Step 10: Apply the Configuration

Deploy the Kubernetes resources:

```bash
terraform apply
```

- Type `yes` when prompted
- Terraform will create the namespace, deployment, and service

**Expected Output:**
```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

---

## Step 11: Verify the Deployment

### Check Terraform State

View the resources managed by Terraform:

```bash
terraform show
```

### Check Kubernetes Resources

Verify the namespace:

```bash
kubectl get namespaces
```

Verify the deployment:

```bash
kubectl get deployments -n terraform-demo
kubectl get pods -n terraform-demo
```

Verify the service:

```bash
kubectl get services -n terraform-demo
```

Get detailed pod information:

```bash
kubectl describe pods -n terraform-demo
```

---

## Step 12: Access the Application

### Option 1: Using Minikube Service

Get the service URL:

```bash
minikube service nginx-service -n terraform-demo --url
```

Access the application:

```bash
curl $(minikube service nginx-service -n terraform-demo --url)
```

### Option 2: Using kubectl Port Forward

Forward a local port to the service:

```bash
kubectl port-forward -n terraform-demo service/nginx-service 8080:80
```

In another terminal, test the connection:

```bash
curl http://localhost:8080
```

You should see the nginx welcome page HTML.

---

## Step 13: Create Pod Resource (Alternative Approach)

Create a new file `pod.tf` for a standalone pod:

```bash
nano pod.tf
```

Add the following configuration:

```hcl
# Create a standalone pod
resource "kubernetes_pod" "nginx_standalone" {
  metadata {
    name      = "nginx-pod"
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
    labels = {
      app  = "nginx-standalone"
      tier = "frontend"
    }
  }

  spec {
    container {
      image = "nginx:1.25"
      name  = "nginx"

      port {
        container_port = 80
      }

      env {
        name  = "ENVIRONMENT"
        value = "development"
      }

      liveness_probe {
        http_get {
          path = "/"
          port = 80
        }
        initial_delay_seconds = 10
        period_seconds        = 5
      }
    }
  }
}

# Create a service for the standalone pod
resource "kubernetes_service" "nginx_standalone" {
  metadata {
    name      = "nginx-standalone-service"
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
  }

  spec {
    selector = {
      app = "nginx-standalone"
    }

    port {
      port        = 80
      target_port = 80
    }

    type = "ClusterIP"
  }
}
```

Apply the changes:

```bash
terraform apply
```

Verify the new pod:

```bash
kubectl get pods -n terraform-demo
kubectl describe pod nginx-pod -n terraform-demo
```

---

## Step 14: Add Variables

Create `variables.tf`:

```bash
nano variables.tf
```

Add the following content:

```hcl
variable "namespace_name" {
  description = "Name of the Kubernetes namespace"
  type        = string
  default     = "terraform-demo"
}

variable "deployment_name" {
  description = "Name of the deployment"
  type        = string
  default     = "nginx-deployment"
}

variable "replicas" {
  description = "Number of replicas"
  type        = number
  default     = 2
}

variable "nginx_image" {
  description = "Docker image for nginx"
  type        = string
  default     = "nginx:1.25"
}

variable "service_port" {
  description = "Service port"
  type        = number
  default     = 80
}

variable "node_port" {
  description = "NodePort for external access"
  type        = number
  default     = 30080
}
```

Update `main.tf` to use variables (update relevant sections):

```hcl
resource "kubernetes_namespace" "terraform_demo" {
  metadata {
    name = var.namespace_name
  }
}

resource "kubernetes_deployment" "nginx" {
  metadata {
    name      = var.deployment_name
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
    labels = {
      app = "nginx"
    }
  }

  spec {
    replicas = var.replicas
    
    # ... rest of configuration
  }
}
```

---

## Step 15: Add Outputs

Create `outputs.tf`:

```bash
nano outputs.tf
```

Add the following content:

```hcl
output "namespace_name" {
  description = "Name of the created namespace"
  value       = kubernetes_namespace.terraform_demo.metadata[0].name
}

output "deployment_name" {
  description = "Name of the deployment"
  value       = kubernetes_deployment.nginx.metadata[0].name
}

output "service_name" {
  description = "Name of the service"
  value       = kubernetes_service.nginx.metadata[0].name
}

output "service_type" {
  description = "Type of the service"
  value       = kubernetes_service.nginx.spec[0].type
}

output "node_port" {
  description = "NodePort for external access"
  value       = kubernetes_service.nginx.spec[0].port[0].node_port
}
```

Apply to see outputs:

```bash
terraform apply
terraform output
```

---

## Step 16: Scale the Deployment

Scale the deployment using Terraform variables:

```bash
terraform apply -var="replicas=4"
```

Verify the scaling:

```bash
kubectl get pods -n terraform-demo -w
```

You should see 4 pods running. Press Ctrl+C to stop watching.

---

## Step 17: Create a ConfigMap

Create `configmap.tf`:

```bash
nano configmap.tf
```

Add the following:

```hcl
resource "kubernetes_config_map" "nginx_config" {
  metadata {
    name      = "nginx-config"
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
  }

  data = {
    "nginx.conf" = <<-EOT
      events {
        worker_connections 1024;
      }
      
      http {
        server {
          listen 80;
          location / {
            return 200 "Hello from Terraform-managed Kubernetes!\n";
            add_header Content-Type text/plain;
          }
        }
      }
    EOT
  }
}
```

Apply the changes:

```bash
terraform apply
```

Verify the ConfigMap:

```bash
kubectl get configmap -n terraform-demo
kubectl describe configmap nginx-config -n terraform-demo
```

---

## Step 18: Create a Secret

Create `secret.tf`:

```bash
nano secret.tf
```

Add the following:

```hcl
resource "kubernetes_secret" "app_secret" {
  metadata {
    name      = "app-secret"
    namespace = kubernetes_namespace.terraform_demo.metadata[0].name
  }

  data = {
    username = base64encode("admin")
    password = base64encode("terraform123")
  }

  type = "Opaque"
}
```

Apply the changes:

```bash
terraform apply
```

Verify the secret:

```bash
kubectl get secrets -n terraform-demo
kubectl describe secret app-secret -n terraform-demo
```

---

## Step 19: View Terraform State

List all resources in the state:

```bash
terraform state list
```

Show details of a specific resource:

```bash
terraform state show kubernetes_deployment.nginx
```

---

## Step 20: Monitor Pod Logs

View logs from your pods:

```bash
# Get pod names
kubectl get pods -n terraform-demo

# View logs from a specific pod (replace POD_NAME)
kubectl logs -n terraform-demo <POD_NAME>

# Follow logs in real-time
kubectl logs -n terraform-demo <POD_NAME> -f

# View logs from all pods with a label
kubectl logs -n terraform-demo -l app=nginx
```

---

## Step 21: Execute Commands in Pods

Execute commands inside a running pod:

```bash
# Get a shell in a pod (replace POD_NAME)
kubectl exec -n terraform-demo -it <POD_NAME> -- /bin/bash

# Run a single command
kubectl exec -n terraform-demo <POD_NAME> -- nginx -v

# Exit the shell
exit
```

---

## Step 22: Access Kubernetes Dashboard (Optional)

Enable and access the Kubernetes dashboard:

```bash
# Enable dashboard addon
minikube addons enable dashboard

# Access the dashboard
minikube dashboard
```

This will open the dashboard in your default browser where you can see all your resources.

---

## Step 23: Create Multiple Environments

Create `terraform.tfvars` for development:

```bash
nano terraform.tfvars
```

Add:

```hcl
namespace_name  = "dev-environment"
deployment_name = "nginx-dev"
replicas        = 2
node_port       = 30081
```

Create another file for production:

```bash
nano production.tfvars
```

Add:

```hcl
namespace_name  = "prod-environment"
deployment_name = "nginx-prod"
replicas        = 4
node_port       = 30082
```

Apply with specific variable file:

```bash
terraform apply -var-file="production.tfvars"
```

---

## Step 24: Import Existing Resources (Optional)

If you have existing Kubernetes resources, you can import them:

```bash
# Example: Import an existing namespace
terraform import kubernetes_namespace.existing default

# Import an existing service
terraform import kubernetes_service.existing default/kubernetes
```

---

## Step 25: Cleanup

Destroy all Terraform-managed resources:

```bash
terraform destroy
```

Type `yes` when prompted.

Verify resources are deleted:

```bash
kubectl get all -n terraform-demo
```

Stop Minikube (optional):

```bash
minikube stop
```

Delete Minikube cluster (optional):

```bash
minikube delete
```

---

## Common Issues and Troubleshooting

### Issue 1: Minikube Won't Start

**Error:** `Exiting due to GUEST_MISSING_CONNTRACK`

**Solution:**
```bash
sudo apt install -y conntrack
minikube start --driver=docker
```

### Issue 2: Permission Denied for Docker

**Error:** `permission denied while trying to connect to Docker`

**Solution:**
```bash
sudo usermod -aG docker $USER
# Log out and back in
```

### Issue 3: Unable to Connect to Minikube Cluster

**Error:** `Unable to connect to the server`

**Solution:**
```bash
minikube status
kubectl config use-context minikube
kubectl config current-context
```

### Issue 4: Pods Stuck in Pending State

**Solution:**
```bash
# Check pod events
kubectl describe pod <POD_NAME> -n terraform-demo

# Check node resources
kubectl top nodes

# Check if there are sufficient resources
minikube ssh
free -h
```

### Issue 5: ImagePullBackOff Error

**Solution:**
```bash
# Check pod events for details
kubectl describe pod <POD_NAME> -n terraform-demo

# Verify image name is correct
# Check if Minikube can access the registry
```

---

## Key Concepts Learned

1. **Minikube:** Local Kubernetes cluster for development and testing
2. **Terraform Kubernetes Provider:** Infrastructure as Code for Kubernetes
3. **Kubernetes Resources:**
   - Namespaces for resource isolation
   - Deployments for managing replicated pods
   - Services for exposing applications
   - Pods as the smallest deployable units
   - ConfigMaps for configuration data
   - Secrets for sensitive information
4. **Service Types:**
   - ClusterIP (internal access only)
   - NodePort (external access via node port)
5. **State Management:** Tracking Kubernetes resources with Terraform
6. **Scaling:** Adjusting replica counts dynamically

---

## Additional Exercises

### Exercise 1: Deploy Different Application
Deploy a different containerized application (e.g., Apache, Redis, PostgreSQL).

### Exercise 2: Create LoadBalancer Service
Modify the service to use LoadBalancer type (works with `minikube tunnel`).

### Exercise 3: Add Resource Limits
Experiment with different CPU and memory limits for containers.

### Exercise 4: Create Ingress
Create an Ingress resource to route traffic to multiple services.

### Exercise 5: Persistent Storage
Add a PersistentVolumeClaim and mount it to your pods.

### Exercise 6: Multiple Containers in Pod
Create a pod with multiple containers (sidecar pattern).

---

## Best Practices

1. **Use Namespaces:** Isolate resources by environment or team
2. **Set Resource Limits:** Prevent resource exhaustion
3. **Use Labels:** Organize and select resources effectively
4. **Health Checks:** Implement liveness and readiness probes
5. **ConfigMaps/Secrets:** Externalize configuration
6. **Version Control:** Keep Terraform configs in Git
7. **State Management:** Consider remote state for team collaboration

---

## Useful Commands Reference

### Minikube Commands
```bash
minikube start           # Start cluster
minikube stop            # Stop cluster
minikube delete          # Delete cluster
minikube status          # Check cluster status
minikube dashboard       # Open dashboard
minikube service <name>  # Get service URL
minikube ssh             # SSH into node
minikube logs            # View logs
```

### kubectl Commands
```bash
kubectl get pods -n <namespace>              # List pods
kubectl get services -n <namespace>          # List services
kubectl get deployments -n <namespace>       # List deployments
kubectl describe pod <name> -n <namespace>   # Pod details
kubectl logs <pod-name> -n <namespace>       # View logs
kubectl exec -it <pod-name> -- /bin/bash     # Shell access
kubectl delete pod <name> -n <namespace>     # Delete pod
kubectl scale deployment <name> --replicas=3 # Scale deployment
```

### Terraform Commands
```bash
terraform init           # Initialize project
terraform validate       # Validate configuration
terraform plan           # Preview changes
terraform apply          # Apply changes
terraform destroy        # Destroy resources
terraform output         # Show outputs
terraform state list     # List state resources
terraform fmt            # Format files
```

---

## Next Steps

- Learn about Helm charts for Kubernetes package management
- Explore Terraform modules for reusable Kubernetes configurations
- Study Kubernetes networking concepts (NetworkPolicies, Ingress)
- Learn about StatefulSets for stateful applications
- Explore Kubernetes operators and custom resources
- Set up monitoring with Prometheus and Grafana
- Implement CI/CD pipelines with Terraform and Kubernetes

---

## Resources

- [Terraform Kubernetes Provider Documentation](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs)
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [HashiCorp Learn - Terraform Kubernetes](https://learn.hashicorp.com/tutorials/terraform/kubernetes-provider)

---

## Lab Completion Checklist

- [ ] Minikube installed and started successfully
- [ ] kubectl configured and working
- [ ] Terraform initialized with Kubernetes provider
- [ ] Created namespace with Terraform
- [ ] Deployed nginx deployment (2 replicas)
- [ ] Created and exposed service (NodePort)
- [ ] Verified pods are running
- [ ] Successfully accessed the application
- [ ] Created standalone pod
- [ ] Implemented variables and outputs
- [ ] Created ConfigMap and Secret
- [ ] Scaled deployment to 4 replicas
- [ ] Viewed logs and executed commands in pods
- [ ] Successfully destroyed all resources
- [ ] Understood Kubernetes and Terraform integration

**Congratulations!** You have completed the Terraform Kubernetes lab exercise with Minikube.
