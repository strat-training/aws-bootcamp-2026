# Module 8: Monitoring and Operations

How to see what your resources are doing, how an alarm reaches a person, how to find out who did what in an account, and the order to check things when something breaks.

> **Welcome back!**
> Building something is half the job. The other half is knowing whether it works and finding out why it doesn't. Read this top to bottom on Day 8. After that, keep it handy: jump to **The Troubleshooting Order** (section 3) or the **Glossary** (last page) whenever something misbehaves. This material explains the ideas. Your brief and checklist ask you to apply them using metrics, logs, an alarm and Event history, and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 8, about 1.5 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. Metrics, logs, alarms and Event history are all per Region, so check the Console before you look |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for m08](../00-best-practices/best-practices.md#m08-monitoring-and-operations) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | CloudWatch Metrics, Logs and Alarms | Three tools, and the different question each one answers | 8.1 |
| 2 | SNS Notifications and CloudTrail Event History | How an alarm reaches a person, and how to see who did what | 8.2 |
| 3 | The Troubleshooting Order | The order to check things, and the first check for three common problems | 8.3 |
| 4 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. CloudWatch Metrics, Logs and Alarms

**Amazon CloudWatch** is AWS's monitoring service. Three of its parts matter here, and they answer different questions.

| Tool | What it holds | The question it answers |
|---|---|---|
| **Metrics** | Numbers measured over time | *How is it doing?* For example, how busy is this instance? |
| **Logs** | Text records written by services and applications | *What happened, in detail?* |
| **Alarms** | A watch on one metric with a threshold | *Tell me when it crosses the line.* |

### Metrics

A **metric** is a series of numbers recorded over time, such as an instance's **CPU utilization** (the percentage of its processing capacity in use). Each metric belongs to a namespace (for EC2, `AWS/EC2`), has a name, and is split by dimensions, such as the instance ID.

| Fact | Detail |
|---|---|
| EC2 default metrics | CPU utilization, network traffic, disk activity and status checks |
| Granularity | EC2 **basic monitoring** reports every 5 minutes. **Detailed monitoring** reports every minute and costs extra |
| What is *not* there by default | Memory and disk-space usage. Those need an agent on the instance |

Reading a metric chart tells you *what the numbers did* and *when*, which is how you notice a sudden spike or a flat line.

### Logs

**CloudWatch Logs** stores log records from services such as Lambda and from applications.

| Term | What it is |
|---|---|
| **Log event** | One record, with a timestamp and a message |
| **Log stream** | A sequence of events from one source, such as one run of a function |
| **Log group** | A collection of streams that share settings, such as retention. Lambda names its group `/aws/lambda/<function-name>` |

Log groups keep data **forever by default**, and stored logs are billed, so set a retention period and remove log groups you no longer need.

### Alarms

A **CloudWatch alarm** watches **one metric** and compares it with a **threshold** over a period of time.

| State | Meaning |
|---|---|
| **OK** | The metric is within the threshold |
| **ALARM** | The metric has crossed the threshold |
| **INSUFFICIENT_DATA** | There isn't enough data yet, for example right after the alarm was created |

An alarm can run an **action** when it changes state, most often sending a notification (next section). Your instructor provides the threshold for the lab.

### Which one do you reach for?

| You want to... | Use |
|---|---|
| See how busy an instance is, or whether traffic dropped | A **metric** |
| Find the error message a function printed | A **log** record |
| Be told when CPU stays above a limit | An **alarm** |

---

## 2. SNS Notifications and CloudTrail Event History

### Amazon SNS

**Amazon Simple Notification Service (SNS)** sends messages to many recipients using a **publish/subscribe** model.

| Term | What it is |
|---|---|
| **Topic** | A named channel that messages are published to |
| **Publisher** | Whatever sends a message to the topic, such as a CloudWatch alarm |
| **Subscription** | A recipient attached to the topic, such as an email address, a Lambda function or an HTTP endpoint |

