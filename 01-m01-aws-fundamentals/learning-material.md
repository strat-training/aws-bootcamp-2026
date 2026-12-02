# Module 1: AWS Fundamentals

The cloud in plain words, where your resources live, who is responsible for what, how to sign in and check who you are, and how to keep a sandbox safe and cheap.

> **Welcome to the bootcamp!**
> This course is self-paced, so this material is your lecture. Read it top to bottom on Day 2 to get the big picture. After that, keep it handy: jump to the **Troubleshooting Order** (section 5) or the **Glossary** (last page) whenever you need a refresher. You don't need to memorize anything. This material explains the ideas. Your brief and checklist ask you to apply them in the sandbox and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 2, about 6.75 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`** |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for every day](../00-best-practices/best-practices.md#habits-for-every-day): read this first, before you create anything |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Cloud Computing and the AWS Global Footprint | What the cloud is, the service models, and Regions, Availability Zones and Edge Locations | 1.1 |
| 2 | Accounts and the Shared Responsibility Model | What an AWS account is and where AWS's job ends and yours begins | 1.2 |
| 3 | Console, CloudShell and the AWS CLI | Three ways to work with AWS, and how to check who you are | 1.3 |
| 4 | Pricing, Budgets, Tags and Cleanup | What costs money, where to see spend, and how to leave nothing behind | 1.4 |
| 5 | The Troubleshooting Order | The seven-step habit you will reuse in every module | All |
| 6 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. Cloud Computing and the AWS Global Footprint

**Cloud computing** means renting IT resources (servers, storage, databases, networking) over the internet, on demand, and paying only for what you use. Instead of buying and running your own hardware, you ask the provider for what you need, use it, and release it.

### Why teams move to the cloud

| Benefit | What it means |
|---|---|
| On demand | Resources are ready in minutes, not weeks |
| Pay as you go | You are billed for use, so idle resources are the thing to avoid |
| Elastic | You can grow or shrink capacity as demand changes |
| Global | You can place workloads close to your users around the world |
| Managed | The provider runs the data centers, power and hardware |

Typical AWS use cases include hosting websites and applications, storing and backing up files, running databases, analyzing data, and recovering from disasters.

### Service models: IaaS, PaaS and SaaS

The models differ in how much **you** manage and how much the provider manages.

| Model | You manage | The provider manages | AWS example |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | Operating system, runtime, application, data | Hardware, networking, virtualization | Amazon EC2 |
| **PaaS** (Platform as a Service) | Application and data | Operating system, runtime, scaling | AWS Elastic Beanstalk |
| **SaaS** (Software as a Service) | Your own use of the software | Everything else | Web email or an online CRM (AWS offers a few, such as Amazon Connect) |

> **A quick rule**
> The further down the list, the less you manage and the less control you have. Most of this bootcamp sits at the IaaS and managed-service end.

### Regions, Availability Zones and Edge Locations

The **AWS global infrastructure** is built from three pieces.

| Piece | What it is | Example |
|---|---|---|
| **Region** | A separate geographic area that contains several Availability Zones | Asia Pacific (Singapore), `ap-southeast-1` |
| **Availability Zone (AZ)** | One or more data centers inside a Region, with independent power and networking, connected to the other AZs by fast links | `ap-southeast-1a` (Singapore has three AZs) |
| **Edge Location** | A site close to users that caches content and answers DNS queries, used by services such as Amazon CloudFront and Amazon Route 53 | Many cities worldwide |

```mermaid
flowchart LR
    U(["Users"])
    E["<b>Edge Locations</b><br/>cache content and<br/>answer DNS close to users"]
    subgraph R["Region: Asia Pacific (Singapore) ap-southeast-1"]
        direction LR
        subgraph A["Availability Zone A"]
            DA["Data center(s)"]
        end
        subgraph B["Availability Zone B"]
            DB["Data center(s)"]
        end
        subgraph C["Availability Zone C"]
            DC["Data center(s)"]
        end
    end
    U --> E --> R

    classDef blue fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    classDef teal fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    class DA,DB,DC blue
    class E teal
    style R fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style A fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style B fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style C fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
```

*Spreading a workload over more than one AZ keeps it running if one AZ has a problem. Regions are independent of each other.*

