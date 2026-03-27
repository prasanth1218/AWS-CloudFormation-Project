# AWS-CloudFormation-Project
A hands-on AWS CloudFormation project built in 2 hours.
Covers S3, EC2, Parameters, Outputs, Static Website Hosting, and Drift Detection.

---

## 📁 Project Structure

| File | Description |
|------|-------------|
| `s3-basic.yaml` | Basic S3 bucket stack |
| `s3-parameters.yaml` | S3 bucket with Parameters and Outputs |
| `ec2_instance.yaml` | EC2 Instance (t3.micro) |
| `final-project.yaml` | Final Project — S3 Static Website + EC2 |
| `index.html` | Static website hosted on S3 |

---

## 🛠️ Prerequisites

- AWS CLI installed and configured
- AWS Account with appropriate permissions
- Git installed

---

## 🚀 How to Deploy

### Deploy Basic S3 Stack
```bash
aws cloudformation create-stack --stack-name my-first-stack --template-body file://s3-basic.yaml
```

### Deploy S3 with Parameters
```bash
aws cloudformation create-stack --stack-name my-param-stack --template-body file://s3-parameters.yaml
```

### Deploy EC2 Instance
```bash
aws cloudformation create-stack --stack-name my-ec2-stack --template-body file://ec2_instance.yaml
```

### Deploy Final Project (S3 Website + EC2)
```bash
aws cloudformation create-stack --stack-name final-project-stack --template-body file://final-project.yaml
```

---

## 🌐 Live Website

After deploying the final project, upload the webpage:
```bash
aws s3 cp index.html s3://my-website-<YOUR-ACCOUNT-ID>/index.html
```

Then visit:
```
http://my-website-<YOUR-ACCOUNT-ID>.s3-website-us-east-1.amazonaws.com
```

---

## 🔍 Drift Detection

Check if anyone manually changed your infrastructure:
```bash
aws cloudformation detect-stack-drift --stack-name final-project-stack
```

---

## 🧹 Cleanup (Delete All Stacks)
```bash
aws cloudformation delete-stack --stack-name final-project-stack
aws cloudformation delete-stack --stack-name my-ec2-stack
aws cloudformation delete-stack --stack-name my-param-stack
aws cloudformation delete-stack --stack-name my-first-stack
```

---

## 📚 What I Learned

- ✅ CloudFormation Template Structure
- ✅ Deploy stacks via AWS CLI
- ✅ Parameters and Outputs
- ✅ S3 Static Website Hosting
- ✅ EC2 Instance via CloudFormation
- ✅ Drift Detection
- ✅ Infrastructure as Code (IaC)

---