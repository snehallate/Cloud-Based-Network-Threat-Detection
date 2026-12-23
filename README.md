# Cloud-Based-Network-Threat-Detection

A lightweight AWS security-monitoring project that collects VPC
network-flow metadata, evaluates selected traffic patterns with an AWS
Lambda function written in Python, stores matching events as JSON
evidence in Amazon S3, and sends email notifications through Amazon SNS.
AWS Region: Asia Pacific (Mumbai) --- ap-south-1

Project overview
Cloud servers receive network connections continuously. Reviewing
network logs manually can be slow, so this project demonstrates a small
event-driven pipeline for identifying selected network activity and
making it easier to investigate.

The system monitors traffic associated with an Amazon EC2 Linux web
server. VPC Flow Logs deliver connection metadata to Amazon CloudWatch
Logs. A subscription filter invokes the NetworkThreatDetector Lambda
function, which evaluates each record against explicit rules. Matching
events are saved in a private S3 bucket and reported through an SNS
email subscription.
Objectives
- Monitor network-flow metadata for an EC2 web server.
- Identify selected rejected connections to sensitive service ports.
- Send an email notification when a detection rule matches.
- Preserve structured JSON event records in Amazon S3 for later
  review.
- Demonstrate a low-complexity, student-sized AWS security monitoring
  pipeline.
Architecture
Internet traffic
      |
      v
VPC + Security Group
      |
      v
EC2 Linux web server
      |
      v
VPC Flow Logs
      |
      v
Amazon CloudWatch Logs
      |
      v
AWS Lambda (Python detection rules)
      |                         |
      v                         v
Amazon S3                  Amazon SNS
JSON evidence              Email alert
Event flow: Network activity → VPC Flow Logs → CloudWatch Logs →
Lambda → S3 evidence + SNS notification.
AWS services used
  AWS service                         Responsibility
  Amazon VPC                          Provides the network boundary for
the lab.

  Public subnet, route table and      Provide network connectivity for
Internet Gateway                    the demo EC2 instance.

  Amazon EC2                          Hosts the Linux test website.

  Security Groups                     Control permitted inbound
connections to EC2.

  VPC Flow Logs                       Capture network-flow metadata and
ACCEPT/REJECT actions.

  Amazon CloudWatch Logs              Receives and stores VPC Flow Log
records.

  AWS Lambda                          Parses incoming log data and
applies Python detection rules.

  Amazon S3                           Stores structured JSON evidence
records privately.

  Amazon SNS                          Sends email notifications.
AWS IAM                             Grants the services the permissions
needed to work together.
Detection rules
The first version uses transparent, rule-based checks:
  Flow Log condition                  Detection indicator
  REJECT + destination port 22    Rejected SSH connection

  REJECT + destination port 3389  Rejected RDP connection

  REJECT + destination port 3306  Rejected database-port connection
or 5432                           
ACCEPT + administrative port from Review against the known
an unexpected source                administrator IP allowlist
These are investigation signals, not proof of malicious activity. A
rejected connection can be caused by ordinary misconfiguration or an
authorized test. The project does not automatically classify every
matching event as an attack.
Scope and limitations
VPC Flow Logs provide metadata such as source and destination IP
addresses, ports, protocol, packet and byte counts, time information,
and the traffic action.

They do not capture packet payloads or the contents of encrypted
application sessions. This project is therefore flow-metadata
monitoring, not deep packet inspection. The documented first version
uses explicit Python rules; it does not claim to use machine learning.
Implementation summary
The accompanying project documentation and screenshots describe these
stages:
1. Create the VPC --- ThreatDetection-VPC with IPv4 CIDR
   10.0.0.0/16.
2. Create the public subnet --- Public-Subnet with CIDR
   10.0.1.0/24.
3. Configure internet routing --- create and attach
   ThreatDetection-IGW, create Public-Route-Table, add the default
   route to the Internet Gateway, and associate the subnet.
