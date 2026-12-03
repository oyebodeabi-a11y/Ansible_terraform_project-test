# Ansible_terraform_project-test
This is a project test to provision multiple instances automatically and having a master controller to manage the instances. 

In the ansible controller:
For department a:
ansible -i inventory all -a "mkdir abi"
echo "i am working remotely" >> abi.txt
ls
cat abi.txt

## Project write up:
### AWS Cloud Infrastructure & DevOps Automation. 

I am currently working on a practical AWS Cloud Infrastructure and DevOps project.

The Scenario:

A cloud consulting company operating within AWS has four departments (A, B, C and D), each requiring a dedicated Ubuntu-based EC2 instance with specific compute requirements.

In addition, a fifth EC2 instance, called the Master Server, will be provisioned to centrally manage the deployment and configuration of all four departmental servers.

Infrastructure Requirements

All five EC2 instances must use Ubuntu and the same SSH key pair.

The specifications are:

Master Server: t3.micro

Department A: Minimum t3.micro

Department B: t3.medium

Department C: Minimum t3.micro

Department D: Minimum t3.micro

All four departmental instances must be deployed across different AWS Availability Zones.

Project Tasks and Deliverables

Task 1 – Automated Infrastructure Provisioning

Provision all five EC2 instances automatically, without manual instance creation.

Use the Master Server to orchestrate the provisioning and configuration of the four departmental EC2 instances.

Ensure the departmental instances are distributed across different Availability Zones.

Task 2 – Department A: Linux Administration

Connect to the departmental EC2 instance.

Create a directory and navigate into it.

Create a text file named abi.txt.

Write the following message into the file: "I am working remotely."

Task 3 – Department B: Kubernetes and Container Orchestration

Connect to the EC2 instance via SSH.

Deploy an Amazon Elastic Kubernetes Service (EKS) cluster.

Configure the cluster with a maximum of two worker nodes.

Task 4 – Department C: Web Server Configuration

Connect to the EC2 instance.

Install, configure and access an Apache Web Server.

Task 5 – Department D: CI/CD and DevOps Automation

Install and configure Jenkins.

Integrate Jenkins with a GitHub repository.

Install and configure the following Jenkins plugins:

Docker

Docker Pipeline

Stage View

Configure and execute a test CI/CD pipeline to validate the integration.

Task 6 – Master Server: Centralised Management and Orchestration

Provision a dedicated Master EC2 instance with a t3.micro instance type.

Use the Master Server as the central management machine.

From the Master Server, automate the provisioning and configuration of all four departmental EC2 instances.

Establish SSH connectivity between the Master Server and the departmental servers.

Solution: 