### Why the Region matters every day

Most AWS resources belong to **one Region**. The Console shows you only the resources of the Region you have selected. If you create a resource in one Region and then look in another, it will seem to have vanished, even though nothing is wrong.

| Scope | Examples | What to remember |
|---|---|---|
| **Global** | IAM, Amazon Route 53, Amazon CloudFront | Not tied to one Region, so the Console shows "Global" |
| **Regional** | Amazon S3 buckets, Lambda functions, CloudFormation stacks, VPCs | Created in, and visible from, one Region |
| **Zonal** | EC2 instances, subnets | Live in one AZ inside a Region |

> **Region also affects price and availability**
> The same service can cost a different amount in a different Region, and not every service or feature is available in every Region. This is one reason the whole bootcamp stays in one Region.

---

## 2. Accounts and the Shared Responsibility Model

### The AWS account

An **AWS account** is the container for your AWS resources and the boundary around them. It is identified by a 12-digit **account ID**. Everything you create belongs to exactly one account, and by default one account cannot see or use another account's resources.

| What the account gives you | Why it matters |
|---|---|
| A security boundary | Identities and resources in one account are separate from another account's |
| A billing boundary | Charges are collected per account |
| A place to organize resources | Accounts, Regions and tags are the main ways of keeping resources tidy |

Many companies use several accounts (for example development, testing and production) and group them with **AWS Organizations**. In this bootcamp you work in training **sandbox accounts** that your instructor provides, never in a personal or production account.

> **The root user**
> Every account has a **root user** with unrestricted access. It is used only for a few account-level tasks, protected with multi-factor authentication, and never shared. In this bootcamp you will not use root credentials at all.

### The Shared Responsibility Model

Security in AWS is shared. AWS describes the split as security **of** the cloud and security **in** the cloud.

| | AWS is responsible for... | You are responsible for... |
|---|---|---|
| **Security of the cloud** | The physical data centers, hardware, the global network and the software that runs the services | |
| **Security in the cloud** | | Your data, who can access it (identities and permissions), how services are configured, and the guest operating system of anything you launch |

The line moves with the service:

| Service | AWS manages | You manage |
|---|---|---|
| Amazon EC2 | Hardware and the virtualization layer | The operating system, patches, firewall rules (Security Groups), your application and data |
| Amazon S3 | The storage infrastructure and durability | Who can read and write your buckets, public access settings, what you store |
| AWS IAM | The IAM service itself | Every user, role and policy you create |

A good test: *if you could change it in the Console, it is probably your responsibility.*

---

## 3. Console, CloudShell and the AWS CLI

There are three everyday ways to work with AWS. They all call the same AWS APIs underneath.

| Tool | What it is | Good for |
|---|---|---|
| **AWS Management Console** | The web interface in your browser | Exploring, learning, and one-off tasks |
| **AWS CloudShell** | A browser-based shell opened from the Console, already signed in as you, with the AWS CLI installed | Quick commands with nothing to install |
| **AWS CLI** | A command-line tool: `aws <service> <command> [options]` | Repeatable commands and scripts |

### What the Console tells you at a glance

The top navigation bar shows the **Region** you are working in (a drop-down), and your signed-in identity and **account** (in the account menu). Looking at these two before you create anything takes a second and prevents most early mistakes.

### CloudShell

CloudShell opens a terminal in the Region currently selected in the Console, using the same credentials you used to sign in. You don't install or configure anything. Commands default to that Region.

### Signing in: IAM Identity Center

Many organizations sign people in with **AWS IAM Identity Center**. You sign in through a portal, choose an account and a role, and receive **temporary credentials** that expire. This is why you don't need, and must not create, long-term access keys. If you use the CLI on your own computer, the CLI can sign in with the same method through a named profile. Your instructor tells you which sign-in method your sandbox uses.

### Who am I? `aws sts get-caller-identity`

This command asks AWS Security Token Service (STS) which identity your commands are using. It changes nothing and is safe to run at any time.

```json
{
    "UserId": "AROAEXAMPLEID:your.name",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/ExampleRole/your.name"
}
```

*Example values only. Yours will differ.*

