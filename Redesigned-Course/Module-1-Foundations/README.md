# Module 1: Terraform Foundations & AWS Integration

> **Duration**: 1-2 days | **Goal**: Master HCL, AWS provider, and deploy your first infrastructure

## 📚 Module Overview

In this module, you'll transition from "what is Terraform" to "I can deploy production infrastructure." We consolidate installation, setup, and fundamentals into a cohesive learning path that builds from concepts to practical deployment.

### What You'll Learn
- ✅ Infrastructure as Code principles and benefits
- ✅ Terraform architecture and execution model
- ✅ HCL syntax and resource definitions
- ✅ AWS provider configuration
- ✅ Complete Terraform workflow (init → plan → apply → destroy)
- ✅ State files and their importance
- ✅ Deploy and manage real AWS resources

### What You'll Build
- A complete web server infrastructure with networking
- VPC with public/private subnets
- EC2 instance with security groups
- Load balancing configuration
- Working Terraform project with proper structure

---

## 🗂️ Module Contents

### Lessons
1. **[01-iac-fundamentals.md](./01-iac-fundamentals.md)** - IaC concepts and why they matter
2. **[02-terraform-architecture.md](./02-terraform-architecture.md)** - How Terraform works internally
3. **[03-hcl-syntax-complete.md](./03-hcl-syntax-complete.md)** - Master HCL language
4. **[04-aws-provider-setup.md](./04-aws-provider-setup.md)** - Configure AWS for Terraform
5. **[05-first-ec2.md](./05-first-ec2.md)** - Deploy your first resource
6. **[06-state-management-basics.md](./06-state-management-basics.md)** - Understanding state files
7. **[07-complete-project.md](./07-complete-project.md)** - Full web server project

### Examples (Ready-to-Run)

#### Example 1: Simple EC2
**File**: `Examples/01-simple-ec2/`  
**What it does**: Launches a basic EC2 instance  
**Learning**: Resource definition, attributes, outputs  
**Time**: 5 minutes

#### Example 2: EC2 with VPC
**File**: `Examples/02-ec2-with-vpc/`  
**What it does**: Creates VPC, subnet, security group, and EC2  
**Learning**: Resource dependencies, networking  
**Time**: 15 minutes

#### Example 3: Complete Web Server
**File**: `Examples/03-complete-web-server/`  
**What it does**: Full-stack deployment with load balancing  
**Learning**: Module structure, real-world patterns  
**Time**: 30 minutes

### Hands-On Labs

#### Lab 1: Deploy Your First EC2
**File**: `Labs/lab-1-first-ec2.md`  
**Task**: Deploy an EC2 instance from scratch  
**Skills**: init, plan, apply, destroy  
**Difficulty**: ⭐ Easy  
**Time**: 20 minutes

#### Lab 2: Create a VPC with Multiple Subnets
**File**: `Labs/lab-2-vpc-setup.md`  
**Task**: Build networking infrastructure  
**Skills**: Multiple resources, outputs, variables  
**Difficulty**: ⭐⭐ Intermediate  
**Time**: 45 minutes

### Reference Materials
- **[terraform-cli.md](./Cheat-Sheets/terraform-cli.md)** - CLI commands reference
- **[hcl-syntax.md](./Cheat-Sheets/hcl-syntax.md)** - HCL syntax quick reference
- **[aws-resources.md](./Cheat-Sheets/aws-resources.md)** - Common AWS resources

---

## 🎯 Learning Path

```
Start Here
    ↓
┌─────────────────────────────────┐
│ 1. IaC Fundamentals             │  Understand WHY Terraform
│    (10 min read)                │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ 2. Terraform Architecture       │  Understand HOW Terraform works
│    (15 min read)                │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ 3. HCL Syntax                   │  Learn the LANGUAGE
│    (30 min read + practice)     │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ 4. AWS Provider Setup           │  Configure YOUR CLOUD
│    (15 min setup)               │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ 5. First EC2 Deployment         │  Deploy SOMETHING REAL
│    (Example 1 - 5 min)          │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ 6. State Files Explained        │  Understand PERSISTENCE
│    (15 min read)                │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ 7. Complete Web Server          │  Build COMPLETE PROJECT
│    (Example 3 - 30 min)         │
└─────────────────────────────────┘
    ↓
┌─────────────────────────────────┐
│ Lab 1 & 2: Hands-on Challenges  │  VALIDATE Learning
│    (1 hour)                     │
└─────────────────────────────────┘
    ↓
Ready for Module 2! 🎉
```

---

## 📖 Detailed Lesson Breakdown

### Lesson 1: IaC Fundamentals (10 minutes)
**Key Points:**
- What is Infrastructure as Code
- Benefits: Version Control, Repeatability, Documentation, Collaboration
- Declarative vs Imperative
- Terraform advantages over manual deployment

**Key Takeaway**: "Infrastructure is like code; treat it that way."

---

### Lesson 2: Terraform Architecture (15 minutes)
**Key Points:**
- The Core workflow: Write → Plan → Apply
- The State file: Single source of truth
- Providers: Plugins for cloud providers
- Resources: Infrastructure components
- Resource graph: Dependency tracking

