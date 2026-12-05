# AWS TERRAFORM SETUP
## S3 Remote Backend Configuration Runbook

**Purpose:** Standard procedure for setting up Terraform with AWS and configuring an S3 remote backend.

**Operating System:** Linux (examples use EndeavourOS / Arch Linux)  
**Cloud Provider:** Amazon Web Services (AWS)  
**Infrastructure as Code:** Terraform  
**Version Control:** Git  
**Remote State Storage:** Amazon S3  
**State Locking:** S3 Native Lockfile

---

# 1. PREREQUISITES

Before starting, prepare the following:

- AWS account
- Authorized AWS IAM identity or federated credentials
- GitHub or another Git repository hosting service
- AWS access permissions to create and manage the Terraform state bucket
- Local development machine

Required AWS permissions include access to:
- AWS STS for identity verification
- Amazon S3 for bucket creation and configuration
- Amazon S3 object operations for Terraform state
- Amazon S3 lockfile operations

Use least-privilege permissions in production.

---

# 2. INSTALL DEVELOPMENT TOOLS

## 2.1 Install Terraform

For EndeavourOS:

```bash
yay -S terraform-bin
```

Verify installation:

```bash
terraform version
```

Use Terraform 1.10 or newer to support native S3 state locking through `use_lockfile`.

## 2.2 Install AWS CLI

For EndeavourOS:

```bash
sudo pacman -S aws-cli-v2
```

Verify:

```bash
aws --version
```

## 2.3 Install Git

```bash
sudo pacman -S git
```

Verify:

```bash
git --version
```

---

# 3. CONFIGURE GIT

Configure Git identity:

```bash
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
```

Set recommended defaults:

```bash
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global push.autoSetupRemote true
git config --global core.editor nano
```

Verify:

```bash
git config --global --list
```

## 3.1 Configure SSH Authentication

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "YOUR_EMAIL"
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to your Git hosting account.

Test GitHub authentication:

```bash
ssh -T git@github.com
```

---

# 4. CREATE THE TERRAFORM PROJECT REPOSITORY

Create a private repository using your preferred Git hosting service.

Example repository name:

```text
project-infrastructure
```

Create the local project directory:

```bash
mkdir project-infrastructure
cd project-infrastructure
```

Initialize Git:

```bash
git init
```

Connect the remote repository:

```bash
git remote add origin git@github.com:USERNAME/REPOSITORY.git
```

Verify:

```bash
git remote -v
```

Create the initial commit:

```bash
git add .
git commit -m "Initial infrastructure setup"
git push -u origin main
```

---

# 5. CONFIGURE AWS AUTHENTICATION

Configure AWS credentials using an authorized IAM identity.

For access-key authentication:

```bash
aws configure
```

Provide:

- AWS Access Key ID
- AWS Secret Access Key
- Default region
- Default output format: json

For production, prefer short-lived credentials through IAM Identity Center, IAM roles, or another supported federated authentication method.

Verify authentication:

```bash
aws sts get-caller-identity
```

Expected output:

```json
{
  "UserId": "...",
  "Account": "123456789012",
  "Arn": "..."
}
```

Record the AWS account ID and region.

Never commit AWS credentials or secret keys to Git.

---

# 6. CREATE THE INITIAL TERRAFORM CONFIGURATION

Recommended initial project structure:

```text
project-infrastructure/
├── backend.tf
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── .gitignore
└── README.md
```

## 6.1 providers.tf

Define the Terraform version and AWS provider:

```hcl
terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

## 6.2 variables.tf

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
}
```

## 6.3 main.tf

Create a temporary AWS identity data source:

```hcl
data "aws_caller_identity" "current" {}
```

## 6.4 outputs.tf

```hcl
output "aws_account_id" {
  description = "Authenticated AWS account ID"
  value       = data.aws_caller_identity.current.account_id
}

output "aws_user_arn" {
  description = "Authenticated AWS identity"
  value       = data.aws_caller_identity.current.arn
}
```

