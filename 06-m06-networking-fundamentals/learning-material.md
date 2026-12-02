# Module 6: Networking Fundamentals

Where your resources live in a network, what makes a subnet "public", and the two firewalls that decide what can reach an instance.

> **Welcome back!**
> Every EC2 instance, and many other services, live inside a network you control. Read this top to bottom on Day 7. After that, keep it handy: jump to **Public Subnets, Route Tables and Internet Gateways** (section 2) or the **Glossary** (last page) when a connection doesn't work. This material explains the ideas. Your brief and checklist ask you to apply them by inspecting a prepared network and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 7, about 3.25 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. A VPC belongs to one Region, so check the Console before you look |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for m06](../00-best-practices/best-practices.md#m06-networking-fundamentals) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | VPCs, CIDR Ranges and Subnets | Your private network, how address ranges work, and how subnets relate to Availability Zones | 6.1 |
| 2 | Public Subnets, Route Tables and Internet Gateways | What makes a subnet public, and how traffic finds its way out | 6.2 |
| 3 | Security Groups, NACLs and Out-of-Scope Concepts | Two kinds of firewall, and the concepts to recognize but not build | 6.3 |
| 4 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. VPCs, CIDR Ranges and Subnets

A **Virtual Private Cloud (VPC)** is your own logically isolated network inside AWS. It belongs to one account and one Region, and you decide its address range. Most Regions also give each account a **default VPC** so you can launch something right away.

### CIDR: choosing the address range

A VPC's size comes from its **CIDR range** (Classless Inter-Domain Routing). It is written as an address plus a prefix length, like `10.0.0.0/16`.

- An IPv4 address has 32 bits.
- The number after the slash says how many of those bits are **fixed**. The rest are free to use for addresses.
- A **smaller** prefix number means a **larger** network.

| CIDR | Addresses | Typical use |
|---|---|---|
| `/16` | 65,536 | A whole VPC |
| `/20` | 4,096 | A large subnet |
| `/24` | 256 | A common subnet size |
| `/28` | 16 | A very small subnet |

VPC ranges normally come from the **private address ranges**: `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. The CIDR range **decides how many addresses your VPC has**, and what its subnets can be carved from. A VPC IPv4 range can be between `/16` and `/28`.

### Subnets and Availability Zones

A **subnet** is a slice of the VPC's range. A subnet lives in **exactly one Availability Zone**, while a VPC spans all the AZs of its Region.

```mermaid
flowchart TB
    subgraph VPC["VPC 10.0.0.0/16, Region: ap-southeast-1"]
        direction LR
        subgraph AZA["Availability Zone A"]
            S1["<b>Subnet</b><br/>10.0.1.0/24"]
        end
        subgraph AZB["Availability Zone B"]
            S2["<b>Subnet</b><br/>10.0.2.0/24"]
        end
    end

    style VPC fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style AZA fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style AZB fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style S1 fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style S2 fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
