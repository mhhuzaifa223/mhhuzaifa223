# Huzaifa Muhammad

**DevOps & Cloud Engineer | AWS | Kubernetes | CI/CD | Infrastructure Automation**

I work on cloud infrastructure, containerized applications, CI/CD pipelines, and automation using AWS and modern DevOps tools.

I enjoy troubleshooting technical issues, finding root causes, and building reliable solutions. My focus is on infrastructure automation, application deployments, monitoring, security, and improving system reliability through practical hands-on projects.

## Technical Skills

- **Cloud:** AWS, EC2, EKS, ECR, CloudFront, ACM, VPC, IAM, RDS, S3, CloudWatch, SNS, Systems Manager
- **Containers:** Docker, Kubernetes, Helm
- **Infrastructure as Code:** Terraform, Ansible
- **CI/CD:** GitHub Actions (OIDC), Jenkins
- **Monitoring & Logging:** Prometheus, Grafana, Loki, Alloy, CloudWatch
- **Scripting & Operating Systems:** Linux, Bash, Python
- **Version Control:** Git, GitHub
- **Security:** Gitleaks, Trivy, dependency vulnerability scanning

## Featured Project

### Production AWS Deployment for an HR Compliance Web App

Took an existing HR compliance web app (React frontend, FastAPI and PostgreSQL backend) to production in a client's own AWS account.

- Built the infrastructure with Terraform, with state in a versioned, private S3 bucket.
- Website on a private S3 bucket behind CloudFront with ACM HTTPS; API on an ARM EC2 instance running Nginx and the app in Docker, with no SSH (access through SSM Session Manager).
- RDS PostgreSQL 16 in a private subnet, encrypted, with 7-day backups and a tested point-in-time restore.
- GitHub Actions pipeline using OIDC (no stored AWS keys): checks, ARM image build, ECR, deploy through SSM Run Command, health check, and automatic rollback.
- CloudWatch alarms to SNS email, and a handover and operations guide for the client.

**Technologies:** Terraform, CloudFront, S3, ACM, EC2, RDS, SSM, ECR, CloudWatch, SNS, Docker, Nginx, GitHub Actions

[View Repository](https://github.com/mhhuzaifa223/aws-production-deployment-case-study) · [Read the case study](https://mhhuzaifa.com/projects/client-hr-compliance-aws/)

## Personal Projects

### 1. Saleor E-Commerce Deployment on Amazon EKS

Deployed an open-source e-commerce application on AWS EKS using Terraform, Kubernetes manifests, Amazon RDS PostgreSQL, and Valkey, with HTTPS through an ALB and ACM.

- Automated AWS infrastructure provisioning with Terraform.
- Worked with Kubernetes deployments, services, ingress, and container images.
- Configured application integration with PostgreSQL (SSL) and Valkey.
- Set up Prometheus, Grafana, and Alertmanager with email alerts.
- Maintained a separate Helm chart, validated with `helm lint` and `helm template` in GitHub Actions.

**Technologies:** AWS, EKS, Terraform, Kubernetes, Helm, Docker, PostgreSQL, Valkey, Prometheus, Grafana

[View Repository](https://github.com/mhhuzaifa223/saleor-eks)

### 2. Secure CI/CD Pipeline for Tabulae

Built a CI/CD workflow using GitHub Actions to validate application changes and improve software delivery reliability.

- Automated backend tests and frontend linting.
- Validated Docker builds and production build steps.
- Added security checks for secrets and vulnerable dependencies.
- Investigated pipeline failures, environment configuration, imports, and database-related test issues.

**Technologies:** GitHub Actions, Docker, Python, JavaScript, Pytest, ESLint, Gitleaks, Trivy

[View Repository](https://github.com/mhhuzaifa223/project-02-ci-cd)

### 3. AWS Infrastructure Automation

Worked on infrastructure provisioning and verification using Terraform, Ansible, Jenkins, and AWS services.

- Automated infrastructure provisioning with Terraform, with remote state in an encrypted S3 bucket.
- Built a Jenkins pipeline with a saved plan and a manual approval step before apply.
- Used AWS Systems Manager and Ansible for Nginx and Linux health checks.
- Practised troubleshooting IAM permissions, AWS Systems Manager, Terraform state, and configuration issues.

**Technologies:** AWS, Terraform, Ansible, Jenkins, EC2, IAM, Systems Manager, Linux, Bash

[View Repository](https://github.com/mhhuzaifa223/project-03-terraform-ansible-jenkins)

### 4. AWS Observability Platform

Built an observability stack to monitor application health, collect metrics, centralize logs, and configure alert rules.

- Configured Prometheus for metrics collection and alert evaluation.
- Created Grafana dashboards for monitoring system and application health.
- Used Loki and Alloy for log collection and querying.
- Configured Blackbox Exporter for endpoint health checks.
- Troubleshot monitoring targets and container networking.

**Technologies:** Prometheus, Grafana, Loki, Alloy, Blackbox Exporter, Docker Compose

[View Repository](https://github.com/mhhuzaifa223/project-06-observability)

## 110 Days of DevOps Learning Journey

Completed a structured 110-day DevOps learning journey focused on building practical skills through hands-on projects, troubleshooting, and automation.

Throughout this journey, I worked with:

- **Linux & Bash:** Command-line tools, shell scripting, and system administration
- **Git & GitHub:** Version control and repository management
- **CI/CD:** Automated build, test, and deployment workflows
- **Docker:** Containerization and application deployment
- **Kubernetes:** Deployments, services, and container orchestration
- **Terraform:** Infrastructure as Code
- **AWS:** Cloud infrastructure and application deployment
- **Python:** Scripting and automation
- **GitOps:** Argo CD, Helm, and automated synchronization
- **Observability:** Prometheus, Grafana, centralized logging, and alerting

The journey helped me strengthen my understanding of DevOps workflows, troubleshoot technical problems, and connect individual tools into practical deployment and monitoring solutions.

My focus was not only on completing projects, but also on understanding how the tools work together and how to diagnose issues when things fail.

[View Repository](https://github.com/mhhuzaifa223/110-days-devops)

## Problem-Solving & Troubleshooting

I focus on understanding why a problem occurs, not just applying a temporary fix.

- Root-cause analysis and systematic debugging
- Linux system administration and command-line troubleshooting
- AWS infrastructure, IAM, networking, and permissions
- Docker containers and Kubernetes deployments
- CI/CD pipeline failures and build issues
- Application configuration and environment variables
- Logs, metrics, health checks, and alerting
- Infrastructure automation and configuration management
- Security scanning and dependency checks
- Technical documentation and continuous improvement

## Continuous Learning

I continue to improve my DevOps and cloud engineering skills through hands-on projects involving AWS, Kubernetes, infrastructure as code, CI/CD, observability, and security.

My goal is to build reliable, maintainable infrastructure and develop strong troubleshooting skills by working through real technical challenges.

## Education

**Master's in Software Engineering**  
Universitatea Politehnica Timișoara, Romania

## Connect With Me

- **Portfolio:** https://mhhuzaifa.com
- **GitHub:** https://github.com/mhhuzaifa223
- **LinkedIn:** https://www.linkedin.com/in/muhammad-huzaifa-668b63224
- **Upwork:** https://www.upwork.com/freelancers/~0190eca5f75b6f5ee0
- **Email:** mhhuzaifa223@gmail.com
- **Location:** Bucharest, Romania