## 6.5 .gitignore

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
crash.log
```

Important:

- Never commit Terraform state files.
- Never commit AWS credentials.
- Commit `.terraform.lock.hcl`.
- Use `terraform.tfvars.example` for sample variable values.
- Keep actual `terraform.tfvars` out of Git.

---

# 7. INITIALIZE TERRAFORM

Initialize the working directory:

```bash
terraform init
```

Terraform will:

1. Read the Terraform configuration.
2. Resolve required providers.
3. Download the required provider plugins.
4. Generate `.terraform.lock.hcl`.
5. Prepare the local working environment.

Format the configuration:

```bash
terraform fmt -recursive
```

Validate the configuration:

```bash
terraform validate
```

Run a test plan:

```bash
terraform plan -var="aws_region=YOUR_AWS_REGION"
```

At this stage, the configuration only reads AWS account identity. No infrastructure is created.

Commit the configuration:

```bash
git add .
git commit -m "Configure Terraform AWS provider"
git push
```

---

# 8. CREATE THE S3 REMOTE STATE BUCKET

The S3 bucket used for Terraform state should be dedicated to state storage.

Recommended naming convention:

```text
terraform-state-ACCOUNT_ID-UNIQUE_SUFFIX
```

S3 bucket names must be globally unique.

## 8.1 Set AWS Environment Variables

```bash
export AWS_REGION=YOUR_AWS_REGION

ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account \
  --output text)

BUCKET="terraform-state-${ACCOUNT_ID}-UNIQUE_SUFFIX"

echo "$BUCKET"
```

Replace `UNIQUE_SUFFIX` with a suitable identifier.

## 8.2 Create the S3 Bucket

For regions other than us-east-1:

```bash
aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region "$AWS_REGION" \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"
```

For us-east-1:

```bash
aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region us-east-1
```

## 8.3 Enable Bucket Versioning

Versioning allows recovery of previous Terraform state versions.

```bash
aws s3api put-bucket-versioning \
  --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled
```

Verify:

```bash
aws s3api get-bucket-versioning \
  --bucket "$BUCKET"
```

## 8.4 Enable Default Encryption

Use server-side encryption with Amazon S3-managed keys (SSE-S3):

```bash
aws s3api put-bucket-encryption \
  --bucket "$BUCKET" \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

## 8.5 Block Public Access

Terraform state must not be publicly accessible.

```bash
aws s3api put-public-access-block \
  --bucket "$BUCKET" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Verify:

```bash
aws s3api get-public-access-block \
  --bucket "$BUCKET"
```

---

# 9. CONFIGURE THE S3 BACKEND

Create:

```text
backend.tf
```

Add the following configuration:

```hcl
terraform {
  backend "s3" {
    bucket       = "terraform-state-123456789012-UNIQUE_SUFFIX"
    key          = "PROJECT_NAME/terraform.tfstate"
    region       = "YOUR_AWS_REGION"
    encrypt      = true
    use_lockfile = true
  }
}
```

Replace the example values:

| Parameter | Description |
|---|---|
| bucket | Name of the S3 state bucket |
| key | State object path inside the bucket |
| region | AWS region where the bucket exists |
| encrypt | Enables server-side encryption |
| use_lockfile | Enables S3-native state locking |

The backend declaration:

```hcl
backend "s3"
```

is Terraform syntax.

The filename `backend.tf` is an organizational convention. Terraform automatically loads all `.tf` files in the working directory.

The state key:

```text
PROJECT_NAME/terraform.tfstate
```

is an object path inside the S3 bucket, not a separate bucket.

Different projects or environments can use different keys or separate state buckets.

---

# 10. MIGRATE TO THE S3 BACKEND

Initialize Terraform with the S3 backend:

```bash
terraform init -migrate-state
```

Terraform will:

1. Detect the new backend configuration.
2. Connect to the configured S3 bucket.
3. Check for existing local state.
4. Offer to migrate existing state if present.
5. Configure Terraform to use the remote backend.

If existing local infrastructure state is found, review the migration prompt before confirming.

If there is no existing infrastructure state, there may be nothing to migrate.

Expected result:

```text
Terraform has been successfully initialized!
```

---

# 11. VERIFY THE REMOTE BACKEND

## 11.1 Verify Backend Metadata

Run:

```bash
grep -A 5 '"backend"' .terraform/terraform.tfstate
```

Look for:

```json
"backend": {
  "type": "s3"
}
```

Note: `.terraform/terraform.tfstate` is local backend metadata, not the actual infrastructure state.

## 11.2 Verify Terraform Initialization

```bash
terraform init
```

Expected:

```text
Terraform has been successfully initialized!
```

## 11.3 Verify Terraform Plan

```bash
terraform plan -var="aws_region=YOUR_AWS_REGION"
```

Terraform should successfully connect to AWS and evaluate the configuration using the remote backend.

## 11.4 Check S3 Contents

```bash
aws s3 ls "s3://${BUCKET}/"
```

An empty result is normal if no infrastructure state has been persisted yet.

The remote state object is created when Terraform has state to persist, typically after a successful infrastructure apply.

Do not run `terraform apply` solely to create an empty state file.

---

# 12. UNDERSTANDING TERRAFORM STORAGE

| Component | Storage | Purpose |
|---|---|---|
| Terraform configuration | Git repository | Infrastructure definitions |
| Terraform state | AWS S3 | Recorded infrastructure state |
| Backend metadata | Local `.terraform/` | Backend configuration metadata |
| Provider plugins | Local `.terraform/` | Downloaded Terraform providers |
| Provider lock file | Git repository | Consistent provider versions |

## Local vs Remote Backend

Without an explicit backend declaration, Terraform uses its default local backend.

The local state file is normally:

```text
terraform.tfstate
```

With an S3 backend, the authoritative state is stored remotely in S3.

---

# 13. USING TERRAFORM FROM ANOTHER MACHINE

To use the same infrastructure configuration from another machine:

Clone the repository:

```bash
git clone git@github.com:USERNAME/REPOSITORY.git