4. Enable public IPv4 assignment for the demo subnet.
5. Launch one EC2 Linux instance --- ThreatDetection-Server,
   using Amazon Linux 2023.
6. Configure the Security Group --- allow SSH (port 22) from your
   own IP only and HTTP (port 80) for the public demo page. Keep
   unnecessary ports closed.
7. Install the web server --- install and start Apache (httpd),
   enable it at boot, and create a simple project landing page.
8. Enable VPC Flow Logs --- use the All filter, a one-minute
   aggregation interval for the lab, and CloudWatch Logs destination
   /aws/vpc/threat-detection.
9. Verify log delivery in CloudWatch Logs.
10. Create the Lambda function --- NetworkThreatDetector, using
    Python 3.12 (or a currently supported runtime), with a small demo
    configuration.
11. Create S3 evidence storage --- keep Block Public Access enabled
    and store event objects under security-events/.
12. Create the SNS topic --- NetworkSecurityAlerts; add an email
    subscription and confirm it from the inbox.
13. Configure Lambda environment variables and IAM permissions.
14. Create a CloudWatch Logs subscription filter to invoke the
    Lambda function.
15. Run a controlled connectivity check against your own lab server
    and verify the CloudWatch record, Lambda invocation, S3 evidence
    object, and SNS email.
Important configuration
Resource names used in the guide
  Resource               Example name / value
  VPC                    ThreatDetection-VPC
VPC CIDR               10.0.0.0/16
Public subnet          Public-Subnet
Subnet CIDR            10.0.1.0/24
Internet Gateway       ThreatDetection-IGW
Route table            Public-Route-Table
EC2 instance           ThreatDetection-Server
Security Group         ThreatDetection-SG
Flow Log               ThreatDetection-FlowLog
CloudWatch log group   /aws/vpc/threat-detection
Lambda function        NetworkThreatDetector
SNS topic              NetworkSecurityAlerts
S3 object prefix       security-events/
Lambda environment variables
Configure these values in the Lambda function:
- BUCKET_NAME --- the name of your S3 bucket.
- SNS_TOPIC_ARN --- the ARN of your SNS topic.
Replace example values and placeholders with the resource identifiers
from your own AWS account. Do not commit credentials, private keys,
access keys, or sensitive account details to GitHub.
IAM permissions
Use least-privilege permissions for the Lambda execution role:
- Basic CloudWatch Logs permissions for Lambda logging.
- s3:PutObject limited to
  arn:aws:s3:::YOUR-BUCKET/security-events/*.
- sns:Publish limited to the ARN of the project SNS topic.
The VPC Flow Logs delivery role also needs the permissions required to
publish records to the selected CloudWatch log group.
Verification
After the controlled test, verify each stage in order:
1. CloudWatch Logs: a relevant flow record appears with the
   expected REJECT action.
2. Lambda: a new invocation appears. Check the function's Monitor
   view and log stream for parsing or permission errors.
3. Amazon S3: a JSON event object appears under security-events/.
4. Amazon SNS: the confirmed email subscription receives the
   notification.
If a stage is missing, troubleshoot that integration boundary before
changing the detection rules.

Security and cost notes
- Restrict SSH access to your own IP; do not expose SSH to the whole
  internet.
- Keep the S3 bucket private and retain encryption.
- Never upload AWS credentials, private keys, real secrets, or
  unredacted sensitive logs.
- Flow Logs, CloudWatch Logs, Lambda invocations, S3 storage, and SNS
  usage may incur charges depending on current account offers and
  usage. Check the AWS pricing pages and billing dashboard before
  deployment.
- Delete lab resources when finished to avoid ongoing charges. Review
  and remove the EC2 instance, Flow Log, CloudWatch log group, Lambda
  function, S3 objects and bucket, SNS topic, IAM roles/policies, and
  networking resources that are no longer needed.
