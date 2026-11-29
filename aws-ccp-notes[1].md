# AWS Cloud Practitioner Notes

Study notes for the AWS Certified Cloud Practitioner (CLF-C02) exam, written Oct–Nov 2026.

## Jump to

Colour key: **blue** = Domain 1 · **red** = Domain 2 · **green** = Domain 3 · **purple** = Domain 4 · **bold** = must-know for the exam.

| Part | Sections |
| --- | --- |
| [Exam overview](#exam-overview) | Format, domain weights, study plan, exam-day tips |
| [Domain 1: Cloud Concepts (24%)](#domain-1-cloud-concepts-24) | [What is Cloud Computing](#what-is-cloud-computing-slides-section-1) · [Global Infrastructure basics](#aws-global-infrastructure-slides-section-1) · [Shared Responsibility](#shared-responsibility-model-intro) · [Architecting & Ecosystem](#aws-architecting--ecosystem) |
| [Domain 2: Security & Compliance (30%)](#domain-2-security-and-compliance-30) | [IAM](#iam-identity-and-access-management) · [Security & Compliance](#security--compliance) · [Advanced Identity](#advanced-identity) |
| [Domain 3: Cloud Technology & Services (34%)](#domain-3-cloud-technology-and-services-34) | [Global vs Regional](#global-vs-regional-services) · [EC2](#amazon-ec2-elastic-compute-cloud) · [EC2 Storage](#ec2-instance-storage) · [ELB & ASG](#elastic-load-balancing-elb--auto-scaling-groups-asg) · [S3](#amazon-s3-simple-storage-service) · [Databases](#databases--analytics) · [Other Compute](#other-compute-containers-serverless-batch-lightsail) · [Deploying & Managing](#deploying--managing-infrastructure-at-scale) · [Global Infrastructure](#global-infrastructure--global-applications) · [Cloud Integration](#cloud-integration-decoupling-applications) · [Monitoring](#cloud-monitoring) · [VPC](#amazon-vpc-virtual-private-cloud) · [Machine Learning](#machine-learning) · [Other Services](#other-aws-services) |
| [Domain 4: Billing, Pricing & Support (12%)](#domain-4-billing-pricing-and-support-12) | [Account Management, Billing & Support](#account-management-billing--support) |

## Exam overview

| **EXAM OVERVIEW** · [↑ Jump to](#jump-to) |
| --- |

The exam is CLF-C02: 65 questions, 90 minutes, pass mark 700 out of 1000. Security and Technology together are 64% of the score, so they get the most study time.

| Item | Detail |
| --- | --- |
| Questions | 65 (50 scored, 15 unscored and unmarked) |
| Question types | Multiple choice (1 answer) and multiple response (2+ answers) |
| Time | 90 minutes |
| Passing score | 700 / 1000 (scaled) |
| Cost | 100 USD (approximate; check when booking) |

| Domain | Weight | Study time |
| --- | --- | --- |
| 3. Cloud Technology and Services | 34% | Week 2 |
| 2. Security and Compliance | 30% | Week 3 |
| 1. Cloud Concepts | 24% | Week 1 |
| 4. Billing, Pricing, and Support | 12% | Week 4 (plus review) |

- [ ] Week 1: Cloud Concepts
- [ ] Week 2: Cloud Technology and Services
- [ ] Week 3: Security and Compliance
- [ ] Week 4: Billing, Pricing, and Support + full practice exams (aim for 80%+)

**Exam-day tips (from the slides)**

- **Multiple response** questions say how many to pick ("SELECT TWO"), but the software **won't warn you** if you pick the wrong number.
- **No penalty for wrong answers**: never leave a question blank. **Flag** questions to review at the end.
- **Eliminate** answers you know are wrong, then pick the one that makes the most sense. Very few trick questions; **don't overthink**. A feasible but very complicated solution is probably wrong.
- Many options are **distractors** (there are 200+ services). Read each main service's **overview page** (e.g. aws.amazon.com/s3).
- Register at aws.training; bring **two ID documents**; no notes, no pen. You see pass/fail right away and the score a few days later by email.
- **If you fail, you can retake after 14 days.**

Sources: [AWS CLF-C02 exam guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/cloud-practitioner-02.html), [Scaler syllabus summary](https://www.scaler.com/blog/aws-cloud-practitioner-syllabus/)

## Domain 1: Cloud Concepts (24%)

| **DOMAIN 1 · CLOUD CONCEPTS · 24% of the exam** · [↑ Jump to](#jump-to) |
| --- |

Covers: benefits of the cloud, Well-Architected Framework, Cloud Adoption Framework (CAF), migration strategies, cloud economics.

### What is Cloud Computing (slides section 1)

| **Domain 1 · What is Cloud Computing** · [↑ Jump to](#jump-to) |
| --- |

**How websites work**

- A client (browser) and a server talk over a network. Both have IP addresses, like sending post mail to an address.
- A server is made of: **Compute** (CPU), **Memory** (RAM), **Storage** (data), **Database** (structured data), **Network** (routers, switches, DNS).
- **Router**: forwards data packets between networks; knows where to send packets on the internet.
- **Switch**: delivers a packet to the right server or client inside your network.

**Problems with traditional IT (own data center)**

- Pay rent, power, cooling and maintenance
- Adding or replacing hardware takes time; scaling is limited
- Need a 24/7 team to monitor it
- Disasters (earthquake, power cut, fire) are your problem

**Definition**: cloud computing is the **on-demand delivery** of compute, database storage, applications and other IT resources through a cloud platform with **pay-as-you-go pricing**. You provision exactly the type and size you need, almost instantly. AWS owns and maintains the hardware; you provision and use what you need.

**Deployment models**

| Model | What it is | Why choose it |
| --- | --- | --- |
| Private cloud | Cloud used by one organization, not exposed to the public | Complete control, security for sensitive apps, specific business needs |
| Public cloud | Owned and run by a third-party provider (AWS, Azure, GCP), delivered over the internet | The six advantages of cloud computing |
| Hybrid cloud | Some servers on-premises, some capabilities extended to the cloud | Keep control of sensitive assets + flexibility and cost of public cloud |

**Five characteristics of cloud computing**

1. **On-demand self service**: provision resources without talking to the provider
2. **Broad network access**: available over the network from many kinds of devices
3. **Multi-tenancy and resource pooling**: many customers share the same physical infrastructure, securely and privately
4. **Rapid elasticity and scalability**: get and release resources automatically and quickly as demand changes
5. **Measured service**: usage is measured; you pay for what you use

**Six advantages of cloud computing** (very common exam question)

1. **Trade CAPEX for OPEX**: pay on demand, don't own hardware; lower Total Cost of Ownership (TCO)
2. **Benefit from massive economies of scale**: AWS's size makes prices lower
3. **Stop guessing capacity**: scale on actual measured usage
4. **Increase speed and agility**
5. **Stop spending money running and maintaining data centers**
6. **Go global in minutes**: use the AWS global infrastructure

**Problems the cloud solves**

| Term | Meaning |
| --- | --- |
| Flexibility | Change resource types when needed |
| Cost-effectiveness | Pay as you go, only for what you use |
| Scalability | Handle bigger loads by making hardware stronger (scale up) or adding nodes (scale out) |
| Elasticity | Scale out and scale in automatically as demand changes |
| High availability and fault tolerance | Build across multiple data centers |
| Agility | Develop, test and launch software quickly |

**Types of cloud computing**

- **IaaS**: building blocks (networking, computers, storage). Most flexibility; closest to traditional IT. Example: **EC2**.
- **PaaS**: no need to manage the underlying infrastructure; you focus on deploying and managing your app. Example: **Elastic Beanstalk** (also Heroku, Google App Engine).
- **SaaS**: a complete product run and managed by the provider. Examples: **Rekognition**, Gmail, Dropbox, Zoom.

Who manages what (Y = you, P = provider):

| Layer | On-premises | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| Applications | Y | Y | Y | P |
| Data | Y | Y | Y | P |
| Runtime | Y | Y | P | P |
| Middleware | Y | Y | P | P |
| O/S | Y | Y | P | P |
| Virtualization | Y | P | P | P |
| Servers | Y | P | P | P |
| Storage | Y | P | P | P |
| Networking | Y | P | P | P |

**Pricing fundamentals (pay-as-you-go)**

- **Compute**: pay for compute time
- **Storage**: pay for data stored
- **Data transfer OUT** of the cloud: you pay. **Data transfer IN is free.**

**AWS history and facts**: launched internally 2002; publicly 2004 with **SQS**; relaunched 2006 with **SQS, S3 and EC2**; Europe 2007. Market leader (about 31% share, Q1 2024) with over 1,000,000 active users. Use cases: enterprise IT, backup and storage, big data analytics, website hosting, mobile and social apps, gaming.

### AWS Global Infrastructure (slides section 1)

| **Domain 1 · Global Infrastructure basics** · [↑ Jump to](#jump-to) |
| --- |

| Component | Key facts |
| --- | --- |
| Region | A cluster of data centers in one geographic area, named like us-east-1, eu-west-3. Most services are Region-scoped. |
| Availability Zone (AZ) | Each Region has usually 3 AZs (min 3, max 6), e.g. ap-southeast-2a/2b/2c. An AZ is one or more discrete data centers with redundant power, networking and connectivity. AZs are isolated from each other's disasters but linked by high-bandwidth, ultra-low-latency networking. |
| Data centers | The physical buildings inside each AZ. |
| Edge locations / Points of Presence | 400+ PoPs (edge locations + regional caches) in 90+ cities, 40+ countries. Deliver content to users with lower latency (used by CloudFront). |

**How to choose a Region** (4 factors, exam favourite):

1. **Compliance**: data governance and legal rules; data never leaves a Region without your explicit permission
2. **Proximity** to customers: lower latency
3. **Available services**: not every service or feature exists in every Region
4. **Pricing**: varies by Region

**Global vs Region-scoped in the console**: Global = IAM, Route 53, CloudFront, WAF. Region-scoped = EC2 (IaaS), Elastic Beanstalk (PaaS), Lambda (Function as a Service), Rekognition (SaaS). Full list in Domain 3 below.

### Shared Responsibility Model (intro)

| **Domain 1 · Shared Responsibility Model** · [↑ Jump to](#jump-to) |
| --- |

- **AWS**: security **OF** the cloud (hardware, global infrastructure, facilities).
- **Customer**: security **IN** the cloud (your data, configuration, IAM, encryption).

**AWS Acceptable Use Policy**: no illegal, harmful or offensive use or content; no security violations; no network abuse; no email or message abuse (spam).

### AWS Architecting & Ecosystem

| **Domain 1 · Architecting & Ecosystem** · [↑ Jump to](#jump-to) |
| --- |

The **Well-Architected Framework** (6 pillars) is AWS's checklist for good architecture, and the **Well-Architected Tool** reviews your workloads against it. The **Cloud Adoption Framework (CAF)** plans the organisation's move to the cloud (6 perspectives, 4 phases). The **ecosystem** (Marketplace, Partner Network, training, re:Post, Managed Services) is where you get help. **The 6 pillars and the CAF perspectives are frequently tested.**

**Well-Architected Framework: general guiding principles**

- **Stop guessing your capacity needs**
- **Test systems at production scale**
- **Automate** to make architectural experimentation easier
- Allow for **evolutionary architectures** (design for changing requirements)
- **Drive architectures using data**
- **Improve through game days** (e.g. simulate flash-sale traffic)

**Cloud best-practice design principles**

- **Scalability**: vertical and horizontal.
- **Disposable resources**: servers should be disposable and easy to configure.
- **Automation**: serverless, infrastructure as code, Auto Scaling.
- **Loose coupling**: break a growing monolith into smaller, loosely coupled components so **a change or failure in one doesn't cascade** to others.
- **Services, not servers**: don't use just EC2; use managed services, databases, serverless.

**The 6 pillars** (not trade-offs to balance; they work together as a **synergy**)

| Pillar | Goal | Key design principles | AWS services |
| --- | --- | --- | --- |
| **1. Operational Excellence** | Run and monitor systems to deliver business value; continually improve processes | **Perform operations as code (IaC)**; make **frequent, small, reversible changes**; refine procedures often; **anticipate failure**; **learn from all operational failures**; use managed services; implement **observability** | Prepare: CloudFormation, Config · Operate: CloudFormation, Config, CloudTrail, CloudWatch, X-Ray · Evolve: CloudFormation, CodeBuild, CodeCommit, CodeDeploy, CodePipeline |
| **2. Security** | Protect information, systems and assets through risk assessment and mitigation | **Strong identity foundation** (centralise privileges, least privilege, avoid long-term credentials); **enable traceability**; **apply security at all layers**; **automate security best practices**; **protect data in transit and at rest**; **keep people away from data**; **prepare for security events**; shared responsibility | Identity: IAM, STS, MFA, Organizations · Detective: Config, CloudTrail, CloudWatch · Infrastructure: CloudFront, VPC, Shield, WAF, Inspector · Data: KMS, S3, ELB, EBS, RDS · Incident response: IAM, CloudFormation, EventBridge |
| **3. Reliability** | Recover from disruptions, acquire resources to meet demand, mitigate misconfigurations and transient network issues | **Test recovery procedures**; **automatically recover from failure**; **scale horizontally** (no single point of failure); **stop guessing capacity** (Auto Scaling); **manage change in automation** | Foundations: IAM, VPC, Service Quotas, Trusted Advisor · Change: Auto Scaling, CloudWatch, CloudTrail, Config · Failure: Backups, CloudFormation, S3, S3 Glacier, Route 53 |
| **4. Performance Efficiency** | Use computing resources efficiently as demand and technology change | **Democratise advanced technologies** (use them as services); **go global in minutes**; **use serverless architectures**; **experiment more often**; **mechanical sympathy** (know all AWS services) | Selection: Auto Scaling, Lambda, EBS, S3, RDS · Review: CloudFormation · Monitoring: CloudWatch, Lambda · Trade-offs: RDS, ElastiCache, Snowball, CloudFront |
| **5. Cost Optimization** | Deliver business value at the **lowest price point** | **Adopt a consumption model** (pay for what you use); **measure overall efficiency** (CloudWatch); **stop spending on data center operations**; **analyse and attribute expenditure** (use **tags**, measure ROI); **use managed services** to reduce cost of ownership | Awareness: Budgets, Cost and Usage Report, Cost Explorer, RI reporting · Cost-effective resources: Spot, Reserved Instances, S3 Glacier · Supply and demand: Auto Scaling, Lambda · Optimise over time: Trusted Advisor, Cost and Usage Report |
| **6. Sustainability** | **Minimise the environmental impact** of cloud workloads | **Understand your impact**; **set sustainability goals**; **maximise utilisation** (right-size, minimise idle resources); **adopt new, more efficient hardware and software**; **use managed services**; **reduce downstream impact** (customers needn't upgrade devices) | Auto Scaling, Lambda, Fargate, Cost Explorer, **Graviton** and T instances, Spot, EFS-IA, S3 Glacier, EBS Cold HDD, S3 Lifecycle and Intelligent-Tiering, Data Lifecycle Manager; "read local, write global": RDS read replicas, Aurora Global DB, DynamoDB Global Tables, CloudFront |

Memory trick for the 6 pillars: **"CRISPS"** = **C**ost optimization, **R**eliability, operational excellence (**I**mprove ops), **S**ecurity, **P**erformance efficiency, **S**ustainability.

**AWS Well-Architected Tool**: a **free** tool to **review your architectures against the 6 pillars**. Select your workload and answer questions → review answers against the pillars → get advice (videos, documentation), a report and a dashboard.

**AWS Customer Carbon Footprint Tool**: track, measure, review and **forecast the carbon emissions** from your AWS usage (over time, by geography and by service) to meet your sustainability goals.

**AWS Cloud Adoption Framework (CAF)**

- Helps you **build and execute a plan for digital transformation** using AWS; built from AWS best practices and lessons from thousands of customers.
- Identifies the **organisational capabilities** behind successful cloud transformations, grouped into **6 perspectives**:

| Perspective | Type | Focus |
| --- | --- | --- |
| **Business** | Business | Cloud investments **accelerate digital transformation and business outcomes** |
| **People** | Business | **Bridge between technology and business**: **culture, organisational structure, leadership, workforce**; continuous learning |
| **Governance** | Business | **Orchestrate cloud initiatives**, maximise benefits, **minimise transformation risks** |
| **Platform** | Technical | Build an enterprise-grade, scalable, **hybrid cloud platform**; modernise workloads; cloud-native solutions |
| **Security** | Technical | **Confidentiality, integrity and availability** of data and workloads |
| **Operations** | Technical | Cloud services delivered at a **level that meets business needs** |

Memory trick: business side = **B**usiness, **P**eople, **G**overnance ("**BPG**"); technical side = **P**latform, **S**ecurity, **O**perations ("**PSO**").

**CAF transformation domains**: **Technology** (migrate and modernise infrastructure, apps, data) · **Process** (digitise, automate and optimise operations; data, analytics and ML) · **Organization** (reimagine the operating model; teams around products; agile methods) · **Product** (new value propositions and revenue models).

**CAF transformation phases** (in order):

1. **Envision**: show how the cloud accelerates business outcomes; identify transformation opportunities.
2. **Align**: identify **capability gaps** across the 6 perspectives → an **action plan**.
3. **Launch**: build and deliver **pilot initiatives in production**; show incremental value.
4. **Scale**: expand pilots to the desired scale and realise the business benefits.

**AWS Right Sizing**

- Picking the most powerful instance isn't best: the cloud is **elastic**, and **scaling up is easy, so start small**.
- Right sizing = **matching instance types and sizes to workload performance and capacity needs at the lowest possible cost**, and finding deployed instances to **eliminate or downsize**.
- Do it **before a cloud migration** and **continuously afterwards** (requirements change).
- Tools: **CloudWatch, Cost Explorer, Trusted Advisor** (and Compute Optimizer), third-party tools.

**AWS ecosystem**

| Resource | What it is |
| --- | --- |
| **Free resources** | **AWS Blogs**, forums, **Whitepapers and Guides**, **AWS Solutions Library** (formerly Quick Starts): **vetted technology solutions** (e.g. live streaming on AWS) |
| **AWS Marketplace** | **Digital catalog** of thousands of **third-party software listings**: custom AMIs, CloudFormation templates, SaaS, containers. **Purchases go on your AWS bill.** You can also **sell** your own solutions. |
| **AWS Training** | Digital (online) and classroom training; private training for your organization; programmes for US Government and enterprise; **AWS Academy** for universities |
| **AWS Professional Services** | AWS's **global team of experts** who work alongside your team and an APN partner |
| **AWS Partner Network (APN)** | **Technology Partners** (hardware, connectivity, software) · **Consulting Partners** (professional services firms that help build on AWS) · **Training Partners** (help you learn AWS) · **AWS Competency Program** (partners with proven expertise in specialised areas) · **AWS Navigate Program** (helps partners become better partners) |
| **AWS IQ** | Find and pay **AWS Certified third-party experts** for on-demand project work; billing via your AWS bill. **Update (web): shut down 28 May 2026**; AWS points to **AWS Marketplace Professional Services** instead. |
| **AWS re:Post** | AWS-managed **community Q&A** with crowd-sourced, **expert-reviewed answers** (replaced the old AWS Forums). Members earn reputation points. Unanswered questions from **Premium Support** customers go to AWS Support engineers. **Not for time-sensitive or proprietary questions.** |
| **re:Post Knowledge Center** | The **most frequent and common questions** and requests, answered by AWS |
| **AWS Managed Services (AMS)** | **A team of AWS experts that manages and operates your infrastructure** for security, reliability and availability: change requests, monitoring, **patch management**, security, backups. Reduces operational overhead and risk; **24/365**. |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Infrastructure as code, small reversible changes, learn from failures | **Operational Excellence** |
| Least privilege, traceability, encrypt data, security at every layer | **Security** |
| Recover automatically, test recovery, scale horizontally | **Reliability** |
| Serverless, go global in minutes, experiment, right resource types | **Performance Efficiency** |
| Pay only for what you use, tags to attribute spend, lowest price | **Cost Optimization** |
| Reduce environmental impact, maximise utilisation, Graviton | **Sustainability** |
| Review a workload against the 6 pillars | **Well-Architected Tool** |
| Measure carbon emissions of AWS usage | **Customer Carbon Footprint Tool** |
| Plan the organisation's cloud transformation | **Cloud Adoption Framework (CAF)** |
| Culture, leadership, workforce, organisational structure | CAF **People** perspective |
| Minimise transformation risk, orchestrate initiatives | CAF **Governance** perspective |
| Identify capability gaps → action plan | CAF **Align** phase |
| Pilot initiatives in production | CAF **Launch** phase |
| Match instance size to workload at lowest cost | **Right sizing** |
| Buy third-party software (AMIs, SaaS) billed through AWS | **AWS Marketplace** |
| Find a consulting firm to help build on AWS | **APN Consulting Partner** |
| Community Q&A about AWS | **AWS re:Post** |
| AWS experts operate your infrastructure for you | **AWS Managed Services (AMS)** |
| Pre-built, vetted reference solutions | **AWS Solutions Library** |

**Slide summary**: Well-Architected general principles (stop guessing capacity, test at production scale, automate, evolutionary architectures, data-driven, game days) · design principles (scalability, disposable resources, automation, loose coupling, services not servers) · 6 pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability · Well-Architected Tool · Carbon Footprint Tool · CAF: 6 perspectives (Business, People, Governance, Platform, Security, Operations), 4 domains (Technology, Process, Organization, Product), 4 phases (Envision, Align, Launch, Scale) · Right sizing · Ecosystem: free resources, Marketplace, Training, Professional Services and APN, IQ, re:Post, Knowledge Center, AMS.

Sources: course slides (AWS Architecting & Ecosystem section), [AWS Well-Architected: Sustainability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html), [Towards the Cloud: AWS IQ alternatives](https://towardsthecloud.com/blog/aws-iq-alternative)

## Domain 2: Security and Compliance (30%)

| **DOMAIN 2 · SECURITY AND COMPLIANCE · 30% of the exam** · [↑ Jump to](#jump-to) |
| --- |

Covers: shared responsibility model, IAM, compliance and governance, security services (Shield, WAF, GuardDuty, Inspector and others).

### IAM (Identity and Access Management)

| **Domain 2 · IAM** · [↑ Jump to](#jump-to) |
| --- |

IAM controls **who** (authentication) can do **what** (authorization) on **which** AWS resources. It is a **global** service, it is **free**, and managing it is the **customer's** job under the shared responsibility model.

**Core building blocks**

| Item | What it is | Remember |
| --- | --- | --- |
| Root user | The email + password used to create the account. Has full, unrestricted access. | Policies cannot restrict it. Use only for root-only tasks; protect with MFA. |
| IAM user | One person or app with long-term credentials (password and/or access keys). | One user per person; never share credentials. |
| IAM group | A collection of users that share permissions. | Holds users only, never other groups. A user can be in many groups. Groups cannot log in. |
| IAM role | An identity with permissions that is *assumed*, giving temporary credentials. | Used by AWS services (e.g. EC2 reading S3), cross-account access and federated users. No password or long-term keys. |
| IAM policy | A JSON document that allows or denies actions on resources. | Attached to users, groups or roles (identity-based) or to resources like S3 buckets (resource-based). |

**Policies**

- Written in JSON with: **Effect** (Allow/Deny), **Action** (e.g. s3:GetObject), **Resource** (ARN), optional **Condition** (e.g. IP range, MFA present).
- Evaluation order: everything starts as **implicit deny** → an **Allow** grants access → an **explicit Deny always wins**.
- **AWS managed** (made by AWS, broad), **customer managed** (you write, reusable), **inline** (embedded in one identity, deleted with it).
- **Permission boundaries** set the maximum permissions a user or role can ever get.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

**Policy structure (from slides)**

- **Version**: policy language version, always "2012-10-17"
- **Id**: identifier for the policy (optional)
- **Statement**: one or more statements (required), each with:
  - **Sid**: statement identifier (optional)
  - **Effect**: Allow or Deny
  - **Principal**: the account, user or role the policy applies to
  - **Action**: list of actions allowed or denied
  - **Resource**: list of resources the actions apply to
  - **Condition**: when the policy is in effect (optional)

**Policy inheritance**: a user gets the policies of every group they belong to. A user in no group (or needing something extra) can get an **inline policy** attached directly.

**Password policy** options: minimum length; require uppercase, lowercase, numbers and non-alphanumeric characters; let users change their own password; force password expiry; prevent password re-use.

**Ways to access AWS**

| Method | Credential |
| --- | --- |
| AWS Management Console | Username + password (+ MFA) |
| AWS CLI | Access key ID + secret access key |
| AWS SDKs (code) | Access key ID + secret access key |
| AWS CloudShell | Uses your console sign-in; browser-based CLI |

**MFA (multi-factor authentication)**: password (something you know) + device (something you have). Types: virtual MFA app (Google Authenticator, Authy), hardware TOTP token, FIDO security keys / passkeys. Since June 2025 AWS requires MFA on the root user for all account types ([Coralogix](https://coralogix.com/guides/aws-iam-security-best-practices/)).

**MFA device options (from slides)**

| Device | Examples | Note |
| --- | --- | --- |
| Virtual MFA device | Google Authenticator, Authy (phone apps) | Multiple tokens on one device |
| U2F security key | YubiKey (3rd party) | Multiple root and IAM users on one key |
| Hardware key fob | Gemalto (3rd party) | Physical token showing codes |
| Hardware key fob for GovCloud (US) | SurePassID (3rd party) | Only for AWS GovCloud |

Main benefit of MFA: if a password is stolen, the account is still not compromised.

**Access keys, CLI and SDK**

- Access keys are generated in the console; each user manages their own. **Access Key ID ≈ username, Secret Access Key ≈ password.** Never share them.
- **AWS CLI**: run commands in your shell to call AWS's public APIs; good for scripts; open source.
- **AWS SDK**: language libraries (JavaScript, Python, Java, .NET, Go and more, plus mobile and IoT SDKs) embedded in your app. The AWS CLI itself is built on the Python SDK.

**IAM roles for services**: AWS services that act on your behalf get permissions through roles. Common ones: **EC2 instance roles, Lambda function roles, roles for CloudFormation**.

**Tasks only the root user can do** (frequently tested)

- Change account settings: root email, root password, root access keys (standalone accounts)
- Close the AWS account
- Restore IAM permissions if the only admin locked themselves out
- Activate IAM access to the Billing console; some billing and tax invoice tasks
- Sign up for GovCloud; register as a Reserved Instance Marketplace seller; configure some S3 settings (MFA Delete)

**Best practices**

- [ ] Enable MFA on root; don't create root access keys; lock root away
- [ ] Use federation / IAM Identity Center for people, roles for workloads (temporary credentials)
- [ ] Grant **least privilege**: only the permissions needed for the task
- [ ] Assign permissions to groups, not individual users
- [ ] Set a strong password policy; rotate access keys; remove unused users and permissions
- [ ] Never put access keys in code or share them; use roles on EC2 instead
- [ ] Audit with the tools below and CloudTrail

**IAM security tools**

| Tool | Level | What it shows |
| --- | --- | --- |
| IAM Credentials Report | Account | A CSV of all users and their credential status: passwords, access keys, MFA. |
| IAM Access Advisor (last accessed) | User / role | Which services a user can use and when they last used them, so you can remove unused permissions. |
| IAM Access Analyzer | Account / Org | Finds resources shared with outside entities, validates policies and generates least-privilege policies from activity. |

**Shared responsibility for IAM**

| AWS | You |
| --- | --- |
| Infrastructure (global network security) | Users, groups, roles, policies: management and monitoring |
| Configuration and vulnerability analysis | Enable MFA on all accounts |
| Compliance validation | Rotate keys often; use IAM tools to set the right permissions; analyse access patterns and review permissions |

**IAM summary (slide recap)**: Users = one physical person with a console password · Groups = contain users only · Policies = JSON permissions for users or groups · Roles = for EC2 and other AWS services · Security = MFA + password policy · CLI / SDK = manage AWS from the command line or code · Access keys = for CLI/SDK · Audit = Credentials Report and Access Advisor.

**Related services**

| Service | Use it when |
| --- | --- |
| IAM Identity Center (formerly AWS SSO) | One sign-in for people across many AWS accounts and business apps. Uses permission sets and temporary credentials. |
| AWS Organizations + SCPs | Manage many accounts centrally. Service control policies cap what any identity in an account can do (except the management account). |
| AWS STS | Issues the temporary credentials behind roles. |
| Amazon Cognito | Sign-up/sign-in for users of *your* web or mobile app (customers, not employees). |
| AWS Directory Service | Managed Microsoft Active Directory in AWS. |
| IAM federation (SAML 2.0 / OIDC) | Employees sign in with an existing corporate identity provider instead of IAM users. |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| EC2 needs to access S3 securely | IAM **role** attached to EC2 (not access keys) |
| Give permissions to many users at once | IAM **group** |
| Only the permissions needed | **Least privilege** |
| Extra login security | **MFA** |
| Report of all users' credential status | **Credentials Report** |
| Which services a user hasn't used | **Access Advisor** |
| Resources shared outside the account | **IAM Access Analyzer** |
| Single sign-on across many accounts | **IAM Identity Center** |
| Limit what whole accounts can do | **SCPs** in AWS Organizations |
| Login for mobile app customers | **Cognito** |
| Access from another AWS account | **Cross-account IAM role** |
| Who manages IAM users and permissions? | The **customer** (shared responsibility) |

Sources: [AWS IAM best practices](https://aws.amazon.com/iam/resources/best-practices), [AWS root user guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user), [Coralogix IAM practices](https://coralogix.com/guides/aws-iam-security-best-practices/), [TrackIt: IAM vs Identity Center](https://trackit.io/iam-vs-iam-identity-center-choosing-the-right-approach), [CLF-C02 notes repo](https://github.com/dev0psking/cloud-practioner-clf_c02)

### Security & Compliance

| **Domain 2 · Security & Compliance** · [↑ Jump to](#jump-to) |
| --- |

AWS secures the cloud; you secure what you put in it. AWS gives you tools for each job: **block attacks** (Shield, WAF, Network Firewall, Firewall Manager), **encrypt** (KMS, CloudHSM, ACM, Secrets Manager), **detect threats** (GuardDuty, Inspector, Macie), **track compliance** (Config, Artifact, CloudTrail), and **investigate** (Security Hub, Detective). This domain is **30%** of the exam.

**Shared Responsibility Model (in depth)**

- **AWS: security OF the cloud**: protecting the infrastructure (hardware, software, facilities, networking) that runs every AWS service, plus managed services like S3, DynamoDB, RDS.
- **Customer: security IN the cloud**: for EC2, the **guest OS (security patches and updates)**, firewall and network configuration, IAM; **encrypting application data**.
- **Shared controls**: **patch management, configuration management, awareness and training**.

| Service | AWS is responsible for | You are responsible for |
| --- | --- | --- |
| **RDS** | The underlying EC2 instance, **disabling SSH**, **automated DB and OS patching**, auditing the instance and disks | Security group inbound rules (ports/IPs), **in-database users and permissions**, public vs private access, forcing **SSL** connections, **encryption setting** |
| **S3** | **Unlimited storage**, providing encryption, **separating customers' data**, ensuring **AWS employees can't access your data** | **Bucket configuration**, **bucket policy / public settings**, IAM users and roles, **enabling encryption** |

**DDoS protection**

A **DDoS (Distributed Denial-of-Service)** attack floods an app with traffic from many bots so real users can't reach it.

| Tool | What it does |
| --- | --- |
| **AWS Shield Standard** | **Free**, automatic for every customer. Protects against **SYN/UDP floods, reflection attacks and other Layer 3/4 attacks**. |
| **AWS Shield Advanced** | Paid premium DDoS protection: **$3,000 per month per organization** with a **1-year commitment**. Protects EC2, ELB, CloudFront, Global Accelerator, Route 53 against sophisticated attacks. **24/7 AWS DDoS Response Team (DRT)**; **protection against higher bills from DDoS usage spikes**. |
| **AWS WAF** | Filters requests by rules (Layer 7) |
| **CloudFront + Route 53** | Global edge network for availability; with Shield, mitigates attacks at the edge |
| **Auto Scaling** | Be ready to scale during an attack |

**AWS WAF (Web Application Firewall)**

- Protects web apps from **common web exploits at Layer 7 (HTTP)**; Layer 4 is TCP.
- Deploy on **ALB, API Gateway, CloudFront** (also AppSync, Cognito).
- Define a **Web ACL (Web Access Control List)**: rules on **IP addresses, HTTP headers, HTTP body or URI strings**.
- Protects against **SQL injection and Cross-Site Scripting (XSS)**; size constraints; **geo-match (block countries)**; **rate-based rules** (count requests) for DDoS protection.

**AWS Network Firewall**: protects **your entire VPC**, **Layer 3 to Layer 7**, in **any direction**: VPC to VPC, outbound and inbound internet, and traffic to or from Direct Connect and Site-to-Site VPN.

**AWS Firewall Manager**: manages **security rules across all accounts in an AWS Organization**. A security policy is a common set of rules: VPC security groups, **WAF rules**, **Shield Advanced**, **Network Firewall**. Rules apply automatically to **new resources and future accounts** (good for compliance).

**Penetration testing on AWS**

- Allowed **without prior approval** on 8 services: EC2 instances, NAT Gateways and ELBs · RDS · CloudFront · Aurora · API Gateway · Lambda and Lambda@Edge · Lightsail · Elastic Beanstalk. (You won't be tested on the exact list.)
- **Prohibited**: **DNS zone walking** via Route 53 hosted zones; **DoS, DDoS, simulated DoS/DDoS**; **port flooding, protocol flooding, request flooding** (login or API floods). For other simulated events, contact aws-security-simulated-event@amazon.com.

**Encryption**

- **Data at rest**: stored or archived on a device (hard disk, RDS instance, S3 Glacier Deep Archive...).
- **Data in transit (in motion)**: moving across the network (on-premises to AWS, EC2 to DynamoDB...).
- Encrypt **both**, using encryption keys.

**AWS KMS (Key Management Service)**

- **"Encryption" on an AWS service usually means KMS**: **AWS manages the encryption keys** for you.
- **Opt-in encryption**: **EBS volumes**, **S3** (SSE-S3 on by default, SSE-KMS opt-in), **Redshift**, **RDS**, **EFS**.
- **Automatically encrypted**: **CloudTrail logs, S3 Glacier, Storage Gateway**.

**Types of KMS keys**

| Key type | Who manages it | Notes |
| --- | --- | --- |
| **Customer managed key** | **You** create, manage and use it | Enable/disable; **rotation policy** (new key every year, old one kept); **bring your own key** possible |
| **AWS managed key** | AWS, on your behalf | Used by AWS services: **aws/s3, aws/ebs, aws/redshift** |
| **AWS owned key** | AWS, across many accounts | Protects your resources but **you can't view them** |
| **CloudHSM keys** (custom key store) | Generated in **your own CloudHSM** device | Crypto operations happen inside the CloudHSM cluster |

**AWS CloudHSM**

- **KMS = AWS manages the software for encryption. CloudHSM = AWS provisions dedicated encryption hardware.**
- **HSM = Hardware Security Module**: dedicated hardware. **You manage your own encryption keys entirely** (not AWS).
- Device is **tamper resistant**, **FIPS 140-2 Level 3** compliant. AWS manages the hardware; you manage the keys.

**AWS Certificate Manager (ACM)**

- Provision, manage and deploy **SSL/TLS certificates** for **in-flight encryption (HTTPS)**.
- Supports **public and private** certificates; **public TLS certificates are free**; **automatic renewal**.
- Integrates with **ELB, CloudFront distributions and API Gateway**.

**AWS Secrets Manager**

- Newer service for **storing secrets**; can **force rotation every X days**.
- **Automates generating secrets on rotation (uses Lambda)**; integrates with **RDS (MySQL, PostgreSQL, Aurora)**.
- Secrets are **encrypted with KMS**. Mostly meant for **RDS integration**.
- Compare: **SSM Parameter Store** = configuration and secrets, no built-in automatic rotation, cheaper.

**AWS Artifact** (a portal, not really a service)

- On-demand access to **AWS compliance documentation and agreements**.
- **Artifact Reports**: download **AWS security and compliance documents** from third-party auditors: **ISO certifications, PCI, SOC reports**.
- **Artifact Agreements**: review, accept and track AWS agreements such as the **Business Associate Addendum (BAA)** or **HIPAA**, for one account or your organization.
- Supports **internal audit and compliance**.

**Threat detection and compliance services**

| Service | What it does | Key facts |
| --- | --- | --- |
| **Amazon GuardDuty** | **Intelligent threat discovery** for your account | **Machine learning**, anomaly detection, third-party data. **One click to enable** (30-day trial), **no software to install**. Inputs: **CloudTrail** event logs (unusual API calls, unauthorised deployments), CloudTrail management and S3 data events, **VPC Flow Logs** (unusual traffic or IPs), **DNS logs** (compromised EC2 sending data in DNS queries). Optional: EKS, RDS and Aurora, EBS, Lambda, S3. Findings → **EventBridge** → Lambda or SNS. Dedicated finding for **cryptocurrency attacks**. |
| **Amazon Inspector** | **Automated security assessments** for **EC2 instances, container images in ECR and Lambda functions only** | EC2: uses the **SSM agent**; checks **network reachability** and the running OS against **known vulnerabilities (CVE database)**. ECR: scans images as they're pushed. Lambda: scans code and package dependencies at deployment. Continuous scanning; **risk score** for prioritisation; reports to **Security Hub** and EventBridge. |
| **AWS Config** | **Records configurations and changes over time**; audits **compliance** of resources | Answers: **unrestricted SSH in my security groups?**, **public access on my buckets?**, **how has my ALB config changed?** **SNS alerts** on changes; data can go to S3 (analyse with Athena). **Per-Region** service, can be aggregated across Regions and accounts. View compliance, configuration and CloudTrail API calls per resource over time. |
| **Amazon Macie** | **Finds sensitive data (PII)** in **S3** | Fully managed data security and privacy service using **machine learning and pattern matching**; alerts via EventBridge |
| **AWS Security Hub** | **Central security dashboard across multiple accounts**; automated security checks | **Aggregates findings** from **Config, GuardDuty, Inspector, Macie, IAM Access Analyzer, Systems Manager, Firewall Manager, AWS Health** and partner tools. **AWS Config must be enabled first.** |
| **Amazon Detective** | **Finds the root cause** of security issues or suspicious activity | GuardDuty, Macie and Security Hub *find* issues; Detective *investigates* them using **ML and graphs**. Collects from VPC Flow Logs, CloudTrail, GuardDuty into a unified view with visualisations. |
| **IAM Access Analyzer** | Finds **resources shared externally** | Covers S3 buckets, IAM roles, KMS keys, Lambda functions and layers, SQS queues, Secrets Manager secrets. You define a **zone of trust** (your account or organization); access from outside it creates **findings**. |

Update (web): a **new AWS Security Hub** became generally available on **2 December 2025**. It correlates signals from GuardDuty, Inspector, Macie and **Security Hub CSPM** (the original Security Hub's checks, now renamed) to prioritise risks. For the exam, **Security Hub = one place to see security findings across accounts**.

**AWS Abuse**: report AWS resources used for **abusive or illegal purposes**: **spam**, **port scanning**, **DoS/DDoS attacks** from AWS IPs, **intrusion attempts**, **hosting objectionable or copyrighted content**, **distributing malware**. Contact via the **AWS abuse form** or abuse@amazonaws.com.

**Root user privileges** (full list in the IAM section above): change account settings (name, email, root password, root access keys), view certain tax invoices, **close the account**, restore IAM user permissions, **change or cancel the AWS Support plan**, **register as a seller in the Reserved Instance Marketplace**, configure S3 **MFA Delete**, edit or delete an S3 bucket policy with an invalid VPC ID or VPC endpoint ID, **sign up for GovCloud**.

**Find vs investigate vs centralise** (often confused)

| Need | Service |
| --- | --- |
| Threats in account activity (logs) | **GuardDuty** |
| Software vulnerabilities in EC2/ECR/Lambda | **Inspector** |
| Sensitive data (PII) in S3 | **Macie** |
| Configuration changes and compliance rules | **Config** |
| Who made which API call | **CloudTrail** |
| All findings in one dashboard, across accounts | **Security Hub** |
| Root cause of a finding | **Detective** |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Free, automatic DDoS protection (Layer 3/4) | **Shield Standard** |
| 24/7 DDoS response team, cost protection during attacks | **Shield Advanced** |
| Block SQL injection, XSS, specific countries, rate-limit requests | **AWS WAF** |
| Protect a whole VPC, Layer 3–7 | **Network Firewall** |
| Manage WAF/Shield/security group rules across all accounts in an Organization | **Firewall Manager** |
| Who patches the guest OS on EC2? | **Customer** |
| Who patches the OS/database for RDS? | **AWS** |
| Managed encryption keys | **KMS** |
| Dedicated hardware, you control the keys, FIPS 140-2 Level 3 | **CloudHSM** |
| SSL/TLS certificates for HTTPS, free public certs, auto-renew | **ACM** |
| Store and **automatically rotate** database passwords | **Secrets Manager** |
| Download SOC, PCI, ISO reports / accept a BAA | **AWS Artifact** |
| Detect malicious activity from CloudTrail, VPC Flow Logs, DNS logs | **GuardDuty** |
| Scan EC2, ECR images, Lambda for vulnerabilities | **Inspector** |
| Is there unrestricted SSH? Track configuration history | **AWS Config** |
| Find PII in S3 | **Macie** |
| Single dashboard of security findings across accounts | **Security Hub** |
| Investigate the root cause of a security finding | **Detective** |
| Resources shared outside your account/organization | **IAM Access Analyzer** |
| Report spam or attacks coming from AWS resources | **AWS Abuse** team |
| Is a DDoS test allowed? | **No**: DoS/DDoS simulation is **prohibited** |

**Slide recap**: Shared responsibility · Shield = automatic DDoS protection (+24/7 support for Advanced) · WAF = filter requests by rules · KMS = AWS-managed keys · CloudHSM = hardware encryption, you manage keys · ACM = SSL/TLS certificates · Artifact = compliance reports (PCI, ISO...) · GuardDuty = malicious behaviour from VPC, DNS and CloudTrail logs · Inspector = software vulnerabilities in EC2, ECR, Lambda · Network Firewall = protect a VPC from network attacks · Config = config changes and compliance · Macie = sensitive data in S3 · CloudTrail = API calls · Security Hub = findings from multiple accounts · Detective = root cause · AWS Abuse = report abusive AWS resources · Root user privileges · IAM Access Analyzer = externally shared resources · Firewall Manager = security rules across an Organization.

Sources: course slides (Security & Compliance section), [AWS Shield pricing](https://aws.amazon.com/shield/pricing), [AWS News Blog: new Security Hub generally available](https://aws.amazon.com/blogs/aws/aws-security-hub-now-generally-available-with-near-real-time-analytics-and-risk-prioritization/)

### Advanced Identity

| **Domain 2 · Advanced Identity** · [↑ Jump to](#jump-to) |
| --- |

Each identity service has a different audience. **IAM** is for trusted people in your company inside one account. **STS** issues temporary credentials. **Cognito** is for the (possibly millions of) users of *your* web and mobile apps. **Directory Services** brings Microsoft Active Directory to AWS. **IAM Identity Center** gives **one login** across many AWS accounts and business apps.

**AWS STS (Security Token Service)**

- Creates **temporary, limited-privilege credentials** to access AWS resources; you **configure the expiration period**.
- A user or service **assumes an IAM role** (same or cross-account) → STS returns temporary security credentials.
- Use cases:
  - **Identity federation**: users managed in an external system get STS tokens to access AWS.
  - **IAM roles for cross-account or same-account access**.
  - **IAM roles for EC2**: temporary credentials for instances to reach AWS resources.

**Amazon Cognito** (simplified)

- **Identity for your web and mobile app users** (potentially **millions**).
- **Instead of creating IAM users, you create users in Cognito.**
- Users can sign in with a Cognito database of users or a **social identity provider**: **"Login with Facebook, Google, Twitter..."**.
- From the web: **user pools** verify **who** users are (sign-up and sign-in); **identity pools** decide **what AWS resources** signed-in users can access.

**Microsoft Active Directory (AD)**: found on any Windows Server with AD Domain Services. A **database of objects** (user accounts, computers, printers, file shares, security groups) for **centralised security management**: create accounts and assign permissions. A **domain controller** checks logins.

**AWS Directory Services**

| Option | What it does | Key facts |
| --- | --- | --- |
| **AWS Managed Microsoft AD** | Your **own AD in AWS** | Manage users **locally in AWS**; supports **MFA**; can set up **trust** with your on-premises AD |
| **AD Connector** | A **directory gateway (proxy)** to your **on-premises AD** | Users stay **managed on-premises**; supports **MFA** |
| **Simple AD** | AD-compatible managed directory on AWS | **Cannot be joined with an on-premises AD** |

**AWS IAM Identity Center** (successor to AWS Single Sign-On)

- **One login (single sign-on)** for:
  - all **AWS accounts in AWS Organizations**
  - **business cloud apps** (Salesforce, Box, Microsoft 365...)
  - **SAML 2.0-enabled apps**
  - **EC2 Windows instances**
- Identity sources: the **built-in Identity Center identity store**, or a **third party**: **Active Directory, OneLogin, Okta**...
- Login flow: user signs in once to the Identity Center portal → picks an account or app → gets access with **temporary credentials** (via permission sets).

**Which identity service?**

| Who needs access | Service |
| --- | --- |
| Your employees, inside one AWS account | **IAM** |
| Employees across **many AWS accounts and business apps**, one login | **IAM Identity Center** |
| Temporary credentials for roles, federation, cross-account | **STS** |
| **Customers** of your web/mobile app, social login | **Cognito** |
| Existing **Microsoft Active Directory** users | **Directory Services** (Managed AD or AD Connector) |
| Many accounts managed centrally | **Organizations** |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Temporary, limited-privilege credentials | **STS** |
| Users of a mobile app log in with Google/Facebook | **Cognito** |
| Millions of app users, don't create IAM users | **Cognito** |
| Run Microsoft AD in AWS, managed | **AWS Managed Microsoft AD** |
| Use the existing on-premises AD without syncing users to AWS | **AD Connector** |
| Simple AD-compatible directory, no on-premises link | **Simple AD** |
| Single sign-on to all accounts in an Organization + Salesforce/Microsoft 365 | **IAM Identity Center** |
| Formerly called AWS SSO | **IAM Identity Center** |

**Slide recap**: IAM = identity and access inside your account, for trusted company users · Organizations = manage multiple accounts · STS = temporary, limited-privilege credentials · Cognito = database of users for mobile and web apps · Directory Services = integrate Microsoft Active Directory in AWS · IAM Identity Center = one login for multiple AWS accounts and applications.

Sources: course slides (Advanced Identity section), [AWS Knowledge Center: Cognito user pools vs identity pools](https://aws.amazon.com/premiumsupport/knowledge-center/cognito-user-pools-identity-pools/)

## Domain 3: Cloud Technology and Services (34%)

| **DOMAIN 3 · CLOUD TECHNOLOGY AND SERVICES · 34% of the exam** · [↑ Jump to](#jump-to) |
| --- |

Covers: global infrastructure (Regions, AZs, edge locations), compute, storage, databases, networking, and other core services.

### Global vs Regional services

| **Domain 3 · Global vs Regional services** · [↑ Jump to](#jump-to) |
| --- |

Most AWS services are Regional: you pick a Region and the resource lives there. A few are Global: one setup works across every Region, and the console shows "Global" instead of a Region name.

**Global services**

| Service | What it does / why it's global |
| --- | --- |
| IAM | Manages users, groups, roles and permissions. One IAM setup applies to the whole account in every Region. |
| Route 53 | DNS service that routes users to your apps. DNS is worldwide, so it isn't tied to one Region. |
| CloudFront | CDN that caches content at edge locations close to users. It runs on the global edge network, not in one Region. |
| AWS WAF (with CloudFront) | Web firewall that blocks common attacks like SQL injection. Attached to CloudFront it protects globally; with ALB/API Gateway it is Regional. |
| AWS Shield | DDoS protection (Standard is free and automatic, Advanced is paid). Protects edge services worldwide. |
| AWS Global Accelerator | Sends user traffic over the AWS backbone using fixed anycast IPs. Built for global users, so it's global. |
| AWS Organizations | Groups many AWS accounts for central management and consolidated billing. Works at account level, not per Region. |
| Billing, Cost Explorer, Budgets | Track spend, forecast costs and set alerts. Billing covers the whole account. |
| AWS Trusted Advisor | Checks your account for cost, security, performance and limit best practices. Results cover all Regions. |
| AWS Artifact | Self-service portal for compliance reports (SOC, ISO, PCI). Documents apply to AWS as a whole. |
| AWS Health Dashboard | Shows AWS service status and events that affect your account. Covers all Regions. |

**Regional services (most common on the exam)**

| Service | What it does |
| --- | --- |
| Amazon EC2 | Virtual servers in the cloud. Instances run in one AZ inside the chosen Region. |
| Amazon EBS | Block storage disks attached to EC2. Each volume is tied to a single AZ. |
| Amazon EFS | Shared file system for many EC2 instances. Data spans multiple AZs in one Region. |
| Amazon S3 | Object storage for files and backups. Bucket names are globally unique, but each bucket lives in one Region. |
| S3 Glacier | Low-cost archive storage. Slow retrieval, cheap long-term keeping. |
| Amazon VPC | Your private, isolated network. Spans the AZs of one Region; subnets sit in one AZ. |
| Elastic Load Balancing | Spreads traffic across instances. Works across AZs in a Region. |
| EC2 Auto Scaling | Adds or removes instances based on demand. Keeps capacity matched to load. |
| AWS Lambda | Runs code without servers (serverless). You pay only while code runs. |
| Amazon ECS / EKS / Fargate | Run containers (EKS = managed Kubernetes). Fargate removes server management. |
| Elastic Beanstalk | Deploys and manages web apps for you (PaaS). You upload code, AWS handles the infrastructure. |
| Amazon RDS | Managed relational databases (MySQL, PostgreSQL, Oracle, SQL Server). AWS handles patching and backups. |
| Amazon Aurora | AWS's high-performance relational database. MySQL/PostgreSQL compatible, faster and more available than standard RDS. |
| Amazon DynamoDB | Managed NoSQL key-value database. Millisecond latency at any scale. |
| Amazon Redshift | Data warehouse for analytics. Runs fast SQL queries over large datasets. |
| Amazon ElastiCache | Managed in-memory cache (Redis/Memcached). Speeds up apps by reducing database reads. |
| Amazon CloudWatch | Monitors metrics, logs and alarms. Tells you how resources are performing. |
| AWS CloudTrail | Records API calls: who did what, and when. Key for auditing (can be set to log all Regions). |
| AWS Config | Tracks resource configuration changes over time. Checks compliance against rules. |
| AWS KMS | Creates and manages encryption keys. Keys stay in the Region they're created in. |
| AWS Secrets Manager | Stores and rotates passwords and API keys. Avoids hard-coding secrets. |
| Amazon GuardDuty | Threat detection using logs and machine learning. Flags suspicious activity. |
| Amazon Inspector | Scans EC2 and containers for vulnerabilities. Gives a risk-ranked findings list. |
| Amazon Macie | Finds sensitive data (like PII) in S3. Uses machine learning. |
| Amazon SNS | Pub/sub notifications (email, SMS, push). One message goes to many subscribers. |
| Amazon SQS | Message queue that decouples app parts. Messages wait until a consumer processes them. |
| Amazon API Gateway | Creates and manages APIs. Often the front door for Lambda. |
| AWS CloudFormation | Infrastructure as code using templates. Builds resources repeatably. |
| AWS Systems Manager | Manages and patches servers at scale. Runs commands on many instances at once. |
| Amazon Cognito | Sign-up and sign-in for app users. Supports social logins. |
| Amazon Athena | Runs SQL queries directly on files in S3. Serverless, pay per query. |
| Amazon Kinesis | Collects and processes real-time streaming data. Used for logs, clickstreams and IoT. |
| Amazon SageMaker | Build, train and deploy ML models. Fully managed ML platform. |

**Exam tips**

- Global: IAM, Route 53, CloudFront, WAF (on CloudFront), Shield, Organizations, Billing.
- Trap: S3 bucket names are global, but buckets are Regional.
- AZ-level: EC2 instances, EBS volumes and subnets are tied to one AZ.

### Amazon EC2 (Elastic Compute Cloud)

| **Domain 3 · EC2** · [↑ Jump to](#jump-to) |
| --- |

EC2 = renting virtual servers in the cloud. It is **IaaS** and **Regional**, and each instance runs in **one AZ**. EC2 is the base for most of the course: it covers renting VMs (EC2), virtual drives (EBS), spreading load (ELB) and scaling (ASG).

**What you choose when launching an instance**

| Option | Choices |
| --- | --- |
| Operating system (via an AMI) | Linux, Windows, macOS |
| CPU | Compute power and number of cores |
| RAM | Amount of memory |
| Storage | Network-attached (**EBS, EFS**) or hardware (**EC2 Instance Store**) |
| Network | Card speed, public IP address |
| Firewall | **Security group** |
| Bootstrap script | **EC2 User Data** |

**EC2 User Data**

- A script that **bootstraps** the instance: runs commands when it starts.
- Runs **only once, at the first start** of the instance.
- Runs as the **root user**.
- Used for: installing updates and software, downloading files, any setup task.

**Instance lifecycle**: Start → Stop (you keep the EBS volume and pay only for storage) → Start again (often a new public IP) → **Terminate** (instance deleted; the root EBS volume is deleted by default).

**Instance types**

Naming: **m5.2xlarge** = **m** (instance class/family) + **5** (generation; higher is newer) + **2xlarge** (size: more vCPU and RAM). Extra letters after the number show features: **g** = Graviton (ARM), **a** = AMD, **i** = Intel, **d** = local NVMe storage, **n** = more networking.

| Category | Letter(s) | Optimized for | Use cases |
| --- | --- | --- | --- |
| General purpose | **T, M** | Balance of compute, memory, networking | Web servers, code repositories (t2.micro / t3.micro = free tier) |
| Compute optimized | **C** | High-performance processors | Batch processing, media transcoding, high-performance web servers, HPC, scientific modelling and ML, dedicated gaming servers |
| Memory optimized | **R, X, z** | Large data sets in memory | High-performance databases, distributed caches, in-memory BI databases, real-time big unstructured data |
| Storage optimized | **I, D, H** | High sequential read/write to local storage | OLTP systems, relational and NoSQL databases, Redis cache, data warehousing, distributed file systems |
| Accelerated computing | **P, G, Inf, Trn** | GPUs and ML chips | ML training and inference, graphics |
| HPC optimized | **Hpc** | Tightly coupled HPC | Weather, simulation |

Memory trick: **C** = Compute, **R** = RAM, **I** = I/O (storage), **G** = Graphics, **T/M** = general. Compare types at [instances.vantage.sh](https://instances.vantage.sh).

**Security groups (the EC2 firewall)**

- Control traffic **into (inbound)** and **out of (outbound)** instances. They contain **allow rules only** (no deny rules).
- Rules can reference **IP ranges** (IPv4/IPv6) or **other security groups**.
- Regulate: access to ports, authorized IP ranges, inbound and outbound traffic.
- **Default: all inbound blocked, all outbound allowed.**
- One security group can attach to many instances, and one instance can have many security groups.
- Locked to a **Region / VPC** combination.
- They live **outside** the instance: blocked traffic never reaches it.
- Good practice: keep a separate security group just for SSH.
- Troubleshooting: **timeout = security group problem**; **"connection refused" = application error** or the app isn't running.
- Security groups are **stateful**: return traffic is allowed automatically. (Network ACLs, at the subnet level, are stateless; covered in VPC.)

**Ports to know**

| Port | Protocol | Use |
| --- | --- | --- |
| 22 | SSH | Log into a Linux instance |
| 22 | SFTP | Upload files using SSH |
| 21 | FTP | Upload files to a file share |
| 80 | HTTP | Unsecured websites |
| 443 | HTTPS | Secured websites |
| 3389 | RDP | Log into a Windows instance |

**Connecting to an instance**

| Method | Needs | Notes |
| --- | --- | --- |
| SSH (Mac/Linux/Windows 10+) | Key pair file (.pem), port 22 open | Command line access |
| PuTTY (older Windows) | Key converted to .ppk, port 22 open | Free SSH client |
| **EC2 Instance Connect** | Port 22 open, no key file | Browser-based; AWS pushes a **temporary key**. Out of the box on Amazon Linux 2/2023 (and Ubuntu). |
| **Systems Manager Session Manager** | IAM role + SSM agent; **no port 22, no keys** | Most secure; works for Linux and Windows; sessions can be logged |

Never put access keys on an instance (e.g. via aws configure). Attach an **IAM role** (instance role) instead.

**Purchasing options**

| Option | Discount vs On-Demand | Commitment | Best for |
| --- | --- | --- | --- |
| **On-Demand** | None (highest price) | None; billed per second (Linux/Windows, after 1st minute), per hour for other OS | Short-term, uninterrupted, unpredictable workloads |
| **Reserved Instances (Standard)** | Up to 72% | 1 or 3 years; fixed instance type, Region, tenancy, OS | Steady-state apps (e.g. a database) |
| **Convertible RI** | Up to 66% | 1 or 3 years; can change type, family, OS, scope, tenancy | Long workloads that may change |
| **Savings Plans** | Up to 72% | Commit to $ per hour (e.g. $10/hr) for 1 or 3 years | Long workloads wanting flexibility |
| **Spot Instances** | Up to 90% (cheapest) | None; AWS can reclaim with a **2-minute warning** | Fault-tolerant work: batch jobs, data analysis, image processing, distributed or flexible-timing jobs. **Not for critical jobs or databases.** |
| **Dedicated Hosts** | Most expensive | On-demand or reserved 1/3 years | A whole physical server: **BYOL** (per-socket/per-core licences), strict compliance |
| **Dedicated Instances** | Higher than On-Demand | None | Your own hardware (may share with your own account's instances); no control over placement |
| **Capacity Reservations** | No discount | None; cancel any time | Guaranteed capacity in **a specific AZ**; you pay On-Demand rate even if unused |

RI details: payment = **No Upfront (+), Partial Upfront (++), All Upfront (+++)** discount; 3 years > 1 year; scope = **Regional or Zonal**; unused RIs can be sold on the **Reserved Instance Marketplace**.

Savings Plans types: **EC2 Instance Savings Plan** (up to 72%, locked to an instance family + Region, e.g. M5 in us-east-1; flexible on size, OS, tenancy) and **Compute Savings Plan** (up to 66%, also covers **Fargate and Lambda**, any Region or family). Usage above the commitment is billed On-Demand.

Hotel analogy (from the slides): On-Demand = walk in and pay full price · Reserved = book long ahead for a discount · Savings Plans = pay a fixed amount per hour, any room type · Spot = bid on empty rooms, can be kicked out any time · Dedicated Host = book the whole building · Capacity Reservation = book a room at full price even if you don't stay.

**Shared responsibility for EC2**

| AWS | You |
| --- | --- |
| Infrastructure (global network security) | Security group rules |
| Isolation on physical hosts | OS patches and updates |
| Replacing faulty hardware | Software and utilities installed on the instance |
| Compliance validation | IAM roles for EC2 and IAM user access |
|  | Data security on the instance |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Run a script/setup at first boot | **EC2 User Data** |
| Firewall for an EC2 instance | **Security group** |
| App times out | Security group rule missing |
| Cheapest, can be interrupted, fault-tolerant | **Spot** |
| Steady workload for 1–3 years, lowest cost | **Reserved Instances** or **Savings Plans** |
| Commit to $/hour, flexible across EC2, Fargate, Lambda | **Compute Savings Plan** |
| Short-term, can't be interrupted, unpredictable | **On-Demand** |
| Server-bound software licences (BYOL) or physical server compliance | **Dedicated Host** |
| Guarantee capacity in one AZ, no long commitment | **On-Demand Capacity Reservation** |
| Connect from browser without managing keys | **EC2 Instance Connect** |
| Connect without opening port 22 | **Session Manager** |
| Let EC2 access S3 securely | **IAM role** attached to the instance |
| Patching the guest OS on EC2 is whose job? | **Customer** |

**Slide recap**: EC2 instance = AMI (OS) + size (CPU + RAM) + storage + security groups + user data. Security groups = firewall. User data = script at first start. SSH = port 22. Instance role = IAM role for EC2. Purchasing = On-Demand, Spot, Reserved (Standard + Convertible), Savings Plans, Dedicated Host, Dedicated Instance, Capacity Reservation.

Sources: course slides (EC2 section), [AWS EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html), [in28minutes EC2 pricing models](https://cloud.in28minutes.com/aws-certification-ec2-pricing-models), [AWS re:Post: Instance Connect vs Session Manager](https://www.repost.aws/questions/QUnV4R9EoeSdW0GT3cKBUR7w/what-is-the-difference-between-ec2-instance-connect-and-session-manager-ssh-connections)

### EC2 Instance Storage

| **Domain 3 · EC2 Instance Storage** · [↑ Jump to](#jump-to) |
| --- |

EC2 has four storage options. **EBS** is a network drive for one instance in one AZ. **Instance Store** is a fast physical disk that loses its data when the instance stops. **EFS** is a shared Linux file system across many instances and AZs. **FSx** provides managed third-party file systems (Windows, Lustre, NetApp ONTAP, OpenZFS).

**EBS (Elastic Block Store) volumes**

- A **network drive** (not physical) you attach to an instance while it runs. Think "network USB stick".
- **Persists data** even after the instance is terminated (unless deleted on termination).
- At the CCP level, attached to **one instance at a time** (io1/io2 support Multi-Attach, but that's beyond this exam).
- **Locked to one AZ**: a volume in us-east-1a can't attach to an instance in us-east-1b. To move it, **snapshot** it and restore in the other AZ.
- Uses the network, so a little latency. Can be detached and re-attached quickly.
- You choose **size (GB) and IOPS** and are **billed for all provisioned capacity**, used or not. Size can be increased later.
- An instance can have several EBS volumes; volumes can also sit unattached.

**Delete on Termination attribute**

- **Root EBS volume: deleted** by default (attribute enabled).
- **Other attached EBS volumes: not deleted** by default (attribute disabled).
- Changeable in the console or CLI. Use case: keep the root volume after terminating.

**EBS volume types** (beyond the slides; just recognise them)

| Type | Kind | Boot volume? | Use |
| --- | --- | --- | --- |
| gp3 / gp2 | General Purpose SSD | Yes | Most workloads, boot volumes (gp3 is the newer default) |
| io2 / io1 | Provisioned IOPS SSD | Yes | Critical, high-IOPS databases; supports Multi-Attach |
| st1 | Throughput Optimized HDD | No | Big data, data warehouses, log processing |
| sc1 | Cold HDD | No | Rarely accessed data, lowest cost |

**EBS Snapshots**

- A **point-in-time backup** of a volume. Detaching first isn't required but is recommended.
- Can be **copied across AZs or Regions**: this is how you move EBS data elsewhere.
- **Snapshot Archive**: moves a snapshot to an archive tier that is **75% cheaper**; restoring takes **24–72 hours**.
- **Recycle Bin**: rules that **keep deleted snapshots** so you can recover them after accidental deletion. Retention **1 day to 1 year**.
- Snapshots are stored in S3 behind the scenes (you don't see them in your buckets). **Amazon Data Lifecycle Manager** can automate creating and deleting them.

**AMI (Amazon Machine Image)**

- A customized template of an EC2 instance: OS, software, configuration, monitoring.
- **Faster boot and setup**, because everything is pre-packaged.
- **Built for a specific Region**, but can be **copied across Regions**.
- Three sources: **Public AMI** (provided by AWS, e.g. Amazon Linux), **your own AMI** (you build and maintain it), **AWS Marketplace AMI** (made, and possibly sold, by someone else).
- Process: launch and customize an instance → **stop it** (for data integrity) → **create AMI** (this also creates EBS snapshots) → launch new instances from the AMI, even in other AZs.

**EC2 Image Builder**

- **Automates** creating, maintaining, validating and **testing** AMIs (and container images).
- Flow: builder instance applies components → new AMI created → test instance runs a test suite (does it work, is it secure?) → AMI **distributed**, possibly to multiple Regions.
- Can run on a **schedule** (weekly, or when packages update).
- **Free**: you pay only for the underlying resources.

**EC2 Instance Store**

- A **physical hardware disk** on the host server: **much higher I/O performance** (very high IOPS) than EBS.
- **Ephemeral**: data is **lost when the instance is stopped or terminated**, and at risk if the hardware fails.
- Good for **buffer, cache, scratch data, temporary content**.
- **Backups and replication are your responsibility.**

**EFS (Elastic File System)**

- A **managed NFS** (network file system) that can be **mounted on hundreds of EC2 instances at once**.
- Works with **Linux** instances, **across multiple AZs** in a Region.
- Highly available and scalable; **no capacity planning**; **pay per use** (GB actually stored). About **3x the price of gp2 EBS**.
- Access controlled by a security group around the mount targets.

**EBS vs EFS vs Instance Store**

|  | EBS | EFS | Instance Store |
| --- | --- | --- | --- |
| Type | Network block drive | Network file system (NFS) | Physical disk on the host |
| Attach to | One instance (CCP level) | Hundreds of instances | The one instance on that host |
| Scope | One AZ | Multiple AZs in a Region | That instance only |
| Persistence | Persists after termination (if not deleted) | Persists | **Lost on stop/terminate** |
| OS | Linux and Windows | **Linux only** | Any |
| Billing | Provisioned size | Used storage | Included in instance price |
| Move across AZ | Via snapshot | Already multi-AZ | Not possible |

**EFS storage classes**

| Class | For | Notes |
| --- | --- | --- |
| EFS Standard | Frequently accessed files | Sub-millisecond latency |
| **EFS Infrequent Access (EFS-IA)** | Files not accessed every day | **Up to 92% cheaper** per the slides (AWS now says up to 95%); small fee per access |
| EFS Archive | Files accessed a few times a year | Even cheaper; 90-day minimum |
| One Zone variants | Dev/test, non-critical data | Data kept in a single AZ; cheaper but less resilient |

Enable EFS-IA with a **Lifecycle Policy**, e.g. move files not accessed for **60 days** to IA. This is **transparent** to applications.

**Amazon FSx (fully managed third-party file systems)**

| Service | Key facts | Use when |
| --- | --- | --- |
| **FSx for Windows File Server** | Windows-native shared file system; **SMB** protocol and **NTFS**; integrates with **Microsoft Active Directory**; multi-AZ; accessible from AWS or on-premises | Windows apps need a shared drive |
| **FSx for Lustre** | High-performance file system for **HPC** ("Linux" + "cluster"); 100s of GB/s, millions of IOPS, sub-ms latency; can link to **S3** | ML, analytics, video processing, financial modelling |
| FSx for NetApp ONTAP / OpenZFS | Managed NetApp or ZFS file systems | Moving existing NetApp/ZFS workloads to AWS |

**Shared responsibility for EC2 storage**

| AWS | You |
| --- | --- |
| Infrastructure | Backup and snapshot procedures |
| Replicating data for EBS volumes and EFS | Data encryption |
| Replacing faulty hardware | Any data on the drives |
| Ensuring AWS employees can't access your data | Understanding the risk of Instance Store |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Persistent block storage for one EC2 instance | **EBS** |
| Highest-performance local disk; temporary/cache data | **EC2 Instance Store** |
| Data lost when instance stops | **Instance Store** (not EBS) |
| Shared file system for many Linux instances across AZs | **EFS** |
| Cheaper EFS for rarely used files | **EFS-IA** + lifecycle policy |
| Shared Windows file system, SMB, Active Directory | **FSx for Windows File Server** |
| HPC / ML high-performance file system | **FSx for Lustre** |
| Back up an EBS volume / move it to another AZ or Region | **EBS Snapshot** |
| Cheaper long-term snapshot storage | **EBS Snapshot Archive** |
| Recover an accidentally deleted snapshot | **Recycle Bin** |
| Pre-configured template to launch instances fast | **AMI** |
| Automate building, testing and distributing AMIs | **EC2 Image Builder** |
| Third-party pre-built AMIs | **AWS Marketplace** |
| EBS can't attach to an instance in another AZ | EBS is **AZ-locked** |

**Slide recap**: EBS = network drive, one instance at a time, one AZ, snapshots for backup or moving across AZs · AMI = ready-to-use instance with your customizations · Image Builder = automatically build, test and distribute AMIs · Instance Store = fast hardware disk, lost on stop/terminate · EFS = network file system for hundreds of instances in a Region · EFS-IA = cheaper class for infrequently accessed files · FSx for Windows = Windows file system · FSx for Lustre = HPC Linux file system.

Sources: course slides (EC2 Instance Storage section), [AWS re:Post: EBS volume types](https://www.repost.aws/knowledge-center/ebs-volume-type-differences), [AWS EFS storage classes](https://aws.amazon.com/efs/storage-classes/)

### Elastic Load Balancing (ELB) & Auto Scaling Groups (ASG)

| **Domain 3 · ELB & ASG** · [↑ Jump to](#jump-to) |
| --- |

A **load balancer** spreads traffic across many EC2 instances, often in several AZs. An **Auto Scaling Group** adds or removes instances as demand changes. Used together they give **high availability + elasticity**.

**Scalability vs high availability vs elasticity vs agility** (frequently confused on the exam)

| Term | Meaning | EC2 example |
| --- | --- | --- |
| **Vertical scaling** (scale **up/down**) | Make one instance bigger. Common for non-distributed systems like **databases**. Has a hardware limit. Call-centre analogy: replace a junior operator with a senior one. | t2.micro → t2.large (from t2.nano 0.5 GB RAM up to u-12tb1.metal, 12.3 TB RAM, 448 vCPUs) |
| **Horizontal scaling** (scale **out/in**) | Add more instances. Needs distributed systems; common for web apps. Analogy: hire more operators. | Auto Scaling Group + Load Balancer |
| **High availability** | Run the app in **at least 2 AZs** to **survive a data-center loss**. Usually goes with horizontal scaling. Analogy: offices in New York and San Francisco. | ASG and ELB in **multi-AZ** mode |
| **Elasticity** | Once scalable, **scale automatically** with the load: pay per use, match demand, optimise cost. | ASG |
| **Agility** | **Not about scaling (a distractor)**: new IT resources are a click away, cutting provisioning time from weeks to minutes. | — |

**What a load balancer does**

- Forwards internet traffic to multiple downstream servers (EC2 instances).
- Spreads load; exposes a **single point of access (DNS name)** for the app.
- **Handles failures**: runs regular **health checks** and stops sending traffic to unhealthy instances.
- Provides **SSL/TLS termination (HTTPS)**.
- **High availability across AZs.**

**Why Elastic Load Balancer (managed)**: AWS guarantees it works and handles upgrades, maintenance and high availability. You get fewer configuration knobs. Running your own load balancer is cheaper but much more effort.

**The 4 types of ELB**

| Type | OSI layer | Protocols | Key features | Use when |
| --- | --- | --- | --- | --- |
| **Application Load Balancer (ALB)** | **Layer 7** | HTTP, HTTPS, gRPC | **HTTP routing** (by URL path, host name, headers), redirects, **static DNS name (URL)**; targets: EC2, IPs, **Lambda**, containers | Web apps, microservices, HTTP traffic |
| **Network Load Balancer (NLB)** | **Layer 4** | TCP, UDP, TLS | **Ultra-high performance: millions of requests per second**, very low latency, **static IP via Elastic IP** | Extreme performance, TCP/UDP, gaming, need a fixed IP |
| **Gateway Load Balancer (GWLB)** | **Layer 3** | IP packets (**GENEVE** protocol) | Routes traffic through **3rd-party security virtual appliances** you run on EC2: firewalls, intrusion detection, deep packet inspection | Inspecting traffic with security appliances |
| Classic Load Balancer (CLB) | Layer 4 & 7 | TCP, HTTP, HTTPS | Old generation; **retired 2023** | Don't choose it |

Memory trick: **A**LB = **A**pplication / HTTP (L7) · **N**LB = **N**umbers: fast + TCP/UDP + static IP (L4) · **G**WLB = **G**uarding traffic with firewalls (L3).

**Auto Scaling Group (ASG)**

- **Scale out** (add instances) when load rises, **scale in** (remove instances) when it drops.
- Keeps the instance count between a **minimum** and a **maximum**; the current target is the **desired capacity**.
- **Automatically registers new instances** with the load balancer.
- **Replaces unhealthy instances** (using EC2 or ELB health checks).
- **Cost saving**: run only at the capacity you need.
- **Can span multiple AZs** for high availability.
- The ASG itself is **free**: you pay only for the EC2 instances it launches.
- Uses a **launch template** that says what to launch (AMI, instance type, security groups, user data).

**ASG scaling strategies**

| Strategy | How it works | Example |
| --- | --- | --- |
| **Manual** | You change the ASG size yourself | Set desired to 5 |
| **Dynamic: Simple / Step** | A **CloudWatch alarm** triggers a change | CPU > 70% → add 2 instances; CPU < 30% → remove 1 |
| **Dynamic: Target Tracking** | Keep a metric at a target value (easiest) | Keep average CPU around **40%** |
| **Scheduled** | Scale ahead of **known** patterns | Raise minimum capacity to 10 at 5 pm every Friday |
| **Predictive** | **Machine learning** forecasts traffic and launches instances **in advance** | Daily or weekly repeating load patterns |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Distribute HTTP/HTTPS traffic, route by URL path | **ALB** |
| Millions of requests per second, TCP/UDP, ultra-low latency, static IP | **NLB** |
| Route traffic through third-party firewalls or intrusion detection | **GWLB** |
| Automatically add/remove EC2 instances based on demand | **Auto Scaling Group** |
| Replace unhealthy instances automatically | **ASG** (with health checks) |
| Stop sending traffic to failed instances | **ELB health checks** |
| Survive the loss of a data center | **Multi-AZ** deployment (high availability) |
| Increase instance size | **Vertical** scaling (scale up) |
| Add more instances | **Horizontal** scaling (scale out) |
| Scale automatically with load, pay only for what you use | **Elasticity** |
| Resources available in minutes instead of weeks | **Agility** |
| Known traffic spike every Friday at 5 pm | **Scheduled** scaling |
| Use ML to scale before traffic arrives | **Predictive** scaling |
| Keep average CPU at 40% | **Target tracking** scaling |

**Slide recap**: High availability vs scalability (vertical/horizontal) vs elasticity vs agility · ELB distributes traffic across backend EC2 instances, can be multi-AZ, supports health checks; 4 types: Classic (old), Application (HTTP, L7), Network (TCP, L4), Gateway (L3) · ASG implements elasticity across multiple AZs, scales EC2 on demand, replaces unhealthy instances, integrates with ELB.

Sources: course slides (ELB & ASG section), [AWS Elastic Load Balancing features](https://www.amazonaws.cn/en/elasticloadbalancing/features/), [KodeKloud: scaling types in AWS Auto Scaling](https://notes.kodekloud.com/docs/AWS-Certified-SysOps-Administrator-Associate/Domain-2-Reliability-and-BCP/The-Various-Scaling-Types-in-AWS-Auto-Scaling)

### Amazon S3 (Simple Storage Service)

| **Domain 3 · S3** · [↑ Jump to](#jump-to) |
| --- |

S3 is **object storage** that scales without limit: files (**objects**) go into **buckets**. It is one of AWS's main building blocks; many websites and AWS services rely on it. Bucket names are **globally unique**, but each bucket lives in **one Region**.

**Use cases**: backup and storage, disaster recovery, archive (Nasdaq keeps 7 years of data in S3 Glacier), hybrid cloud storage, application and media hosting, **data lakes and big data analytics**, software delivery, **static websites**.

**Buckets**

- A bucket is a container ("directory") for objects.
- Name must be **globally unique across all Regions and all accounts**.
- Created **in a Region**: S3 *looks* global, but buckets are Regional.
- Naming rules: **no uppercase, no underscores**, **3–63 characters**, not an IP address, must start with a lowercase letter or number, must not start with "xn--" or end with "-s3alias".

**Objects**

- Each object has a **key** = its **full path**, e.g. s3://my-bucket/my\_folder1/another\_folder/my\_file.txt. Key = **prefix** (my\_folder1/another\_folder/) + **object name** (my\_file.txt).
- **There are no real directories**: just long keys containing slashes (the console makes them look like folders).
- **Max object size 5 TB**. Uploads over **5 GB must use multi-part upload**.
- An object also has: **metadata** (key/value pairs), **tags** (up to 10; for security or lifecycle), and a **version ID** (if versioning is on).

**S3 security**

| Type | Mechanism | Use |
| --- | --- | --- |
| User-based | **IAM policies** | Which S3 API calls an IAM user or role may make |
| Resource-based | **Bucket policies** (JSON) | Bucket-wide rules; allow **public access**, **force encryption on upload**, **cross-account access** |
| Resource-based | Object ACL / Bucket ACL | Fine-grained, older method; can be disabled |
| Encryption | Encryption keys | Protect objects at rest |

Access rule: an IAM principal can access an object if **(IAM permissions allow it OR the resource policy allows it) AND there is no explicit Deny**.

Which to use:

- **Public website visitors** → **bucket policy** allowing public reads.
- **IAM user** in your account → **IAM policy**.
- **EC2 instance** → **IAM role** (instance role).
- **User in another AWS account** → **bucket policy** allowing cross-account access.

**Block Public Access**: settings that prevent company data leaks. Leave them **on** if the bucket should never be public. Can be set at **account level**. (Since April 2023 they are on by default for new buckets.)

**Bucket policy structure**: Resources (buckets and objects), Effect (Allow/Deny), Actions (API calls), Principal (who it applies to). Same JSON style as IAM policies.

**Static website hosting**

- S3 can host **static websites** (HTML, CSS, JS, images; no server-side code).
- URL: http://**bucket-name**.s3-website-**region**.amazonaws.com (or s3-website.region, depending on Region).
- **403 Forbidden** error → the bucket policy doesn't allow **public reads**.

**Versioning**

- Enabled at the **bucket level**. Overwriting the same key creates a new version (1, 2, 3...).
- Best practice: protects against **accidental deletes** (restore an old version) and allows **easy rollback**.
- Files uploaded before versioning was enabled have version **"null"**.
- **Suspending versioning does not delete** previous versions.

**Replication (CRR and SRR)**

- **Versioning must be enabled** on both source and destination buckets.
- **Cross-Region Replication (CRR)**: for compliance, lower-latency access, replication across accounts.
- **Same-Region Replication (SRR)**: for log aggregation, live replication between production and test accounts.
- Buckets can be in **different AWS accounts**; copying is **asynchronous**; S3 needs the right **IAM permissions**.

**Durability vs availability**

- **Durability = 99.999999999% (11 nines)** for **all storage classes**: store 10 million objects and expect to lose one every 10,000 years on average.
- **Availability** varies by class: S3 Standard is **99.99%** (about 53 minutes unavailable per year).

**Storage classes** (move between them manually or with **S3 Lifecycle rules**)

| Class | Availability | AZs | Min. storage | Retrieval | Use case |
| --- | --- | --- | --- | --- | --- |
| **S3 Standard** | 99.99% | ≥ 3 | None | Instant, no fee | Frequently accessed data: big data analytics, mobile and gaming apps, content distribution. Survives 2 concurrent facility failures. |
| **S3 Intelligent-Tiering** | 99.9% | ≥ 3 | None | Instant, **no retrieval fee** | Unknown or changing access patterns; small monthly monitoring fee |
| **S3 Standard-IA** | 99.9% | ≥ 3 | 30 days | Instant, per-GB fee | Infrequently accessed but needed fast: **disaster recovery, backups** |
| **S3 One Zone-IA** | 99.5% | **1** | 30 days | Instant, per-GB fee | **Secondary backup copies** or data you can recreate; **lost if the AZ is destroyed** |
| **S3 Glacier Instant Retrieval** | 99.9% | ≥ 3 | 90 days | **Milliseconds** | Archive accessed about **once a quarter** |
| **S3 Glacier Flexible Retrieval** | 99.99% | ≥ 3 | 90 days | Expedited **1–5 min**, Standard **3–5 hrs**, Bulk **5–12 hrs** (free) | Archives you can wait minutes to hours for |
| **S3 Glacier Deep Archive** | 99.99% | ≥ 3 | **180 days** | Standard **12 hrs**, Bulk **48 hrs** | Long-term archive, **cheapest** (e.g. 7–10 year compliance records) |
| S3 Express One Zone | 99.95% | 1 | None | Single-digit ms | Very high performance (see below) |

Storage price example (us-east-1, per GB per month): Standard $0.023 → Standard-IA $0.0125 → One Zone-IA $0.01 → Glacier Instant $0.004 → Glacier Flexible $0.0036 → **Deep Archive $0.00099**. The colder the class, the cheaper to store but the more it costs and the longer it takes to retrieve.

**Intelligent-Tiering access tiers**: Frequent Access (default) → Infrequent Access (no access for **30 days**) → Archive Instant Access (**90 days**) → optional Archive Access (90 to 700+ days) → optional Deep Archive Access (180 to 700+ days). All moves are automatic.

**S3 Express One Zone**: high-performance storage in a single AZ using a **directory bucket**. Handles hundreds of thousands of requests per second at **single-digit millisecond latency**, **up to 10x faster than S3 Standard** with 50% lower request costs. Durability 11 nines, availability 99.95%. Put compute in the same AZ for the lowest latency. Use cases: AI/ML training, financial modelling, media processing, HPC; integrates with SageMaker, Athena, EMR, Glue.

**Encryption**

- **Server-side encryption (default)**: S3 encrypts the file after receiving it. Since **January 2023 all new objects are encrypted automatically** with **SSE-S3** (S3-managed keys, AES-256) at no cost.
- Other server-side options: **SSE-KMS** (keys in AWS KMS: more control, key usage logged in CloudTrail), DSSE-KMS (two layers), **SSE-C** (you supply the keys).
- **Client-side encryption**: you encrypt the file **before** uploading it.
- **In transit**: use HTTPS (TLS).

**IAM Access Analyzer for S3**: checks that only the intended people can access your buckets, flagging **public buckets** or buckets **shared with other accounts**. Evaluates bucket policies, ACLs and access point policies.

**Other S3 features to recognise** (beyond the slides)

| Feature | What it does |
| --- | --- |
| **S3 Lifecycle rules** | Automatically move objects to cheaper classes or delete them after X days |
| **S3 Object Lock** / **Glacier Vault Lock** | **WORM** (write once, read many): objects can't be deleted or changed for a set period. Compliance. |
| **S3 Transfer Acceleration** | Faster long-distance uploads through CloudFront edge locations |
| **Pre-signed URL** | Temporary link that grants access to a private object |
| **S3 Event Notifications** | Trigger Lambda, SQS or SNS when objects are uploaded or deleted |
| **Requester Pays** | The person downloading pays the transfer cost, not the bucket owner |

**Shared responsibility for S3**

| AWS | You |
| --- | --- |
| Infrastructure: global security, durability, availability, surviving loss of two facilities | S3 Versioning |
| Configuration and vulnerability analysis | Bucket policies |
| Compliance validation | Replication setup |
|  | Logging and monitoring |
|  | Choosing storage classes |
|  | Encryption at rest and in transit |

**AWS Snowball (offline data transfer and edge computing)**

- Secure, portable devices to **migrate data into and out of AWS** (up to **petabytes**) and to **process data at the edge**.
- **Rule of thumb: if a network transfer would take more than a week, use Snowball.** Example: 100 TB takes 124 days at 100 Mbps.
- Network problems Snowball solves: limited connectivity or bandwidth, high network cost, shared bandwidth, unstable connections.
- Flow: AWS ships the device → you load the data → ship it back → AWS imports it into S3.

| Device | vCPUs | Memory | Storage |
| --- | --- | --- | --- |
| Snowball Edge **Storage Optimized** | 104 | 416 GB | 210 TB |
| Snowball Edge **Compute Optimized** | 104 | 416 GB | 28 TB |

- **Edge computing**: process data where it is created with little or no internet (a truck, a ship, a mine). Snowball Edge can run **EC2 instances or Lambda functions**. Uses: preprocessing data, machine learning, transcoding media.
- Pricing: pay for device use and data transfer **out** of AWS; **data transfer into S3 is free**. On-Demand includes a one-time job fee with **10 days** (80 TB) or **15 days** (210 TB) of use, and **shipping days don't count**. **Committed Upfront** (monthly, 1 or 3 years) for edge computing gives up to **62% off**.
- Update (web): **since November 7, 2025, Snowball Edge is only available to existing customers**. Snowcone was discontinued in November 2024. AWS now recommends **AWS DataSync** for most migrations, **AWS Data Transfer Terminal** for physical transfers and **AWS Outposts** for edge computing. The exam may still ask about Snowball.

**Hybrid cloud and AWS Storage Gateway**

- AWS supports **hybrid cloud**: part of your infrastructure on-premises, part in the cloud. Reasons: long migrations, security or compliance requirements, IT strategy.
- S3 is proprietary storage (unlike EFS/NFS), so on-premises servers can't use it directly. The answer is **AWS Storage Gateway**.
- **Storage Gateway = a bridge between on-premises data and cloud storage** (S3, EBS, Glacier). Use cases: **disaster recovery, backup and restore, tiered storage**.
- Types: **File Gateway, Volume Gateway, Tape Gateway** (you don't need the details for the exam).

**Cloud-native storage types**

| Block | File | Object |
| --- | --- | --- |
| Amazon EBS, EC2 Instance Store | Amazon EFS (and FSx) | Amazon S3, Glacier |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Object storage, unlimited, static files | **S3** |
| Host a static website cheaply | **S3 static website hosting** |
| 403 error on an S3 website | Bucket policy doesn't allow public reads |
| Make a bucket public / allow another account / force encryption | **Bucket policy** |
| Prevent accidental public buckets | **Block Public Access** |
| Recover deleted or overwritten files | **Versioning** |
| Copy data to a bucket in another Region | **Cross-Region Replication** (needs versioning) |
| Frequently accessed data | **S3 Standard** |
| Unknown or changing access patterns | **S3 Intelligent-Tiering** |
| Backups / DR, accessed rarely but needed instantly | **S3 Standard-IA** |
| Re-creatable data, cheapest IA, one AZ is fine | **S3 One Zone-IA** |
| Archive accessed quarterly, needs milliseconds | **Glacier Instant Retrieval** |
| Archive, retrieval in minutes to hours | **Glacier Flexible Retrieval** |
| Cheapest long-term archive, 12–48 hour retrieval | **Glacier Deep Archive** |
| Automatically move objects to cheaper storage over time | **S3 Lifecycle rules** |
| Files can't be deleted or changed for compliance | **S3 Object Lock** (WORM) |
| Durability of S3 | **11 nines**, same for every class |
| Petabytes of data, slow network, offline transfer | **Snowball** |
| Compute at a remote site with no internet | **Snowball Edge** (edge computing) |
| On-premises servers using S3 storage | **Storage Gateway** |
| Find buckets shared publicly or with other accounts | **IAM Access Analyzer for S3** |

**Slide recap**: Buckets vs objects (globally unique name, tied to a Region) · Security: IAM policy, bucket policy (public access), encryption · Static websites · Versioning prevents accidental deletes · Replication: same-Region or cross-Region, needs versioning · Storage classes: Standard, IA, One Zone-IA, Intelligent-Tiering, Glacier (Instant, Flexible, Deep Archive) · Snowball: import data to S3 on a physical device, edge computing · Storage Gateway: hybrid, extends on-premises storage to S3.

Sources: course slides (Amazon S3 section), [AWS S3 server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html), [AWS S3 storage classes](https://aws.amazon.com/s3/storage-classes/), [AWS Storage Blog: Snow device updates](https://aws.amazon.com/blogs/storage/aws-snow-device-updates)

### Databases & Analytics

| **Domain 3 · Databases & Analytics** · [↑ Jump to](#jump-to) |
| --- |

AWS has a **purpose-built database for each data shape**: relational (RDS, Aurora), key-value (DynamoDB), in-memory (ElastiCache), document (DocumentDB), graph (Neptune), time series (Timestream) and data warehouse (Redshift). It also offers analytics tools around them (Athena, EMR, QuickSight, Glue). Exam questions are mostly "match the use case to the service".

**Why use a database instead of disk storage**: structure the data, build **indexes** to query and search it efficiently, and define **relationships** between datasets.

**Relational vs NoSQL**

|  | Relational (SQL) | NoSQL (non-relational) |
| --- | --- | --- |
| Shape | Tables like linked Excel sheets | Purpose-built models: key-value, document, graph, in-memory, search |
| Query | **SQL** language | Model-specific APIs |
| Schema | Fixed | **Flexible**; e.g. **JSON**, nested data, fields change over time |
| Scaling | Mostly vertical (+ read replicas) | **Scale out** with distributed clusters |
| AWS examples | RDS, Aurora, Redshift | DynamoDB, DocumentDB, Neptune, ElastiCache |

**Managed databases and shared responsibility**: AWS managed databases give you quick provisioning, high availability, vertical and horizontal scaling, **automated backup and restore**, upgrades, **OS patching by AWS**, monitoring and alerting. You *can* run any database on EC2 yourself, but then **you** handle resilience, backups, patching, high availability, fault tolerance and scaling.

**Amazon RDS (Relational Database Service)**

- Managed relational databases using **SQL**. Engines: **PostgreSQL, MySQL, MariaDB, Oracle, Microsoft SQL Server, IBM Db2, Aurora**.
- Advantages over running the database on EC2: automated provisioning and **OS patching**; **continuous backups** with **Point-in-Time Restore**; monitoring dashboards; **read replicas**; **Multi-AZ** for disaster recovery; maintenance windows for upgrades; vertical and horizontal scaling; storage backed by EBS.
- **But you can't SSH into RDS instances.**
- Typical architecture: users → ELB → EC2 (in an ASG) → RDS.

**RDS deployment options** (exam favourite)

| Option | Purpose | Key facts |
| --- | --- | --- |
| **Read Replicas** | **Scale reads** (performance) | Up to **15** replicas; data is **written only to the main DB**; apps read from replicas |
| **Multi-AZ** | **High availability / failover** | Standby in **another AZ**; automatic failover if the AZ or main DB fails; the standby is **not used for reads** (passive); only **1 failover AZ** |
| **Multi-Region** (cross-Region read replicas) | **Disaster recovery** across Regions + **local read performance** for global users | Writes still go to the main Region; **replication costs** apply |

Memory trick: Read Replica = **R**ead **R**eplica for **R**eads (performance). Multi-AZ = **A**vailability.

**Amazon Aurora**

- **AWS proprietary** (not open source) relational database, compatible with **MySQL and PostgreSQL**.
- "Cloud optimized": **5x faster than MySQL on RDS**, **3x faster than PostgreSQL on RDS**.
- Storage **grows automatically in 10 GB increments up to 256 TB**.
- Costs about **20% more than RDS** but is more efficient.
- **Aurora Serverless**: database starts and **auto-scales with actual usage**; no capacity planning; **least management overhead**; **pay per second**. Good for **infrequent, intermittent or unpredictable** workloads.

**Amazon ElastiCache**

- **Managed Redis or Memcached** (ElastiCache is to caches what RDS is to relational databases). Valkey is now also supported.
- **In-memory** database: **very high performance, low latency**.
- **Reduces load on databases** for **read-intensive** workloads: the app reads from the fast cache first and falls back to the slower database.
- AWS handles OS maintenance and patching, setup, monitoring, failure recovery and backups.

**Amazon DynamoDB**

- **Fully managed, serverless NoSQL key-value** database (not relational); replicated across **3 AZs**.
- Scales to massive workloads: **millions of requests per second**, trillions of rows, hundreds of TB.
- **Single-digit millisecond latency**, consistent performance.
- Integrated with **IAM**; low cost with auto scaling; **Standard and Infrequent Access (IA) table classes**.
- **DAX (DynamoDB Accelerator)**: fully managed **in-memory cache only for DynamoDB**; **10x faster**, from milliseconds to **microseconds**. At CCP level: **DAX = cache for DynamoDB only; ElastiCache = cache for other databases**.
- **Global Tables**: low latency in **multiple Regions** with **active-active replication** (read and write in any Region, two-way replication).

**Amazon Redshift (data warehouse)**

- Based on PostgreSQL but used for **OLAP** (online analytical processing: **analytics and data warehousing**), **not OLTP** (transactions).
- Load data in batches (e.g. hourly, not every second); scales to **petabytes**; claims **10x better performance** than other warehouses.
- **Columnar storage** (instead of rows) and **massively parallel query execution (MPP)**; highly available.
- **SQL interface**; integrates with BI tools like **QuickSight** and Tableau; pay as you go for provisioned instances.
- **Redshift Serverless**: provisions and scales capacity automatically, pay only for use. Use cases: reporting, dashboards, real-time analytics.

**Analytics and other database services**

| Service | What it is | Key facts / use cases |
| --- | --- | --- |
| **Amazon EMR** (Elastic MapReduce) | Managed **Hadoop clusters** for big data | Clusters of hundreds of EC2 instances; also Spark, HBase, Presto, Flink; auto scaling, works with **Spot**. Data processing, ML, web indexing, big data. |
| **Amazon Athena** | **Serverless SQL queries directly on S3** | CSV, JSON, ORC, Avro, Parquet (built on Presto). **$5 per TB scanned**; compressed or columnar data costs less. BI, reporting, querying VPC Flow Logs, ELB logs, CloudTrail. |
| **Amazon QuickSight** | Serverless, ML-powered **BI dashboards** | Interactive dashboards and visualizations; per-session pricing; works with RDS, Aurora, Athena, Redshift, S3 |
| **Amazon DocumentDB** | **"Aurora for MongoDB"** (NoSQL **JSON document** database) | Fully managed, replicated across 3 AZs; storage grows in 10 GB increments; millions of requests per second |
| **Amazon Neptune** | Managed **graph database** | Highly connected data: **social networks**, **knowledge graphs** (Wikipedia), **fraud detection**, **recommendation engines**. 3 AZs, up to 15 read replicas, billions of relations, millisecond queries. |
| **Amazon Timestream** | Serverless **time series database** | Trillions of events per day; 1000x faster and 1/10th the cost of relational databases for time series; built-in time series analytics. IoT and metrics data. |
| **Amazon Managed Blockchain** | Join public blockchain networks or create **private** ones | Multiple parties transact **without a trusted central authority**; supports **Hyperledger Fabric and Ethereum** |
| **AWS Glue** | Serverless **ETL** (extract, transform, load) | Prepares and transforms data for analytics (e.g. S3/RDS → Redshift). **Glue Data Catalog** = catalog of datasets used by Athena, Redshift, EMR. |
| **AWS DMS** (Database Migration Service) | **Migrate databases to AWS** | Resilient, self-healing; **source stays available during migration**. **Homogeneous** (Oracle → Oracle) and **heterogeneous** (SQL Server → Aurora) migrations. |

Other database services you may see as answer options (beyond the slides): **Amazon Keyspaces** (managed Apache **Cassandra**), **Amazon MemoryDB** (durable Redis-compatible in-memory database), **Amazon OpenSearch Service** (search and log analytics).

Service status updates (web): **Timestream for LiveAnalytics stopped accepting new customers on June 20, 2025**; AWS recommends **Timestream for InfluxDB** instead. **Amazon QLDB** (ledger database, in older exam material) reached end of support in **July 2025**. For the exam, still know what each service is for.

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Managed relational database, SQL, OLTP | **RDS** (or **Aurora**) |
| MySQL/PostgreSQL compatible, highest performance, cloud-native | **Aurora** |
| Relational DB that scales automatically with unpredictable usage | **Aurora Serverless** |
| Improve **read** performance of RDS | **Read Replicas** |
| **High availability** / automatic failover for RDS | **Multi-AZ** |
| Disaster recovery for RDS across Regions | **Multi-Region read replicas** |
| Need OS-level access to the database server | Run the database on **EC2** (RDS doesn't allow SSH) |
| In-memory cache to reduce database load | **ElastiCache** (Redis/Memcached) |
| Serverless NoSQL key-value, single-digit ms latency | **DynamoDB** |
| Microsecond latency cache for DynamoDB | **DAX** |
| DynamoDB read/write in multiple Regions | **DynamoDB Global Tables** |
| Data warehouse, OLAP, analytics on petabytes, columnar | **Redshift** |
| Hadoop / Spark big data clusters | **EMR** |
| Serverless SQL queries on files in S3 | **Athena** |
| BI dashboards and visualizations | **QuickSight** |
| MongoDB-compatible, JSON documents | **DocumentDB** |
| Social network, relationships, fraud detection, graph | **Neptune** |
| IoT sensor or time series data | **Timestream** |
| Blockchain, no central authority, Hyperledger/Ethereum | **Managed Blockchain** |
| ETL, prepare data for analytics, data catalog | **Glue** |
| Migrate a database to AWS with minimal downtime | **DMS** |
| Managed Cassandra | **Keyspaces** |
| Who patches the OS of an RDS database? | **AWS** |
| Who patches the OS of a database installed on EC2? | **Customer** |

**Slide recap**: Relational / OLTP = RDS and Aurora (SQL) · Know Multi-AZ vs Read Replicas vs Multi-Region · In-memory = ElastiCache · Key/value = DynamoDB (serverless) + DAX (cache for DynamoDB) · Warehouse / OLAP = Redshift (SQL) · Hadoop cluster = EMR · Athena = query S3 (serverless SQL) · QuickSight = dashboards (serverless) · DocumentDB = "Aurora for MongoDB" (JSON, NoSQL) · Managed Blockchain = Hyperledger Fabric and Ethereum · Glue = managed ETL + Data Catalog · DMS = database migration · Neptune = graph database · Timestream = time series database.

Sources: course slides (Databases & Analytics section), [AWS Timestream for LiveAnalytics availability change](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html), [Notion: RDS Read Replicas vs Multi-AZ](https://cobalt-samba-401.notion.site/90-RDS-Read-Replicas-vs-Multi-AZ-b07e70cf2a8e827b979881753308d6b3)

### Other Compute (containers, serverless, Batch, Lightsail)

| **Domain 3 · Other Compute** · [↑ Jump to](#jump-to) |
| --- |

Besides EC2, AWS runs your code as **containers** (ECS, Fargate, EKS, with images stored in ECR), as **serverless functions** (Lambda, usually exposed through API Gateway), as **batch jobs** (AWS Batch), or on **simple fixed-price servers** (Lightsail).

**Docker and containers**

- Docker packages an app and everything it needs into a **container** that runs the same way on **any machine or OS**: no compatibility issues, predictable behaviour, easier to deploy and maintain.
- Works with any language, OS or technology. Containers **scale up and down in seconds**.
- Images are stored in **repositories**: public = **Docker Hub**; private on AWS = **Amazon ECR**.
- **Containers vs virtual machines**: each VM runs its own guest OS on a hypervisor. Containers share the host OS through the Docker daemon, so they are lighter and **many containers fit on one server**.

**Container services**

| Service | What it is | Who manages the servers |
| --- | --- | --- |
| **Amazon ECS** (Elastic Container Service) | Runs Docker containers on AWS; AWS starts and stops containers; integrates with ALB | **You** provision and maintain the EC2 instances |
| **AWS Fargate** | **Serverless** containers: you specify CPU and RAM and AWS runs them | **AWS** (no EC2 to manage); simpler |
| **Amazon ECR** (Elastic Container Registry) | **Private Docker image registry** on AWS; images used by ECS and Fargate | Fully managed |
| **Amazon EKS** (Elastic Kubernetes Service) | Managed **Kubernetes** clusters: the open-source system for deploying, managing and scaling containers | Nodes on EC2 (you) or **Fargate** (serverless) |

Why EKS: Kubernetes is **cloud-agnostic** (works on Azure, GCP and others), so it suits companies already using Kubernetes or wanting portability.

**Serverless**

- Developers **don't manage servers**: they just deploy code or functions. Originally serverless meant **FaaS (Function as a Service)**, pioneered by **AWS Lambda**.
- Now includes any fully managed service: **S3, DynamoDB, Fargate, Lambda**, Aurora Serverless, Athena and others.
- **Serverless doesn't mean no servers**: you just don't manage, provision or see them.

**AWS Lambda**

| EC2 | Lambda |
| --- | --- |
| Virtual servers | Virtual **functions**; no servers to manage |
| Limited by RAM and CPU | Limited by **time**: short executions, **up to 15 minutes** |
| Runs continuously | Runs **on demand** |
| Scaling needs you to add or remove servers | **Scaling is automatic** |

- **Event-driven**: AWS invokes the function when something happens (a file upload, a schedule, an API call).
- **Pricing**: pay **per request** and **per compute time** (duration x memory). Free tier: **1,000,000 requests** and **400,000 GB-seconds** per month. After that: **$0.20 per 1 million requests**, about **$1 per 600,000 GB-seconds**, billed in **1 ms** increments. Usually very cheap.
- Memory **128 MB to 10 GB**; **more RAM also gives more CPU and network**.
- Languages: **Node.js, Python, Java, C# (.NET) / PowerShell, Ruby**, plus a **Custom Runtime API** (e.g. Rust, Go).
- **Lambda container images** must implement the Lambda Runtime API. For **arbitrary Docker images, use ECS or Fargate**.
- Integrated with the whole AWS suite; monitored with **CloudWatch**.
- Example 1, **serverless thumbnail creation**: image uploaded to S3 → triggers Lambda → Lambda saves a thumbnail to S3 and metadata to DynamoDB.
- Example 2, **serverless CRON job**: **EventBridge** (CloudWatch Events) rule fires every hour → Lambda runs a task.

**Amazon API Gateway**

- Fully managed service to **create, publish, maintain, monitor and secure APIs**. Serverless and scalable.
- Supports **RESTful** and **WebSocket** APIs; security, user authentication, **API throttling**, API keys, monitoring.
- Classic serverless API: **Client → API Gateway → Lambda → DynamoDB**.

**AWS Batch**

- Fully managed **batch processing at any scale**: hundreds of thousands of batch jobs.
- A **batch job** has a **start and an end** (as opposed to running continuously).
- Batch **dynamically launches EC2 or Spot instances** with the right amount of compute and memory. You submit or schedule jobs; Batch does the rest.
- Jobs are defined as **Docker images** and run on **ECS**. Helps optimise cost.

**Batch vs Lambda**

| Lambda | Batch |
| --- | --- |
| **Time limit (15 min)** | **No time limit** |
| Limited runtimes | **Any runtime** packaged as a Docker image |
| Limited temporary disk space | Uses EBS or instance store for disk |
| Serverless | Runs on EC2 (can be managed by AWS) |

**Amazon Lightsail**

- Virtual servers, storage, databases and networking with **low, predictable monthly pricing**.
- **Simpler alternative** to EC2, RDS, ELB, EBS and Route 53; great for people with **little cloud experience**.
- Use cases: **simple web apps** (LAMP, Nginx, MEAN, Node.js templates), **websites** (WordPress, Magento, Plesk, Joomla), **dev/test environments**.
- Has monitoring and notifications and high availability, but **no auto scaling** and **limited AWS integrations**.

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Run Docker containers on EC2 instances you manage | **ECS** |
| Run containers **without managing servers** | **Fargate** |
| Store private Docker images | **ECR** |
| Managed Kubernetes / cloud-agnostic containers | **EKS** |
| Run code without servers, event-driven, pay per request | **Lambda** |
| Function needs to run longer than 15 minutes | **Not Lambda**: use Batch, ECS/Fargate or EC2 |
| Run code every hour without a server (cron) | **EventBridge + Lambda** |
| Process images when uploaded to S3 | **S3 event → Lambda** |
| Expose Lambda as a REST/HTTP API | **API Gateway** |
| Thousands of batch jobs with a start and end, using Spot | **AWS Batch** |
| Simple website or WordPress, fixed low price, beginner | **Lightsail** |
| Who manages servers for Lambda and Fargate? | **AWS** |

**Slide recap**: Docker = container technology · ECS = Docker containers on EC2 · Fargate = containers without provisioning infrastructure (serverless) · ECR = private Docker image repository · Batch = batch jobs across managed EC2 · Lightsail = predictable, low pricing for simple app and database stacks · Lambda = serverless FaaS, seamless scaling, reactive; billed by run time x RAM and by invocations; many languages except arbitrary Docker; up to 15 minutes; use cases: S3 thumbnails, serverless cron · API Gateway = expose Lambda functions as an HTTP API.

Sources: course slides (Other Compute section), [AWS Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)

### Deploying & Managing Infrastructure at Scale

| **Domain 3 · Deploying & Managing** · [↑ Jump to](#jump-to) |
| --- |

Three families. **Infrastructure as code** builds resources from templates or code (CloudFormation, CDK). **Elastic Beanstalk** deploys apps as a managed platform. The **developer tools** (CodeCommit → CodeBuild → CodeDeploy, orchestrated by CodePipeline) automate code delivery. **Systems Manager** patches and runs commands across fleets of servers.

**AWS CloudFormation (Infrastructure as Code)**

- A **declarative** way to describe your AWS infrastructure in a **template** (JSON or YAML). Example: "I want a security group, two EC2 instances using it, an S3 bucket and an ELB in front." CloudFormation creates them **in the right order with the exact configuration**.
- The resources a template creates form a **stack**.
- Benefits:
  - **Infrastructure as code**: nothing created by hand, so better control; changes are reviewed as code.
  - **Cost**: every resource in a stack is tagged, so you can see what a stack costs; estimate costs from the template. Savings trick: delete dev stacks at 5 pm and recreate them at 8 am.
  - **Productivity**: destroy and re-create infrastructure on the fly; automatic diagrams of templates; no need to work out ordering yourself.
  - **Don't reinvent the wheel**: reuse templates from the web.
  - Supports **almost all AWS resources**; "custom resources" cover the rest.
- **Repeat the same infrastructure across Regions and accounts.**
- **AWS Infrastructure Composer** (formerly Application Composer): a visual view of a stack's resources and how they connect.

**AWS CDK (Cloud Development Kit)**

- Define infrastructure in a **familiar programming language**: JavaScript/TypeScript, Python, Java, .NET (also Go).
- The code is **"compiled" (synthesized) into a CloudFormation template** (JSON/YAML), then deployed by CloudFormation.
- Lets you deploy **infrastructure and application code together**; great for Lambda functions and ECS/EKS containers.

**Typical 3-tier web app**: ELB → EC2 in an Auto Scaling group across 3 AZs → RDS (Multi-AZ) for data + ElastiCache for session and cached data. Developers don't want to manage this every time, which is why Beanstalk exists.

**AWS Elastic Beanstalk**

- A **developer-centric** way to deploy an app: it uses EC2, ASG, ELB, RDS and others behind **one easy view**, while you keep full control of the configuration.
- **Platform as a Service (PaaS)**. **Beanstalk itself is free**; you pay for the underlying resources.
- Beanstalk handles: instance and **OS configuration**, the deployment strategy, **capacity provisioning**, **load balancing and auto scaling**, and **health monitoring**. **Only the application code is the developer's responsibility.**
- Three architecture models: **single instance** (good for dev), **LB + ASG** (production or pre-production web apps), **ASG only** (non-web apps in production, e.g. workers).
- Platforms: Go, Java SE, Java with Tomcat, .NET on Windows Server with IIS, Node.js, PHP, Python, Ruby, Packer Builder, and single-container, multi-container or preconfigured **Docker**.
- **Health monitoring**: a health agent pushes metrics to **CloudWatch** and publishes health events.

**Developer tools (CI/CD)**

| Service | What it does | Key facts |
| --- | --- | --- |
| **CodeCommit** | Stores code in **private Git repositories** (AWS's alternative to GitHub) | Fully managed, scalable, highly available, private and secure; changes versioned automatically |
| **CodeBuild** | **Builds and tests code** in the cloud: compiles source, runs tests, produces ready-to-deploy packages | Fully managed, **serverless**; **pay only for build time** |
| **CodeDeploy** | **Deploys and upgrades applications** onto servers automatically (v1 → v2) | **Hybrid**: works with **EC2 and on-premises servers**; servers must be set up beforehand with the **CodeDeploy agent** |
| **CodePipeline** | **Orchestrates** the steps that take code automatically to production: code → build → test → provision → deploy | Basis of **CI/CD** (continuous integration and delivery); works with CodeCommit, CodeBuild, CodeDeploy, Beanstalk, CloudFormation, GitHub and third-party tools |
| **CodeArtifact** | Stores and retrieves **software packages and dependencies** (artifact management) | Works with Maven, Gradle, npm, yarn, twine, pip, NuGet; developers and CodeBuild pull dependencies from it |

Pipeline order to remember: **CodeCommit (store) → CodeBuild (build/test) → CodeDeploy (deploy)**, all orchestrated by **CodePipeline**.

Update (web): CodeCommit was closed to new customers after July 2024 but **returned to general availability on 24 November 2025**.

**AWS Systems Manager (SSM)**

- Manages **EC2 and on-premises systems at scale**: a **hybrid** service. Gives operational insight into your infrastructure; a suite of 10+ tools.
- Most important features: **patching automation** (for compliance), **run commands across a whole fleet**, store configuration in **Parameter Store**.
- Works on Linux, Windows, macOS and Raspberry Pi OS.
- **How it works**: install the **SSM agent** on each server (pre-installed on Amazon Linux and some Ubuntu AMIs). **If an instance can't be controlled by SSM, it's probably an SSM agent problem** (or a missing IAM role).
- **Session Manager**: a secure shell on EC2 and on-premises servers **with no SSH, no bastion hosts, no SSH keys and no port 22**. Supports Linux, macOS, Windows. Session logs can go to **S3 or CloudWatch Logs**. Access controlled by **IAM**.
- **Parameter Store**: secure storage for **configuration and secrets** (API keys, passwords). Serverless, scalable, durable. Access via **IAM**, **version tracking**, optional **encryption with KMS**.

**Hybrid vs AWS-only**

| AWS only | Hybrid (AWS + on-premises) |
| --- | --- |
| CloudFormation, Elastic Beanstalk | **CodeDeploy**, **Systems Manager** |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Infrastructure as code, templates, repeat across Regions/accounts | **CloudFormation** |
| Define infrastructure in Python/TypeScript/Java | **AWS CDK** |
| Developer just uploads code; AWS handles capacity, load balancing, scaling, health | **Elastic Beanstalk** (PaaS) |
| Private Git repository on AWS | **CodeCommit** |
| Compile code and run tests | **CodeBuild** |
| Deploy app updates to EC2 **and on-premises** servers | **CodeDeploy** |
| Automate the whole release from code to production (CI/CD) | **CodePipeline** |
| Store software packages / dependencies (npm, pip, Maven) | **CodeArtifact** |
| Patch or run commands on many EC2 and on-premises servers | **Systems Manager** |
| Shell into instances without SSH or port 22 | **SSM Session Manager** |
| Store configuration and secrets, with versions | **SSM Parameter Store** |
| Beanstalk: what is the developer responsible for? | **Application code only** |

**Slide recap**: CloudFormation (AWS only) = infrastructure as code for almost all resources, repeatable across Regions and accounts · Beanstalk (AWS only) = PaaS, limited to certain languages or Docker; deploys code consistently on a known architecture (ALB + EC2 + RDS) · CodeDeploy (hybrid) = deploy and upgrade apps on servers · Systems Manager (hybrid) = patch, configure and run commands at scale · CodeCommit = private Git · CodeBuild = build and test · CodePipeline = orchestrate code → build → deploy · CodeArtifact = packages and dependencies · CDK = infrastructure in a programming language.

Sources: course slides (Deploying & Managing Infrastructure at Scale section), [AWS DevOps Blog: CodeCommit returns to general availability](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability), [AWS: Application Composer is now Infrastructure Composer](https://aws.amazon.com/about-aws/whats-new/2024/10/aws-application-composer-infrastructure-composer)

### Global Infrastructure & Global Applications

| **Domain 3 · Global Infrastructure** · [↑ Jump to](#jump-to) |
| --- |

AWS makes apps fast and resilient worldwide by routing users with **Route 53**, caching content at the edge with **CloudFront**, speeding up traffic over the AWS network with **Global Accelerator** and **S3 Transfer Acceleration**, and bringing AWS closer to users with **Outposts** (your data center), **Wavelength** (5G networks) and **Local Zones** (big cities).

**Why build a global application** (deployed in multiple Regions and/or edge locations)

- **Lower latency**: latency is the time a network packet takes to reach a server. Deploy closer to users for a better experience.
- **Disaster recovery (DR)**: if a Region goes down (earthquake, storm, power cut, politics), **fail over to another Region**.
- **Attack protection**: distributed global infrastructure is harder to attack.

Recap of the building blocks: **Regions** (where you deploy apps), **Availability Zones** (one or more data centers each), **Edge Locations / Points of Presence** (deliver content as close to users as possible). See infrastructure.aws.

**Amazon Route 53 (managed DNS)**

- **DNS** = rules and records that tell clients how to reach a server from a URL. Route 53 is **global**.
- Common record types:

| Record | Maps | Example |
| --- | --- | --- |
| **A** | Hostname → **IPv4** | www.google.com → 12.34.56.78 |
| **AAAA** | Hostname → **IPv6** | www.google.com → 2001:db8::7334 |
| **CNAME** | Hostname → another **hostname** | search.google.com → www.google.com |
| **Alias** | Hostname → an **AWS resource** | example.com → ELB, CloudFront, S3, RDS... |

- How it works: browser asks Route 53 for myapp.mydomain.com → Route 53 returns the IP (A record) → browser sends the HTTP request to that IP.
- Uses: route users to the **closest deployment with lowest latency**; **disaster recovery** strategies. Also registers domain names and runs **health checks**.

**Route 53 routing policies** (know at a high level)

| Policy | What it does | Use |
| --- | --- | --- |
| **Simple** | Returns one record; **no health checks** | A single resource |
| **Weighted** | Splits traffic by percentage (e.g. 70 / 20 / 10) | Testing new versions, gradual rollouts |
| **Latency** | Sends users to the Region with **lowest latency** for them | Global apps, best performance |
| **Failover** | Health check on the **primary**; switches to the **secondary** if it fails | **Disaster recovery** (active-passive) |
| Geolocation | Routes by the user's **location** (country/continent) | Localised content, legal restrictions |
| Geoproximity | Routes by distance, with an adjustable bias | Shift traffic between Regions |
| Multivalue answer | Returns several healthy records | Simple client-side load balancing |
| IP-based | Routes by the user's IP range | Known networks or ISPs |

The slides cover the first four; the other four are in the AWS docs and less likely on CCP.

**Amazon CloudFront (CDN)**

- **Content Delivery Network**: **caches content at edge locations** (hundreds of PoPs worldwide), improving read performance and user experience.
- **DDoS protection** (because it's spread worldwide); integrates with **AWS Shield** and **AWS WAF**.
- **Origins** (where CloudFront fetches content from):
  - **S3 bucket**: distribute and cache files at the edge, or upload through CloudFront. Secured with **Origin Access Control (OAC)** + bucket policy, so the bucket stays private.
  - **VPC origin**: apps in private subnets (private ALB, NLB or EC2).
  - **Custom origin (HTTP)**: an S3 static website, or any public HTTP backend (e.g. a public ALB).
- Flow: the user requests a file → the edge location serves it from the **local cache**, or fetches it from the origin and caches it.

**CloudFront vs S3 Cross-Region Replication**

| CloudFront | S3 CRR |
| --- | --- |
| Global edge network | Set up per Region you want |
| Files **cached for a TTL** (e.g. a day) | Files updated in **near real time** |
| Best for **static content** needed **everywhere** | Read-only; best for **dynamic content** needed at low latency in **a few Regions** |

**S3 Transfer Acceleration**: speeds up **uploads and downloads to S3 across long distances**. The file goes over the public internet to the nearest **edge location**, then over the fast private AWS network to the bucket's Region (e.g. a file in the USA to a bucket in Australia).

**AWS Global Accelerator**

- Improves **availability and performance** of global apps by using the **AWS internal network** (about **60% improvement**).
- Creates **2 Anycast static IP addresses** for your app; traffic enters at the nearest edge location and travels on AWS's network to your app (e.g. a public ALB).

**Global Accelerator vs CloudFront**

|  | CloudFront | Global Accelerator |
| --- | --- | --- |
| Both | Use the AWS global network and edge locations; integrate with **Shield** for DDoS protection |  |
| What it is | **CDN: caches content** at the edge | **No caching**: proxies packets to apps in one or more Regions |
| Best for | **Cacheable content** (images, videos) | **TCP/UDP** apps (gaming, IoT, VoIP); HTTP apps needing **static IPs** or **fast, deterministic regional failover** |

**Bringing AWS closer: Outposts, Wavelength, Local Zones**

| Service | Where it runs | Key facts | Exam keywords |
| --- | --- | --- | --- |
| **AWS Outposts** | **Your own data center** (on-premises) | **Hybrid cloud**: AWS installs and manages **Outposts racks** (also smaller Outposts servers) giving the **same AWS services, APIs and tools** on-premises. **You are responsible for the rack's physical security.** Runs EC2, EBS, S3, EKS, ECS, RDS, EMR. Benefits: low-latency access to on-prem systems, **local data processing**, **data residency**, easier migration, fully managed. | On-premises, hybrid, data residency |
| **AWS Wavelength** | Inside **telecom providers' data centers at the edge of 5G networks** | Brings EC2, EBS, VPC to the 5G edge for **ultra-low latency**; traffic **doesn't leave the carrier's network**; high-bandwidth link to the parent Region; no extra charges or agreements. Uses: smart cities, ML diagnostics, connected vehicles, live video, AR/VR, real-time gaming. | **5G**, mobile carrier, ultra-low latency |
| **AWS Local Zones** | **Major cities** near users (e.g. Boston, Chicago, Dallas, Houston, Miami for us-east-1) | **Extension of an AWS Region**: extend your VPC to more locations; runs EC2, RDS, ECS, EBS, ElastiCache, Direct Connect. For **latency-sensitive** apps. | Specific city / metro, low latency |

**Global application architectures**

| Architecture | High availability | Global latency | Difficulty |
| --- | --- | --- | --- |
| Single Region, single AZ | Low | High | Easy |
| Single Region, **multi-AZ** | Better (survives an AZ loss) | High | Easy-medium |
| Multi-Region, **active-passive** | High | **Reads fast** globally; **writes** still go to one Region | Medium |
| Multi-Region, **active-active** | Highest | **Reads and writes fast** globally | Hardest |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Managed DNS, register a domain, route users | **Route 53** |
| Map a domain to an ELB/CloudFront/S3 | **Alias record** |
| Send users to the lowest-latency Region | Route 53 **latency** routing |
| Switch to a backup site when the primary is unhealthy | Route 53 **failover** routing |
| Split traffic 80/20 between versions | Route 53 **weighted** routing |
| Cache static content (images, video) near users | **CloudFront** |
| Keep the S3 origin private behind CloudFront | **Origin Access Control (OAC)** |
| Speed up long-distance uploads to S3 | **S3 Transfer Acceleration** |
| Static IPs + AWS backbone for a global TCP/UDP app, no caching | **Global Accelerator** |
| Run AWS services in your own data center | **Outposts** |
| Ultra-low latency for 5G / mobile devices | **Wavelength** |
| Low latency for users in a specific city | **Local Zones** |
| Survive a whole Region failure | **Multi-Region** deployment |

**Slide recap**: Route 53 = global DNS, routes users to the closest deployment, disaster recovery · CloudFront = CDN, replicates part of the app to edge locations and caches common requests · S3 Transfer Acceleration = faster global uploads and downloads to S3 · Global Accelerator = better availability and performance over the AWS global network · Outposts = racks in your own data center extending AWS services · Wavelength = AWS at the edge of 5G networks, ultra-low latency · Local Zones = AWS compute, database and storage closer to users for latency-sensitive apps.

Sources: course slides (Global Infrastructure section), [KindaTechnical: Local Zones vs Wavelength vs Outposts](https://kindatechnical.com/aws-certification-cloud-practitioner/aws-local-zones-vs-wavelength-zones-vs-outposts.html), [AWS Route 53: choosing a routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)

### Cloud Integration (decoupling applications)

| **Domain 3 · Cloud Integration** · [↑ Jump to](#jump-to) |
| --- |

When apps talk to each other, **decouple** them so each can scale independently: **SQS** = queue (one message processed by one consumer) · **SNS** = pub/sub (one message sent to all subscribers) · **Kinesis** = real-time data streaming · **Amazon MQ** = managed open-protocol broker for apps migrated from on-premises.

**Two communication patterns**

| Synchronous | Asynchronous / event-based |
| --- | --- |
| App talks **directly** to app (buying service → shipping service) | App → **queue/topic** → app |
| Problems during **sudden traffic spikes** (e.g. encode 1,000 videos instead of the usual 10) | Middle layer absorbs spikes; each side **scales independently** |

Ways to decouple: **SQS** (queue model), **SNS** (pub/sub model), **Kinesis** (real-time streaming model).

**Amazon SQS (Simple Queue Service)**

- **Producers send** messages to a queue; **consumers poll** (pull) them. Many producers, many consumers.
- **Oldest AWS service** (over 10 years old; launched 2004). Fully managed, roughly serverless; used to **decouple applications**.
- Scales from 1 to **tens of thousands of messages per second**; **no limit** on messages in the queue.
- Message retention: **default 4 days, maximum 14 days**.
- **Messages are deleted after consumers read and process them**; consumers **share the work** and scale horizontally.
- Low latency (under 10 ms to send and receive). Max message size **1 MiB** (raised from 256 KB in August 2025, per AWS).
- Typical use: web servers (ASG) → SQS queue → video-processing servers (separate ASG that scales with queue length).
- **Standard queue**: maximum throughput, messages may arrive out of order. **FIFO queue**: **First In, First Out**, messages processed **in order**.

**Amazon SNS (Simple Notification Service)**

- **Send one message to many receivers**: **publish/subscribe (pub/sub)**.
- Event publishers send to **one SNS topic**; **every subscriber gets every message**.
- Subscribers: **SQS, Lambda, Data Firehose, email, SMS and mobile push notifications, HTTP(S) endpoints**.
- Up to **12,500,000 subscriptions per topic**; 100,000 topics per account.
- **No message retention**: if not delivered, the message isn't stored.
- Common pattern ("fan-out"): SNS topic → several SQS queues, so each service processes every event.

**Amazon Kinesis (real-time big data streaming)**

- For the exam: **Kinesis = real-time big data streaming**. Managed service to **collect, process and analyse streaming data** at any scale.
- Sources: **click streams, IoT devices, metrics and logs**.
- **Kinesis Data Streams**: low-latency streaming that ingests data from hundreds of thousands of sources.
- **Amazon Data Firehose** (formerly Kinesis Data Firehose): **loads streams into S3, Redshift, OpenSearch** and others.

**Amazon MQ**

- SQS and SNS are **cloud-native** with **AWS proprietary protocols**.
- On-premises apps often use **open protocols**: **MQTT, AMQP, STOMP, OpenWire, WSS**.
- When migrating, instead of re-engineering the app for SQS/SNS, use **Amazon MQ**: a **managed message broker** for **Apache ActiveMQ and RabbitMQ**.
- Has **both queues (like SQS) and topics (like SNS)**.
- Runs on servers; can run **Multi-AZ with failover**; **doesn't scale as much** as SQS/SNS.

**Amazon EventBridge** (covered in Cloud Monitoring, related here): a serverless **event bus** that routes events from AWS services, SaaS apps and your own apps to targets using rules. It also does **scheduled (cron) events**.

**SQS vs SNS vs Kinesis vs MQ**

|  | SQS | SNS | Kinesis | Amazon MQ |
| --- | --- | --- | --- | --- |
| Model | **Queue** (pull) | **Pub/sub** (push) | **Real-time stream** | Broker: queues + topics |
| Who gets a message | **One** consumer processes it | **All** subscribers | Many consumers can read the stream | Depends |
| Retention | 4 days default, **up to 14 days** | **None** | Configurable (stream keeps data) | Broker storage |
| Best for | Decoupling, buffering work | Fan-out notifications, alerts | Click streams, IoT, logs, real-time analytics | **Migrating apps using MQTT/AMQP** |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Decouple app tiers, buffer messages, queue | **SQS** |
| Messages must be processed in exact order | **SQS FIFO** |
| Send one message to many subscribers (email, SMS, Lambda) | **SNS** |
| Notify admins by email when something happens | **SNS** (often via a CloudWatch alarm) |
| Real-time streaming data, click streams, IoT telemetry | **Kinesis** |
| Load streaming data into S3 / Redshift | **Amazon Data Firehose** |
| Migrate on-premises app using MQTT, AMQP, ActiveMQ, RabbitMQ | **Amazon MQ** |
| Route events between AWS services and SaaS apps, or run on a schedule | **EventBridge** |
| Max SQS retention | **14 days** |

**Slide recap**: SQS = queue service; multiple producers; messages kept up to 14 days; multiple consumers share reading and delete messages when done; decouples apps · SNS = notification service; subscribers: email, Lambda, SQS, HTTP, mobile; all subscribers get all messages; no retention · Kinesis = real-time streaming, persistence and analysis · Amazon MQ = managed ActiveMQ and RabbitMQ broker (MQTT, AMQP...).

Sources: course slides (Cloud Integration section), [AWS: SQS increases max message payload size to 1 MiB](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib), [KindaTechnical: SQS vs SNS vs EventBridge](https://kindatechnical.com/aws-certification-cloud-practitioner/amazon-sqs-vs-sns-vs-eventbridge-messaging-services-compared.html)

### Cloud Monitoring

| **Domain 3 · Cloud Monitoring** · [↑ Jump to](#jump-to) |
| --- |

**CloudWatch** watches performance (metrics, alarms, logs). **EventBridge** reacts to events or schedules. **CloudTrail** records **who did what** (API calls). **X-Ray** traces requests through distributed apps. **CodeGuru** reviews code and profiles performance. The **Health Dashboards** show AWS's own service status.

**Amazon CloudWatch Metrics**

- Metrics for **every AWS service**. A **metric** is a variable to monitor (CPUUtilization, NetworkIn...), with **timestamps**. Build **CloudWatch dashboards** from them.
- Important metrics:

| Resource | Metrics |
| --- | --- |
| **EC2** | CPU utilization, status checks, network (**not RAM** by default). Default every **5 minutes**; **Detailed Monitoring** (paid) every **1 minute** |
| EBS volumes | Disk reads/writes |
| S3 buckets | BucketSizeBytes, NumberOfObjects, AllRequests |
| **Billing** | **Total Estimated Charge** (only in **us-east-1**) |
| Service limits | How much of a service API you've used |
| **Custom metrics** | Push your own (e.g. RAM usage via the CloudWatch agent) |

**CloudWatch Alarms**

- Trigger **notifications for any metric**.
- Actions: **Auto Scaling** (change ASG desired count), **EC2 actions** (stop, terminate, reboot, recover), **SNS notification**.
- Options: sampling, %, max, min; choose the evaluation period.
- Example: a **billing alarm** on the billing metric.
- Alarm states: **OK, INSUFFICIENT\_DATA, ALARM**.

**CloudWatch Logs**

- Collects logs from: **Elastic Beanstalk** (app logs), **ECS** (containers), **Lambda** (function logs), **CloudTrail** (filtered), the **CloudWatch agent** on EC2 or on-premises servers, **Route 53** (DNS queries).
- **Real-time log monitoring**; adjustable **retention**.
- **EC2 sends no logs by default**: you must **install the CloudWatch agent** on the instance and give it the right **IAM permissions**. The agent also works **on-premises**.

**Amazon EventBridge** (formerly CloudWatch Events)

- **Schedule**: cron jobs, e.g. every hour → trigger a Lambda function.
- **Event pattern**: rules that react when a service does something, e.g. **root user signs in → SNS topic → email alert**.
- Sources: EC2 (instance started), CodeBuild (failed build), S3 (object uploaded), Trusted Advisor (new finding), **CloudTrail (any API call)**, schedules.
- Destinations: Lambda, Batch, ECS task, SQS, SNS, Kinesis Data Streams, Step Functions, CodePipeline, CodeBuild, SSM, EC2 actions.
- **Event buses**: **default** (AWS services), **partner** (AWS SaaS partners), **custom** (your apps).
- **Schema Registry** models event structure; **archive** events (indefinitely or for a set time) and **replay** them.

**AWS CloudTrail**

- **Governance, compliance and audit** for your account. **Enabled by default.**
- Records a **history of events / API calls** made via the **console, SDK, CLI and AWS services**, by IAM users and roles.
- Logs can go to **CloudWatch Logs or S3** (for long-term storage).
- A **trail** can apply to **all Regions (default)** or one Region.
- **If a resource was deleted, check CloudTrail first.**
- From the web: **Event history keeps 90 days** of management events for free. Create a **trail** to keep records longer. **Management events** = operations on resources (e.g. creating an instance); **data events** = activity inside resources (e.g. S3 object reads), off by default.
- **CloudTrail Insights**: automated analysis that detects **unusual activity** (abnormal API call volume or error rates). Paid, and must be enabled.

**AWS X-Ray**

- The old way of debugging production (test locally, add logs everywhere, redeploy) is hard with **distributed microservices**: log formats differ and there's no common view.
- X-Ray gives a **visual analysis (service map) of your application** by **tracing requests** across services.
- Advantages: troubleshoot **performance bottlenecks**, understand **microservice dependencies**, pinpoint service issues, review request behaviour, find errors and exceptions, check whether **SLAs** are met, see where you're **throttled**, identify **impacted users**.

**Amazon CodeGuru**

- **ML-powered** automated **code reviews** and **application performance recommendations**.
- **CodeGuru Reviewer** (development): automated **static code analysis**; finds critical issues, **security vulnerabilities**, hard-to-find bugs, resource leaks, input-validation problems. Learned from millions of code reviews. Supports **Java and Python**; integrates with GitHub, Bitbucket, CodeCommit.
- **CodeGuru Profiler** (production): understands **runtime behaviour**, e.g. an app using too much CPU on logging. Removes code inefficiencies, improves performance, **cuts compute costs**, heap summary, anomaly detection. Works on AWS or on-premises with minimal overhead.
- Update (web): **since November 7, 2025, CodeGuru Reviewer can't create new repository associations**. AWS recommends **Amazon Q Developer** for code reviews and **Amazon Inspector** for code security scanning. The exam may still ask about CodeGuru.

**AWS Health Dashboard**

| View | Formerly | Shows |
| --- | --- | --- |
| **Service History** | Service Health Dashboard | **All Regions, all services**: general AWS status, history per day, RSS feed |
| **Your Account** | **Personal Health Dashboard (PHD)** | **Personalised**: how AWS events and outages **affect your resources**; alerts, **remediation guidance**, **proactive notice of scheduled activities** (e.g. maintenance). Global; can aggregate across an **AWS Organization**. |

**CloudWatch vs CloudTrail vs X-Ray vs Config** (often confused)

| Service | Answers the question |
| --- | --- |
| **CloudWatch** | How are my resources **performing**? (metrics, alarms, logs) |
| **CloudTrail** | **Who** made which **API call**, and **when**? (audit) |
| **X-Ray** | Where is a request slow or failing **across microservices**? (tracing) |
| **AWS Config** | How has a resource's **configuration changed**, and is it compliant? (covered later) |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Monitor CPU, network, performance metrics | **CloudWatch Metrics** |
| Get alerted when a metric crosses a threshold / billing alarm | **CloudWatch Alarms** (+ SNS) |
| EC2 memory (RAM) usage | **Custom metric** via the **CloudWatch agent** |
| Metrics every 1 minute for EC2 | **Detailed Monitoring** |
| Collect application logs from EC2 or on-premises | **CloudWatch Logs + CloudWatch agent** |
| Run a Lambda function on a schedule | **EventBridge** schedule rule |
| React to an event (e.g. root user login) | **EventBridge** rule |
| Who deleted a resource / audit API calls | **CloudTrail** |
| Detect unusual API activity | **CloudTrail Insights** |
| Trace requests across microservices, find bottlenecks | **X-Ray** |
| ML-based automated code review / find expensive code in production | **CodeGuru Reviewer** / **CodeGuru Profiler** |
| Is an AWS service down in a Region? | **Health Dashboard: Service History** |
| How does an AWS outage affect **my** resources? | **Health Dashboard: Your Account** |

**Slide recap**: CloudWatch Metrics = performance and billing metrics · Alarms = notifications, EC2 actions, SNS based on a metric · Logs = collect logs from EC2, servers, Lambda · EventBridge = react to events or trigger rules on a schedule · CloudTrail = audit API calls · CloudTrail Insights = automated analysis of CloudTrail events · X-Ray = trace requests through distributed apps · Health Dashboard = status of all AWS services in all Regions · Account Health Dashboard = AWS events that affect your infrastructure · CodeGuru = automated code reviews and performance recommendations.

Sources: course slides (Cloud Monitoring section), [AWS: How CloudTrail works](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html), [AWS: CodeGuru Reviewer availability change](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html)

### Amazon VPC (Virtual Private Cloud)

| **Domain 3 · VPC** · [↑ Jump to](#jump-to) |
| --- |

A **VPC** is your private network in a Region, split into **subnets** (one AZ each). **Gateways** connect it to the internet, **firewalls** (security groups, NACLs) protect it, and **peering, endpoints, VPN, Direct Connect and Transit Gateway** link it to other VPCs, AWS services and your on-premises network. Expect only **1–2 VPC questions** on the exam.

**IP addresses in AWS**

| Type | Key facts |
| --- | --- |
| **Public IPv4** | Usable on the internet. An EC2 instance gets a **new public IP every time you stop and start it** (default). |
| **Private IPv4** | For private networks (LAN), e.g. 192.168.1.1. **Fixed** for an EC2 instance even after stop/start. |
| **Elastic IP** | A **fixed public IPv4** you attach to an instance. |
| **IPv6** | 3.4 x 10^38 addresses; **every IPv6 address is public** in AWS; **free**. |

Cost: **all public IPv4 addresses are charged $0.005 per hour** (including Elastic IPs), since February 2024.

**VPC and subnets**

- **VPC** = private network for your resources; a **Regional** resource. Has a **CIDR range** (IP range), e.g. 10.0.0.0/16.
- **Subnets** partition the VPC; each subnet is in **one AZ**.
- **Public subnet**: reachable from the internet. **Private subnet**: not reachable from the internet.
- **Route tables** define internet access and traffic between subnets.
- Every Region has a **default VPC** created by AWS for you.

**Internet Gateway and NAT Gateway**

- **Internet Gateway (IGW)**: lets VPC instances connect with the internet. **Public subnets have a route to the IGW.** Attached at the **VPC level**.
- **NAT Gateway** (AWS-managed) / **NAT Instance** (self-managed): lets instances in **private subnets reach the internet** (e.g. for updates) **while staying private**. The NAT Gateway sits in a public subnet.

**Network ACLs vs Security Groups**

|  | **Security Group** | **Network ACL (NACL)** |
| --- | --- | --- |
| Level | **Instance** (or ENI) | **Subnet** |
| Rules | **ALLOW only** | **ALLOW and DENY** |
| Rule targets | IP addresses **and other security groups** | **IP addresses only** |
| State | **Stateful**: return traffic allowed automatically | **Stateless**: return traffic must be allowed explicitly |
| Rule evaluation | All rules evaluated together | Rules processed **in number order** (first match wins) |
| Applies to | Instances you assign it to | **All instances in the subnet** automatically |
| Typical use | Main firewall for each instance | Extra layer; **block specific IP addresses** |

**VPC Flow Logs**

- Capture information about **IP traffic** going into your interfaces: VPC, subnet or **ENI** flow logs.
- Help **monitor and troubleshoot connectivity**: subnets to internet, subnet to subnet, internet to subnets.
- Also capture traffic from AWS-managed interfaces: ELB, ElastiCache, RDS, Aurora...
- Logs go to **S3, CloudWatch Logs or Amazon Data Firehose**.

**Connecting VPCs and services**

| Feature | What it does | Key facts |
| --- | --- | --- |
| **VPC Peering** | Connects **two VPCs privately** over AWS's network, as if one network | **No overlapping CIDR** ranges. **Not transitive**: A↔B and B↔C doesn't give A↔C; each pair needs its own peering. |
| **VPC Endpoints** | Reach **AWS services privately** instead of over the public internet | Better security, lower latency. **Gateway endpoint**: **S3 and DynamoDB** only. **Interface endpoint** (an ENI): most services, including S3 and DynamoDB. |
| **AWS PrivateLink** (VPC Endpoint Services) | **Expose a service to thousands of VPCs** privately (e.g. a third-party SaaS) | **Most secure and scalable**. No peering, IGW, NAT or route tables needed. Needs a **Network Load Balancer** (service side) + **ENI** (customer side). |
| **Transit Gateway** | **Hub-and-spoke (star)** connecting **thousands of VPCs and on-premises networks** | **Transitive** peering through **one gateway**; works with Direct Connect Gateway and VPN. |

**Connecting on-premises to AWS**

|  | **Site-to-Site VPN** | **Direct Connect (DX)** | **Client VPN** |
| --- | --- | --- | --- |
| From | On-premises **data center** | On-premises **data center** | **Your computer** (OpenVPN) |
| Path | **Public internet**, encrypted | **Private physical connection** | Public internet, encrypted |
| Encrypted | **Yes, automatically** | **Not by default** (add a VPN on top, or MACsec) | Yes |
| Setup time | Quick (minutes) | **At least a month** | Quick |
| Speed / reliability | Limited by the internet | **Fast, consistent, private, secure** | Internet |
| Components | **Customer Gateway (CGW)** on-premises + **Virtual Private Gateway (VGW)** on AWS | Physical link at a DX location | OpenVPN client |

Client VPN lets you reach EC2 instances by their **private IP**, as if you were inside the VPC, and can also reach on-premises networks connected via Site-to-Site VPN.

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Private network in AWS for your resources | **VPC** |
| Partition of a VPC tied to one AZ | **Subnet** |
| Give a VPC internet access | **Internet Gateway** |
| Private-subnet instances need outbound internet but must stay private | **NAT Gateway** |
| Fixed public IP for an EC2 instance | **Elastic IP** |
| Firewall at instance level, stateful, allow rules only | **Security Group** |
| Firewall at subnet level, stateless, can **deny** an IP | **Network ACL** |
| Log IP traffic for troubleshooting | **VPC Flow Logs** |
| Connect two VPCs privately | **VPC Peering** (non-transitive) |
| Access S3/DynamoDB without the internet | **VPC Gateway Endpoint** |
| Access other AWS services privately | **VPC Interface Endpoint** |
| Expose a service privately to thousands of customer VPCs | **PrivateLink** |
| Connect thousands of VPCs + on-premises in a hub-and-spoke | **Transit Gateway** |
| Quick, encrypted connection over the internet to on-premises | **Site-to-Site VPN** |
| Dedicated, private, consistent high-bandwidth link | **Direct Connect** |
| Employee laptop connecting into the VPC | **Client VPN** |
| Direct Connect but need encryption | **VPN over Direct Connect** |

**Slide recap**: VPC = Virtual Private Cloud · Subnets = tied to an AZ · Internet Gateway = VPC-level internet access · NAT Gateway/Instance = internet access for private subnets · NACL = stateless subnet rules for inbound and outbound · Security groups = stateful, instance or ENI level · VPC Peering = two VPCs, non-overlapping IPs, non-transitive · Elastic IP = fixed public IPv4, ongoing cost if unused · VPC Endpoints = private access to AWS services · PrivateLink = private connection to a service in a third-party VPC · Flow Logs = network traffic logs · Site-to-Site VPN = over the public internet · Client VPN = OpenVPN from your computer · Direct Connect = direct private connection · Transit Gateway = connect thousands of VPCs and on-premises networks.

Sources: course slides (VPC section), [OneUptime: security groups vs network ACLs](https://oneuptime.com/blog/post/2026-02-12-security-groups-vs-network-acls/view), [AWS Direct Connect features](https://aws.amazon.com/directconnect/features/), [AWS whitepaper: Direct Connect connectivity options](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect.html)

### Machine Learning

| **Domain 3 · Machine Learning** · [↑ Jump to](#jump-to) |
| --- |

AWS offers **ready-made AI services** you call with an API, no ML expertise needed (images, speech, text, chatbots, search, recommendations, documents). **SageMaker AI** is for building your own models, and **Bedrock** for generative AI. Exam questions are almost always "**which service matches this use case?**"

**AI services by input and task**

| Service | Input → output | Key facts / use cases |
| --- | --- | --- |
| **Amazon Rekognition** | **Images and video** → labels, faces, text | Find **objects, people, text, scenes**; **facial analysis and search** for user verification and people counting; database of "familiar faces" or **celebrity recognition**. Uses: labelling, **content moderation**, text detection, face detection (gender, age range, emotions), face search and verification, **pathing** (e.g. sports game analysis). |
| **Amazon Transcribe** | **Speech → text** | **Automatic speech recognition (ASR)** with deep learning; **automatically removes PII (redaction)**; **automatic language identification** for multilingual audio. Uses: transcribe **customer service calls**, **closed captions and subtitles**, searchable media archives. |
| **Amazon Polly** | **Text → speech** | **Lifelike speech** using deep learning: apps that talk |
| **Amazon Translate** | Text → text in another language | Natural, accurate **language translation**; **localise** websites and apps; translate large volumes of text |
| **Amazon Lex** | Speech/text → intent | **Same technology as Alexa**: ASR + **natural language understanding** to recognise intent. Builds **chatbots and call-centre bots**. |
| **Amazon Connect** | Phone calls | **Cloud-based virtual contact center**: receive calls, create contact flows; integrates with CRMs and AWS; **no upfront payments**, **80% cheaper** than traditional contact centers. Typical flow: call → Connect → Lex (intent) → Lambda → CRM. |
| **Amazon Comprehend** | Text → insights | **Natural Language Processing (NLP)**; fully managed, serverless. Detects **language**, extracts **key phrases, places, people, brands, events**, **sentiment (positive or negative)**, tokenization and parts of speech, **organises text files by topic**. Uses: analyse customer emails, group articles by topic. |
| **Amazon Kendra** | Documents → answers | **ML-powered document search**: extracts answers from text, PDF, HTML, PowerPoint, Word, FAQs. **Natural language search** ("Where is the IT support desk?" → "1st floor"); learns from user feedback; manual fine-tuning. Sources: S3, RDS, Google Drive, SharePoint, OneDrive and more. |
| **Amazon Personalize** | User behaviour → recommendations | **Real-time personalised recommendations**, the **same technology as Amazon.com**. E.g. a user bought gardening tools → recommend the next one. Implement **in days, not months** (no need to build or train models). Uses: retail, media, entertainment; integrates with websites, apps, SMS, email. |
| **Amazon Textract** | **Scanned documents** → text and data | Extracts **text, handwriting and data** (forms and tables) from PDFs and images. Uses: **financial** (invoices, reports), **healthcare** (medical records, insurance claims), **public sector** (tax forms, ID documents, **passports**). |

**Amazon SageMaker AI**

- **Fully managed** service for developers and data scientists to **build, train and deploy their own ML models**.
- Normally the ML process is hard to do in one place, and you'd have to provision servers. SageMaker covers it end to end: label historical data → **build** → **train and tune** → **apply the model** to new data → prediction.
- Slide example: predict an exam score from years of IT experience, years with AWS and time spent on the course.
- Note (web): renamed **Amazon SageMaker AI** in December 2024; the name "Amazon SageMaker" now refers to a wider data, analytics and AI platform (SageMaker Unified Studio).

**Generative AI services** (beyond the slides; may appear as answer options)

| Service | What it does |
| --- | --- |
| **Amazon Bedrock** | Fully managed service to **build generative AI apps** on **foundation models** from Anthropic, Meta, Mistral, Amazon and others, through an API. No infrastructure to manage. |
| **Amazon Q** | Generative AI assistant. **Q Business** answers questions over company data; **Q Developer** helps write, debug and review code (replaced CodeWhisperer). |

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Detect faces, objects, celebrities or inappropriate content in images/video | **Rekognition** |
| Convert speech/audio to text, subtitles, transcribe calls | **Transcribe** |
| Convert text to lifelike speech | **Polly** |
| Translate text between languages | **Translate** |
| Build a chatbot / voice bot (Alexa technology) | **Lex** |
| Cloud contact center / call center | **Connect** |
| Sentiment analysis, key phrases, NLP on text | **Comprehend** |
| Build, train and deploy custom ML models | **SageMaker AI** |
| Intelligent search over company documents | **Kendra** |
| Product recommendations like Amazon.com | **Personalize** |
| Extract text and data from scanned forms, invoices, IDs | **Textract** |
| Build generative AI apps with foundation models | **Bedrock** |
| AI coding assistant / AI assistant for company data | **Amazon Q** |

Memory trick: **Transcribe** = speech **to** text (like a transcript) · **Polly** = the **parrot** that speaks text aloud · **Textract** = ex**tract** **text** from documents · **Rekognition** = **recognise** images · **Comprehend** = **understand** text.

**Slide recap**: Rekognition = face detection, labelling, celebrity recognition · Transcribe = audio to text (e.g. subtitles) · Polly = text to audio · Translate = translations · Lex = conversational bots (chatbots) · Connect = cloud contact center · Comprehend = natural language processing · SageMaker = machine learning for every developer and data scientist · Kendra = ML-powered search engine · Personalize = real-time personalised recommendations · Textract = detect text and data in documents.

Sources: course slides (Machine Learning section), [Open Exam Prep: CLF-C02 AI/ML and analytics services](https://open-exam-prep.com/exams/aws-cloud-practitioner/cloud-technology-and-services/ai-ml-analytics-services), [AWS: next generation of Amazon SageMaker](https://aws.amazon.com/about-aws/whats-new/2024/12/next-generation-amazon-sagemaker)

### Other AWS Services

| **Domain 3 · Other AWS Services** · [↑ Jump to](#jump-to) |
| --- |

A mixed group of services that appear **rarely** on the exam, usually as a single "which service?" question. Learn one line per service. **Disaster recovery strategies** and the **7 Rs of migration** are the most testable parts.

**End-user computing**

| Service | What it is | Key facts |
| --- | --- | --- |
| **Amazon WorkSpaces** | Managed **Desktop as a Service (DaaS)**: Windows or Linux desktops in the cloud | Removes the need to manage on-premises **VDI** (Virtual Desktop Infrastructure); scales to thousands of users; **KMS** encryption; pay monthly or hourly. Deploy WorkSpaces in Regions near users (e.g. us-east-1 for California, eu-west-2 for Paris) for low latency. |
| **Amazon AppStream 2.0** | **Desktop application streaming** | Delivers a **single app to any computer through a web browser**, no VDI needed; choose an instance type per app (CPU, RAM, GPU). Now renamed **Amazon WorkSpaces Applications** (web). |

WorkSpaces vs AppStream: **WorkSpaces = a full virtual desktop** (on-demand or always on). **AppStream = stream one application to a browser.**

**App development and testing**

| Service | What it is | Key facts |
| --- | --- | --- |
| **AWS IoT Core** | Connect **IoT (Internet of Things) devices** to AWS | Serverless, secure, scales to **billions of devices and trillions of messages**; publish/subscribe messages; apps can reach devices even when they're offline; integrates with Lambda, S3, SageMaker |
| **AWS AppSync** | **Store and sync data** across mobile and web apps **in real time** | Uses **GraphQL** (from Facebook); auto-generated client code; integrates with DynamoDB and Lambda; real-time subscriptions; **offline data sync** (replaces Cognito Sync); fine-grained security |
| **AWS Amplify** | Tools to **develop and deploy full-stack web and mobile apps** | Authentication, storage, APIs (REST, GraphQL), CI/CD, PubSub, analytics, AI/ML, monitoring; uses S3, Cognito, AppSync, API Gateway, Lambda, DynamoDB behind the scenes. Think "**Elastic Beanstalk for web and mobile apps**". |
| **AWS Infrastructure Composer** | **Visually design serverless apps** | Drag-and-drop; generates **CloudFormation** infrastructure as code; can import existing CloudFormation/SAM templates to visualise them |
| **AWS Device Farm** | **Test web and mobile apps on real devices** | Real phones, tablets and desktop browsers (**not emulators**); tests run concurrently; configure GPS, language, Wi-Fi, Bluetooth; reports, logs, screenshots |
| **AWS Step Functions** | **Serverless visual workflows** that orchestrate **Lambda functions** | Sequence, parallel, conditions, timeouts, error handling; integrates with EC2, ECS, on-premises servers, API Gateway, SQS; supports **human approval** steps. Uses: order fulfilment, data processing, any workflow |
| **AWS Fault Injection Simulator (FIS)** | **Chaos engineering**: run fault-injection experiments | Creates disruptive events (sudden CPU or memory spikes) to see how the system responds; finds hidden bugs and bottlenecks; supports EC2, ECS, EKS, RDS; pre-built templates |
| **AWS Ground Station** | Control **satellite communications** | Global network of ground stations near AWS Regions; download satellite data to your VPC in seconds, to S3 or EC2. Uses: weather forecasting, surface imaging, communications, video broadcasts |
| **Amazon Pinpoint** | **2-way marketing communications**: email, SMS, push, voice, in-app | Segments, personalised messages, templates, schedules, full **campaigns**; billions of messages a day. vs SNS/SES: there you manage each message's audience and delivery yourself. **Update (web): support ended 30 October 2026** (no new customers since May 2025); replaced by Amazon Connect outbound campaigns, AWS End User Messaging (SMS/voice/push) and SES (email). |

**AWS Backup**

- **Fully managed, central backup** across AWS services: **EC2, EBS, S3, RDS, Aurora, DynamoDB, EFS, FSx, Storage Gateway**...
- **On-demand and scheduled** backups; **Point-in-Time Recovery (PITR)**; retention periods, lifecycle management, **backup plans and policies**.
- **Cross-Region** and **cross-account** backups (with AWS Organizations).

**Disaster recovery strategies** (cheapest and slowest → most expensive and fastest)

| Strategy | What runs in AWS before a disaster | Recovery speed | Cost |
| --- | --- | --- | --- |
| **Backup and Restore** | Only **backups** (e.g. in S3) | Slowest | **Lowest** |
| **Pilot Light** | **Core functions** of the app (e.g. the database), ready to scale with minimal setup | Faster | Low |
| **Warm Standby** | **Full version of the app at minimum size** | Fast | Higher |
| **Multi-Site / Hot-Site** | **Full version of the app at full size** (active-active) | Near instant | **Highest** |

Typical cloud DR setup: the app runs in one Region across AZs and **fails over** to a second Region (e.g. us-east-1 → eu-west-2).

**AWS Elastic Disaster Recovery (DRS)** (formerly CloudEndure Disaster Recovery): quickly recover **physical, virtual and cloud servers into AWS**. **Continuous block-level replication** to low-cost staging instances; **failover in minutes**, then failback. Protects critical databases (Oracle, MySQL, SQL Server), enterprise apps (SAP) and data from **ransomware**.

**Migration**

**AWS DataSync**: move **large amounts of data from on-premises to AWS** using an agent. Syncs to **S3 (any storage class, including Glacier), EFS, FSx for Windows**. Tasks can run **hourly, daily or weekly**; **incremental after the first full load**. Encrypted with TLS.

**Cloud migration strategies: the 7 Rs**

| Strategy | Nickname | What it means | Example |
| --- | --- | --- | --- |
| **Retire** | — | **Turn off** what you don't need; smaller attack surface; save maybe 10–20% | Decommission unused apps |
| **Retain** | — | **Do nothing for now** (still a decision): security, compliance, performance, unresolved dependencies, no business value | Mainframes, non-x86 Unix apps |
| **Relocate** | — | Move apps to their cloud version; move EC2 to another VPC, account or Region | VMware SDDC → **VMware Cloud on AWS** |
| **Rehost** | **"Lift and shift"** | Migrate machines **as is**, no cloud optimisation; could save **up to 30%** | **AWS Application Migration Service** |
| **Replatform** | **"Lift and reshape"** | Keep the core architecture but use some cloud optimisations (managed or serverless) | Database → **RDS**; app → **Elastic Beanstalk** |
| **Repurchase** | **"Drop and shop"** | Move to a **different product**, often **SaaS**; expensive short term, quick to deploy | CRM → **Salesforce**, HR → **Workday**, CMS → Drupal |
| **Refactor / Re-architect** | — | **Reimagine the architecture** with cloud-native features for scalability, performance, agility | **Monolith → microservices**; move to serverless, S3 |

**Migration tools**

| Tool | What it does |
| --- | --- |
| **AWS Application Discovery Service** | **Plan migrations** by gathering data about on-premises data centers: server utilisation and **dependency mapping**. **Agentless** (VM inventory, CPU, memory, disk history) or **agent-based** (system config, performance, running processes, network connections). Results shown in Migration Hub. |
| **AWS Application Migration Service (MGN)** | **Lift-and-shift (rehost)**: converts physical, virtual and cloud servers to run **natively on AWS**; continuous replication then cutover; minimal downtime. Evolution of CloudEndure Migration; replaced Server Migration Service (SMS). |
| **AWS Migration Evaluator** | Builds a **data-driven business case** for migration: baseline of what you run today (agentless collector), target state, migration plan |
| **AWS Migration Hub** | **Central place** to collect inventory and **plan and track migrations**; **Orchestrator** templates (SAP, SQL Server); status from MGN and DMS |

Update (web): **Migration Hub and Application Discovery Service stopped accepting new customers on 7 November 2025**; AWS recommends **AWS Transform** (launched May 2025, AI-driven migration and modernisation) instead. The exam may still ask about the original tools.

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Virtual desktops for employees, replace on-premises VDI | **WorkSpaces** |
| Stream a single desktop app to a web browser | **AppStream 2.0** |
| Connect billions of IoT devices | **IoT Core** |
| GraphQL, real-time data sync for mobile apps | **AppSync** |
| Build and deploy full-stack web/mobile apps quickly | **Amplify** |
| Visually design serverless apps, generate CloudFormation | **Infrastructure Composer** |
| Test apps on real mobile devices | **Device Farm** |
| Orchestrate Lambda functions in a visual workflow | **Step Functions** |
| Chaos engineering, inject faults | **Fault Injection Simulator** |
| Satellite data | **Ground Station** |
| Marketing campaigns via SMS/email/push | **Pinpoint** |
| Centrally automate backups across services and accounts | **AWS Backup** |
| Cheapest DR, slowest recovery | **Backup and Restore** |
| Only core components (e.g. database) running in AWS | **Pilot Light** |
| Scaled-down full copy of the app always running | **Warm Standby** |
| Full production copy running, near-zero downtime | **Multi-Site / Hot-Site** |
| Recover on-premises servers into AWS, continuous replication | **Elastic Disaster Recovery** |
| Move large data sets from on-premises NAS to S3/EFS on a schedule | **DataSync** |
| Migrate servers as is | **Rehost** with **Application Migration Service** |
| Move database to RDS during migration | **Replatform** |
| Move to a SaaS product | **Repurchase** |
| Rebuild as microservices / serverless | **Refactor** |
| Keep an app on-premises for now | **Retain** |
| Discover on-premises servers and dependencies before migrating | **Application Discovery Service** |
| Build a business case for migration | **Migration Evaluator** |
| Track migration progress centrally | **Migration Hub** |

Sources: course slides (Other AWS Services section), [AWS: Amazon Pinpoint end of support](https://docs.aws.amazon.com/pinpoint/latest/userguide/migrate.html), [AWS: Migration Hub availability change](https://docs.aws.amazon.com/migrationhub/latest/ug/migrationhub-availability-change.html), [AWS: Application Discovery Service availability change](https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html), [Tutorials Dojo: Amazon WorkSpaces applications](https://tutorialsdojo.com/amazon-workspaces-applications/)

## Domain 4: Billing, Pricing, and Support (12%)

| **DOMAIN 4 · BILLING, PRICING AND SUPPORT · 12% of the exam** · [↑ Jump to](#jump-to) |
| --- |

Covers: pricing models (On-Demand, Reserved, Savings Plans, Spot), billing tools (Cost Explorer, Budgets), and Support plans.

### Account Management, Billing & Support

| **Domain 4 · Account Management, Billing & Support** · [↑ Jump to](#jump-to) |
| --- |

**Manage many accounts** with Organizations (SCPs, consolidated billing), Control Tower, RAM and Service Catalog. **Estimate costs** with the Pricing Calculator, **track** them with Cost Explorer, tags and Cost and Usage Reports, and **control** them with Budgets, billing alarms and Cost Anomaly Detection. **Get help** from Trusted Advisor and the Support plans, which **AWS restructured in December 2025** (see below).

**AWS Organizations**

- **Global** service to **manage multiple AWS accounts**. The main account is the **management (master) account**.
- Cost benefits:
  - **Consolidated billing** across all accounts: **one payment method, one bill**.
  - **Volume pricing** from aggregated usage (EC2, S3...).
  - **Pooling of Reserved Instances and Savings Plans discounts** across accounts. The management account can turn off RI sharing for any account, including itself.
- **API to automate account creation**.
- **Restrict account privileges with Service Control Policies (SCPs).**
- Accounts are grouped into **Organizational Units (OUs)**: by business unit (Finance, HR), environment (Dev, Prod) or project.
- Consolidated billing example: Bob's account has no RIs, Susan's has 5. In the same organization, Bob's matching instances can benefit from Susan's unused RIs.

**Multi-account strategies**: separate accounts per department, cost center, dev/test/prod, regulatory needs (with SCPs), resource isolation, separate service limits, an **isolated logging account**. Use **tagging standards** for billing; send **CloudTrail logs from all accounts to a central S3 account**; send **CloudWatch Logs to a central logging account**.

**Service Control Policies (SCPs)**

- **Allow-list or deny-list IAM actions**; applied at the **OU or account level**.
- **Do not apply to the management account.**
- Apply to **all users and roles in an account, including the root user**.
- **Don't affect service-linked roles** (which let other AWS services integrate with Organizations).
- Must have an **explicit Allow**: an SCP **doesn't allow anything by default**.
- Uses: block certain services (e.g. no EMR); **enforce PCI compliance** by explicitly disabling services.
- SCPs set the **maximum** permissions; they don't grant permissions by themselves (IAM still has to allow the action).

**AWS Control Tower**

- Easy way to **set up and govern a secure, compliant multi-account environment** based on **best practices**, in a few clicks.
- **Automates ongoing policy management with guardrails** (now called **controls**); **detects and remediates policy violations**; **interactive compliance dashboard**.
- **Runs on top of AWS Organizations**: automatically sets up Organizations and applies SCPs.

**AWS Resource Access Manager (RAM)**: **share resources you own** with other AWS accounts or your organization to **avoid duplication**. Supported resources include **Aurora, VPC subnets, Transit Gateway, Route 53, EC2 Dedicated Hosts, License Manager configurations**.

**AWS Service Catalog**

- New AWS users have too many options and may create **non-compliant stacks**.
- Service Catalog is a **self-service portal** to launch **pre-approved products defined by admins** (VMs, databases, storage...).
- **Admins** create **products** (CloudFormation templates), group them into **portfolios**, and control access with **IAM permissions**. **Users** see the list of authorised products and launch them, already **properly configured and tagged**.

**AWS pricing models (4)**

1. **Pay as you go**: pay for what you use; stay agile and responsive to scale.
2. **Save when you reserve**: minimise risk, predictable budgets, long-term requirements. Reservations exist for **EC2 Reserved Instances, DynamoDB Reserved Capacity, ElastiCache Reserved Nodes, RDS Reserved Instances, Redshift Reserved Nodes**.
3. **Pay less by using more**: **volume-based discounts**.
4. **Pay less as AWS grows** (economies of scale).

**Free Tier / Free Plan**

- A new AWS account gets **up to $200 in credits** and picks a **Free Plan** or **Paid Plan**.
- **Free Plan**: expires after **6 months** or when credits run out (no charges). **Paid Plan**: charged after credits are used.
- Both plans get the **Always Free** services, with monthly limits, e.g. **Lambda: 1,000,000 requests and 400,000 GB-seconds**; **DynamoDB: 25 GB storage and 200 million requests**.

**What drives cost, by service**

| Service | You pay for |
| --- | --- |
| **EC2** | Number of instances; configuration (Region, OS and software, instance type and size); ELB running time and data processed; detailed monitoring. **On-Demand**: minimum 60 seconds, per second (Linux/Windows) or per hour. **Reserved**: up to 72–75% off, 1 or 3 years. **Spot**: up to 90% off. **Dedicated Host**: on-demand or reserved. **Savings Plans** as an alternative. |
| **Lambda** | **Per call** and **per duration** |
| **ECS** | **EC2 launch type: no extra fee**, you pay for the EC2 resources. **Fargate**: pay for **vCPU and memory** allocated. |
| **S3** | Storage class; number and size of objects (tiered); number and type of requests; **data transfer OUT** of the Region; Transfer Acceleration; lifecycle transitions. (EFS: pay per use.) |
| **EBS** | Volume type; **GB provisioned per month**; IOPS (included for gp, provisioned for io); snapshots (per GB per month); outbound transfer (tiered). **Inbound is free.** |
| **RDS** | **Per hour**; engine, size, memory class; On-Demand or Reserved (1 or 3 years); **backup storage free up to 100% of your database storage** in the Region; extra storage; I/O requests; Single-AZ vs Multi-AZ; outbound transfer. |
| **CloudFront** | Different prices by geographic Region; **data transfer out** (volume discount); number of HTTP/HTTPS requests |

**Networking costs (simplified)**

- **Data IN to AWS is free.**
- Traffic **within the same AZ using private IPs is free**.
- Between AZs in the same Region: **$0.01/GB with private IPs**, **$0.02/GB with public or Elastic IPs**.
- **Between Regions: $0.02/GB**.
- Tips: **use private IPs** (cheaper, better performance); **use the same AZ** for maximum savings, at the cost of high availability.

**Savings Plans** (the easiest long-term commitment)

| Plan | Discount | Flexibility |
| --- | --- | --- |
| **EC2 Savings Plan** | **Up to 72%** | Locked to an **instance family in a Region** (e.g. M5); any AZ, size, OS, tenancy |
| **Compute Savings Plan** | **Up to 66%** | Any family, Region, size, OS; covers **EC2, Fargate, Lambda** |
| **Machine Learning Savings Plan** | — | **SageMaker** |

Commit to **$ per hour for 1 or 3 years**; set up from the **Cost Explorer** console.

**AWS Compute Optimizer**: uses **machine learning** on CloudWatch metrics to **recommend optimal (right-sized) resources**, finding over- or under-provisioned ones. Supports **EC2 instances, Auto Scaling groups, EBS volumes, Lambda functions**. Can **lower costs by up to 25%**; recommendations can be exported to S3.

**Billing and costing tools**

| Goal | Tool | Key facts |
| --- | --- | --- |
| **Estimate** | **Pricing Calculator** | calculator.aws: estimate the cost of a solution **before** building it |
| Track | **Billing Dashboard** | High-level overview of costs, free tier usage |
| Track | **Cost Allocation Tags** | Track costs in detail. **AWS-generated** tags start with **aws:** (e.g. aws:createdBy); **user-defined** tags start with **user:** |
| Track | **Tags + Resource Groups** | Organise resources (Name, Environment, Team...); create **Resource Groups** from shared tags; manage with **Tag Editor**. CloudFormation tags all stack resources the same way. |
| Track | **Cost and Usage Reports (CUR)** | **Most comprehensive** cost and usage dataset: hourly or daily line items, RI metadata, tags. Analyse with **Athena, Redshift or QuickSight**. |
| Track | **Cost Explorer** | **Visualise** costs over time; custom reports; monthly, hourly or resource-level detail; **choose a Savings Plan**; **forecast usage up to 12 months** |
| Monitor | **Billing Alarms** (CloudWatch) | Billing metric stored in **us-east-1**; covers **worldwide** costs; **actual** cost, not projected; a simple alarm |
| Monitor | **AWS Budgets** | Alerts when costs **exceed (or are forecast to exceed) a budget**. **4 types: Usage, Cost, Reservation, Savings Plans**. Tracks RI utilisation (EC2, ElastiCache, RDS, Redshift). **Up to 5 SNS notifications per budget**; same filters as Cost Explorer. |
| Monitor | **Cost Anomaly Detection** | **Machine learning** learns your spend pattern and flags **one-time spikes or continuous increases**, **no thresholds needed**; root-cause analysis; alerts or daily/weekly summaries via SNS |
| Monitor | **Service Quotas** | Notifies you when you're **close to a service quota** (e.g. Lambda concurrent executions); CloudWatch alarms; request an increase |

**AWS Trusted Advisor**

- **No installation**: a high-level **account assessment** with recommendations in **6 categories**: **Cost optimization, Performance, Security, Fault tolerance, Service limits, Operational excellence**.
- **Basic (and Developer)** plans: **core checks only** (7 per the slides). **Business-level plans and above: full set of checks + programmatic access via the AWS Support API**.

**AWS Support plans as taught in the slides** (still in many exam questions)

| Plan | Access | Response times | Extras |
| --- | --- | --- | --- |
| **Basic** (free) | 24x7 customer service, documentation, whitepapers, forums | — | **Core Trusted Advisor checks**; **Personal Health Dashboard** |
| **Developer** | **Business-hours email** to Cloud Support Associates; unlimited cases, 1 primary contact | General guidance < 24 business hrs; system impaired < 12 business hrs | — |
| **Business** (24/7) | **24x7 phone, email, chat** with Cloud Support **Engineers**; unlimited cases and contacts | + **Production system impaired < 4 hrs**; **production system down < 1 hr** | **Full Trusted Advisor + API**; Infrastructure Event Management (extra fee). For **production workloads**. |
| **Enterprise On-Ramp** (24/7) | All of Business | + **Business-critical system down < 30 min** | **Pool of TAMs**; Concierge Support Team (billing and account); Infrastructure Event Management, Well-Architected and Operations Reviews |
| **Enterprise** (24/7) | All of Business | + **Business-critical system down < 15 min** | **Designated TAM**; Concierge; IEM, Well-Architected and Ops Reviews; Incident Detection and Response (extra fee). For **mission-critical workloads**. |

**Update (web): new Support plans from 2 December 2025**

| New plan | Starting price | Critical-case response | TAM |
| --- | --- | --- | --- |
| **Basic** | Free | — | No |
| **Business Support+** | $29/month | 30 minutes | No |
| **Enterprise Support** | $5,000/month | 15 minutes | **Designated TAM** |
| **Unified Operations Support** | $50,000/month | 5 minutes | TAM + core team (domain engineer, billing specialist) |

- **Developer, Business (classic) and Enterprise On-Ramp** remain available to existing customers until **1 January 2027**, then retire (still offered in GovCloud).
- AWS hasn't said when exam questions will change. **Learn the slide plans** (Basic, Developer, Business, Enterprise On-Ramp, Enterprise) **and recognise the new ones.**

**Account best practices**

- Operate multiple accounts with **Organizations**; restrict them with **SCPs**; set up best-practice accounts with **Control Tower**.
- Use **tags and cost allocation tags** for management and billing.
- IAM: **MFA, least privilege, password policy, password rotation**.
- **Config** to record configurations and compliance; **CloudFormation** to deploy stacks across accounts and Regions.
- **Trusted Advisor** for insights; pick a **Support plan** that fits your needs.
- Send service and access logs to **S3 or CloudWatch Logs**; **CloudTrail** for API calls.
- **If your account is compromised**: **change the root password**, **delete and rotate all passwords and keys**, **contact AWS Support**.
- Let users launch admin-approved stacks with **Service Catalog**.

**Exam keywords → answer**

| If the question says... | Answer |
| --- | --- |
| Manage multiple accounts, one bill, shared volume discounts | **AWS Organizations** (consolidated billing) |
| Restrict what accounts in an organization can do | **Service Control Policies** |
| Set up a secure multi-account environment with best-practice guardrails | **Control Tower** |
| Share subnets / Transit Gateway with other accounts | **Resource Access Manager (RAM)** |
| Self-service portal of admin-approved products | **Service Catalog** |
| Estimate costs before deploying | **Pricing Calculator** |
| Visualise past costs and forecast future costs | **Cost Explorer** |
| Most detailed billing data, analyse with Athena | **Cost and Usage Reports** |
| Alert when spend exceeds or is forecast to exceed a set amount | **AWS Budgets** |
| Detect unusual spend automatically with ML | **Cost Anomaly Detection** |
| Right-size EC2, EBS, Lambda using ML | **Compute Optimizer** |
| Track costs by project or team | **Cost Allocation Tags** |
| Recommendations on cost, security, performance, fault tolerance, limits | **Trusted Advisor** |
| Alert when close to a service limit | **Service Quotas** |
| Cheapest plan with 24x7 phone support (slide answer) | **Business** (new lineup: **Business Support+**) |
| Designated Technical Account Manager | **Enterprise** |
| Pool of TAMs | **Enterprise On-Ramp** (old lineup) |
| < 15 min response for business-critical system down | **Enterprise** |
| Full Trusted Advisor checks | **Business** plan or higher |
| Data transfer into AWS costs? | **Free** |
| Account compromised: first steps | Change root password, rotate all keys, contact Support |

**Slide recap (billing tools)**: Compute Optimizer = recommends configurations to cut cost · Pricing Calculator = cost of services · Billing Dashboard = high-level overview · Cost Allocation Tags = detailed reports · Cost and Usage Reports = most comprehensive dataset · Cost Explorer = current usage and forecast · Billing Alarms = us-east-1, overall and per-service billing · Budgets = track usage, costs, RIs and alert · Savings Plans = save on long-term usage · Cost Anomaly Detection = unusual spend via ML · Service Quotas = alerts near quota limits.

Sources: course slides (Account Management, Billing & Support section), [AWS News Blog: new and enhanced AWS Support plans](https://aws.amazon.com/blogs/aws/new-and-enhanced-aws-support-plans-add-ai-capabilities-to-expert-guidance), [DEV Community: AWS Support plans changed](https://dev.to/thibaudlepan/aws-support-plans-changed-and-most-clf-c02-notes-have-not-5fll)
