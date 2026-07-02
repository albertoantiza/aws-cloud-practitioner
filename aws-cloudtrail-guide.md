## What is AWS CloudTrail?

AWS CloudTrail is a **governance, compliance, operational auditing, and risk auditing service**. It records **every API call** made in your AWS account — whether through the **AWS Management Console, CLI, SDKs, or AWS services themselves** — and logs it as a **CloudTrail event**.

**Think of it as a security camera for your AWS account** — it records who did what, when, where, and from which IP address.

### Key details for the exam:

| Feature | Detail |
|---|---|
| Primary purpose | Audit & compliance — track API activity |
| Event types | **Management events** (control plane: create/delete resources) and **Data events** (data plane: S3 object-level operations, Lambda Invoke) |
| Default retention | **90 days** of event history in the CloudTrail console |
| Long-term storage | Configure a **Trail** to deliver logs to an **S3 bucket** (indefinitely) |
| Log encryption | Automatically encrypted with **SSE-S3** by default |
| Log integrity validation | Can enable to verify logs haven't been altered |
| Free tier | **One copy** of management events for each Region is free (90 days viewable in console) |

### When to use CloudTrail:

- A security team needs to investigate **who deleted an S3 bucket**
- Compliance requires proving that **only authorized users modified IAM policies**
- Troubleshooting **"who changed the security group to open SSH to 0.0.0.0/0?"**
- Auditing **root user login activity**
- Detecting **unusual API activity patterns**

---

## How CloudTrail Connects with Other Services

### 1. CloudTrail + **Amazon S3** (Default log destination)

When you create a **Trail**, CloudTrail delivers log files to an S3 bucket. You can set lifecycle policies to archive or delete old logs.

### 2. CloudTrail + **Amazon CloudWatch Logs**

You can configure CloudTrail to send events to CloudWatch Logs, then:
- Create **metric filters** to detect specific API calls (e.g., `DeleteTrail`, `CreateUser`)
- Set **CloudWatch Alarms** to notify security teams

### 3. CloudTrail + **Amazon EventBridge**

CloudTrail events can be ingested by EventBridge to trigger **event-driven automation**:
- Detect `RunInstances` with a specific instance type → trigger Lambda
- Detect `CreateVpc` → send SNS notification

### 4. CloudTrail + **Amazon SNS**

Get notified when a new log file is delivered to your S3 bucket.

### 5. CloudTrail + **AWS Config**

These two are often paired:
- **CloudTrail** → *"Who made the API call?"*
- **AWS Config** → *"What did the resource look like before and after?"*
- Example: CloudTrail shows Alice modified the security group. AWS Config shows the security group config before and after the change.

### 6. CloudTrail + **AWS Lambda**

Send events to Lambda for custom processing or automated remediation.

---

## CloudTrail vs CloudWatch vs Config (Exam Crib Sheet)

| | **CloudTrail** | **CloudWatch** | **AWS Config** |
|---|---|---|---|
| What it does | Logs **API calls** (who did what) | Monitors **performance** (CPU, memory, metrics) | Tracks **resource configuration** over time |
| Question answered | *Who made this change?* | *Is everything running OK?* | *What does my resource look like?* |
| Use case | Audit, compliance, security investigation | Alarms, dashboards, performance monitoring | Compliance rules, configuration snapshots |
| Log destination | S3 (default), CloudWatch Logs (optional) | CloudWatch Logs + Metrics | S3 (configuration history) |

---

## Exam-Style Questions

Try these. I'll reveal the answers after you respond.

### Question 1

A company's security team needs to investigate a security incident. They need to find out **who deleted an Amazon S3 bucket** and **which IP address was used** to perform the action.

Which AWS service should they use?
- A. Amazon CloudWatch
- B. AWS CloudTrail
- C. AWS Config
- D. Amazon GuardDuty

### Question 2

A company has enabled AWS CloudTrail and wants to receive **real-time notifications** whenever an IAM user creates a new access key. The company already uses Amazon SNS.

Which additional step should the company take?
- A. Configure CloudTrail to deliver logs to Amazon S3
- B. Configure CloudTrail to send events to CloudWatch Logs, create a metric filter, and set a CloudWatch Alarm with SNS notification
- C. Configure AWS Config to track IAM user changes
- D. Enable CloudTrail Insights to detect anomalous activity

### Question 3

Which of the following is **solely the responsibility of AWS**, according to the Shared Responsibility Model, when using AWS CloudTrail?
- A. Encrypting CloudTrail log files at rest
- B. Managing S3 bucket policies for the CloudTrail log delivery bucket
- C. Protecting the physical infrastructure where CloudTrail log data is stored
- D. Setting up CloudTrail trails for all AWS Regions

### Question 4

A company wants to audit API calls made in their AWS account, including actions performed through the AWS Management Console, CLI, and SDKs. They need to retain logs for **5 years** for compliance purposes.

Which action should they take?
- A. View event history in the CloudTrail console — it retains data for 5 years by default
- B. Create a CloudTrail trail that delivers logs to an S3 bucket and configure lifecycle policies
- C. Enable CloudWatch Logs to capture API activity automatically
- D. Use AWS Config to record all API calls and export to S3

### Question 5

A security engineer notices an EC2 security group was modified to allow inbound SSH traffic from 0.0.0.0/0. They need to determine:
1. **Who** made the change (CloudTrail)
2. **What the security group configuration looked like** before and after the change

Which two AWS services should they use? (Choose TWO)
- A. AWS CloudTrail
- B. Amazon CloudWatch
- C. AWS Config
- D. AWS Trusted Advisor
- E. Amazon GuardDuty

---

Answer whenever you're ready and I'll score you and explain each answer.
