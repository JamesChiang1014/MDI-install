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
    
3. **Download https://code.visualstudio.com/**
   - install remote development
     
4. **Dwonload source code**
  - wget install https://jameschiang1001.s3.us-east-1.amazonaws.com/MDI-v2.3.0.zip
    
6. **Unzip MDI-v2.3.0.zip**
   - mkdir folder and move v2.3.0-ab8c4eb1.zip under folder
   - unzip v2.3.0-ab8c4eb1.zip
     
8. **Check /packages/cdk/README.md file**
   - fallow Configure AWS Credentials to follow the instructions
   
10. **Add user in congital user pool**
    
12. **use workshop to check service**
   - https://catalog.us-east-1.prod.workshops.aws/workshops/6658b6c2-55a1-4ecd-8717-469e94472c6b/en-US/usecases/medicaltranslator

13. **related document**
   - https://amzn-chn.feishu.cn/docx/GqzFdGS1Wov4TlxtwJWcPfgDnxh
     
