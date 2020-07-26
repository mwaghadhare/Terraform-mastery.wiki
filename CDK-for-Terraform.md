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

### Getting Started
The community preview for CDK for Terraform includes features that allow a user familiar with Terraform to write programming constructs and generate Terraform configuration in JSON files. Use the CDK for Terraform CLI to initialize a project in either Typescript or Python.

The example for getting started uses TypeScript. Begin by installing Node.js, yarn.

### Next, install the CDK for Terraform globally.

`$ npm install -g cdktf-cli`

Once the installation is done you can check the cdktf installation via cdktf

`Commands:
  cdktf deploy [OPTIONS]   Deploy the given stack
  cdktf destroy [OPTIONS]  Destroy the given stack
  cdktf diff [OPTIONS]     Perform a diff (terraform plan) for the given stack
  cdktf get [OPTIONS]      Generate CDK Constructs for Terraform providers and modules.
  cdktf init [OPTIONS]     Create a new cdktf project from a template.
  cdktf login              Retrieves an API token to connect to Terraform Cloud.
  cdktf synth [OPTIONS]    Synthesizes Terraform code for the given app in a directory.                                                                                                                                  [aliases: synthesize]`

`Options:
  --version          Show version number                                                                                                                                                                                             [boolean]
  --disable-logging  Dont write log files. Supported using the env CDKTF_DISABLE_LOGGING.                                                                                                                            [boolean] [default: true]
  --log-level        Which log level should be written. Only supported via setting the env CDKTF_LOG_LEVEL                                                                                                                            [string]
  -h, --help         Show help                                                                                                                                                                                                       [boolean]`

`Options can be specified via environment variables with the "CDKTF_" prefix (e.g. "CDKTF_OUTPUT")`

### Initialize a New Project
Some sample project work we will create a project where we will deploy Nginx on top of Docker using cdktf and Python3. For the Typescript example please check terraform-cdk.

`mkdir python-docker && cd $_`

Initialize the project with the init command. We will use the --local flag so that infrastructure state will be stored locally.

`cdktf init --template=python --local`

Make sure you pass python and not python3 else you will get below error

`Invalid values: Argument: template, Given: "python3", Choices: "python", "typescript"`

cdktf will generate the template for us, in our case, we will be using docker to get Nginx running so make sure to change the provider in cdktf.json

`{
  "language": "python",
  "app": "pipenv run ./main.py",
  "terraformProviders": ["docker"],
  "codeMakerOutput": "imports"
}`

Run the get command to download the dependencies for using Docker with Python.

`cdktf get`

Now add your code in main.py file for building Docker

First import the Docker provider, this means the imports is local directory created by above command

`from imports.docker import Image, Container`

followed by following code:

`docker_image = Image(self, 'nginx-latest', name='nginx:latest', keep_locally=False)`

`Container(self, 'nginx-cdktf', name='nginx-python-cdktf',
                  image=docker_image.name, ports=[
                      {
                          'internal': 80,
                          'external': 8000
                      }], privileged=False)`

Add the dependencies in Pipenv file in our case

`[packages]
constructs="3.0.4"
cdktf="0.0.12"`

Pipenv will throw an error if you don't define the version for the packages

Run pipenv to get all the dependencies to install the pipenv check the official website pipenv

`pipenv install`

Now compile and generate Terraform configuration

`cdktf synth`

The above command will create a folder called cdktf.out that contains all Terraform JSON configuration that was generated.

We can run the regular Terraform commands

`cd cdktf.out
terraform init
terraform plan
terraform apply`

OR

We can deploy

`cdktf deploy`

## Now time to watch Real Demo:  
[CDK-Demo-CLICK-HERE](https://asciinema.org/a/349186)