```

*Each subnet's range is a part of the VPC's range, and the subnet sits in one AZ.*

| Fact | Detail |
|---|---|
| Subnet range | Must fit inside the VPC range and must not overlap other subnets |
| AWS reserves 5 addresses in each subnet | So a `/24` subnet has 251 usable addresses, not 256 |
| Placement | When you launch an instance you choose its subnet, which also decides its AZ |

---

## 2. Public Subnets, Route Tables and Internet Gateways

### Route tables

A **route table** is a list of rules that says where network traffic is sent. Each route has a **destination** (an address range) and a **target** (where to send it). Every subnet is associated with one route table.

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Traffic inside the VPC stays inside the VPC. Every route table has this |
| `0.0.0.0/0` | Internet Gateway | Everything else goes to the internet. This is the **default route** |

The most specific matching route wins, so traffic for the VPC's own range uses the `local` route even though `0.0.0.0/0` also matches it.

### Internet Gateways

An **Internet Gateway (IGW)** is the door between a VPC and the internet. You **attach** it to a VPC, and it is horizontally scaled and managed by AWS, so there is nothing to size or patch.

### What makes a subnet public?

A subnet is **public** when its route table has a route to an Internet Gateway, such as `0.0.0.0/0` to the IGW. A subnet without that route is **private**. Being public isn't a setting on the subnet itself. It comes from the route.

For an instance in a public subnet to be reachable from the internet, **all of these** have to be true:

| Needed | Why |
|---|---|
| The VPC has an **Internet Gateway attached** | It is the way in and out |
| The subnet's route table has a **default route to the IGW** | Traffic needs somewhere to go |
| The instance has a **public IPv4 address** | The IGW translates between the public address and the instance's private one |
| The **Security Group** allows the traffic | Next section |
| The **network ACL** allows the traffic | Next section |

```mermaid
flowchart LR
    NET(["Internet"]) <--> IGW["<b>Internet Gateway</b><br/>attached to the VPC"]
    subgraph VPC["VPC"]
        direction LR
        RT["<b>Route table</b><br/>local<br/>0.0.0.0/0 to IGW"]
        subgraph PUB["Public subnet"]
            I["<b>EC2 instance</b><br/>public IPv4 address"]
        end
    end
    IGW <--> RT
    RT --- PUB

    style NET fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style IGW fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    style RT fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style I fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style VPC fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style PUB fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#0f6f66
```

### When an instance can't be reached

Follow the order from the troubleshooting guide, moving from the cheap, common causes to the more detailed ones:

1. Is the **account and Region** right, and is the instance **running** with its status checks passed?
2. Does it have a **public IP address**?
3. Does its subnet's route table have a **route to the Internet Gateway**?
4. Does the **Security Group** have an inbound rule for the traffic?
5. Is there anything wrong **inside** the instance, such as the application not starting?

Change one thing at a time, and retest after each.

---

## 3. Security Groups, NACLs and Out-of-Scope Concepts

Two kinds of firewall filter traffic in a VPC. They work at different levels and treat return traffic differently.

### Security Groups

A **Security Group** is a virtual firewall attached to an instance (more exactly, to its network interface).

- It is **stateful**: if a request is allowed in, the response is **automatically** allowed out, and the other way around.
- It has **allow rules only**. Anything not allowed is denied.
- A new Security Group allows **no inbound traffic** and **all outbound traffic** by default.
- An **inbound rule** has a protocol, a port and a **source**. A source can be an address range or another Security Group. For example, HTTP is TCP port 80.
- You can attach several Security Groups to one instance, and their rules add up.

### Network ACLs (NACLs)

A **network ACL** is a firewall at the **subnet** boundary.

- It is **stateless**: it doesn't remember a request, so return traffic must be allowed by its own rule.
- It has **allow and deny rules**, numbered and checked from the lowest number up. The first match applies.
- The default NACL allows all traffic in and out. You rarely need to change it for beginner work.

| | Security Group | Network ACL |
|---|---|---|
| Applies to | An instance (network interface) | A whole subnet |
| Rule types | Allow only | Allow and deny |
| Return traffic | Allowed automatically (**stateful**) | Needs its own rule (**stateless**) |
| Rule order | All rules evaluated together | Numbered, first match wins |
| Default | Deny all inbound, allow all outbound | Default NACL allows all |

```mermaid
flowchart LR
    T(["Traffic from<br/>the internet"]) --> IGW["Internet<br/>Gateway"] --> RT["Route<br/>table"] --> NACL["<b>Network ACL</b><br/>subnet level<br/>stateless"] --> SG["<b>Security Group</b><br/>instance level<br/>stateful"] --> I["EC2<br/>instance"]

    classDef step fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    classDef fw fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    class T,IGW,RT,I step
    class NACL,SG fw