| Field | What it tells you |
|---|---|
| `Account` | The 12-digit ID of the account your commands will act on |
| `Arn` | The Amazon Resource Name of your identity: who you are, and what kind of identity it is |
| `UserId` | A unique ID for the identity |

An **ARN** has a fixed shape, `arn:partition:service:region:account-id:resource`. In the example above, `assumed-role` tells you the identity is a **role** that was assumed, not an IAM user. Some ARNs leave the Region or account blank because that service doesn't use it.

### Check three things before you create anything

```mermaid
flowchart LR
    A["<b>Account</b><br/>Is this the sandbox<br/>I was assigned?"]
    R["<b>Region</b><br/>Is it Asia Pacific<br/>(Singapore)?"]
    I["<b>Identity</b><br/>Which role or user<br/>am I acting as?"]
    C(["Create<br/>the resource"])
    A --> R --> I --> C

    classDef step fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    class A,R,I step
    style C fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
```

Resources created in the wrong account, in the wrong Region or as the wrong identity are hard to find later, can cost money, and can break an exercise in a confusing way.

---

## 4. Pricing, Budgets, Tags and Cleanup

### How AWS pricing works

AWS is **pay as you go**: you pay for what you use, and the price depends on the service, the amount, and the Region. For a small training sandbox, these are the usual sources of charges:

| Source | Why it can surprise you |
|---|---|
| Running compute (such as EC2) | It is billed for as long as it runs, even if nobody uses it |
| Public IPv4 addresses | They are billed by the hour |
| Data transfer | Data going out to the internet is charged, and data between Regions can be |
| Requests | Services such as S3 charge for the number of requests |
| Storage and logs | Stored objects, volumes and log data accumulate over time |

> **Pricing changes**
> Prices vary by Region and AWS updates them. Use the AWS Pricing Calculator and the service's own pricing page for current numbers, not a memorized figure.

### Where to see and control spend

| Tool | What it does |
|---|---|
| **Billing and Cost Management** console | Your bills and cost information |
| **Cost Explorer** | Charts and breakdowns of past and forecast spend |
| **AWS Budgets** | Lets you set a cost or usage amount and alerts you when actual or forecast spend crosses it |
| **AWS Pricing Calculator** | Estimates the cost of an architecture before you build it |

What you can see in a sandbox depends on the permissions you were given. Part of your task is to find where cost information is displayed for yours.

### Tags

A **tag** is a key-value label you attach to a resource, for example `Project = bootcamp`. Tags help you find, group and clean up resources, and, once activated as cost allocation tags in billing, group costs. Pick a small consistent set of keys and use them every time.

### Cleanup is part of the job

The cheapest resource is one that no longer exists.

| Habit | Why |
|---|---|
| Delete what you no longer need at the end of every lab | Idle resources still cost money |
| Empty an S3 bucket before deleting it | A bucket that still holds objects cannot be deleted |
| Remember the extras | Logs, alarms, event settings and snapshots can outlive the resource that made them |
| Follow the instructor's instruction | Some resources are kept for later stages on purpose |

```mermaid
flowchart LR
    C["<b>Check</b><br/>account, Region,<br/>identity"] --> B["<b>Build</b><br/>small, approved<br/>sizes only"] --> T["<b>Tag</b><br/>label what<br/>you create"] --> U["<b>Test</b><br/>confirm it<br/>works"] --> D["<b>Clean up</b><br/>remove what<br/>you don't need"]
    D -.-> C

    classDef step fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    class C,B,T,U,D step
```

---

## 5. The Troubleshooting Order

When something doesn't work, the goal is a repeatable habit, not memorizing error messages. This is the order the whole bootcamp uses.

| Step | Check | Typical question |
|---|---|---|
| 1 | **Account and Region** | Am I in the account and Region I think I am? |
| 2 | **Identity and permissions** | Who am I acting as, and is that identity allowed to do this? |
| 3 | **Resource name and configuration** | Is the name, ID or setting exactly right? |
| 4 | **Network path and Security Group** | If it is a connection problem, can the traffic get there? |
| 5 | **Service status, metrics, logs or events** | What do the service's own records say? |
| 6 | **Change one thing at a time and retest** | Did that single change fix it? |
| 7 | **Record the symptom, the cause and the fix** | Could I explain this to someone else next time? |