cd REPOSITORY
```

Initialize Terraform:

```bash
terraform init
```

The machine must have:

- Terraform installed.
- AWS credentials configured.
- Authorized access to the AWS account.
- Permission to access the S3 state bucket.
- Permission to read and write the state lockfile.

Terraform will initialize the backend and access the shared remote state.

Git synchronizes configuration files.

S3 stores the shared Terraform state.

Terraform does not continuously synchronize state locally; it accesses the remote state when performing operations.

---

# 14. TERRAFORM OPERATING COMMANDS

```bash
# Initialize Terraform
terraform init

# Format configuration
terraform fmt -recursive

# Validate configuration
terraform validate

# Preview infrastructure changes
terraform plan

# Apply infrastructure changes
terraform apply

# Refresh-only plan
terraform plan -refresh-only

# List managed resources
terraform state list

# Inspect a specific resource
terraform state show RESOURCE_ADDRESS

# Display outputs
terraform output

# Check Terraform version
terraform version
```

---

# 15. INFRASTRUCTURE MANAGEMENT BEST PRACTICES

1. Never commit Terraform state files.
2. Never commit AWS credentials or secrets.
3. Always commit `.terraform.lock.hcl`.
4. Run `terraform plan` before applying changes.
5. Avoid manually changing Terraform-managed infrastructure through the AWS Console.
6. Enable S3 bucket versioning for state recovery.
7. Keep the state bucket private.
8. Do not delete the remote state bucket while Terraform depends on it.
9. Use state locking to prevent concurrent modifications.
10. Apply least-privilege IAM permissions.
11. Consider enabling S3 lifecycle policies to manage old noncurrent state versions.
12. Consider enabling CloudTrail or S3 data-event logging for state access auditing.

---

# 16. FINAL CHECKLIST

[ ] Terraform installed and verified  
[ ] AWS CLI installed and verified  
[ ] Git installed and configured  
[ ] SSH authentication configured  
[ ] Git repository created  
[ ] AWS credentials configured  
[ ] AWS identity verified  
[ ] Terraform provider configured  
[ ] Terraform initialized  
[ ] Terraform configuration validated  
[ ] S3 state bucket created  
[ ] S3 versioning enabled  
[ ] S3 encryption enabled  
[ ] S3 public access blocked  
[ ] S3 backend configured  
[ ] Terraform initialized with S3 backend  
[ ] Remote backend verified  
[ ] Terraform plan executed successfully  

---

**END OF RUNBOOK**

Document: AWS Terraform Setup and S3 Remote Backend Configuration  
Scope: Reusable across AWS infrastructure projects.
