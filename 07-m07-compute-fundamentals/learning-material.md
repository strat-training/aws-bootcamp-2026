# Module 7: Compute Fundamentals

What an EC2 instance is made of, how to expose a simple web page safely, and how a first-boot script and an IAM role replace manual setup and stored keys.

> **Welcome back!**
> EC2 is the service that gives you virtual servers, and the final checkpoint builds on it. Read this top to bottom on Day 7. After that, keep it handy: jump to **Instance Networking and Web Access** (section 2) or the **Glossary** (last page) when a page doesn't load. This material explains the ideas. Your brief and checklist ask you to apply them by launching a small instance and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 7, about 3.5 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. Instances are launched in one Region, so check the Console before you launch |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for m07](../00-best-practices/best-practices.md#m07-compute-fundamentals) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | EC2 Instances, AMIs and Instance Types | What an instance is, how to choose one, and its lifecycle | 7.1 |
| 2 | Instance Networking and Web Access | Public access, Security Group rules and status checks | 7.2 |
| 3 | User Data and Managed Access | Setting up a server at first boot, and access without SSH or stored keys | 7.3 |
| 4 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

You should be comfortable with VPCs, subnets, route tables and Security Groups from Module 6 before you start.

---

## 1. EC2 Instances, AMIs and Instance Types

**Amazon EC2 (Elastic Compute Cloud)** provides virtual servers, called **instances**, that you launch in minutes and pay for while they run. Common uses are web servers, application servers, batch jobs and development machines.

### What goes into an instance

| Piece | What it is |
|---|---|
| **AMI** (Amazon Machine Image) | The template an instance starts from: the operating system and any pre-installed software. AMIs are specific to a Region, so the same image has a different ID in each Region |
| **Instance type** | The hardware size: how much CPU, memory and network capacity. For example `t3.micro` |
| **Subnet and network** | Where the instance lives in your VPC (Module 6) |
| **Security Group** | The firewall rules for the instance |
| **EBS volume** | The instance's disk: network-attached block storage that holds the operating system and your data |

### Reading an instance type name

`t3.micro` has three parts: a **family** (`t`, a burstable general-purpose family), a **generation** (`3`) and a **size** (`micro`). Larger sizes in the same family have more CPU and memory. Families differ in what they emphasize: general purpose, compute-heavy, memory-heavy and so on.

### Choosing an AMI and instance type

For a small training web server, you weigh:

| Question | Why it matters |
|---|---|
| Is the AMI **approved and from a trusted source**? | An unknown image can carry unknown software |
| Does the AMI's operating system suit the **commands and script** you plan to use? | Package managers and paths differ between operating systems |
| Is the instance type **small enough** for the job and the budget? | Larger types cost more for every hour they run |
| Is the AMI available **in your Region**? | AMI IDs are Region-specific |

In this bootcamp your instructor tells you which AMI and instance type to use.

### The instance lifecycle

```mermaid
stateDiagram-v2
    state "shutting-down" as shutting
    [*] --> pending: launch
    pending --> running
    running --> stopping: stop
    stopping --> stopped
    stopped --> pending: start
    running --> shutting: terminate
    stopped --> shutting: terminate
    shutting --> terminated
    terminated --> [*]
```

| State | What it means | Billing and data |
|---|---|---|
| **pending** | Starting up | Not yet billed as running |
| **running** | Ready to use | Instance hours are billed |
| **stopping / stopped** | Shut down but kept | No instance-hour charge, but the **EBS volume still costs**, and a public address may change when it starts again |
| **shutting-down / terminated** | Deleted | The instance is gone. By default its root EBS volume is deleted with it |

> **Stop is not terminate**
> A stopped instance can be started again. A terminated instance can't be recovered. When you finish a lab, **terminate** the instance (unless your instructor designates it for reuse) so nothing keeps billing.

---

## 2. Instance Networking and Web Access

### What a web page needs

To reach a simple web server from a browser, the pieces from Module 6 all have to line up.