Subscribers are sent every message published to the topic. An email subscription has to be **confirmed** by the person before it receives anything.

```mermaid
flowchart LR
    M[("<b>Metric</b><br/>CPU utilization")] --> AL{"<b>Alarm</b><br/>crosses the<br/>threshold"}
    AL -- "state changes to ALARM" --> T["<b>SNS topic</b>"]
    T --> E["Email<br/>subscriber"]
    T --> L["Other subscribers<br/>(for example Lambda)"]

    style M fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style AL fill:#FFF8EF,stroke:#f0a040,stroke-width:2px,color:#14304d
    style T fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    style E fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
    style L fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
```

*An alarm doesn't contact a person directly. It publishes to a topic, and the topic delivers to its subscribers.*

### AWS CloudTrail Event history

**AWS CloudTrail** records the **API calls** made in your account: who did what, when, and from where. These are called **management events** when they manage resources, such as creating a bucket or launching an instance.

**Event history** is the part you can use right away, with nothing to set up:

| Fact | Detail |
|---|---|
| What it shows | The **last 90 days** of management events in the account, **per Region** |
| What each event says | The event name, who made the call, the time, the source IP address and the resource |
| How to use it | View it in the Console and filter by event name, user name, resource type and more |
| Delay | Events can take a few minutes to appear |
| Global services | Events for global services such as IAM are recorded in **US East (N. Virginia)**, so look there if you can't find one |
| Longer history | A **trail** keeps events beyond 90 days and in your own bucket. You don't need one for this module |

### CloudWatch or CloudTrail?

They look at different things, so use the right one for the question.

| | CloudWatch | CloudTrail |
|---|---|---|
| Focus | How a resource is **performing**, and what it **reports** | Who **did what** to your account |
| Examples | CPU utilization, a function's log, an alarm | "Who created this bucket?", "When was this role changed?" |
| Typical question | Why is it slow or failing? | Who changed it, and when? |

---

## 3. The Troubleshooting Order

The goal is a repeatable habit, not memorizing error messages. Work down this list and stop when you find the cause.

| Step | Check | Typical question |
|---|---|---|
| 1 | **Account and Region** | Am I looking in the right account and Region? |
| 2 | **Identity and permissions** | Who am I acting as, and is that allowed? |
| 3 | **Resource name and configuration** | Is the name, ID or setting exactly right? |
| 4 | **Network path and Security Group** | If it is a connection problem, can traffic reach it? |
| 5 | **Service status, metrics, logs or events** | What do the service's own records say? |
| 6 | **Change one thing at a time and retest** | Did that single change fix it? |
| 7 | **Record the symptom, cause and fix** | Could I explain it to someone next time? |

```mermaid
flowchart LR
    S(["Something<br/>fails"]) --> A["1. Account<br/>and Region"] --> I["2. Identity and<br/>permissions"] --> R["3. Resource name<br/>and configuration"] --> N["4. Network path<br/>and Security Group"] --> O["5. Status, metrics,<br/>logs, events"] --> C["6. Change one thing<br/>and retest"] --> W(["7. Record it"])

    classDef step fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    class A,I,R,N,O,C step
    style S fill:#FDECEC,stroke:#b94040,stroke-width:2px,color:#b94040
    style W fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
```

> **Why does the order matter?**
> It goes from the cheapest and most common mistakes to the more detailed ones. Jumping straight to the logs wastes time if you were simply in the wrong Region. And changing several things at once means you never learn which one fixed it.

### Three scenarios and their first checks

The beginner troubleshooting guide gives these starting points. In each, confirm the account and Region first.

| Scenario | First checks |
|---|---|
| **An S3 request returns AccessDenied** | The bucket name, the object key, the identity's permissions, the bucket policy, and whether you are using the expected account |
| **An EC2 web page doesn't load** | The instance state and status checks, the public IP, the subnet's route to the Internet Gateway, public IP assignment, the Security Group's HTTP rule, and the User Data output |
| **A CloudFormation resource fails** | Open the stack's **Events** tab, find the **first** resource failure, and read its status reason. Then check the parameter values and the template syntax |

