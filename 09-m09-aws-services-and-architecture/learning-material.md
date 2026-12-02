# Module 9: AWS Services and Architecture Overview

What the commonly used AWS services are for, how they combine into a simple web application, and how to pick one by starting from the requirement.

> **Welcome back!**
> AWS has more than two hundred services, and nobody uses them all. This module is the map: what the common ones do and when a team reaches for each. Read this top to bottom on Day 8. After that, keep it handy: jump to the **comparison tables** or the **Glossary** (last page) whenever you need to place a service. This is a reading-and-thinking module. You won't create any of these services. Your brief asks you to explain them and make a recommendation in writing, in your own words.

| | |
|---|---|
| **Time** | Day 8, about 1.25 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. Nothing is provisioned in this module, but the same rule applies when you start building |
| **Brief** | `brief.md`: objective, written exercise and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for m09](../00-best-practices/best-practices.md#m09-aws-services-and-architecture-overview) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Data and Messaging Services | RDS, DynamoDB, SQS and SNS, and how to tell them apart | 9.1 |
| 2 | Delivery and Scaling Services | API Gateway, load balancing, Auto Scaling, Route 53 and CloudFront | 9.2 |
| 3 | Service Selection | Starting from the requirement, not the service | 9.3 |
| 4 | From Study to Lab | Which section to re-read for each exercise step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. Data and Messaging Services

### Amazon RDS: managed relational databases

**Amazon RDS (Relational Database Service)** runs a relational database for you, with engines such as MySQL, PostgreSQL, MariaDB, Oracle, SQL Server and Amazon Aurora. Data lives in **tables with rows and columns**, you query it with **SQL**, and the database enforces relationships and transactions. AWS handles the server, backups and patching, and can run a standby copy in a second Availability Zone (Multi-AZ).

*Typical fit:* applications with structured, related data, such as orders, customers and invoices, where you need joins and consistent transactions.

### Amazon DynamoDB: managed NoSQL

**Amazon DynamoDB** is a fully managed **NoSQL key-value and document** database. You store **items** in a table and look each one up by its **key**. There is no server to manage, and it scales to very large volumes with fast, predictable response times.

*Typical fit:* very large or fast-growing workloads with simple access patterns, such as session data, shopping carts, or user profiles looked up by ID.

| | **Amazon RDS** | **Amazon DynamoDB** |
|---|---|---|
| Data model | Relational tables with a fixed structure | Key-value and document items |
| Query language | SQL, including joins | Look up by key (and a limited set of queries) |
| Strength | Rich queries and relationships | Scale and speed for simple lookups |
| Scaling | Larger instance, read replicas | Scales automatically |
| Choose it when | Your data is related and you query it in many ways | You know your access pattern and need to scale |

> **There is no better one in general**
> The better fit depends on the data and how you read it. A team that needs ad hoc reports across related tables leans to a relational database. A team looking up items by ID at enormous scale leans to DynamoDB.

### Amazon SQS and Amazon SNS: messaging

Both move messages between parts of an application, but they work differently.

**Amazon SQS (Simple Queue Service)** is a **message queue**. A producer puts a message in the queue, and a consumer **pulls** it when it is ready and deletes it once handled. The queue holds the message until someone processes it. It **decouples** the two sides: the sender doesn't wait, and the receiver can fall behind or restart without losing work.

**Amazon SNS (Simple Notification Service)** is **publish/subscribe**. A publisher sends one message to a **topic**, and SNS **pushes** a copy to **every subscriber** right away: an email address, a Lambda function, a queue.

```mermaid
flowchart LR
    subgraph Q["SQS: queue (pull)"]
        direction LR
        P1["Producer"] --> QU[["<b>Queue</b><br/>holds messages"]] --> C1["Consumer<br/>pulls when ready"]
    end
    subgraph N["SNS: topic (push)"]
        direction LR
        P2["Publisher"] --> TO(["<b>Topic</b>"])
        TO --> S1["Subscriber 1"]
        TO --> S2["Subscriber 2"]
        TO --> S3["Subscriber 3"]
    end

    classDef n fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    class P1,QU,C1,P2,TO,S1,S2,S3 n
    style Q fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#2b5578
    style N fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#0f6f66
```

| | **Amazon SQS** | **Amazon SNS** |
|---|---|---|
| Model | A queue: messages wait to be fetched | Topic: messages are pushed to subscribers |
| Who receives | One consumer processes each message | Every subscriber gets a copy |
| If the receiver is busy or down | The message waits in the queue | Delivery depends on the subscriber type |
| Choose it when | You want to smooth out work or keep two components apart | You want to **notify** several recipients at once |

*Queue versus notification:* a queue holds **work to be done** that someone will pick up. A notification **tells people something happened**. They are often combined: one SNS topic can feed several SQS queues.

---

## 2. Delivery and Scaling Services

### Amazon API Gateway

**Amazon API Gateway** is a managed **front door for APIs**. It receives HTTP requests from clients, applies things like authentication and rate limits, and forwards them to a backend such as a Lambda function or a web service. It is how you expose backend code as a web API without running your own gateway.

### Elastic Load Balancing

**Elastic Load Balancing (ELB)** spreads incoming traffic across several targets, usually EC2 instances in different Availability Zones. It also runs **health checks** and stops sending traffic to a target that fails. An **Application Load Balancer (ALB)** works with HTTP and HTTPS traffic and can route by URL path or host name.

### Amazon EC2 Auto Scaling

**EC2 Auto Scaling** keeps the right number of EC2 instances running. You define an **Auto Scaling group** with a minimum, a desired and a maximum size, and a template that says how to launch an instance. Policies add instances when demand rises and remove them when it falls, and unhealthy instances are replaced.

### The load balancer and the Auto Scaling group together

The load balancer decides **where traffic goes**. The Auto Scaling group decides **how many instances exist**. Together they give a web application that survives an instance failing and grows with traffic.

```mermaid
flowchart TB
    U(["Users"]) --> R53["<b>Route 53</b><br/>finds the address<br/>for the domain name"]
    R53 --> CF["<b>CloudFront</b><br/>caches content close to users"]
    CF --> ALB["<b>Application Load Balancer</b><br/>spreads requests, checks health"]
    subgraph ASG["Auto Scaling group: adds and removes instances"]
        direction LR
        subgraph AZ1["Availability Zone A"]
            E1["EC2 instance"]
        end
        subgraph AZ2["Availability Zone B"]
            E2["EC2 instance"]
        end
    end
    ALB --> E1
    ALB --> E2
    E1 --> DB[("<b>Database</b><br/>for example RDS")]
    E2 --> DB

    classDef n fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    classDef f fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    class U,E1,E2,DB n
    class R53,CF,ALB f
    style ASG fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#2b5578
    style AZ1 fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style AZ2 fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
```

### Amazon Route 53 and Amazon CloudFront: in front of the application

| Service | What it does | Where it sits |
|---|---|---|
| **Amazon Route 53** | **DNS**: turns a domain name such as `example.com` into an address. It can also register domains and route users by rules, such as to the nearest or a healthy endpoint | The first step, before any traffic reaches the application |
| **Amazon CloudFront** | A **content delivery network**: caches copies of content at edge locations close to users, so pages load faster and your origin handles less traffic | In front of the application or website, such as an S3 bucket (Module 4) or a load balancer |

A visitor types a name, **Route 53** resolves it, the request goes to a **CloudFront** edge location that may answer from its cache, and anything it doesn't have continues to the **origin**.

---

## 3. Service Selection

### Start with the requirement, not the service

It is tempting to choose a service you already know. A better habit is to **write the requirement first** and then ask which service fits it. These questions help:

| Question | Why it matters |
|---|---|
| What kind of data is it, and how will it be read? | Related data and flexible queries point one way. Simple lookups at scale point another |
| Does the sender need an answer straight away? | Direct calls suit immediate answers. A queue suits "do this later" |
| Who needs to hear about it, and how many? | One consumer, or many recipients |
| Is traffic steady or does it spike? | It affects scaling and whether you want managed capacity |
| Where are the users, and how fast must it feel? | Distance and caching point to a content delivery network |
| How much do you want to run yourself? | Managed services trade control for less operational work |

### A starting map

| If the requirement is... | A likely candidate |
|---|---|
| Structured, related data queried with SQL | Amazon RDS |
| Key-based lookups at very large scale | Amazon DynamoDB |
| Decouple two components, so work waits until it is picked up | Amazon SQS |
| Tell several recipients that something happened | Amazon SNS |
| Offer a managed web API in front of backend code | Amazon API Gateway |
| Spread web traffic and survive an instance failure | Elastic Load Balancing |
| Adjust the number of servers to demand | EC2 Auto Scaling |
| Map a domain name to an application | Amazon Route 53 |
| Serve content fast to users around the world | Amazon CloudFront |

A "likely candidate" is a starting point. A real design also looks at cost, skills and constraints.

> **Why this module provisions nothing**
> Load balancers, NAT gateways, RDS databases and multi-AZ setups cost money while they run, and you don't need to build them to understand them. They are covered by explanation only.

---

## 4. From Study to Lab

Use this table when you start the written exercise in your brief. It points to the section to re-read. It doesn't give you the answers.

| Exercise step | What you do | Re-read |
|---|---|---|
| 1 | Match a workload requirement to a likely service | Section 3 |
| 2 | Compare RDS and DynamoDB at a basic use-case level | Section 1 |
| 3 | Compare SQS and SNS using the queue-versus-notification scenario | Section 1 |
| 4 | Explain how an ALB and an Auto Scaling group support a web application | Section 2 |
| 5 | Describe how Route 53 and CloudFront can sit in front of an application | Section 2 |

Because this stage has no console output, your written answers are the evidence, so write them in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

A team stores orders, customers and invoices that are related to each other and wants to query them with SQL, including joins. Which service is the more natural fit?

- A) Amazon DynamoDB
- B) Amazon SNS
- C) Amazon CloudFront
- D) Amazon RDS

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

