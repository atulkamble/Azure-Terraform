# Module 1.1: Introduction to Infrastructure as Code (IaC)

## 🎯 Learning Objectives
- Understand what Infrastructure as Code is
- Learn the benefits of IaC
- Compare IaC tools
- Understand when to use Terraform

---

## 📚 What is Infrastructure as Code?

**Infrastructure as Code (IaC)** is the practice of managing and provisioning infrastructure through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools.

### Traditional Infrastructure Management
```
Developer → Manual Setup → Azure Portal → Click, Click, Click → Resources Created
```

**Problems:**
- ❌ Manual and error-prone
- ❌ Not reproducible
- ❌ No version control
- ❌ Difficult to scale
- ❌ No audit trail
- ❌ Configuration drift

### Infrastructure as Code Approach
```
Developer → Write Code → Version Control → Automated Deployment → Resources Created
```

**Benefits:**
- ✅ Automated and consistent
- ✅ Fully reproducible
- ✅ Version controlled
- ✅ Easy to scale
- ✅ Complete audit trail
- ✅ No configuration drift

---

## 🌟 Benefits of IaC

### 1. **Speed and Efficiency**
- Deploy infrastructure in minutes, not hours
- Automate repetitive tasks
- Parallel resource creation

### 2. **Consistency**
- Same code = same infrastructure every time
- Eliminate human error
- Standardized environments

### 3. **Version Control**
- Track all changes with Git
- Rollback capabilities
- Collaborative development
- Code review process

### 4. **Documentation**
- Code serves as living documentation
- Always up-to-date
- Easy to understand infrastructure

### 5. **Cost Optimization**
- Destroy unused environments easily
- Prevent over-provisioning
- Track resource usage

### 6. **Testing**
- Test infrastructure changes
- Create temporary environments
- Validate before production

---

## 🔧 IaC Categories

### 1. **Declarative vs Imperative**

**Declarative (What):**
```hcl
# Terraform - Declarative
resource "azurerm_resource_group" "example" {
  name     = "my-rg"
  location = "East US"
}
```
You declare the desired state, and the tool figures out how to achieve it.

**Imperative (How):**
```python
# Python Script - Imperative
client.create_resource_group("my-rg")
client.set_location("my-rg", "East US")
client.add_tags("my-rg", {"env": "prod"})
```
You specify exact steps to achieve the desired state.

### 2. **Mutable vs Immutable**

**Mutable:**
- Resources are updated in place
- Example: Ansible, Chef

**Immutable:**
- Resources are replaced rather than modified
- Example: Terraform (mostly), CloudFormation

---

## 🛠️ Popular IaC Tools

### 1. **Terraform** (Our Focus)
- **Provider:** HashiCorp
- **Type:** Declarative
- **Multi-cloud:** AWS, Azure, GCP, and 1000+ providers
- **Language:** HCL (HashiCorp Configuration Language)
- **State Management:** Yes
- **Best For:** Multi-cloud, complex infrastructures

### 2. **ARM Templates**
- **Provider:** Microsoft
- **Type:** Declarative
- **Cloud:** Azure only
- **Language:** JSON
- **State Management:** Yes (Azure manages it)
- **Best For:** Azure-native solutions

### 3. **Bicep**
- **Provider:** Microsoft
- **Type:** Declarative
- **Cloud:** Azure only
- **Language:** Bicep (DSL)
- **State Management:** Yes (Azure manages it)
- **Best For:** Simpler Azure-native solutions

### 4. **Pulumi**
- **Provider:** Pulumi
- **Type:** Declarative
- **Multi-cloud:** Yes
- **Language:** Python, TypeScript, Go, C#
- **State Management:** Yes
- **Best For:** Developers preferring general-purpose languages

### 5. **Ansible**
- **Provider:** Red Hat
- **Type:** Declarative/Imperative
- **Multi-cloud:** Yes
- **Language:** YAML
- **State Management:** No
- **Best For:** Configuration management + provisioning

---

## 🆚 Terraform vs Other Tools

### Terraform vs ARM Templates

| Feature | Terraform | ARM Templates |
|---------|-----------|---------------|
| Learning Curve | Moderate | Steep |
| Readability | High | Low |
| Multi-cloud | Yes | No |
| Community | Large | Azure-specific |
| Preview Features | Later | Immediate |
| Modularity | Excellent | Good |

### Terraform vs Bicep

| Feature | Terraform | Bicep |
|---------|-----------|-------|
| Syntax | HCL | Bicep DSL |
| Multi-cloud | Yes | No |
| Maturity | High | Growing |
| State Management | Manual | Automatic |
| Azure Integration | Good | Excellent |

---

