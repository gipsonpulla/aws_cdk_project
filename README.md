# aws_cdk_project
With the AWS CDK, we describe our infrastructure using constructs in a high-level programming language such as Python, Java, or TypeScript. This then gets compiled into CloudFormation templates for us.


# Installing the AWS CDK
In order to use the CDK, you’ll need Node.js installed. Use npm to install the latest version of the cdk.
npm install -g aws-cdk
cdk version

# Deploy your first cdk project
#create a empty dir
mkdir first-cdk-stack && cd first-cdk-stack

# Initiate a new CDK project using python
cdk init app --language python
source .venv/bin/activate

# Install the packages required using pip
python3 -m pip install -r requirements.txt


