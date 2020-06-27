# CloudTrail


CloudTrail is an AWS service that generates log files of all API calls made within AWS, including the AWS management console, SDKs, command line tools, etc. This capability allows organizations to continuously monitor activities in AWS for compliance auditing and post-incident forensic investigations. The generated log files are stored in an S3 bucket. If a cyber attacker gains access to an AWS account, one of the first things they’ll do is disable CloudTrail and delete the log files. To get the full benefit of CloudTrail, organizations must:
		
* 		Enable CloudTrail across all geographic regions and AWS services to prevent activity monitoring gaps.
* 		Turn on CloudTrail log file validation so that any changes made to the log file itself after it has been delivered to the S3 bucket is trackable to ensure log file integrity.
* 		Enable access logging for CloudTrail S3 bucket so that you can track access requests and identify potentially unauthorized or unwarranted access attempts.
* 		Turn on multifactor authenthication (MFA) to delete CloudTrail S3 buckets, and encrypt all CloudTrail log files in flight and at rest.


# Follow Identity and Access Management (IAM) best practices

IAM is an AWS service that provides user provisioning and access control capabilities for AWS users. AWS administrators can use IAM to create and manage AWS users and groups and apply granular permission rules to users and groups of users to limit access to AWS APIs and resources . To make the most of IAM, organizations should:

When creating IAM policies, ensure that they’re attached to groups or roles rather than individual users to minimize the risk of an individual user getting excessive and unnecessary permissions or privileges by accident.
Provision access to a resource using IAM roles instead of providing an individual set of credentials for access to ensure that misplaced or compromised credentials don’t lead to unauthorized access to the resource.
Ensure IAM users are given minimal access privileges to AWS resources that still allows them to fulfill their job responsibilities.
As a last line of defense against a compromised account, ensure all IAM users have multifactor authentication activated for their individual accounts, and limit the number of IAM users with administrative privileges.
Rotate IAM access keys regularly and standardize on a selected number of days for password expiration to ensure that data cannot be accessed with a potential lost or stolen key.
Enforce a strong password policy requiring minimum of 14 characters containing at least one number, one upper case letter, and one symbol. Apply a password reset policy that prevents users from using a password they may have used in their last 24 password resets.


# Follow security best practices when using AWS database and data storage services

The recent spat of AWS data leaks caused by misconfigured S3 Buckets has underscored the need to make sure AWS data storage services are kept secure at all times. Amazon offers several database services to its customers, including Amazon RDS (relational DB), Aurora (MySQL relational DB), DynamoDB (NoSQL DB), Redshift (petabyte-scale data warehouse), and ElastiCache (in-memory cache). Amazon also provides data storage services with their Elastic Block Store (EBS) and S3 services. Below are some best practices around AWS database and data storage security:

Ensure that no S3 Buckets are publicly readable/writeable unless required by the business.
Turn on Redshift audit logging in order to support auditing and post-incident forensic investigations for a given database.
Encrypt data stored in EBS as an added layer of security.
Encrypt Amazon RDS as an added layer of security.
Enable require_ssl parameter in all Redshift clusters to minimize the risk of man-in-the-middle attack.
Restrict access to RDS instances to decrease the risk of malicious activities such as brute force attacks, SQL injections, or DoS attacks.
Custom applications security best practices

# AWS WAF (Web Application Firewall) 
allows you to create custom rules to keep your agile developments secure from common attacks such as SQL injections and XSS.

# Amazon Inspector 
gives you security evaluations for your applications and looks for vulnerabilities.

# CloudHSM 
helps you generate encryption keys using managed hardware security modules, or HSMs, stored on your AWS deployments.

# CloudFront
 is Amazon’s content delivery network. It protects your applications from DDoS attacks and allows you to transfer data securely at high speeds.

