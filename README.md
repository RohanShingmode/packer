# AWS Packer AMI Builder

This project uses **HashiCorp Packer** to create a custom AWS AMI.

The AMI is built from an Ubuntu base image and installs:

- Nginx
- Git
- Docker Engine
- Custom Docker systemd service
- Static website from GitHub

## Project Structure

```
.
├── packer.json          # Packer template
├── packer-vars.json     # Variables (do not commit AWS credentials)
├── docker.service       # Custom Docker systemd service
└── README.md
```

## Prerequisites

- AWS Account
- IAM User with EC2 permissions
- Packer installed
- AWS Access Key
- AWS Secret Key

## Install the Amazon Builder Plugin

```bash
packer plugins install github.com/hashicorp/amazon
```

## Configure Variables

Update `packer-vars.json` with your AWS configuration.

Example:

```json
{
  "aws_access_key": "",
  "aws_secret_key": "",
  "region": "us-east-1",
  "source_ami": "",
  "instance_type": "t2.micro",
  "vpc_id": "",
  "subnet_id": ""
}
```

> **Note:** Never commit AWS credentials to Git. Add `packer-vars.json` to `.gitignore` or use environment variables.

## Validate the Template

```bash
packer validate --var-file=packer-vars.json packer.json
```

## Inspect the Template

```bash
packer inspect --var-file=packer-vars.json packer.json
```

## Build the AMI

```bash
packer build --var-file=packer-vars.json packer.json
```

## What the Build Does

- Launches a temporary EC2 instance
- Installs Nginx
- Installs Git
- Clones the sample website repository
- Configures Nginx
- Installs Docker
- Replaces the Docker systemd service
- Creates a custom AMI
- Terminates the temporary EC2 instance

## Output

After a successful build, Packer displays the created AMI ID.

Example:

```text
==> Builds finished. The artifacts of successful builds are:

--> amazon-ebs: AMIs were created:
us-east-1: ami-xxxxxxxxxxxxxxxxx
```

## Security Notes

- Do **not** store AWS Access Keys in Git.
- Use IAM roles whenever possible.
- If Docker Remote API (port 2375) is enabled, restrict network access or configure TLS for production environments.

## Author

**Rohan Shingmode**
