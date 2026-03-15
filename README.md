# Terraform Scripts Monorepo

## Overview
This repository contains a collection of Terraform scripts designed to automate the deployment and management of cloud resources. The scripts are organized in a modular format, making it easier to manage and reuse code across different projects.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Directory Structure](#directory-structure)
3. [Prerequisites](#prerequisites)
4. [Usage](#usage)
5. [Examples](#examples)
6. [License](#license)

## Getting Started
To get started with the Terraform scripts in this repository, clone the repository to your local machine:

```bash
git clone https://github.com/rahulurane/terraform-scripts.git
cd terraform-scripts
```

Ensure that you have [Terraform](https://www.terraform.io/downloads.html) installed on your machine. 

## Directory Structure
The repository follows this directory structure:

```
terraform-scripts/
├── module-1/  # Description of the module
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── module-2/  # Description of another module
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
└── README.md  # Documentation for the repository
```

Each module contains its own set of Terraform files related to a specific service or architecture pattern.

## Prerequisites
Before running the Terraform scripts, ensure you have:
- An active cloud account (e.g., AWS, Azure, GCP)
- Appropriate permissions to create cloud resources

## Usage
1. Change to the desired module directory:
   ```bash
   cd module-1
   ```

2. Initialize Terraform:
   ```bash
   terraform init
   ```

3. Review the execution plan:
   ```bash
   terraform plan
   ```

4. Apply the configuration:
   ```bash
   terraform apply
   ```

5. To destroy the resources, run:
   ```bash
   terraform destroy
   ```

## Examples
Refer to the individual module directories for usage examples and detailed instructions on the resources being managed.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
