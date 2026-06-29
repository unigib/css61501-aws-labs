Infrastructure as Code (IaC) allows you to manage cloud resources using configuration files instead of manual clicks. This tutorial introduces undergraduate students to AWS IaC using AWS CloudFormation, the native tool that uses YAML templates to launch resources automatically.

Here is a beginner-friendly guide to launching your first cloud infrastructure using code.
------------------------------
## 🧱 Core Concepts to Know
Before writing code, understand these three fundamental terms:

* IaC: Writing text files to define, deploy, and update IT infrastructure.
* Template: A YAML or JSON file containing the blueprint of your resources.
* Stack: A single unit of managed AWS resources created by a template

------------------------------
## 🛠️ Prerequisites

* An active AWS Account (AWS Academy accounts provided by your professor are ideal).
* A basic text editor (like VS Code or Notepad++).
* Basic understanding of cloud concepts (like Virtual Machines/EC2)

------------------------------
## 💻 Step-by-Step Tutorial: Deploy an EC2 Instance
We will write a template to launch a single Amazon EC2 instance (a virtual server) inside your AWS account.

## 1. Write the Code
Create a new file named my-first-template.yaml and paste the following code into it:

AWSTemplateFormatVersion: '2010-09-09'
Description: AWS IaC Tutorial - Launches an S3 Bucket and a connected Web Application.

Resources:
  # 1. Amazon S3 Bucket for storage
  MyStorageBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "undergrad-tutorial-bucket-${AWS::AccountId}" # Must be globally unique
      VersioningConfiguration:
        Status: Enabled

  # 2. Security Group to allow web traffic (Port 80)
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow HTTP traffic to the web app
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0 # Allows access from anywhere on the internet

  # 3. EC2 Instance hosting the Web Application
  MyWebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-051f7e7f6c2f40dc1 # Amazon Linux 2023 in us-east-1
      InstanceType: t2.micro
      SecurityGroupIds:
        - !Ref WebSecurityGroup
      Tags:
        - Key: Name
          Value: Undergrad-Web-App
      # Script to install Apache and configure the web app on startup
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          # Update OS and install Apache Web Server
          dnf update -y
          dnf install httpd -y
          systemctl start httpd
          systemctl enable httpd
          
          # Create a custom landing page displaying infrastructure details
          echo "<h1>Welcome to your AWS IaC Web Application!</h1>" > /var/www/html/index.html
          echo "<p>This app was deployed automatically using CloudFormation.</p>" >> /var/www/html/index.html
          echo "<p><strong>Connected S3 Bucket:</strong> undergrad-tutorial-bucket-${AWS::AccountId}</p>" >> /var/www/html/index.html

Outputs:
  WebsiteURL:
    Description: URL for the newly deployed web application
    Value: !Sub "http://${MyWebServer.PublicDnsName}"


## 2. Deploy via AWS Console 

   1. Log in to your AWS Management Console.
   2. Search for CloudFormation in the top search bar and click it.
   3. Click the orange Create stack button (select "With new resources").
   4. Under Prerequisite, select Template is ready.
   5. Under Specify template, select Upload a template file, choose your my-first-template.yaml, and click Next.
   6. Enter a Stack name (e.g., Undergrad-IaC-Stack) and click Next.
   7. Leave default settings on the Configure stack options page and click Next.
   8. Scroll to the bottom and click Submit. [18, 19, 20, 21, 22] 

## 3. Verify the Deployment

* CloudFormation will show the status CREATE_IN_PROGRESS.
* Click the Refresh button. Within 1–2 minutes, it will change to CREATE_COMPLETE.
* Navigate to the EC2 Dashboard in your console. You will see a new virtual server running named Undergrad-Tutorial-Server. [23, 24, 25, 26, 27] 

## 4. Clean Up (Crucial Cloud Habit)
To avoid accidental charges, always delete resources when you finish a lab: [28] 

   1. Go back to the CloudFormation dashboard.
   2. Select your stack (Undergrad-IaC-Stack).
   3. Click Delete at the top right, then confirm by clicking Delete stack.
   4. AWS will automatically delete the EC2 instance for you.

------------------------------
## 📊 Alternative IaC Tools
While CloudFormation is native to AWS, you will encounter other popular tools in the industry: [34, 35] 

| Tool [36, 37, 38, 39, 40] | Language Used | Pros | Cons |
|---|---|---|---|
| AWS CloudFormation | YAML / JSON | No setup required; native to AWS | Only works for AWS resources |
| Terraform | HCL (HashiCorp) | Multi-cloud (AWS, Azure, GCP) | Requires managing a state file |
| AWS CDK | Python, TypeScript, Java | Write infra using standard code | Harder learning curve for beginners |


