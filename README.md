AWS CloudTrail – Security Monitoring & Audit Log Analysis

Project Overview

This project demonstrates hands-on experience using AWS CloudTrail to review and analyze AWS account activity through Event History.

The objective was to understand how CloudTrail records management events, identifies the source of actions, and provides information useful for security monitoring and auditing.

Objectives

- Explore AWS CloudTrail Event History.
- Identify important AWS management events.
- Analyze event details and user identity.
- Review request and response information.
- Understand how CloudTrail supports security auditing.

Environment

- Cloud Service: Amazon Web Services (AWS)
- Service: AWS CloudTrail
- Region: Asia Pacific (Sydney) – "ap-southeast-2"
- Feature: Event History

Events Investigated

1. PutBucketEncryption

- Event source: "s3.amazonaws.com"
- Reviewed the S3 bucket encryption configuration.
- Identified encryption algorithm: "AES256".
- This represents server-side encryption with Amazon S3 managed keys (SSE-S3).

2. CreateBucket

- Event source: "s3.amazonaws.com"
- Reviewed the bucket creation event.
- Identified the bucket name: "vanaja-s3-security-lab-2026".
- User identity type: "AssumedRole".
- Reviewed the AWS region and role information.

3. CreateDefaultVpc

- Event source: "ec2.amazonaws.com"
- User identity type: "AWSService".
- Reviewed the event details and timestamp.
- Learned how CloudTrail records activity performed by AWS services.

4. AssociateDefaultVpc

- Reviewed the event name, event source, AWS region and timestamp.
- User identity type: "AssumedRole".
- Examined "requestParameters" and "responseElements".
- Reviewed the "viewArn" information.
- The "errorCode" field was empty, meaning no error code was recorded in this event.

Key Learnings

- How to navigate AWS CloudTrail Event History.
- How to identify AWS management events.
- How to interpret "eventName", "eventSource" and "awsRegion".
- How to understand "userIdentity" and assumed roles.
- How to review request and response parameters.
- How CloudTrail helps with security auditing and activity investigation.

Security Relevance

CloudTrail provides visibility into AWS account activity and helps security teams investigate actions performed by users, roles and AWS services.

This knowledge is useful for cloud security monitoring, auditing and SOC analysis.

Conclusion

This hands-on project improved my understanding of AWS CloudTrail event analysis and the importance of monitoring cloud activity for security and auditing purposes.

Skills Practiced: AWS CloudTrail | Cloud Security | Event Analysis | Security Monitoring | Audit Logging
