# HTTPD Ansible CI/CD Demo

## Project Objective
Automate Apache HTTPD installation and configuration on a RHEL server.

## Technologies
- Git
- GitHub
- GitHub Actions
- Ansible
- AWX
- RHEL

## CI Pipeline
1. Checkout source code
2. Install Ansible and lint tools
3. Validate YAML
4. Validate Ansible syntax
5. Run Ansible Lint

## Deployment
GitHub Actions will triggers AWX to deploy HTTPD on the target server.

## Target
rahul Linux VM: 192.168.1.39
tharun Linux VM: 192.168.1.45

