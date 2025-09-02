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

from aws_cdk import (
    Stack,
    aws_s3 as s3,
)
from constructs import Construct

class FirstCdkStackStack(Stack):

    def __init__(self, scope: Construct, construct_id: str, **kwargs) -> None:
        super().__init__(scope, construct_id, **kwargs)
        bucket = s3.Bucket(self, "my-first-bucket", bucket_name="gips-bucket")

In order to deploy our previously created application, we need to bootstrap our environment. This needs to be done once per account and region. The bootstrapping deploys some basic resources needed by the CDK into your account. Inside your project folder, run the following:

cdk bootstrap
cdk synth
cdk deploy
cdk destroy





