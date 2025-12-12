## Overview
In this lab, you will learn how to use Terraform to create an EC2 instance on AWS using free-tier eligible resources. You'll configure networking, security groups, and connect to your instance via SSH.

## Prerequisites
- AWS account with free tier eligibility
- Terraform installed (see lab-terraform-install-guide.md)
- AWS CLI installed and configured with credentials
- Basic understanding of AWS services
- Text editor (nano, vim, or VS Code)
- SSH client installed

## Lab Duration
Approximately 45-60 minutes

## Cost Warning
This lab uses free-tier eligible resources. However, ensure you destroy resources after completion to avoid any charges.

---

## Step 1: Verify AWS CLI Configuration

Ensure your AWS CLI is configured with credentials:

```bash
# Check AWS CLI version
aws --version

# Verify your AWS credentials are configured
aws sts get-caller-identity
```

**Expected Output:**
```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-username"
}
```

If not configured, run:

```bash
aws configure
```

Enter your:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., us-east-1)
- Default output format (json)

---

## Step 2: Create Project Directory

Create a dedicated directory for this lab:

```bash
mkdir ~/terraform-ec2-lab
cd ~/terraform-ec2-lab
```

---

## Step 3: Create SSH Key Pair

Generate an SSH key pair for connecting to your EC2 instance:

```bash
# Generate SSH key pair
ssh-keygen -t rsa -b 4096 -f ~/.ssh/terraform-ec2-key -N ""

# Verify keys were created
ls -l ~/.ssh/terraform-ec2-key*
```

---

## Step 4: Create Terraform Configuration Files

### Create main.tf

Create the main configuration file:

```bash
nano main.tf
```

Add the following content:

```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# Get the latest Amazon Linux 2023 AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Create a VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "terraform-vpc"
  }
}

# Create an Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "terraform-igw"
  }
}

# Create a public subnet
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = true

  tags = {
    Name = "terraform-public-subnet"
  }
}

# Get available availability zones
data "aws_availability_zones" "available" {
  state = "available"
}

# Create a route table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "terraform-public-rt"
  }
}

# Associate route table with subnet
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# Create security group
resource "aws_security_group" "ec2_sg" {
  name        = "terraform-ec2-sg"
  description = "Security group for EC2 instance"
  vpc_id      = aws_vpc.main.id

  # SSH access
  ingress {
    description = "SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # HTTP access
  ingress {
    description = "HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # HTTPS access
  ingress {
    description = "HTTPS from anywhere"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Outbound internet access
  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "terraform-ec2-sg"
  }
}

# Create key pair
resource "aws_key_pair" "ec2_key" {
  key_name   = "terraform-ec2-key"
  public_key = file("~/.ssh/terraform-ec2-key.pub")

  tags = {
    Name = "terraform-ec2-key"
  }
}

# Create EC2 instance
resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = var.instance_type
  key_name              = aws_key_pair.ec2_key.key_name
  vpc_security_group_ids = [aws_security_group.ec2_sg.id]
  subnet_id             = aws_subnet.public.id

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y httpd
              systemctl start httpd
              systemctl enable httpd
              echo "<h1>Hello from Terraform EC2 Instance</h1>" > /var/www/html/index.html
              echo "<p>Instance ID: $(ec2-metadata --instance-id | cut -d ' ' -f 2)</p>" >> /var/www/html/index.html
              echo "<p>Availability Zone: $(ec2-metadata --availability-zone | cut -d ' ' -f 2)</p>" >> /var/www/html/index.html
              EOF

  root_block_device {
    volume_size = 8
    volume_type = "gp3"
    encrypted   = true
    
    tags = {
      Name = "terraform-ec2-root-volume"
    }
  }

  tags = {
    Name        = "terraform-ec2-instance"
    Environment = "development"
    ManagedBy   = "terraform"
  }
}
```

Save and exit.

---

## Step 5: Create Variables File

Create `variables.tf`:

```bash
nano variables.tf
```

Add the following content:

```hcl
variable "aws_region" {
  description = "AWS region to deploy resources"
  type        = string
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type (free tier eligible)"
  type        = string
  default     = "t2.micro"
  
  validation {
    condition     = contains(["t2.micro", "t3.micro"], var.instance_type)
    error_message = "Instance type must be free-tier eligible (t2.micro or t3.micro)."
  }
}

variable "project_name" {
  description = "Project name for resource tagging"
  type        = string
  default     = "terraform-ec2-lab"
}
```

Save and exit.

---

## Step 6: Create Outputs File

Create `outputs.tf`:

```bash
nano outputs.tf
```

Add the following content:

```hcl
output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}

output "instance_public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.web.public_ip
}

output "instance_public_dns" {
  description = "Public DNS name of the EC2 instance"
  value       = aws_instance.web.public_dns
}

output "instance_az" {
  description = "Availability Zone of the EC2 instance"
  value       = aws_instance.web.availability_zone
}

output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "security_group_id" {
  description = "ID of the security group"
  value       = aws_security_group.ec2_sg.id
}

output "ssh_connection_command" {
  description = "Command to SSH into the instance"
  value       = "ssh -i ~/.ssh/terraform-ec2-key ec2-user@${aws_instance.web.public_ip}"
}

output "web_url" {
  description = "URL to access the web server"
  value       = "http://${aws_instance.web.public_ip}"
}
```

Save and exit.

---

## Step 7: Initialize Terraform

Initialize Terraform to download the AWS provider:

```bash
terraform init
```

**Expected Output:**
- Terraform will download the AWS provider plugin
- You should see "Terraform has been successfully initialized!"

---

## Step 8: Validate Configuration

Validate your Terraform configuration:

```bash
terraform validate
```

**Expected Output:**
```
Success! The configuration is valid.
```

---

## Step 9: Format Configuration Files

Format your Terraform files for consistency:

```bash
terraform fmt
```

---

## Step 10: Plan the Deployment

Preview what Terraform will create:

```bash
terraform plan
```

**Expected Output:**
- Shows that Terraform will create approximately 10 resources:
  - VPC
  - Internet Gateway
  - Subnet
  - Route Table and Association
  - Security Group
  - Key Pair
  - EC2 Instance

Review the plan carefully, especially:
- Instance type is t2.micro (free tier)
- Region is correct
- AMI is Amazon Linux 2023

---

## Step 11: Apply the Configuration

Deploy the infrastructure:

```bash
terraform apply
```

- Type `yes` when prompted
- Deployment will take 2-3 minutes

**Expected Output:**
```
Apply complete! Resources: 10 added, 0 changed, 0 destroyed.

Outputs:

instance_id = "i-0abcd1234efgh5678"
instance_public_ip = "18.234.56.78"
instance_public_dns = "ec2-18-234-56-78.compute-1.amazonaws.com"
ssh_connection_command = "ssh -i ~/.ssh/terraform-ec2-key ec2-user@18.234.56.78"
web_url = "http://18.234.56.78"
```

---

## Step 12: Verify Resources in AWS Console

Log into AWS Management Console and verify:

1. **EC2 Dashboard:**
   - Navigate to EC2 > Instances
   - Find instance named "terraform-ec2-instance"
   - Status should be "Running"

2. **VPC Dashboard:**
   - Navigate to VPC
   - Find VPC named "terraform-vpc"

3. **Security Groups:**
   - Check security group "terraform-ec2-sg"
   - Verify inbound rules for SSH, HTTP, HTTPS

---

## Step 13: Connect to EC2 Instance via SSH

Connect to your instance using SSH:

```bash
# Set correct permissions on private key
chmod 400 ~/.ssh/terraform-ec2-key

# SSH into the instance (use the output from terraform)
ssh -i ~/.ssh/terraform-ec2-key ec2-user@<PUBLIC_IP>
```

Or use the provided output:

```bash
terraform output -raw ssh_connection_command | bash
```

Once connected, verify:

```bash
# Check OS version
cat /etc/os-release

# Check if Apache is running
sudo systemctl status httpd

# Check web content
curl localhost
```

Exit the SSH session:

```bash
exit
```

---

## Step 14: Test Web Server

Test the web server from your local machine:

```bash
# Get the URL from output
terraform output web_url

# Test with curl
curl $(terraform output -raw web_url)
```

Or open the URL in your browser.

You should see the custom HTML page created by the user_data script.

---

## Step 15: View Terraform State

Inspect the Terraform state:

```bash
# List all resources
terraform state list

# Show details of EC2 instance
terraform state show aws_instance.web

# Show outputs
terraform output
```

---

## Step 16: Modify Instance Tags

Let's modify the instance by adding more tags.

Edit `main.tf` and update the EC2 instance tags:

```hcl
  tags = {
    Name        = "terraform-ec2-instance"
    Environment = "development"
    ManagedBy   = "terraform"
    Owner       = "your-name"
    Project     = "terraform-lab"
  }
```

Apply the changes:

```bash
terraform apply
```

Terraform will only update the tags without recreating the instance.

---