| Needed | Detail |
|---|---|
| A **public subnet** | A subnet with a route to an Internet Gateway |
| A **public IPv4 address** | Auto-assigned at launch when the subnet is set up for it |
| A **Security Group inbound rule** for the web traffic | HTTP is TCP port 80 |
| A **web server running** on the instance | Something has to be listening on port 80 |

### Security Group rules, again

| | Inbound rules | Outbound rules |
|---|---|---|
| Purpose | What may reach the instance | What the instance may reach |
| Default | Nothing allowed | Everything allowed |
| For the lab | Allow **HTTP (port 80)** so a browser can load the page | The default is fine |

Why is HTTP opened but SSH is not? A web page is **meant** to be seen by visitors, so its port has to be reachable. SSH (port 22) is an **administration** door. Opening it to the entire internet invites constant automated attacks. Keep it closed, and use managed access (section 3) when you need a shell.

### Status checks

After launch, EC2 runs two automatic **status checks** on every instance.

| Check | What it looks at |
|---|---|
| **System status check** | The AWS side: the underlying hardware and network |
| **Instance status check** | Your side: the operating system and its network configuration |

The Console shows **2/2 checks passed** when both succeed. A new instance needs a couple of minutes to pass, so wait before you test.

### Testing the page

Open the instance's **public IPv4 address** in a browser using `http://` (not `https://`), because the lab web server speaks HTTP only. If a browser adds `https://` automatically, edit the address.

### When the page doesn't load

The beginner troubleshooting guide lists these first checks for an EC2 website, after confirming your account and Region:

1. The **instance state and status checks**.
2. The **public IP address**, and that one was assigned.
3. The subnet's **route to the Internet Gateway**.
4. The Security Group's **inbound HTTP rule**.
5. The **User Data output**, to see whether the web server was installed and started.

Change one thing at a time, then retest.

---

## 3. User Data and Managed Access

### User Data

**User Data** is a script you give EC2 at launch. On supported images it runs **once, as root, the first time the instance boots**. It is how you set up a server without logging in, for example by installing a web server and writing a page.

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hello from my training server</h1>" > /var/www/html/index.html
```

*An illustration of the shape of a User Data script. The package manager and service names depend on the AMI. Use the script your instructor provides.*

| Fact | Detail |
|---|---|
| Starts with | A line such as `#!/bin/bash`, which says how to run the script |
| Runs | Once, at first boot, as root. It doesn't run again on a reboot by default |
| Size limit | 16 KB |
| Output | Written to a log on the instance, such as `/var/log/cloud-init-output.log`, which is where you look when it didn't work |
| Never put secrets in it | User Data can be read back from the instance |

### IAM roles for EC2

What if software on the instance needs to call an AWS service, such as reading an S3 bucket? You could put access keys on the instance, but then they sit on a disk where they can leak.

Instead, attach an **IAM role** to the instance (through an **instance profile**). The instance then receives **temporary credentials** automatically, renewed for it, from a local metadata service. No keys are stored, and the role's permissions policy limits what the instance can do. This applies the ideas from Module 2: roles, temporary credentials and least privilege.

### AWS Systems Manager Session Manager

**Session Manager** is a way to get a shell on an instance through the AWS Console or CLI, **without opening inbound SSH**.

| | Opening SSH | Session Manager |
|---|---|---|
| Inbound port 22 | Must be open | Not needed |
| Keys | You manage SSH key pairs | None. Access is controlled by IAM |
| Audit | Little or none | Sessions can be logged and appear in CloudTrail |

It needs the Systems Manager agent on the instance, an IAM role that allows Systems Manager to manage it, and a network path to the service. That is why it is the **preferred** way to reach an instance. In this bootcamp you only need to understand the idea, and your sandbox may not have it set up.

