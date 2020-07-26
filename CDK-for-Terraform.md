# Getting started with CDK for Terraform
### CDK for Terraform: Enabling Python & TypeScript Support

Hashicorp recently announced cdktf Cloud Development Kit for Terraform which currently supports Python3 and Typescript.
With cdktf we can write Terraform code in Python3 or Typescript instead of HCL which is the default language for Terraform.
Well, I thought of giving it a try and check out how it works out with Python3.

Developers are accustomed to using their own tooling and writing in familiar languages. For several years, HashiCorp Configuration Language (HCL) has been one of the fastest-growing languages at GitHub, and yet we have often heard the desire to provision infrastructure with familiar programming languages.

Terraform collaborated with AWS and their Cloud Development Kit (CDK) team to support this new project leveraging two key components of the AWS CDK: a set of language native frameworks for defining infrastructure and adaptors to an underlying provisioning tool. Using these libraries, the AWS CDK generates CloudFormation configuration. Similarly, the CDK for Terraform generates Terraform configuration to enable provisioning with Terraform. The adaptor works with any existing provider and modules hosted in the Terraform Registry. The core Terraform workflow remains the same, with the ability to plan changes before applying.


![Terraform-CDK-Flow](https://www.datocms-assets.com/2885/1594922228-cdk-providers.png?fit=max&fm=png&q=80&w=1500)

Terraform supported HCL and JSON, While HCL was meant to be read and written by people, JSON was meant to be machine-generated and consumed

## CDK for Terraform
With the CDK for Terraform project you can define infrastructure resources using the supported programming languages. The tool generates a Terraform configuration in JSON that can be applied with terraform apply or using the CDK for Terraform CLI with cdktf deploy. It supports polyglot languages by using the foundational libraries that the AWS CDK relies upon to generate and synthesize infrastructure configuration.

The CDK for Terraform project includes two packages:

“cdktf-cli” - A CLI that allows users to run commands to initialize, import, and synthesize CDK for Terraform applications.
“cdktf” - A library for defining Terraform resources using programming constructs.

![Demo: CDK for Terraform](https://youtu.be/Y9suaDVT-SY)

Install cdktf
To install the most recent stable release of cdktf, use npm.
npm install --global cdktf-cli