## Step 17: Create Different Instance Types (Optional)

Create a `terraform.tfvars` file for different configurations:

```bash
nano terraform.tfvars
```

Add:

```hcl
aws_region    = "us-west-2"
instance_type = "t2.micro"
project_name  = "my-project"
```

Apply with the variables file:

```bash
terraform apply -var-file="terraform.tfvars"
```

---

## Step 18: View Infrastructure Graph

Generate a visual representation of your infrastructure:

```bash
terraform graph
```

To create a PNG diagram (requires Graphviz):

```bash
# On Ubuntu
sudo apt install -y graphviz

# Generate diagram
terraform graph | dot -Tpng > infrastructure.png
```

---

## Step 19: Export Infrastructure Data

Export instance information:

```bash
# Export all outputs to JSON
terraform output -json > outputs.json

# View specific output
terraform output instance_public_ip
terraform output ssh_connection_command
```

---

## Step 20: Monitor Instance in CloudWatch (Optional)

Check instance metrics using AWS CLI:

```bash
# Get instance ID
INSTANCE_ID=$(terraform output -raw instance_id)

# Get CPU utilization
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

---

## Step 21: Create Additional Security Group Rules

To restrict SSH access to your IP only, create `security.tf`:

```bash
nano security.tf
```

Add:

```hcl
# Get your current public IP
data "http" "myip" {
  url = "http://checkip.amazonaws.com"
}

locals {
  my_ip = chomp(data.http.myip.response_body)
}

# You can reference local.my_ip in security group rules
# Example: cidr_blocks = ["${local.my_ip}/32"]
```

---

## Step 22: Backup and Version Control

Initialize a Git repository (optional but recommended):

```bash
# Initialize git
git init

# Create .gitignore
cat > .gitignore << 'EOF'
# Terraform files
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# SSH keys
*.pem
*.pub
*-key

# OS files
.DS_Store
Thumbs.db
EOF

# Add files
git add .
git commit -m "Initial Terraform EC2 configuration"
```

---

## Step 23: Cost Estimation

Check potential costs (requires terraform-cost-estimation tool):

```bash
# View resources that will incur costs
terraform state list | grep aws_instance
terraform state list | grep aws_ebs
```

Remember: t2.micro instances are free tier eligible (750 hours/month for 12 months).

---

## Step 24: Cleanup Resources

When you're done, destroy all resources to avoid charges:

```bash
terraform destroy
```

- Type `yes` when prompted
- This will delete all AWS resources created by Terraform

**Expected Output:**
```
Destroy complete! Resources: 10 destroyed.
```

Verify in AWS Console that resources are terminated.

---

## Step 25: Verify Cleanup

Double-check that all resources are removed:

```bash
# Check if state file is empty
terraform show

# Verify in AWS CLI
aws ec2 describe-instances --filters "Name=tag:Name,Values=terraform-ec2-instance"

