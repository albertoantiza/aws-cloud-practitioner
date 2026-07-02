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

---

# AWS Organizations

## What is AWS Organizations?

AWS Organizations is a **free account management service** that lets you **centrally manage multiple AWS accounts** as a single group. It helps you consolidate billing, apply policy guardrails, and automate account creation across your enterprise.

**Think of it as a corporate headquarters** — the parent company (management account) owns multiple subsidiaries (member accounts), groups them into divisions (OUs), and enforces company-wide policies (SCPs).

### Key details for the exam:

| Feature | Detail |
|---|---|
| Primary purpose | Centrally manage **multiple AWS accounts** under one organization |
| Management account | The single account that created the organization (formerly "master account") |
| Member accounts | All other accounts that belong to the organization |
| Organizational Units (OUs) | Logical groups of accounts within the root (e.g., "Production", "Development", "Finance") |
| Root | Top-level parent container that holds all accounts and OUs |
| Service Control Policies (SCPs) | Policies that set **permission boundaries** — what is allowed or denied across accounts |
| Consolidated billing | Combined usage across all accounts → **volume discounts** and a single monthly bill |
| Cost | **Free** — no additional charge for using AWS Organizations |
| Account creation | Create new member accounts programmatically via the API |

### When to use AWS Organizations:

- A company with multiple AWS accounts wants a **single monthly bill** with consolidated pricing
- A security team needs to **restrict which services** development accounts can use (e.g., block EC2 in non-prod)
- An enterprise wants to **automate account creation** for new teams without manual setup
- A finance team needs **cost allocation** across departments using **tagging** and consolidated billing
- A governance team needs to enforce that **root user activity is limited** across all accounts

---

## How AWS Organizations Connects with Other Services

### 1. AWS Organizations + **AWS IAM**

SCPs and IAM policies work **together** — an SCP sets the maximum allowed permissions, and IAM policies grant permissions within that boundary. If an SCP denies EC2, no IAM policy (not even the root user) can override it.

### 2. AWS Organizations + **Consolidated Billing**

By default, Organizations enables **consolidated billing** — all member account usage is aggregated, qualifying the entire organization for **volume discount tiers** across services like EC2 and S3. You get a single monthly bill from the management account.

### 3. AWS Organizations + **AWS Cost Explorer**

Cost Explorer can break down costs **by linked account, OU, or tags** — making it easy to see what each department or project is spending across the entire organization.

### 4. AWS Organizations + **AWS Budgets**

Create budgets that track spend across the entire organization or per account. Receive alerts when costs exceed thresholds.

### 5. AWS Organizations + **AWS CloudTrail**

You can enable **CloudTrail for all accounts** in the organization from the management account. Logs from every member account can be delivered to a single S3 bucket for centralized auditing.

### 6. AWS Organizations + **AWS SSO / IAM Identity Center**

Centrally manage user access to multiple accounts using **AWS IAM Identity Center** (formerly AWS SSO). Users sign in once and access accounts based on OU membership.

---

## AWS Management Account vs Member Account (Exam Crib Sheet)

| | **Management Account** | **Member Account** |
|---|---|---|
| Who created the org? | Yes — this account created it | No — was invited or created by management |
| Can create accounts? | Yes | No |
| Can invite accounts? | Yes | No |
| Can apply SCPs? | Yes | No (SCPs apply TO it) |
| Can leave the org? | Cannot leave (must delete the org) | Yes |
| Has billing access? | Sees consolidated bill for all accounts | Sees only its own bill (by default) |

---

## Service Control Policies (SCPs) — Deep Dive for the Exam

SCPs are the most-tested feature of AWS Organizations on the CLF-C02 exam.

### SCP Rules:
- **SCPs do NOT grant permissions** — they only define a **permission boundary** (what's allowed or denied)
- **SCPs affect ALL principals** in an account, including the **root user**
- **SCPs are inherited** — a policy attached to the root applies to all OUs and accounts
- **SCPs alone cannot grant access** — you still need IAM policies to actually grant permissions
- **Deny overrides allow** — if an SCP denies an action, it is blocked even if an IAM policy allows it
- **Default is FullAccess** — if no SCP is attached, all actions are allowed (subject to IAM)

### Example SCP use case:
> A company attaches an SCP to the "Development" OU that denies `ec2:RunInstances` for instance types larger than `t3.large`. Even if a developer has an IAM policy granting full EC2 access, they cannot launch large instances because the SCP blocks it.

---

## AWS Organizations vs AWS IAM (Exam Crib Sheet)

| | **AWS Organizations** | **AWS IAM** |
|---|---|---|
| Scope | Across **multiple accounts** | Within a **single account** |
| Policy type | **SCPs** (service control policies) | **IAM policies** (identity/permission policies) |
| Affects | Root user + all IAM users/roles in member accounts | Only specific IAM users, groups, or roles |
| Grants permissions? | **No** — only sets boundaries | **Yes** — explicitly grants or denies actions |
| Free? | Yes | Yes |

---

## Exam-Style Questions

### Question 1

A company has 15 AWS accounts across development, testing, and production environments. The finance team wants to receive a **single monthly bill** with **consolidated volume discounts**.

Which AWS service should they use?

- A. AWS Budgets
- B. AWS Organizations with Consolidated Billing
- C. AWS Cost Explorer
- D. AWS Trusted Advisor

### Question 2

A company uses AWS Organizations and wants to ensure that member accounts in the "Development" OU **cannot launch Amazon EC2 instances** with more than 8 vCPUs. The security team needs this restriction to apply to **all users, including the root user** of those accounts.

How should they enforce this?

- A. Attach an IAM policy to each IAM user in the development accounts
- B. Apply a Service Control Policy (SCP) to the Development OU
- C. Enable AWS CloudTrail to monitor EC2 launches
- D. Use AWS Config to detect oversized instances and send alerts

### Question 3

Which statement about **Service Control Policies (SCPs)** is correct?

- A. SCPs can grant permissions to IAM users in member accounts
- B. SCPs apply only to IAM users, not to the root user
- C. SCPs define a permission boundary and do not grant permissions
- D. SCPs can only be applied to individual accounts, not to OUs

### Question 4

A company is growing rapidly and needs to **automatically create new AWS accounts** for each new team. They also want to apply baseline security policies to all accounts.

Which AWS service should they use?

- A. AWS CloudFormation
- B. AWS Organizations
- C. AWS Control Tower
- D. AWS Service Catalog

### Question 5

A management account in AWS Organizations wants to **audit all API calls** made in every member account. All logs should be delivered to a **central S3 bucket** owned by the security team.

Which combination of services should they use? (Choose TWO)

- A. AWS Organizations — enable trusted access for CloudTrail
- B. AWS CloudTrail — create an organization trail
- C. Amazon CloudWatch — collect logs from all accounts
- D. AWS IAM — create cross-account roles for each member account
- E. AWS Config — record configuration changes across accounts

---

Answer whenever you're ready and I'll score you and explain each answer.