```

*Traffic has to pass every layer on its way in.*

### Concepts to recognize, not build

These appear in real architectures. You don't create them in this bootcamp.

| Concept | In one line |
|---|---|
| **Private subnet** | A subnet with no route to an Internet Gateway, used for resources that shouldn't be reachable from the internet |
| **NAT Gateway** | Lets resources in a private subnet start connections to the internet without being reachable from it. It is billed by the hour, so it is avoided in this bootcamp |
| **VPC endpoint** | A private connection from your VPC to an AWS service such as S3, without going over the internet |

Also out of scope: VPC peering, Transit Gateway, VPN and complex NACL designs.

---

## 4. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Inspect the prepared VPC and identify its CIDR range | Section 1, *CIDR* |
| 2 | Identify a subnet and its Availability Zone | Section 1, *Subnets and Availability Zones* |
| 3 | Inspect the route table and locate the route to the Internet Gateway | Section 2 |
| 4 | Inspect a Security Group and identify an inbound HTTP rule | Section 3 |
| Optional | Create a simple VPC with a public subnet and Internet Gateway, if allowed | Sections 1 and 2 |

For your write-up, how an instance receives network connectivity, and the first place to look when a connection fails (section 2), are the ideas most worth explaining in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

A VPC has the CIDR range `10.0.0.0/16`. What does the range decide?

- A) The Region the VPC lives in
- B) The number of Availability Zones
- C) How much the VPC costs per hour
- D) The pool of private IP addresses available to the VPC and its subnets

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

The CIDR range is the address space of the VPC. Subnets are carved out of it. A `/16` has 65,536 addresses.

</details>

### Question 2

How is a subnet related to an Availability Zone?

- A) A subnet lives in exactly one Availability Zone
- B) A subnet spans every Availability Zone in the Region
- C) A subnet has nothing to do with Availability Zones
- D) A subnet can live in any number of Regions

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

A VPC spans the Region's AZs, but each subnet is in one AZ. To use two AZs, create a subnet in each.

</details>

### Question 3

What makes a subnet public?

- A) Its name contains the word "public"
- B) It has the most addresses
- C) Its route table has a route to an Internet Gateway
- D) It was created first

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A subnet is public when its route table sends internet-bound traffic (`0.0.0.0/0`) to an Internet Gateway. The name doesn't matter.

</details>

### Question 4

Which statement correctly compares a Security Group with a network ACL?

- A) Both are stateless and apply to the whole VPC
- B) A Security Group is stateful and attached to an instance. A network ACL is stateless and applies to a subnet
- C) A network ACL is stateful and attached to an instance. A Security Group is stateless
- D) They are the same thing with different names

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

Security Groups remember connections, so return traffic is allowed automatically. Network ACLs don't, so return traffic needs its own rule.

</details>

### Question 5

An instance in a public subnet doesn't answer a web request. The instance is running and has a public IP address. Which check comes next?

- A) The route table has a route to the Internet Gateway, and the Security Group allows inbound HTTP
- B) Whether versioning is enabled
- C) Which Region the Pricing Calculator uses
- D) Whether an IAM user exists

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

After the account, Region, instance state and public address, check the network path: the route to the Internet Gateway and then the Security Group's inbound rule.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **VPC** | Virtual Private Cloud: your own isolated network in one AWS Region |
| **CIDR range** | An address range written as an address and prefix length, such as `10.0.0.0/16` |
| **Subnet** | A slice of a VPC's range that lives in one Availability Zone |
| **Route table** | A set of rules that says where traffic goes |
| **Default route** | The route for all other traffic, `0.0.0.0/0` |
| **Internet Gateway (IGW)** | The VPC component that connects it to the internet |
| **Public subnet** | A subnet whose route table has a route to an Internet Gateway |
| **Private subnet** | A subnet with no route to an Internet Gateway |
| **Security Group** | A stateful, allow-only firewall attached to an instance |
| **Network ACL (NACL)** | A stateless firewall with allow and deny rules at the subnet boundary |
| **Stateful / stateless** | Whether the firewall remembers a connection and allows its return traffic automatically |
| **NAT Gateway** | Lets private resources start connections to the internet without being reachable from it |
| **VPC endpoint** | A private connection between a VPC and an AWS service |
