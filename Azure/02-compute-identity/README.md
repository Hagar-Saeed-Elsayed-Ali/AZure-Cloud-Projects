# Azure Compute and Identity Management

## Overview
A hands-on lab to deploy, secure and govern a Linux virtual machine in Microsoft Azure (West US 2).

## What I did
- Deployed an Ubuntu VM (`vm-web-01`) and connected using SSH keys
- Controlled inbound traffic with a Network Security Group
- Managed access with a Microsoft Entra ID group and Azure RBAC
- Stored the SSH private key in Azure Key Vault
- Reviewed disk encryption (SSE with platform-managed keys)
- Applied Azure Policy for tagging, naming and allowed resource types
- Set up a budget with cost alerts

## Services
Virtual Machines, Virtual Network, NSG, Entra ID, RBAC, Key Vault, Azure Policy, Cost Management

## Architecture
![Architecture](architecture.png)

## What I learned
-NSG rules are processed by priority, so an open SSH rule can override a restricted one.
-Granting access through Entra ID groups is easier to manage.
-Key Vault keeps secrets out of code and repositories.
-Azure Policy enforces naming and tagging standards.
-Budgets and alerts help control cost.