## 🎯 When to Use Terraform

### ✅ Use Terraform When:

1. **Multi-cloud Strategy**
   - Using multiple cloud providers
   - Cloud-agnostic architecture
   - Hybrid cloud setup

2. **Complex Infrastructure**
   - Large-scale deployments
   - Multiple environments (dev, staging, prod)
   - Reusable modules needed

3. **Team Collaboration**
   - Multiple team members
   - Code review process
   - Version control integration

4. **State Management Required**
   - Need to track resource changes
   - Import existing resources
   - Drift detection

5. **Strong Community Support**
   - Need extensive documentation
   - Community modules
   - Third-party integrations

### ❌ Consider Alternatives When:

1. **Simple Azure-only Deployments**
   - Single cloud provider
   - Simple architectures
   - Azure-native features priority

2. **Immediate Azure Feature Access**
   - Need latest Azure preview features
   - Terraform provider lags behind

3. **Serverless-heavy Workloads**
   - Consider framework-specific tools
   - Example: Serverless Framework for Functions

---

## 🏗️ IaC Workflow

```
1. WRITE CODE
   └── Define infrastructure in .tf files

2. VERSION CONTROL
   └── Commit to Git repository

3. REVIEW
   └── Code review and validation

4. PLAN
   └── terraform plan (preview changes)

5. APPLY
   └── terraform apply (create resources)

6. MONITOR
   └── Track and maintain infrastructure

7. UPDATE
   └── Modify code and repeat process

8. DESTROY (if needed)
   └── terraform destroy (clean up)
```

---

## 💡 Real-World Example

### Scenario: Deploy Web Application

**Traditional Approach:**
1. Login to Azure Portal (5 min)
2. Create Resource Group (2 min)
3. Create Virtual Network (5 min)
4. Create Subnet (3 min)
5. Create Network Security Group (5 min)
6. Create Public IP (2 min)
7. Create Network Interface (3 min)
8. Create Virtual Machine (10 min)
9. Configure VM (15 min)
10. Install web server (10 min)

**Total Time:** ~60 minutes
**Reproducibility:** ❌
**Errors:** Likely

**Terraform Approach:**
```hcl
# All above steps in one file
module "web_app" {
  source = "./modules/web-app"
  
  resource_group_name = "web-app-rg"
  location           = "East US"
  vm_size            = "Standard_B2s"
}
```

```bash
terraform init
terraform plan
terraform apply
```

**Total Time:** ~10 minutes
**Reproducibility:** ✅
**Errors:** Minimal

---

## 📝 Key Concepts to Remember

1. **IaC treats infrastructure like software**
   - Written in code
   - Version controlled
   - Tested and validated
   - Automated deployment

2. **Benefits compound over time**
   - Initial setup takes effort
   - Long-term gains are substantial
   - Especially valuable at scale

3. **Not just for large companies**
   - Startups benefit from IaC
   - Faster iteration
   - Cost savings

4. **Learning curve exists**
   - Investment in learning
   - Pays off quickly
   - Improves overall DevOps skills

---

## 🎓 Quiz

1. What is the main difference between declarative and imperative IaC?
2. Name three benefits of using Infrastructure as Code.
3. Why might you choose Terraform over ARM templates?
4. What does "immutable infrastructure" mean?
5. In the IaC workflow, what comes after "Plan"?

### Answers
1. Declarative specifies "what" you want; imperative specifies "how" to achieve it
2. Speed/efficiency, consistency, version control, documentation, cost optimization, testing
3. Multi-cloud support, better readability, larger community, easier learning curve
4. Infrastructure is replaced rather than updated in place
5. Apply (after reviewing the plan)

---

## 🚀 Practical Exercise

### Exercise 1: Compare Approaches
1. Write down steps to manually create a resource group in Azure Portal
2. Note how much time each step takes
3. Count potential error points
4. Consider: How would you replicate this in another region?

### Exercise 2: Research
1. Visit Terraform Registry: https://registry.terraform.io/
2. Browse Azure provider documentation
3. Find 3 resources you might need for a web application
4. Read about their basic usage

---

## 📚 Additional Resources

- [Terraform Documentation](https://www.terraform.io/docs)
- [HashiCorp Learn](https://learn.hashicorp.com/terraform)
- [Azure Terraform Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Infrastructure as Code Book](https://www.oreilly.com/library/view/infrastructure-as-code/9781098114664/)

---

## ➡️ Next Steps

In the next module, we'll dive into **Terraform Basics** where you'll learn:
- How Terraform works
- Core Terraform concepts
- Terraform architecture
- Your first Terraform configuration

[Continue to Module 1.2: Terraform Basics →](./02-Terraform-Basics.md)