> **Why this order?**
> It goes from the cheapest, most common mistakes (wrong account or Region) to the more detailed ones. Changing several things at once means you never learn which one mattered.

---

## 6. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Sign in and locate the account and Region | Section 3 |
| 2 | Open CloudShell and run the identity check | Section 3 |
| 3 | Identify the account ID and ARN in the output | Section 3 |
| 4 | Change the Console Region, observe, and switch back to Singapore | Section 1 |
| 5 | Find where budget or cost information is displayed | Section 4 |

For your write-up, the account boundary and the Shared Responsibility Model (section 2) and the troubleshooting order (section 5) are the ideas most worth explaining in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

You create an S3 bucket while the Console is set to one Region, then switch the Console to another Region and can't see the bucket. What is the most likely explanation?

- A) The bucket was deleted when you changed Region
- B) The Console shows the resources of the selected Region, and the bucket is in the other Region
- C) Buckets can only be seen by the root user
- D) Changing Region logs you out of your account

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

Most resources belong to one Region, and the Console lists only the selected Region's resources. Nothing was deleted. Switching back shows the bucket again.

</details>

### Question 2

Which statement about the Shared Responsibility Model is correct?

- A) AWS is responsible for who can access your S3 buckets
- B) You are responsible for the physical security of AWS data centers
- C) AWS is responsible for the security of the cloud, and you are responsible for security in the cloud, such as your permissions and data
- D) Responsibility is the same for every service

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

AWS secures the infrastructure that runs the services. You secure what you put in and configure in your account, such as identities, permissions and data. The exact split varies by service.

</details>

### Question 3

What does `aws sts get-caller-identity` do?

- A) Creates a new IAM user for you
- B) Lists every resource in your account
- C) Switches the CLI to another Region
- D) Returns the account ID, ARN and user ID of the identity your commands are using, without changing anything

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

It is a read-only identity check. It tells you which account and which identity a command will act on, which is why you run it before creating anything.

</details>

### Question 4

Why shouldn't you create long-term access keys for the sandbox?

- A) AWS does not allow access keys
- B) They don't expire, so if they leak they stay usable until someone finds and removes them. Temporary credentials expire on their own
- C) They only work in the Singapore Region
- D) They make the Console slower

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

Long-term keys are easy to leak and hard to track. Temporary credentials, such as those from IAM Identity Center or an assumed role, expire automatically.

</details>

### Question 5

You finish a lab that created an S3 bucket with files in it. What should you do first when cleaning up?

- A) Delete the bucket straight away, because AWS removes the objects too
- B) Leave it, because empty and full buckets cost the same
- C) Empty the bucket, then delete it
- D) Change the Region and delete it from there

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A bucket that still contains objects can't be deleted. Empty it first, then delete it, unless your instructor tells you to keep it for a later stage.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [AWS CLI with IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Amazon EC2 on-demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Cloud computing** | Renting IT resources over the internet, on demand, and paying for what you use |
| **IaaS / PaaS / SaaS** | Service models that differ in how much you manage: infrastructure, a platform, or finished software |
| **Region** | A separate geographic area that contains several Availability Zones |
| **Availability Zone (AZ)** | One or more data centers in a Region with independent power and networking |
| **Edge Location** | A site close to users that caches content and answers DNS queries |
| **AWS account** | The container and security and billing boundary for your resources, identified by a 12-digit account ID |
| **Root user** | The all-powerful identity of an account, not used for everyday work |
| **Shared Responsibility Model** | The split between AWS (security of the cloud) and you (security in the cloud) |
| **AWS Management Console** | The web interface for AWS |
| **AWS CloudShell** | A browser-based shell, signed in as you, with the AWS CLI installed |
| **AWS CLI** | The command-line tool for AWS |
| **IAM Identity Center** | A sign-in service that gives you temporary credentials for the accounts and roles you are assigned |
| **ARN** | Amazon Resource Name, the unique identifier of an AWS resource or identity |
| **Tag** | A key-value label attached to a resource |
| **Budget** | A cost or usage threshold that raises an alert when crossed |
