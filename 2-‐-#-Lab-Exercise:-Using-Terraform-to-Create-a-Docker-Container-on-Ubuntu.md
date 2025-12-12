# Lab Exercise: Using Terraform to Create a Docker Container on Ubuntu

## Overview
In this lab, you will learn how to use Terraform to manage Docker containers on Ubuntu. You'll create a simple Terraform configuration that deploys a Docker container running nginx web server.

## Prerequisites
- Ubuntu Linux system (18.04 or later)
- Terraform installed (see lab-terraform-install-guide.md)
- Docker installed
- Basic understanding of command line
- Text editor (nano, vim, or VS Code)

## Lab Duration
Approximately 30-45 minutes

---

## Step 1: Install Docker

If Docker is not already installed on your Ubuntu system, install it:

```bash
# Update package index
sudo apt update

# Install required packages
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Add Docker repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Update package index again
sudo apt update

# Install Docker
sudo apt install -y docker-ce

# Add your user to the docker group (to run docker without sudo)
sudo usermod -aG docker $USER

# Log out and log back in for group membership to take effect
```

Verify Docker installation:

```bash
docker --version
```

---

## Step 2: Create a Project Directory

Create a dedicated directory for this lab:

```bash
mkdir ~/terraform-docker-lab
cd ~/terraform-docker-lab
```

---

## Step 3: Create Terraform Configuration File

Create a file named `main.tf`:

```bash
nano main.tf
```

Add the following Terraform configuration:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

# Pull the nginx Docker image
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

# Create a Docker container
resource "docker_container" "nginx_container" {
  image = docker_image.nginx.image_id
  name  = "terraform-nginx"
  
  ports {
    internal = 80
    external = 8080
  }
  
  env = [
    "NGINX_HOST=localhost",
    "NGINX_PORT=80"
  ]
}
```

Save and exit (Ctrl+O, Enter, Ctrl+X in nano).

---

## Step 4: Initialize Terraform

Initialize Terraform to download the required Docker provider:

```bash
terraform init
```

**Expected Output:**
- Terraform will download the Docker provider plugin
- You should see "Terraform has been successfully initialized!"

---

## Step 5: Validate the Configuration

Check if your configuration is valid:

```bash
terraform validate
```

**Expected Output:**
```
Success! The configuration is valid.
```

---

## Step 6: Plan the Deployment

Preview what Terraform will create:

```bash
terraform plan
```

**Expected Output:**
- Shows that Terraform will create 2 resources:
  - docker_image.nginx
  - docker_container.nginx_container

Review the plan carefully to ensure it matches your expectations.

---

## Step 7: Apply the Configuration

Deploy the Docker container:

```bash
terraform apply
```

- Type `yes` when prompted to confirm
- Terraform will pull the nginx image and create the container

**Expected Output:**
```
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

---

## Step 8: Verify the Deployment

### Check Terraform State

View the resources managed by Terraform:

```bash
terraform show
```

### Check Docker Container

Verify the container is running:

```bash
docker ps
```

You should see a container named "terraform-nginx" running.

### Test the Web Server

Test the nginx server in your browser or using curl:

```bash
curl http://localhost:8080
```

You should see the default nginx welcome page HTML.

---

## Step 9: Inspect Terraform State

View the Terraform state file:

```bash
terraform state list
```

**Expected Output:**
```
docker_container.nginx_container
docker_image.nginx
```

Get detailed information about a specific resource:

```bash
terraform state show docker_container.nginx_container
```

---

## Step 10: Modify the Configuration (Optional)

Let's modify the container to change the external port.

Edit `main.tf` and change the external port from 8080 to 9090:

```hcl
  ports {
    internal = 80
    external = 9090  # Changed from 8080
  }
```

Apply the changes:

```bash
terraform apply
```

Terraform will destroy and recreate the container with the new port.

Test the new port:

```bash
curl http://localhost:9090
```

---

## Step 11: Add Output Variables

Create a file named `outputs.tf`:

```bash
nano outputs.tf
```

Add the following content:

```hcl
output "container_id" {
  description = "ID of the Docker container"
  value       = docker_container.nginx_container.id
}

output "container_name" {
  description = "Name of the Docker container"
  value       = docker_container.nginx_container.name
}

output "image_id" {
  description = "ID of the Docker image"
  value       = docker_image.nginx.image_id
}
```

Apply to see the outputs:

```bash
terraform apply
```

The outputs will be displayed at the end. You can also view them anytime:

```bash
terraform output
```

---

