## Objective
Learn how to install Terraform on Ubuntu Linux and verify the installation.

## Prerequisites
- An Ubuntu system (20.04 LTS or later recommended)
- sudo privileges
- Internet connection

## Estimated Time
15-20 minutes

---

## Step 1: Update System Packages

First, update your package index to ensure you have the latest package information.

```bash
sudo apt-get update
```

## Step 2: Install Required Dependencies

Install the necessary packages for adding HashiCorp's repository.

```bash
sudo apt-get install -y gnupg software-properties-common
```

**What these packages do:**
- `gnupg`: GNU Privacy Guard for verifying signatures
- `software-properties-common`: Provides scripts for managing software repositories

## Step 3: Add HashiCorp GPG Key

Add the HashiCorp GPG key to verify package authenticity.

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```

## Step 4: Verify the GPG Key Fingerprint

Verify that the key fingerprint matches HashiCorp's official fingerprint.

```bash
gpg --no-default-keyring \
--keyring /usr/share/keyrings/hashicorp-archive-keyring.gpg \
--fingerprint
```

**Expected output should include:**
```
798A EC65 4E5C 1542 8C8E 42EE AA16 FCBC A621 E701
```

## Step 5: Add HashiCorp Repository

Add the official HashiCorp Linux repository to your system.

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
```

## Step 6: Update Package Index Again

Update apt to include packages from the newly added repository.

```bash
sudo apt-get update
```

## Step 7: Install Terraform

Install Terraform using apt.

```bash
sudo apt-get install -y terraform
```

## Step 8: Verify Installation

Confirm Terraform is installed correctly by checking its version.

```bash
terraform version
```

**Expected output:**
```
Terraform v1.x.x
on linux_amd64
```

## Step 9: Enable Tab Completion (Optional)

Enable tab completion for Terraform commands to improve productivity.

```bash
terraform -install-autocomplete
```

**Note:** You'll need to restart your shell or run `source ~/.bashrc` for this to take effect.

## Step 10: Verify Terraform Commands

Test that Terraform is working by running a basic command.

```bash
terraform -help
```

You should see a list of available Terraform commands.

---

## Alternative Installation Method: Manual Binary Installation

If you prefer to install Terraform manually or need a specific version:

### 1. Download Terraform Binary

Visit [Terraform Downloads](https://www.terraform.io/downloads) or use wget:

```bash
wget https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip
```

### 2. Install Unzip (if not already installed)

```bash
sudo apt-get install -y unzip
```

### 3. Extract the Binary

```bash
unzip terraform_1.6.6_linux_amd64.zip
```

### 4. Move Binary to System Path

```bash
sudo mv terraform /usr/local/bin/
```

### 5. Verify Installation

```bash
terraform version
```

---

## Quick Start: Your First Terraform Command

Create a simple test to ensure everything works:

### 1. Create a Test Directory

```bash
mkdir ~/terraform-test
cd ~/terraform-test
```

### 2. Initialize Terraform

```bash
terraform init
```

This initializes a Terraform working directory.

---

## Troubleshooting

### Issue: "terraform: command not found"

**Solution:** Ensure `/usr/local/bin` is in your PATH:
```bash
echo $PATH
```

If not present, add it to your `~/.bashrc`:
```bash
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
source ~/.bashrc
```

### Issue: Permission Denied

**Solution:** Ensure the binary has execute permissions:
```bash
sudo chmod +x /usr/local/bin/terraform
```

### Issue: GPG Key Error

**Solution:** Re-add the GPG key and ensure wget is installed:
```bash
sudo apt-get install -y wget
```

---

## Next Steps

Now that Terraform is installed, you can:

1. Learn about Terraform providers (AWS, Azure, GCP, etc.)
2. Write your first Terraform configuration file
3. Explore Terraform commands: `plan`, `apply`, `destroy`
4. Practice infrastructure as code concepts

## Additional Resources

- [Terraform Documentation](https://www.terraform.io/docs)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [HashiCorp Learn](https://learn.hashicorp.com/terraform)

---

## Summary

✅ Updated system packages  
✅ Installed required dependencies  
✅ Added HashiCorp GPG key and repository  
✅ Installed Terraform via apt  
✅ Verified installation  
✅ Enabled tab completion  

Congratulations! You have successfully installed Terraform on Ubuntu.