[1] [https://blog.symphonia.io](https://blog.symphonia.io/posts/2025-07-28_infrastructure_as_code_for_organizations)
[2] [https://gartsolutions.com](https://gartsolutions.com/cloud-infrastructure-as-a-service-iaas/)
[3] [https://www.env0.com](https://www.env0.com/blog/infrastructure-as-code-101)
[4] [https://medium.com](https://medium.com/@stavocha/choosing-the-right-iac-tool-a-practical-guide-for-startups-bdccb36cea2b)
[5] [https://www.supportpro.com](https://www.supportpro.com/blog/what-is-cloudformation-and-its-concept/)
[6] [https://stackify.com](https://stackify.com/what-is-infrastructure-as-code-how-it-works-best-practices-tutorials/)
[7] [https://www.tenupsoft.com](https://www.tenupsoft.com/blog/how-to-design-a-scalable-cloud-application-architecture.html)
[8] [https://builder.aws.com](https://builder.aws.com/content/30BPBlcg2ZIgES5e6rqa5pDDfaU/from-manual-aws-resources-to-infrastructure-as-code)
[9] [https://builder.aws.com](https://builder.aws.com/content/30BPBlcg2ZIgES5e6rqa5pDDfaU/from-manual-aws-resources-to-infrastructure-as-code)
[10] [https://amolkokje.medium.com](https://amolkokje.medium.com/aws-cloudformation-basics-and-tutorial-6a60d4de958c)
[11] [https://www.udemy.com](https://www.udemy.com/course/aws-cloudformation-simplified-hands-on-learning/)
[12] [https://dev.to](https://dev.to/aws-builders/getting-started-with-aws-tips-that-actually-helped-me-35b9)
[13] [https://medium.com](https://medium.com/@ckekula/demystifying-virtualization-in-cloud-computing-bd5e9a207154)
[14] [https://www.scaler.com](https://www.scaler.com/topics/aws/how-to-create-ec2-instance-in-aws/)
[15] [https://medium.com](https://medium.com/emojot-engineering/how-we-handle-high-traffic-on-aws-using-ecs-and-auto-scaling-with-zero-downtime-2e7c3d51a823)
[16] [https://medium.com](https://medium.com/@darkotechops/how-to-launch-amazon-ec2-instances-in-multiple-availability-zones-hands-on-lab-3987ef5d783e)
[17] [https://github.com](https://github.com/aws-samples/elevate-your-aws-iam-policy-using-iam-access-analyzer)
[18] [https://medium.com](https://medium.com/avmconsulting-blog/protecting-your-web-application-or-apis-using-aws-waf-1829ff79275a)
[19] [https://www.yugabyte.com](https://www.yugabyte.com/blog/connecting-a-spring-boot-application-to-yugabyte-cloud-and-deploying-it-on-amazon-elastic-kubernetes-service-eks/)
[20] [https://leaherb.com](https://leaherb.com/aws-cloudformation-tutorial-101/)
[21] [https://tutorialsdojo.com](https://tutorialsdojo.com/effectively-set-up-your-virtual-private-cloud-using-cloudformation/)
[22] [https://www.ibm.com](https://www.ibm.com/docs/en/kubecost/self-hosted/1.x?topic=integrations-aws-cloud-billing-integration)
[23] [https://docs.teradata.com](https://docs.teradata.com/r/Teradata-VantageTM-on-AWS-DIY-Installation-and-Administration-Guide/April-2020/Deploying-Teradata-Components-Separately/Deploying-Vantage-Using-AWS-CloudFormation)
[24] [https://www.easydeploy.io](https://www.easydeploy.io/blog/setup-ci-cd-pipeline-using-github-actions-for-reactjs-application-hosted-on-aws-ec2/)
[25] [https://circleci.com](https://circleci.com/blog/simultaneous-multi-cloud-deployment-to-aws-and-gcp/)
[26] [https://github.com](https://github.com/aws-samples/aws-health-aware)
[27] [https://medium.com](https://medium.com/@shukla.chandan12/aws-certified-solution-architect-associate-series-ec2-deep-dive-tutorial-3-1515ebd348a7)
[28] [https://dev.to](https://dev.to/aws-builders/aws-cloud-path-week-13-aws-networking-workshop-part-3-security-controls-deep-dive-dkg)
[29] [https://github.com](https://github.com/aws-samples/amazon-sagemaker-r-kernel-access-data-sources)
[30] [https://k21academy.com](https://k21academy.com/azure-aiml/azure-ai-102-certification-course-k21-academy/)
[31] [https://blogs.oracle.com](https://blogs.oracle.com/cloud-infrastructure/getting-started-with-the-resource-manager-on-oracle-cloud-infrastructure)
[32] [https://github.com](https://github.com/aws-solutions-library-samples/guidance-for-ultra-low-latency-machine-learning-feature-stores-on-aws)
[33] [https://docs.rundeck.com](https://docs.rundeck.com/docs/manual/jobs/job-plugins/node-steps/aws.html)
[34] [https://medium.com](https://medium.com/@akpawar.jd/comprehensive-guide-to-building-a-web-application-using-infrastructure-as-code-iac-b411acb46e45)
[35] [https://www.wiz.io](https://www.wiz.io/academy/application-security/what-is-infrastructure-as-code-iac)
[36] [https://medium.com](https://medium.com/illumination/aws-for-data-scientists-what-you-really-need-to-learn-8490200f3f9f)
[37] [https://catalog.us-east-1.prod.workshops.aws](https://catalog.us-east-1.prod.workshops.aws/workshops/ee59d21b-4cb8-4b3d-a629-24537cf37bb5/en-US/lab1/create-crawler-cloudformation.html)
[38] [https://medium.com](https://medium.com/devops-pro/aws-cloudformation-aws-vpc-with-private-public-subnets-with-nat-d92aed5af743)
[39] [https://technogeekscs.com](https://technogeekscs.com/what-is-aws-an-ultimate-guide-to-beginners/)
[40] [https://medium.com](https://medium.com/@akpawar.jd/comprehensive-guide-to-building-a-web-application-using-infrastructure-as-code-iac-b411acb46e45)
[41] [https://www.aquasec.com](https://www.aquasec.com/blog/bucket-monopoly-breaching-aws-accounts-through-shadow-resources/)
[42] [https://www.acte.in](https://www.acte.in/aws-journey-10-beginner-friendly-projects)
[43] [https://dev.to](https://dev.to/prodevopsguytech/automating-infrastructure-with-aws-cloudformation-a-beginners-guide-d1k)
[44] [https://www.youtube.com](https://www.youtube.com/watch?v=RwVazmfaxwU)
