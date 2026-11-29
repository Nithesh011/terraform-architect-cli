# Terraform Architect CLI

An interactive, AI-CLI-native **Terraform Solutions Architect** powered by the official **HashiCorp Terraform MCP Server**.

Describe your cloud infrastructure in plain English inside any AI coding CLI or agentic IDE. The agent guides you through provider selection, region cost/AZ trade-offs, traffic sizing, and remote state setup—grounding every resource schema and provider version in live Terraform Registry documentation before generating a modular, validated codebase.

## Quick Start

1. Clone `github.com/Nithesh011/terraform-architect-cli` and `cd terraform-architect-cli`.
2. Run `make setup` to pull `hashicorp/terraform-mcp-server`.
3. Launch your AI CLI inside the folder and describe your architecture.

## Example Prompts

- *"I want to build a microservice architecture with 3 EC2 instances, an Application Load Balancer, security groups, a VPC, and RDS."*
- *"Design a multi-AZ Kubernetes cluster with managed node groups and private networking."*
- *"Create an S3 bucket and an EC2 instance with an IAM role allowing read/write access to that bucket."*

## Repository Layout

- `AGENTS.md` — Universal 5-stage Solutions Architect workflow rules
- `.mcp.json` — Official HashiCorp Terraform MCP Server definition
- `Makefile` — One-command MCP image setup (`make setup`) & cleanup (`make clean`)
- `templates/tags.tf.tmpl` — Standardized project/environment tagging convention
- `generated/` — Local output directory for generated Terraform stacks (ignored by Git)