# Check VPCs
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=terraform-vpc"
```

---

## Common Issues and Troubleshooting

### Issue 1: AWS Credentials Not Found

**Error:** `No valid credential sources found`

**Solution:**
```bash
aws configure
# Enter your AWS credentials
```

### Issue 2: SSH Connection Refused

**Error:** `Connection refused` or `Connection timed out`

**Solution:**
- Wait 2-3 minutes for instance to fully boot
- Verify security group allows SSH from your IP
- Check instance state: `aws ec2 describe-instances --instance-ids <INSTANCE_ID>`

### Issue 3: Key Permission Error

**Error:** `WARNING: UNPROTECTED PRIVATE KEY FILE!`

**Solution:**
```bash
chmod 400 ~/.ssh/terraform-ec2-key
```

### Issue 4: VPC Limit Reached

**Error:** `VpcLimitExceeded`

**Solution:**
- Delete unused VPCs in AWS Console
- Or use an existing VPC instead of creating a new one

### Issue 5: Instance Type Not Available

**Error:** `Unsupported instance type`

**Solution:**
- Try a different region
- Or use t3.micro instead of t2.micro:
```bash
terraform apply -var="instance_type=t3.micro"
```

### Issue 6: Terraform State Locked

**Error:** `Error acquiring state lock`

**Solution:**
```bash
# Force unlock (use carefully)
terraform force-unlock <LOCK_ID>
```

---

## Key Concepts Learned

1. **AWS Provider Configuration:** Authenticating Terraform with AWS
2. **VPC Networking:** Creating VPCs, subnets, internet gateways, route tables
3. **Security Groups:** Controlling inbound and outbound traffic
4. **EC2 Instances:** Creating and configuring virtual machines
5. **Data Sources:** Fetching latest AMI information
6. **User Data:** Bootstrapping instances with scripts
7. **Key Pairs:** Managing SSH access
8. **Outputs:** Displaying important infrastructure information
9. **State Management:** Tracking infrastructure changes
10. **Resource Tagging:** Organizing AWS resources

---

## Security Best Practices

1. **Restrict SSH Access:**
   - Change security group to allow SSH only from your IP
   - Use: `cidr_blocks = ["YOUR_IP/32"]`

2. **Use IAM Roles:**
   - Instead of access keys, use IAM roles for EC2 instances
   - Attach role with necessary permissions

3. **Enable Encryption:**
   - EBS volumes are encrypted by default in the configuration
   - Consider encrypting snapshots

4. **Regular Updates:**
   - Keep AMIs updated
   - Apply security patches regularly

5. **Use Secrets Management:**
   - Don't commit credentials to Git
   - Use AWS Secrets Manager or Parameter Store

6. **Enable CloudTrail:**
   - Monitor API calls and changes
   - Enable for security auditing

---

## Additional Exercises

### Exercise 1: Multiple Instances
Modify configuration to create 3 EC2 instances using `count`.

### Exercise 2: Different Regions
Deploy the same infrastructure in multiple AWS regions using modules.

### Exercise 3: Load Balancer
Add an Application Load Balancer to distribute traffic.

### Exercise 4: Auto Scaling
Create an Auto Scaling Group for automatic scaling.

### Exercise 5: RDS Database
Add an RDS database instance to your configuration.

### Exercise 6: S3 Backend
Configure remote state storage in S3.

---

## Advanced Topics

### Using Terraform Workspaces

Create separate environments:

```bash
# Create dev workspace
terraform workspace new dev
terraform apply

# Create prod workspace
terraform workspace new prod
terraform apply

# List workspaces
terraform workspace list

# Switch workspace
terraform workspace select dev
```

### Remote State with S3

Create `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "ec2/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

---

## Free Tier Limits

Be aware of AWS Free Tier limits:

- **EC2:** 750 hours/month of t2.micro or t3.micro (12 months)
- **EBS:** 30 GB of General Purpose (SSD) storage
- **Data Transfer:** 15 GB of bandwidth out per month
- **Elastic IP:** Free when associated with running instance

**Always destroy resources when not in use!**

---

## Next Steps

- Learn about Terraform modules for reusable code
- Explore Terraform Cloud for team collaboration
- Study AWS networking in depth (VPC peering, VPN)
- Implement CI/CD pipelines with Terraform
- Learn about Terraform import for existing resources
- Explore other AWS services (RDS, S3, Lambda)

---

## Resources

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [AWS Free Tier Details](https://aws.amazon.com/free/)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

## Lab Completion Checklist

- [ ] AWS CLI configured with credentials
- [ ] SSH key pair generated
- [ ] Terraform initialized successfully
- [ ] Created VPC, subnet, and networking resources
- [ ] Created security group with proper rules
- [ ] Deployed t2.micro EC2 instance (free tier)
- [ ] Connected via SSH successfully
- [ ] Accessed web server via browser
- [ ] Viewed and understood Terraform state
- [ ] Modified instance tags
- [ ] Exported outputs to JSON
- [ ] Successfully destroyed all resources
- [ ] Verified cleanup in AWS Console
- [ ] Understood AWS free tier limits

**Congratulations!** You have completed the Terraform AWS EC2 lab exercise.

---

## Appendix: Quick Reference Commands

### Terraform Commands
```bash
terraform init              # Initialize project
terraform validate          # Validate configuration
terraform fmt              # Format files
terraform plan             # Preview changes
terraform apply            # Apply changes
terraform destroy          # Destroy resources
terraform output           # Show outputs
terraform state list       # List resources
terraform state show       # Show resource details
```

### AWS CLI Commands
```bash
aws ec2 describe-instances              # List instances
aws ec2 describe-vpcs                   # List VPCs
aws ec2 describe-security-groups        # List security groups
aws ec2 describe-key-pairs              # List key pairs
aws sts get-caller-identity             # Check credentials
```

### SSH Commands
```bash
ssh -i ~/.ssh/terraform-ec2-key ec2-user@<PUBLIC_IP>   # Connect
ssh-keygen -t rsa -b 4096 -f ~/.ssh/terraform-ec2-key  # Generate key
chmod 400 ~/.ssh/terraform-ec2-key                     # Fix permissions
```
