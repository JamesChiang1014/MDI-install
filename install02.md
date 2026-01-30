# Medical Deep Insight Agents CDK

This is the CDK package for MDIA, which is used to deploy the solution to your AWS account. Learn more about CDK: [What is the AWS CDK?](https://docs.aws.amazon.com/cdk/v2/guide/home.html)

There are couple CDK commands for deploy the MDIA or Insight Core Service.

## Prerequisites

This section outlines the steps required to prepare your environment for deploying Medical Deep Insight Agents.

### Deployment Environment

We recommend using an EC2 instance in the target deployment region for CDK deployment. This approach ensures proper network connectivity and permissions.

#### Setting Up an EC2 Instance

1. **Launch the Instance**
   - Log in to the AWS Management Console
   - Navigate to the EC2 service
   - Click "Launch Instance"

2. **Configure Instance Details**
   - **Name**: MDI-CDK-Deployment-Instance (or any identifiable name)
   - **AMI**: Deep Learning OSS Nvidia Driver AMI GPU PyTorch 2.7 (Ubuntu 22.04)
   - **Instance Type**: t3.xlarge
   - **Key Pair**: Select existing or create new
   - **Network Settings**:
     - VPC: Select one with access to target ECR repository
     - Subnet: Choose appropriate subnet
     - Security Group: Ensure SSH access (port 22) is allowed
   - **Storage**: At least 200GB SSD storage
   - **IAM Role**: 
     - Standard: Role with AdministratorAccess policy
     - Alternative: Role with least privilege permissions (see [Appendix](#least-privilege))

3. **Complete Setup**
   - Click "Launch Instance"
   - Wait for "Running" status
   - Connect to the instance using SSH

### AWS Configuration

#### Configure AWS Credentials

1. **Set AWS CLI Region**
   ```bash
   aws configure set region <target-deployment-region>
   ```

2. **Credential Notes**
   - Only the region needs to be configured
   - Access key ID, secret access key, and output format are not required if using IAM role
   - Ensure the instance has the appropriate IAM role attached

3. **Verify Configuration**
   ```bash
   aws sts get-caller-identity
   ```
   This command confirms your credentials by returning account ID, user ID, and ARN.

### Required Software Installation

1. **Install Node.js v20**
   ```bash
   NODE_VERSION="20.12.0"
   if ! node --version 2>/dev/null | grep -qE "v20\."; then
       echo "Installing Node.js $NODE_VERSION..."
       curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
       sudo apt install -y nodejs
   fi
   ```

2. **Install Yarn**
   ```bash
   sudo corepack enable && corepack prepare yarn@stable --activate && yarn -v | cat
   ```

3. **Navigate to Project Directory**
   ```bash
   cd medical-deep-insight-agents
   ```

4. **Install Smithy**
   ```bash
   mkdir -p smithy-install/smithy && \
    unzip -qo assets/smithy-cli-linux-x86_64.zip -d smithy-install && \
    mv smithy-install/smithy-cli-linux-x86_64/* smithy-install/smithy 
   ```
   ```bash
   sudo smithy-install/smithy/install
   ```

5. **Install Project Dependencies**
   ```bash
   yarn workspace @ink-ai/core run build:sdk
   yarn install
   yarn lerna run build:lib
   ```

### CDK Bootstrap (First-time Setup)

If you haven't previously bootstrapped CDK in your AWS account:

```bash
yarn workspace cdk run cdk bootstrap -a "yarn ts-node --prefer-ts-exts bin/constructor-core.ts"
```

### SSL Certificate Setup (Optional)

For testing or internal environments, you may need self-signed SSL certificates:

1. **Generate Private Key**
   ```bash
   openssl genrsa -out mdia.key 2048
   ```

2. **Create Certificate Signing Request (CSR)**
   ```bash
   openssl req -new -key mdia.key -out mdia.csr
   ```
   
   You'll need to provide this information:
   - Country Name (2 letter code): e.g., `US`
   - State/Province: e.g., `California`
   - City/Locality: e.g., `San Francisco`
   - Organization Name: Your organization name
   - Organizational Unit: Department name (optional)
   - Common Name: **Important** - Your domain name or IP address
   - Email Address: Your email address

3. **Generate Self-Signed Certificate**
   ```bash
   openssl x509 -req -days 365 -in mdia.csr -signkey mdia.key -out mdia.crt
   ```

4. **Import to AWS Certificate Manager (ACM)**
   ```bash
   aws acm import-certificate \
       --certificate fileb://mdia.crt \
       --private-key fileb://mdia.key
   ```

   **Important Notes:**
   - Self-signed certificates trigger browser security warnings
   - Recommended only for development/testing environments
   - Use trusted CA certificates for production
   - Save the ACM certificate ARN for deployment

### Deployment with Certificate

After setting up your certificate, you can deploy using the ACM certificate ARN:

```bash
yarn workspace cdk deploy --parameters acmCertificateArn="arn:aws:acm:region:account:certificate/certificate-id" --parameters customDomain="your-custom-domain.com"
```

Replace the ARN with either the self-signed certificate you just created or a valid ACM certificate. The `customDomain` parameter is optional - if not provided, the ALB domain will be used by default.

For different deployment variants (such as with existing VPC, with OIDC, etc.), please refer to the deployment commands in the sections below.

### DNS Configuration (Optional)

If you've specified a `customDomain` parameter during deployment, you'll need to configure your DNS settings:

1. After deployment, note the CDK output value `albDnsName`
2. Create a CNAME DNS record for your custom domain that points to this `albDnsName` value

For example:
```
your-custom-domain.com  CNAME  albDnsName-value.region.elb.amazonaws.com
```

This step is necessary to route traffic from your custom domain to the AWS Application Load Balancer.

## MDIA CDK commands

### MDIA

This is the default command to deploy the whole MDIA with frontend portal.
It will spin up a small t4g.medium RDS for storage. Please change the code manually in `packages/cdk/lib/storage-stack.ts` to change to a larger instance or enable Multi-AZ cluster.

The authorization method is Cognito User Pool.

**Deploy command**

```bash
$ yarn workspace cdk deploy --parameters <params_name>="<params_value>" 
```

**Params**

Base params:

| Params | description | default value |
|---|---|---|
| verbose | If "Yes", the log of core service in cloudwatch will contain incoming event and debug level logs. Caution: disable the param in production environment for preventing information disclosure. | No |
| trackingEnabled | If "Yes", enable X-ray tracking for core service, it might generate extra fees. | No |
| brandName | The brand name for LLM role definition. | Amazon AI Writing Assistant |
| companyName | The company name for LLM role definition. | Amazon |
| teamName | The develop team name for LLM role definition. | AWS |
| domainPrefix | The domain prefix for Cognito User Pool. Modify the prefix if you wish to deploy multiple MDIA in single AWS account. | ink-ai |
| customDomain | The custom domain of MDIA portal page. |  |
| acmCertificateArn | The ACM certificate ARN for the custom domain. Required field, can be used with a self-signed certificate. |  |

Bedrock related params:

You can customize MDIA's bedrock configuration by setting various parameters, which allow you to specify the model family and enable cross-region or cross-account inference capabilities.

| Params | description | default value |
|---|---|---|
| bedrockRegion | The target bedrock region. You can choose to call bedrock other than the region of solution deployment. Leave it blank to use Bedrock in current region  |  |
| bedrockEndpoint | The alternative endpoint to access Bedrock service. Leave it blank to use Bedrock with default AWS endpoint  |  |
| bedrockAccessKeyId | The optional AWS access key ID for calling Bedrock  |  |
| bedrockSecretAccessKey | The optional AWS secret access key for calling Bedrock  |  |
| bedrockModelFamily | The optional model family for calling Bedrock. You'll need to change the parameter in order to use Amazon Nova family models or DeepSeek R1 instead of Claude.  |  claude |
| opusEnabled | Allow to invoke Claude3 Opus model (only applicable when modelFamily is 'claude')  | No |

Custom model related params:

By defining the following parameters, the Medical Deep Insight Agents could connect to OpenAI-compatible Large Language Models (LLMs) instead of using Amazon Bedrock.

| Params | description | default value |
|---|---|---|
| customLlmEndpoint | Please provide a custom large language model API key that is compatible with the OpenAI API Schema. | |
| customLlmApiKey | Please provide a custom large language model API key that is compatible with the OpenAI API Schema. | |
| customDefaultLlmId | Please provide a default custom large language model ID that is compatible with the OpenAI API Schema. | |
| customTranslationLlmId | Please provide a custom large language model ID that is used to perform translation related tasks. Leave this field blank to use default model | |
| customArticleLlmId | Please provide a custom large language model ID that is used to perform article generating related tasks. Leave this field blank to use default model | |
| customEmbeddingEndpoint | Please provide a custom embedding model API endpoint that is compatible with the OpenAI API schema. Leave this field blank to use Bedrock models. | |
| customEmbeddingApiKey | Please provide a custom embedding model API key that is compatible with the OpenAI API Schema. | |
| customEmbeddingId | Please provide a custom embedding model ID. | |
| customEmbeddingDimension | Please provide a default custom embedding output dimension. | 1024 |
| isReasoningModel | The custom model can be specified as either a Reasoning model or not (Currently only supports DeepSeek R1 series models)  | No |

OCR related params:

| Params | description | default value |
|---|---|---|
| textinAppId | The App ID for TextIn OCR service | |
| textinSecretCode | The Secret Code for TextIn OCR service | |
| textinBaseEndpoint | The Base Endpoint URL for TextIn OCR service | https://api.textin.com |

**Output**

Basic outputs:

| Output | description |
|---|---|
| portalUrl | The url for MDIA frontend page |
| oidcCallbackUrl | The OIDC callback URL to config custom IDP integration |
| cognitoIssuer | The OIDC issuer of Cognito User Pool |
| cognitoUserPoolId | The Cognito User Pool ID |

API related outputs:

| Output | description |
|---|---|
| apiHost | The API endpoint of Insight Service, auth via OIDC ID token |
| wsHost | The WebSocket endpoint of Insight Service, auth via OIDC access token in query string  |
| coreApiURL | The API endpoint of Insight Core, it's a ALB in private subnet, you'll need to create a public ALB for the ECS task if you want to publicly access the Core Service. |
| coreServiceApiKeyName | The secret manager secret name of Insight Core API key. It's a bearer token. |

Knowledge Base Connector outputs:

| Output | description |
|---|---|
| coreApiRoleName | The role name of Insight Core is used to grant the necessary permissions to the Knowledge Base Connector stack. This allows the Insight Core to invoke the Knowledge Base Connector. |

### MDIA with Existing VPC

Deploy the complete MDIA using an existing VPC.
It will spin up a small t4g.medium RDS for storage. Please change the code manually in `packages/cdk/lib/storage-stack.ts` to change to a larger instance or enable Multi-AZ cluster.

The authorization method is Cognito User Pool.

**Deploy command**

```bash
$ yarn workspace cdk deploy:existing-vpc --parameters <params_name>="<params_value>" 
```

**Additional Params**

| Params | description | default value |
|---|---|---|
| vpcId | The VPC to place ALB and ECS service |  |
| publicSubnets | The public subnets to place ALB | |
| privateSubnets | The private subnet IDs in the selected VPC. Please provide two subnets at least delimited by comma. |  |

### MDIA with OIDC

Use external OIDC IdP to authenticate API.

**Deploy command**

```bash
$ yarn workspace cdk deploy:oidc --parameters <params_name>="<params_value>" 
```

**Additional Params**

| Params | description | default value |
|---|---|---|
| oidcDomain | The domain of OIDC provider |  |
| oidcClientId | The client id of OIDC integration | |
| oidcClientSecret | The client secret of OIDC integration | |

**Additional Output**

| Output | description |
|---|---|
| oidcRedirectUri | The OIDC redirect URI, please add this value into OIDC provider's allowed redirect URIs. |

### MDIA with OIDC and Existing VPC

Deploy the complete MDIA using an existing VPC and OIDC.

**Deploy command**

```bash
$ yarn workspace cdk deploy:oidc:existing-vpc --parameters <params_name>="<params_value>" 
```

**Additional Params**

| Params | description | default value |
|---|---|---|
| vpcId | The VPC to place ALB and ECS service |  |
| publicSubnets | The public subnets to place ALB.  Please provide two subnets at least delimited by comma. | |
| privateSubnets | The private subnet IDs in the selected VPC. Please provide two subnets at least delimited by comma. |  |


## Insight Core

### InsightCoreAlb

It's the CDK command to deploy Insight Core without portal with public ALB + ECS.

The Insight Core stack offers two distinct variants: a full version with OpenSearch that supports importing a large glossary library with over 2,000 terms, and a lite version without this feature but at a lower cost.

**Deploy command (Full version)**

```bash
$ yarn workspace cdk deploy:core:alb --parameters <params_name>="<params_value>" 
```

**Deploy command (Lite version)**

```bash
$ yarn workspace cdk deploy:core:alb:lite --parameters <params_name>="<params_value>" 
```
**Params**

| Params | description | default value |
|---|---|---|
| verbose | If "Yes", the log of core service in cloudwatch will contain incoming event and debug level logs. Caution: disable the param in production environment for preventing information disclosure. | No |
| trackingEnabled | If "Yes", enable X-ray tracking for core service, it might generate extra fees. | No |
| brandName | The brand name for LLM role definition. | Amazon AI Writing Assistant |
| companyName | The company name for LLM role definition. | Amazon |
| teamName | The develop team name for LLM role definition. | AWS |
| vpcId | The VPC to place ALB and ECS service |  |
| publicSubnets | The public subnets to place ALB | |
| privateSubnets | The private subnets to place ECS service | |

You can customize MDIA's bedrock configuration by setting various parameters, which allow you to specify the model family and enable cross-region or cross-account inference capabilities.

| Params | description | default value |
|---|---|---|
| bedrockRegion | The target bedrock region. You can choose to call bedrock other than the region of solution deployment. Leave it blank to use Bedrock in current region  |  |
| bedrockEndpoint | The alternative endpoint to access Bedrock service. Leave it blank to use Bedrock with default AWS endpoint  |  |
| bedrockAccessKeyId | The optional AWS access key ID for calling Bedrock  |  |
| bedrockSecretAccessKey | The optional AWS secret access key for calling Bedrock  |  |
| bedrockModelFamily | The optional model family for calling Bedrock. You'll need to change the parameter in order to use Amazon Nova family models or DeepSeek R1 instead of Claude.  |  claude |
| opusEnabled | Allow to invoke Claude3 Opus model (only applicable when modelFamily is 'claude')  | No |

Custom model related params:

By defining the following parameters, the Medical Deep Insight Agents could connect to OpenAI-compatible Large Language Models (LLMs) instead of using Amazon Bedrock.

| Params | description | default value |
|---|---|---|
| customLlmEndpoint | Please provide a custom large language model API key that is compatible with the OpenAI API Schema. | |
| customLlmApiKey | Please provide a custom large language model API key that is compatible with the OpenAI API Schema. | |
| customDefaultLlmId | Please provide a default custom large language model ID that is compatible with the OpenAI API Schema. | |
| customTranslationLlmId | Please provide a custom large language model ID that is used to perform translation related tasks. Leave this field blank to use default model | |
| customArticleLlmId | Please provide a custom large language model ID that is used to perform article generating related tasks. Leave this field blank to use default model | |
| customEmbeddingEndpoint | Please provide a custom embedding model API endpoint that is compatible with the OpenAI API schema. Leave this field blank to use Bedrock models. | |
| customEmbeddingApiKey | Please provide a custom embedding model API key that is compatible with the OpenAI API Schema. | |
| customEmbeddingId | Please provide a custom embedding model ID. | |
| customEmbeddingDimension | Please provide a default custom embedding output dimension. | 1024 |
| isReasoningModel | The custom model can be specified as either a Reasoning model or not (Currently only supports DeepSeek R1 series models)  | No |

OCR related params:

| Params | description | default value |
|---|---|---|
| textinAppId | The App ID for TextIn OCR service | |
| textinSecretCode | The Secret Code for TextIn OCR service | |
| textinBaseEndpoint | The Base Endpoint URL for TextIn OCR service | https://api.textin.com |

**Output**

| Output | description |
|---|---|
| coreApiURL | The API endpoint of Insight Core |
| coreDocumentUrl | The API document for Insight Core |
| coreBucket | The S3 bucket for upload files to Insight Core, like documents that to be translated. |
| coreApiCallerPolicyName | The IAM policy that allow client to invoke Insight Core and upload files to core bucket. |
| coreServiceApiKeyName | The secret manager secret name of Insight Core API key. It's a bearer token. |

### InsightCorePrivate

It's the command to deploy Insight Core without portal with private ALB + ECS. Fore more detail please refer to [Insight Core Service](../core//README.md)

**Deploy command (Full version)**

```bash
$ yarn workspace cdk deploy:core:private --parameters <params_name>="<params_value>" 
```
**Deploy command (Lite version)**

```bash
$ yarn workspace cdk deploy:core:private:lite --parameters <params_name>="<params_value>" 
```
**Additional Params**

| Params | description | default value |
|---|---|---|
| vpcId | The VPC to place ALB and ECS service |  |
| privateSubnets | The private subnets to place ALB and ECS service | |

**Additional Output**

| Output | description |
|---|---|
| coreApiURL | The API endpoint of Insight Core (In private subnet) |
| coreDocumentUrl | The API document for Insight Core (In private subnet) |

## Knowledge Base Connectors

The Knowledge Base Connectors enable you to link Insight Core Service to diverse external knowledge bases. Workflows such as article generation can retrieve insights from these knowledge bases and generate more well-informed content.


The Medical Deep Insight Agents offers a range of pre-built Knowledge Base Connectors, including a PubMed connector and a Search Engine connector.

To enable the Insight Core Service to invoke a connector, each connector requires a parameter called `grantRoleName`. You can find this parameter's value in the output `coreApiRoleName` of a deployed Medical Deep Insight Agents or Insight Core.

### PubMed connector

The PubMed Connector allows you to access and retrieve information from PubMed, a free database including primarily the MEDLINE database of references and abstracts on life sciences and biomedical topics. With this connector, you can integrate insights from millions of scientific publications into your writing workflows.

**Deploy command**

```bash
$ yarn workspace cdk deploy:connector:pubmed --parameters <params_name>="<params_value>" 
```

**Params**

| Params | description | default value |
|---|---|---|
| apiKey | (Optional) Parameter defines the api key to use.  You can still utilize the PubMed Connector without providing an API key. However, supplying a valid PubMed API key can significantly enhance the concurrent API invocation limit, increasing it from 3 requests per second to 10 requests per second. You can obtain an free API key following this [document](https://support.nlm.nih.gov/knowledgebase/article/KA-05317/en-us) |  |
| grantRoleName | The name of the Role to which the invoke connector permission needs to be added. | |

**Output**

| Output | description |
|---|---|
| ConnectorName | The Function Name of Connector. To import this connector, you need to provide the name to the Medical Deep Insight Agents. Alternatively, you can pass the name to the API of the Insight Core Service to invoke this connector. |

### Search engine connector

The Search engine connector allows you to query various search engines like Google, Bing, Baidu, and others using the SerpAPI.

**Deploy command**

```bash
$ yarn workspace cdk deploy:connector:serpapi --parameters <params_name>="<params_value>" 
```

**Params**

| Params | description | default value |
|---|---|---|
| apiKey | Parameter defines the api key to use. Visit https://serpapi.com/ to obtain an API key. | |
| engine | The search engine to be used. | google |
| grantRoleName | The name of the Role to which the invoke connector permission needs to be added. | |

**Output**

| Output | description |
|---|---|
| ConnectorName | The Function Name of Connector. To import this connector, you need to provide the name to the Medical Deep Insight Agents. Alternatively, you can pass the name to the API of the Insight Core Service to invoke this connector. |


## Appendix

### Least privilege

The minimum level of privilege IAM policy needed to deploy MDIA is:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ssm:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["ecr:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["ec2:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["cognito-idp:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["cognito-identity:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["execute-api:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["apigateway:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["es:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["opensearch:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["application-autoscaling:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["ecs:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["sns:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["cloudformation:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["sqs:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["elasticloadbalancing:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["logs:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["lambda:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["dynamodb:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["secretsmanager:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetPolicy",
        "iam:AttachRolePolicy",
        "iam:DeleteRole",
        "iam:PassRole",
        "iam:RemoveRoleFromInstanceProfile",
        "iam:CreateServiceLinkedRole",
        "iam:ListPolicies",
        "iam:CreateInstanceProfile",
        "iam:AddRoleToInstanceProfile",
        "iam:CreateRole",
        "iam:ListRolePolicies",
        "iam:TagRole",
        "iam:ListRoles",
        "iam:DeleteRolePolicy",
        "iam:GetRolePolicy",
        "iam:GetInstanceProfile",
        "iam:DeleteInstanceProfile",
        "iam:DetachRolePolicy",
        "iam:GetRole",
        "iam:PutRolePolicy",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["rds:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["cloudwatch:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["bedrock:*"],
      "Resource": ["*"]
    },
    {
      "Effect": "Allow",
      "Action": ["xray:*"],
      "Resource": ["*"]
    },
    {
      "Sid": "VisualEditor0",
      "Effect": "Allow",
      "Action": "acm:ImportCertificate",
      "Resource": "*"
    }
  ]
}

```