---

## 4. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Review EC2 monitoring metrics and identify CPU utilization | Section 1, *Metrics* |
| 2 | Open CloudWatch Logs for the prepared sample | Section 1, *Logs* |
| 3 | Create or inspect a basic alarm with the provided threshold | Section 1, *Alarms* |
| 4 | Open CloudTrail Event history and find a recent lab action | Section 2 |
| 5 | Work through the three troubleshooting scenarios | Section 3 |
| Optional | Review how an SNS topic notifies a subscriber | Section 2, *Amazon SNS* |

For your write-up, where to look for metrics, logs and management events, and the order of the troubleshooting checks, are the ideas most worth explaining in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

Which tool would you open to see how busy an EC2 instance's processor has been over the past few hours?

- A) CloudTrail Event history
- B) A CloudWatch metric (CPU utilization)
- C) An SNS topic
- D) The VPC route table

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

Metrics are numbers over time. CPU utilization is one of the default EC2 metrics.

</details>

### Question 2

A CloudWatch alarm is in the state `INSUFFICIENT_DATA`. What does that most likely mean?

- A) The metric has crossed the threshold
- B) The metric is perfectly normal
- C) The alarm has been deleted
- D) There isn't yet enough data to decide, for example right after it was created

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

`OK` and `ALARM` describe the metric against the threshold. `INSUFFICIENT_DATA` means the alarm can't judge yet.

</details>

### Question 3

How does a CloudWatch alarm usually get a message to a person?

- A) It publishes to an SNS topic, and the topic delivers to its subscribers, such as an email address
- B) It writes to the person's computer directly
- C) It edits the person's IAM policy
- D) It creates a new Region

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

The alarm's action publishes to an SNS topic. Subscribers to the topic, such as a confirmed email address, receive the notification.

</details>

### Question 4

You want to know who created an S3 bucket in the account yesterday. Where do you look?

- A) CloudWatch metrics
- B) CloudTrail Event history
- C) The bucket's versioning settings
- D) EC2 status checks

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

CloudTrail records API calls, such as `CreateBucket`, with who made them and when. Event history shows the last 90 days of management events.

</details>

### Question 5

An S3 request returns AccessDenied. Following the troubleshooting order, what do you confirm first?

- A) That a CloudFormation stack exists
- B) The size of the EC2 instance
- C) That you are in the expected account and Region, then the identity's permissions, bucket name, object key and bucket policy
- D) That an alarm has been created

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

The order moves from account and Region to identity and permissions, and then to the resource's name and configuration. Change one thing at a time and retest.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [Using Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html)
- [Viewing CloudTrail events in the console (Event history)](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-console.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Amazon CloudWatch** | The AWS monitoring service for metrics, logs and alarms |
| **Metric** | A series of numbers recorded over time, such as CPU utilization |
| **CPU utilization** | The percentage of an instance's processing capacity in use |
| **Basic monitoring** | EC2's default metrics, reported every 5 minutes |
| **CloudWatch Logs** | The service that stores log records |
| **Log group / log stream / log event** | A collection of streams, a sequence of records from one source, and one record |
| **Alarm** | A watch on a metric that changes state when a threshold is crossed |
| **ALARM / OK / INSUFFICIENT_DATA** | The three states of an alarm |
| **Threshold** | The value a metric is compared against |
| **Amazon SNS** | A publish/subscribe messaging service |
| **Topic / subscription** | A channel messages are published to, and a recipient attached to it |
| **AWS CloudTrail** | The service that records API calls made in an account |
| **Event history** | The last 90 days of management events, per Region, with nothing to set up |
| **Management event** | An API call that manages resources, such as creating a bucket |
| **Troubleshooting order** | Account and Region, identity, resource configuration, network, then service records |