```mermaid
flowchart LR
    subgraph L["Launch"]
        direction TB
        AMI["AMI + instance type"] --> INST["<b>EC2 instance</b><br/>in a public subnet"]
        UD["<b>User Data</b><br/>first-boot script"] --> INST
        SGR["<b>Security Group</b><br/>inbound HTTP"] --> INST
        ROLE["<b>IAM role</b><br/>(optional)<br/>temporary credentials"] --> INST
    end
    INST --> WEB(["Web page on the<br/>public IP, port 80"])

    classDef in fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    class AMI,INST,UD,SGR,ROLE in
    style WEB fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    style L fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
```

---

## 4. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Select the approved AMI and a small instance type | Section 1 |
| 2 | Launch into the prepared public subnet or approved default VPC | Sections 1 and 2 |
| 3 | Configure a Security Group that permits HTTP, without opening SSH to the internet | Section 2 |
| 4 | Use the provided User Data script to install and start a web server | Section 3 |
| 5 | Wait for the status checks and test the page on the public address | Section 2 |
| 6 | Review the instance details, status checks and basic monitoring | Sections 1 and 2 |
| 7 | Terminate the instance after testing, unless told to keep it | Section 1, *The instance lifecycle* |
| Optional | Observe how an attached IAM role grants permissions without stored keys | Section 3 |

For your write-up, why HTTP is open but SSH is not, and why managed access is preferred, are the ideas most worth explaining in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

What is an AMI?

- A) A firewall that protects the instance
- B) The template an instance starts from, including its operating system and any pre-installed software
- C) The size of the instance's CPU
- D) The address an instance uses on the internet

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

An Amazon Machine Image is the template for launching an instance. The instance type sets the hardware size, and AMI IDs are specific to a Region.

</details>

### Question 2

You are finished with a lab instance and won't need it again. What should you do?

- A) Stop it, so it can't cost anything at all
- B) Leave it running in case you need it
- C) Terminate it, unless your instructor designated it for reuse
- D) Change its Region

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A stopped instance's disk still costs money. Terminating removes the instance (and, by default, its root disk) so nothing keeps billing.

</details>

### Question 3

Why is HTTP opened in the Security Group for the lab, while SSH is not opened to the entire internet?

- A) HTTP is encrypted and SSH is not
- B) SSH doesn't work on EC2
- C) The web page has to be reachable by visitors, whereas SSH is an administration door that should not be exposed to everyone
- D) Security Groups can only contain one rule

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

Opening a port to the world should be limited to what the exercise genuinely needs. Administrative access is better through managed access such as Session Manager.

</details>

### Question 4

When does a standard User Data script run?

- A) Once, at the instance's first boot, as root
- B) Every time you open the Console
- C) Every night at midnight
- D) Only when the instance is terminated

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

User Data is a first-boot script. If the web server isn't there, its output log is the place to look.

</details>

### Question 5

Why does attaching an IAM role to an instance remove the need for access keys on it?

- A) Roles give the instance a permanent password
- B) Roles disable the Security Group
- C) The instance can't make AWS calls at all
- D) The instance gets short-lived credentials automatically for the role, so no long-term keys are stored on its disk

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

The role's temporary credentials are delivered to the instance and renewed automatically, and the role's permissions limit what they can do.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [Get started with Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Run commands when you launch an EC2 instance with user data input](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Amazon EC2** | The AWS service that provides virtual servers |
| **Instance** | One virtual server |
| **AMI** | Amazon Machine Image, the template an instance starts from |
| **Instance type** | The hardware size of an instance, such as `t3.micro` |
| **EBS volume** | Network-attached block storage used as an instance's disk |
| **Instance lifecycle** | The states an instance moves through: pending, running, stopping, stopped, shutting-down and terminated |
| **Public IPv4 address** | The internet-facing address of an instance |
| **Security Group** | A stateful firewall attached to an instance |
| **Status checks** | Automatic system and instance health checks |
| **User Data** | A script that runs at an instance's first boot |
| **IAM role for EC2** | A role attached to an instance through an instance profile, giving it temporary credentials |
| **Session Manager** | A Systems Manager feature for shell access without opening SSH |
| **SSH** | A remote login protocol, port 22. Not opened to the entire internet here |
