Ansible-Based Nginx Automation

Project Overview
Automated nginx web server deployment using Ansible

Architecture
*DevOps-Control: Ubuntu 24.04(10.0.2.3)
*DevOps-Target: Ubuntu 24.04(10.0.2.4)
* Ansible core: 2.16.3
* SSH:Passwordless authentication
*Network: DevOps-Network(NAT Network)

Technologies
*Ansible
*Ubuntu Linux
*Nginx
*YAML
*Jinja2
*SSH

Project Features
1. Remote server management
2. Automated Nginx installation
3. Dynamic website deployment
4. Jinja2 templates
5. Ansible variables
6. Handlers for Nginx restart
7. Idempotency testing
8. Service recovery

Project Structure

devops-ansible-project/
|--inventory.ini
|--README.md
|--playbook/
|    |__ install_nginx.yml
|__templates/
  __index.html.j2

Deployment Command

ansible-playbook -i inventory.ini playbook/install_nginx.yml -K

Website Verification

curl http://10.0.2.4

for HTTP status verification:

curl -I http://10.0.2.4

Expected Result

HTTP 200 OK

learning Outcomes
*Configuration management
*Infrastructure automation
*Remote server administration
*YAML playbook development
*Service management
*Jinja2 templating
*Troubleshooting and recovery

Project Status

Core Nginx automation and deployment tasks completed. Final documentation and project verification are in progress


