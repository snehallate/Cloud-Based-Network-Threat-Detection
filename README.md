# Cloud-Based-Network-Threat-Detection

☁️ Monitor • Detect • Alert • Preserve Evidence
A lightweight, event-driven AWS security monitoring project that analyzes network-flow metadata, flags selected suspicious patterns, stores evidence in Amazon S3, and sends email alerts through Amazon SNS.






AWS Region: ap-south-1 — Asia Pacific (Mumbai)
</div>🌟 Project at a glance
Cloud servers continuously receive network connections. Unexpected or rejected connections can be useful signals during a security investigation. This project demonstrates how AWS services can work together to collect network-flow metadata, evaluate selected patterns, notify an administrator, and preserve matching events for later review.
🔍 Monitor	🧠 Analyze	📩 Notify	🗂️ Preserve
VPC Flow Logs	Python rules in Lambda	Amazon SNS email	JSON records in S3
🎯 Project objectives
- Monitor network-flow metadata associated with an Amazon EC2 Linux web server.
- Identify selected rejected connections to sensitive service ports.
- Process incoming log events using an AWS Lambda function.
- Send email notifications when configured rules match.
- Store structured JSON event records in a private Amazon S3 bucket.
- Demonstrate a practical, student-sized cloud security workflow.
🏗️ Architecture
```mermaid
flowchart TD
    A[🌐 Network Traffic] --> B[Amazon VPC + Security Group]
    B --> C[Amazon EC2 Linux Web Server]
    B --> D[VPC Flow Logs]
    D --> E[Amazon CloudWatch Logs]
    E --> F[AWS Lambda<br/>Python Detection Rules]
    F --> G[Amazon S3<br/>JSON Evidence]
    F --> H[Amazon SNS<br/>Email Alert]
```
How it works: Network activity is recorded by VPC Flow Logs. CloudWatch Logs receives the records and invokes the Lambda function through a subscription filter. Lambda evaluates the records and, when a configured rule matches, stores a JSON event in S3 and publishes an SNS notification.
⚙️ AWS services used
Service	What it does in this project
Amazon VPC	Provides the network boundary.
Subnet, Route Table & Internet Gateway	Set up internet connectivity for the demo server.
Amazon EC2	Hosts the Linux test website.
Security Groups	Control permitted inbound traffic.
VPC Flow Logs	Capture network-flow metadata and traffic actions.
Amazon CloudWatch Logs	Receives and stores flow-log records.
AWS Lambda	Runs Python-based detection rules.
Amazon S3	Stores matching events as JSON evidence.
Amazon SNS	Sends email notifications.
AWS IAM	Controls permissions between AWS services.
🚨 Detection logic
The first version uses clear, rule-based checks:
Condition	Detection indicator
REJECT + destination port 22	Rejected SSH connection
REJECT + destination port 3389	Rejected RDP connection
REJECT + destination port 3306 or 5432	Rejected database-port connection
ACCEPT + administrative port from an unexpected source	Review against the administrator IP allowlist
Important: A matching rule is an investigation signal, not proof of an attack. Rejected connections can also result from normal configuration issues or authorized testing.

🧩 Implementation journey
The project was built through these main stages:
- [x] Create a VPC and public subnet.
- [x] Attach an Internet Gateway and configure the route table.
- [x] Launch an Amazon Linux EC2 instance.
- [x] Configure the Security Group.
- [x] Install Apache and publish a simple test webpage.
- [x] Enable VPC Flow Logs and send records to CloudWatch Logs.
- [x] Create the Python Lambda function NetworkThreatDetector.
- [x] Configure S3 evidence storage.
- [x] Create the SNS topic NetworkSecurityAlerts and confirm the email subscription.
- [x] Configure Lambda environment variables and IAM permissions.
- [x] Connect CloudWatch Logs to Lambda using a subscription filter.
- [x] Perform a controlled connectivity check and review the results.
🧪 Validation and results
The documented test checks a port that is not allowed by the lab server's Security Group. The expected result is a rejected connection record, followed by the configured detection workflow.
Validation point	Expected evidence
CloudWatch Logs	Relevant VPC Flow Log record with REJECT action
Lambda	Function invocation and execution logs
Amazon S3	JSON event saved under security-events/
Amazon SNS	Email alert delivered to the confirmed subscription
Example evidence record
Illustrative structure based on the project's documented output:
{
  "source_ip": "example-source",
  "destination_ip": "example-destination",
  "destination_port": 3306,
  "protocol": 6,
  "action": "REJECT",
  "threats": [
    "Rejected connection to database port"
  ]
}

🔐 Security considerations
- Allow SSH access only from your own IP address.
- Keep the S3 bucket private with Block Public Access enabled.
- Apply least-privilege IAM permissions.
- Do not commit AWS access keys, passwords, private keys, or other secrets.
- Use only systems and networks you own or are authorized to test.
- Review AWS usage and billing: Flow Logs, CloudWatch, Lambda, S3, and SNS may incur charges.
- Remove unused lab resources after testing to help avoid ongoing costs.
🔭 Future enhancements
Ideas for a later version:
- Add configurable detection thresholds and administrator IP allowlists.
- Improve event correlation across multiple log records.
- Build a dashboard for security-event visibility.
- Add more detection rules and reporting features.
These are possible future improvements, not features claimed as implemented in the current version.
📌 Scope and limitations
This project analyzes network-flow metadata, including IP addresses, ports, protocol, packet and byte counts, timestamps, and ACCEPT/REJECT actions.

VPC Flow Logs do not capture packet payloads or the contents of encrypted application sessions. Therefore, this is not deep packet inspection. The documented version uses explicit Python rules and does not claim to use machine learning.