RDS provides managed relational databases with SQL, joins and transactions. DynamoDB suits key-based lookups at very large scale.

</details>

### Question 2

What is the main difference between SQS and SNS?

- A) SQS holds messages in a queue until a consumer pulls them, while SNS pushes each message to every subscriber of a topic
- B) SQS only works with email, SNS only with queues
- C) SQS is a database and SNS is a cache
- D) There is no difference

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

A queue holds work to be picked up. A topic notifies all its subscribers. They are often combined, with one SNS topic feeding several SQS queues.

</details>

### Question 3

Which statement describes the roles of a load balancer and an Auto Scaling group correctly?

- A) The Auto Scaling group translates domain names, and the load balancer caches content
- B) The load balancer decides where traffic goes, and the Auto Scaling group decides how many instances exist
- C) Both only store files
- D) The load balancer creates databases, and the Auto Scaling group sends email

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

The load balancer distributes requests across healthy targets. The Auto Scaling group adds, removes and replaces instances to match demand.

</details>

### Question 4

A site's visitors are spread around the world and the pages should load quickly. Which service caches content close to them?

- A) Amazon SQS
- B) Amazon CloudFront
- C) Amazon RDS
- D) AWS Auto Scaling

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

CloudFront is a content delivery network that caches copies at edge locations. Route 53 resolves the domain name before the request reaches it.

