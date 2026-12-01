# AWS Multi-AZ Infrastructure & Kubernetes Platform (Terraform + GitHub Actions)

Production-ready Infrastructure as Code (IaC) setup provisioning an AWS VPC, public/private subnets, security groups for Kubernetes nodes, and an automated CI pipeline using GitHub Actions.

### Architecture & Tools
- **Cloud:** AWS (VPC, Subnets, Security Groups, EKS-ready networking)
- **IaC:** Terraform (`>= 1.5.0`)
- **CI/CD:** GitHub Actions (`terraform fmt`, `init`, and `validate` on every push/PR)