## Step 12: Add Variables

Create a file named `variables.tf`:

```bash
nano variables.tf
```

Add the following content:

```hcl
variable "container_name" {
  description = "Name of the Docker container"
  type        = string
  default     = "terraform-nginx"
}

variable "external_port" {
  description = "External port for the container"
  type        = number
  default     = 8080
}

variable "image_name" {
  description = "Docker image name"
  type        = string
  default     = "nginx:latest"
}
```

Update `main.tf` to use these variables:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name         = var.image_name
  keep_locally = false
}

resource "docker_container" "nginx_container" {
  image = docker_image.nginx.image_id
  name  = var.container_name
  
  ports {
    internal = 80
    external = var.external_port
  }
}
```

Apply with custom variables:

```bash
terraform apply -var="container_name=my-nginx" -var="external_port=8888"
```

---

## Step 13: Create Multiple Containers

Update `main.tf` to create multiple containers using `count`:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

resource "docker_container" "nginx_container" {
  count = 3
  image = docker_image.nginx.image_id
  name  = "terraform-nginx-${count.index + 1}"
  
  ports {
    internal = 80
    external = 8080 + count.index
  }
}
```

Apply the configuration:

```bash
terraform apply
```

This will create 3 nginx containers on ports 8080, 8081, and 8082.

Verify all containers:

```bash
docker ps
curl http://localhost:8080
curl http://localhost:8081
curl http://localhost:8082
```

---

## Step 14: View Terraform Graph

Visualize the dependency graph:

```bash
terraform graph
```

To create a visual diagram (requires Graphviz):

```bash
# Install Graphviz
sudo apt install -y graphviz

# Generate diagram
terraform graph | dot -Tpng > graph.png
```

---

## Step 15: Cleanup

When you're done with the lab, destroy all resources:

```bash
terraform destroy
```

- Type `yes` when prompted
- All Docker containers and images managed by Terraform will be removed

Verify cleanup:

```bash
docker ps -a | grep terraform
```

---

## Common Issues and Troubleshooting

### Issue 1: Permission Denied for Docker Socket

**Error:** `permission denied while trying to connect to the Docker daemon socket`

**Solution:**
```bash
sudo usermod -aG docker $USER
# Log out and log back in
```

### Issue 2: Port Already in Use

**Error:** `Bind for 0.0.0.0:8080 failed: port is already allocated`

**Solution:** Change the external port in your configuration or stop the process using that port.

### Issue 3: Docker Provider Not Found

**Error:** `Could not find provider docker`

**Solution:** Run `terraform init` to download the provider.

---

## Key Concepts Learned

1. **Terraform Providers:** Used the Docker provider to manage Docker resources
2. **Resources:** Created docker_image and docker_container resources
3. **Variables:** Used input variables for flexible configuration
4. **Outputs:** Displayed important information after deployment
5. **State Management:** Terraform tracks resource state in terraform.tfstate
6. **Count Meta-Argument:** Created multiple similar resources
7. **Apply/Destroy Lifecycle:** Managed the full lifecycle of infrastructure

---

## Additional Exercises

### Exercise 1: Deploy a Different Application
Modify the configuration to deploy a different container (e.g., apache, postgres, redis).

### Exercise 2: Add Health Checks
Add health check configuration to the container.

### Exercise 3: Use for_each Instead of Count
Refactor the multiple containers example to use `for_each` instead of `count`.

### Exercise 4: Add Environment Variables
Configure the container with custom environment variables from a variables file.

---

## Next Steps

- Explore Terraform modules for reusable configurations
- Learn about remote state management
- Try deploying more complex multi-container applications
- Integrate with Docker Compose configurations
- Use Terraform workspaces for managing different environments

---

## Resources

- [Terraform Docker Provider Documentation](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs)
- [Docker Documentation](https://docs.docker.com/)
- [Terraform Documentation](https://www.terraform.io/docs)
- [HashiCorp Learn - Terraform Docker](https://learn.hashicorp.com/tutorials/terraform/docker-build)

---

## Lab Completion Checklist

- [ ] Docker installed and verified
- [ ] Terraform initialized successfully
- [ ] Created main.tf configuration file
- [ ] Deployed nginx container with Terraform
- [ ] Verified container is running and accessible
- [ ] Created and used variables
- [ ] Created and viewed outputs
- [ ] Created multiple containers using count
- [ ] Successfully destroyed all resources
- [ ] Understood Terraform state management

**Congratulations!** You have completed the Terraform Docker lab exercise.