**Key Takeaway**: "Terraform maintains a complete picture of your infrastructure."

---

### Lesson 3: HCL Syntax (30 minutes)
**Key Points:**
- Blocks (resources, variables, outputs, modules, etc.)
- Attributes and their syntax
- References and interpolation
- Meta-arguments (count, for_each, depends_on, provider)
- Comments and formatting

**Key Takeaway**: "HCL is declarative and readable; focus on WHAT, not HOW."

---

### Lesson 4: AWS Provider Setup (15 minutes)
**Key Points:**
- AWS credentials configuration
- Provider block structure
- Region and availability zones
- Authentication methods
- Best practices for credentials

**Key Takeaway**: "Never hardcode credentials; use secure methods."

---

### Lesson 5: First EC2 Deployment (20 minutes)
**Key Points:**
- EC2 resource definition
- AMI selection (data sources)
- Instance types and sizing
- Tags and naming
- Key pairs for SSH access
- Outputs for accessing instances

**Key Takeaway**: "Your first deployment is the foundation for everything else."

---

### Lesson 6: State Management Basics (15 minutes)
**Key Points:**
- What is state and why it matters
- Desired state vs Current state
- State file structure
- State locking (preview)
- Common state issues

**Key Takeaway**: "State is critical; protect and backup it carefully."

---

### Lesson 7: Complete Web Server Project (30 minutes)
**Key Points:**
- Project structure best practices
- Multi-file organization
- Networking architecture
- Security groups and CIDR blocks
- Instance user data
- Outputs for infrastructure details

**Key Takeaway**: "Real projects have structure; follow patterns."

---

## 🔧 Practical Demonstrations

Each lesson includes working code examples. Here's a quick example:

### Simple EC2 Instance

```hcl
# Configure AWS Provider
provider "aws" {
  region = "us-east-1"
}

# Define an EC2 instance
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"  # Amazon Linux 2
  instance_type = "t2.micro"
  
  tags = {
    Name = "MyFirstInstance"
  }
}

# Output the instance details
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

**To run:**
```bash
terraform init
terraform plan
terraform apply
terraform output instance_ip
terraform destroy
```

---

## ✅ Module Checklist

Before moving to Module 2, ensure you can:

- [ ] Explain IaC concepts and their benefits
- [ ] Describe how Terraform executes (workflow)
- [ ] Write and understand HCL syntax
- [ ] Configure AWS credentials securely
- [ ] Deploy an EC2 instance with Terraform
- [ ] Understand state files and their role
- [ ] Read and interpret Terraform plans
- [ ] Destroy resources properly
- [ ] Handle basic errors and debugging
- [ ] Structure a multi-file Terraform project

---

## 🚀 Getting Started

### Option 1: Quick Start (20 minutes)
```bash
cd Examples/01-simple-ec2
terraform init
terraform plan
terraform apply
terraform destroy
```

### Option 2: Comprehensive (2 hours)
1. Read lessons 1-3
2. Complete Example 1
3. Read lessons 4-6
4. Complete Example 3
5. Complete Labs 1 & 2

### Option 3: Deep Dive (Full day)
1. Read all lessons thoroughly
2. Complete all examples
3. Complete all labs
4. Reference cheat sheets
5. Review common gotchas

---

## 📚 Key Concepts Summary

| Concept | Definition | Why It Matters |
|---------|-----------|----------------|
| **IaC** | Infrastructure as Code | Version control your infrastructure like code |
| **Provider** | Cloud platform plugin | Terraform communicates with AWS/Azure/GCP |
| **Resource** | Infrastructure component | What you're actually creating (EC2, S3, etc.) |
| **State** | Record of real infrastructure | Terraform knows what exists and what to change |
| **Plan** | Terraform's execution preview | Review changes before applying |
| **Apply** | Actual infrastructure creation | Make real changes in AWS |
| **Module** | Reusable Terraform code | Build once, use many times |

---

## ⚠️ Common Mistakes in Module 1

1. **Hardcoding credentials** → Use AWS profiles or environment variables
2. **Wrong AMI for region** → Always verify AMI IDs per region
3. **Forgetting to destroy** → Costs money; clean up after labs
4. **Not understanding state** → Read state file explanations carefully
5. **Copy-paste errors** → Type out examples to understand syntax

---

## 🎓 Next Steps

After completing Module 1:

1. ✅ Review the production checklist in `Common/PRODUCTION-CHECKLIST.md`
2. ✅ Check common gotchas in `Common/COMMON-GOTCHAS.md`
3. ✅ Progress to **Module 2: Reusability** for advanced patterns

---

## 📖 Additional Resources

- **Terraform CLI Docs**: https://www.terraform.io/cli
- **AWS Provider Reference**: https://registry.terraform.io/providers/hashicorp/aws/latest
- **HCL Syntax**: https://www.terraform.io/language/syntax/configuration
- **Terraform State**: https://www.terraform.io/language/state

---

**Ready to dive in? Start with [01-iac-fundamentals.md](./01-iac-fundamentals.md)** 🚀