</details>

### Question 5

What is the best first step when choosing a service for a new requirement?

- A) Choose the service you used last time
- B) Choose the most expensive option
- C) Start provisioning and see what happens
- D) Write down the requirement and ask what it needs, such as the kind of data, who consumes it and how traffic behaves

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

Requirement first, service second. The questions about data, consumers, scale and location narrow the choice.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [What is Amazon RDS?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [What is Amazon DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [What is Amazon SQS?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [What is Amazon SNS?](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [What is Amazon API Gateway?](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [What is Elastic Load Balancing?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [What is Amazon EC2 Auto Scaling?](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [What is Amazon Route 53?](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [What is Amazon CloudFront?](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Amazon RDS** | A managed relational database service that you query with SQL |
| **Amazon DynamoDB** | A managed NoSQL key-value and document database |
| **Relational / NoSQL** | Structured tables with relationships, versus flexible items looked up by key |
| **Amazon SQS** | A message queue where consumers pull messages |
| **Amazon SNS** | A publish/subscribe service that pushes messages to subscribers |
| **Decoupling** | Keeping two parts of a system independent, so one can slow or fail without breaking the other |
| **Amazon API Gateway** | A managed front door for APIs |
| **Elastic Load Balancing** | A service that spreads traffic across healthy targets |
| **Application Load Balancer (ALB)** | A load balancer for HTTP and HTTPS traffic |
| **EC2 Auto Scaling** | A service that adds and removes instances to match demand |
| **Auto Scaling group** | A set of EC2 instances managed together, with a minimum, desired and maximum size |
| **Amazon Route 53** | The AWS DNS and domain routing service |
| **DNS** | The system that turns domain names into addresses |
| **Amazon CloudFront** | A content delivery network that caches content at edge locations |
| **Origin** | The place CloudFront fetches content from, such as a bucket or a load balancer |
