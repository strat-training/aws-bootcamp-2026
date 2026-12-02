# Module 10: Infrastructure as Code and CloudFormation Fundamentals

Describing infrastructure in a file, how a CloudFormation template is put together, what happens to a stack when you create, update and delete it, and where to look when it fails.

> **Welcome back!**
> Until now you built things by clicking in the Console. This module shows the alternative that teams rely on: write down what you want, and let a tool build it. The final checkpoint is built on this. Read it top to bottom on Day 8. After that, keep it handy: jump to **Template Anatomy** (section 2), the **Stack Lifecycle** (section 3) or the **Glossary** (last page) as you work. This material explains the ideas. Your brief and checklist ask you to apply them with a small starter stack and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 8, about 4.0 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. A stack and its resources live in one Region, so check the Console before you create the stack |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Next** | Checkpoint 3, One-Click Infrastructure: the final checkpoint that builds on this module |
| **Best practices** | [Habits for m10](../00-best-practices/best-practices.md#m10-infrastructure-as-code-and-cloudformation-fundamentals) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Infrastructure as Code and YAML Basics | Why describe infrastructure in a file, and how to read YAML | 10.1 |
| 2 | Template Anatomy and Resources | The sections of a template, logical IDs, types and how resources link | 10.2 |
| 3 | Stack Lifecycle | What happens when you create, update and delete a stack | 10.3 |
| 4 | Troubleshooting, Change Sets and Drift Detection | Where to look when a stack fails, and how to preview a change | 10.4 |
| 5 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. Infrastructure as Code and YAML Basics

**Infrastructure as Code (IaC)** means describing your infrastructure in a text file that a tool reads and turns into real resources. **AWS CloudFormation** is AWS's own IaC service. You write a **template**, CloudFormation creates the resources, and the group of resources it manages together is called a **stack**.

### Console clicking versus a template

| | Creating it by hand in the Console | Describing it in a template |
|---|---|---|
| Repeatability | Hard to repeat exactly | The same file gives the same result every time |
| Speed at scale | Slow, one environment at a time | Create many copies in minutes |
| History | Little or none | The file can live in version control with full history |
| Review | Changes happen immediately | A change can be reviewed before it is made |
| Documentation | Separate and often out of date | The template *is* the description |
| Clean-up | You must remember everything you made | Delete the stack and its resources go with it |

CloudFormation is **declarative**: you describe the **end result** you want, and it works out what to create, change or delete to get there.

### YAML in five minutes

CloudFormation templates are written in **YAML** (or JSON). YAML is plain text where **structure comes from indentation**.

```yaml
# a comment
name: training-bucket          # a key and a value
owner:                         # a key whose value is a nested mapping
  team: platform
  region: ap-southeast-1
tags:                          # a key whose value is a list
  - bootcamp
  - sandbox
```

| Concept | What it looks like | Notes |
|---|---|---|
| **Mapping** (key-value) | `key: value` | A space is required after the colon |
| **Nesting** | Indent the children under the key | Use **spaces**, never tabs. Be consistent |
| **List** | Lines that start with `- ` | Each dash is one item |
| **Comment** | `# text` | Ignored by the parser |

The most common YAML mistakes are a **tab character**, **inconsistent indentation** and a **missing space after a colon**. Because indentation is the structure, a line that is one space off can change the meaning or break the file.

---

## 2. Template Anatomy and Resources

A template is divided into top-level **sections**.

| Section | Required? | What it does |
|---|---|---|
| `AWSTemplateFormatVersion` | No | The template format version. Usually `"2010-09-09"` |
| `Description` | No | A short text describing the template |
| **`Parameters`** | No | Values you supply when you create or update the stack, so one template can be reused |
| **`Resources`** | **Yes** | The AWS resources to create. Every template needs at least one |
| **`Outputs`** | No | Values the stack reports afterwards, such as a name or an address |

Others, such as `Mappings` and `Conditions`, exist but aren't needed at this level.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: A small example that creates one S3 bucket

Parameters:
  Environment:
    Type: String
    Default: training
    Description: A label added to the bucket as a tag

Resources:
  ExampleBucket:
    Type: AWS::S3::Bucket
    Properties:
      Tags:
        - Key: Environment
          Value: !Ref Environment

Outputs:
  BucketName:
    Description: The name CloudFormation generated for the bucket
    Value: !Ref ExampleBucket
```

*An illustration. The templates your instructor provides will be different.*

### Anatomy of a resource

Each entry in `Resources` has the same three parts:

| Part | In the example | What it is |
|---|---|---|
| **Logical ID** | `ExampleBucket` | The name you give the resource **inside the template**. Letters and numbers only, unique in the template. Other parts of the template use it to refer to the resource |
| **Type** | `AWS::S3::Bucket` | What kind of resource it is, written `AWS::<Service>::<Resource>` |
| **Properties** | `Tags: ...` | The settings for that resource. Each type has its own list in the AWS documentation |

The **logical ID** is a name in your template. The real resource gets a separate **physical ID**, such as the generated bucket name. If you leave out a name property, CloudFormation generates one, which also avoids name clashes.

### Intrinsic functions (an introduction)

**Intrinsic functions** are built-in helpers you use inside a template. You only need to recognize the common ones.

| Function | What it does | Example idea |
|---|---|---|
| **`!Ref`** | Returns the value of a **parameter**, or the main identifier of a **resource** (for a bucket, its name) | Use a parameter's value, or point to another resource |
| **`!GetAtt`** | Returns a specific **attribute** of a resource | Get a resource's ARN |
| **`!Sub`** | Substitutes `${...}` placeholders inside a string | Build a text value from a parameter and the stack name |

There are also **pseudo parameters** such as `AWS::Region`, `AWS::AccountId` and `AWS::StackName` that CloudFormation fills in for you. You don't need to memorize any of these.

### Dependencies and creation order

When one resource refers to another with `!Ref` or `!GetAtt`, CloudFormation sees a **dependency**: the first resource needs the second to exist. It builds a map of these links and then:

- creates a resource **only after** the resources it depends on;
- creates **independent** resources **at the same time**;
- on delete, works in **reverse order**.

You can state a dependency yourself with `DependsOn` when there is no reference to show it.

```mermaid
flowchart LR
    SG["<b>SecurityGroup</b><br/>(no dependencies)"] -- "referenced by" --> EC["<b>WebServer</b><br/>uses !Ref SecurityGroup"]
    P["<b>Parameter</b><br/>a value you supply"] -- "referenced by" --> EC
    EC -- "referenced by" --> O["<b>Output</b><br/>reports a value"]

    style SG fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
    style EC fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
    style P fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style O fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
```

*Creation follows the arrows: the Security Group is created before the server that refers to it.*

---

## 3. Stack Lifecycle

A **stack** is the unit CloudFormation manages. You create, update and delete the stack, and CloudFormation creates, changes and removes its resources.

```mermaid
stateDiagram-v2
    [*] --> CREATE_IN_PROGRESS: create stack
    CREATE_IN_PROGRESS --> CREATE_COMPLETE: all resources created
    CREATE_IN_PROGRESS --> ROLLBACK_COMPLETE: a resource failed, rolled back
    CREATE_COMPLETE --> UPDATE_IN_PROGRESS: update
    UPDATE_IN_PROGRESS --> UPDATE_COMPLETE: success
    UPDATE_IN_PROGRESS --> UPDATE_ROLLBACK_COMPLETE: failed, reverted
    UPDATE_COMPLETE --> DELETE_IN_PROGRESS: delete
    CREATE_COMPLETE --> DELETE_IN_PROGRESS: delete
    DELETE_IN_PROGRESS --> DELETE_COMPLETE: all resources removed
    DELETE_IN_PROGRESS --> DELETE_FAILED: a resource couldn't be removed
```

### What happens at each step

| Action | What CloudFormation does | Watch for |
|---|---|---|
| **Create** | Reads the template, creates the resources in dependency order, and reports the stack status | If a resource fails, the stack **rolls back** and removes what it created. A stack that rolled back on creation (`ROLLBACK_COMPLETE`) can't be updated. Delete it and try again |
| **Update** | Compares the new template or parameters with the current state and changes **only what differs** | Some changes happen in place, some cause a brief interruption, and some **replace** the resource with a new one |
| **Delete** | Deletes the resources the stack created, in reverse order | A resource that can't be deleted, such as an S3 bucket that still holds objects, stops the delete (`DELETE_FAILED`) |

### Updates: in place or replaced

For each property, the AWS documentation says how a change takes effect:

| Update behaviour | Meaning |
|---|---|
| **No interruption** | Changed in place, with the resource staying available. For example, changing a tag |
| **Some interruption** | Changed in place but with a short disruption |
| **Replacement** | A new resource is created, and the old one is deleted. The physical ID changes |

Replacement is the one to look out for, because it can lose data held in the old resource.

### Where to look: the stack's tabs

The stack's page in the Console shows what happened:

| Tab | What it shows |
|---|---|
| **Events** | A timeline of every action, with the resource's logical ID, the status and a **status reason** |
| **Resources** | Each resource the stack created, with its logical ID, type and physical ID |
| **Outputs** | The values the template reports |
| **Parameters** | The values the stack was created or updated with |
| **Template** | The template that was used |

---

## 4. Troubleshooting, Change Sets and Drift Detection

### When a stack fails

Start from the stack's **Events** tab:

1. **Find the first failure.** Events are listed newest first, so scroll down to the earliest event whose status ends in `FAILED`. Later events, such as "resource creation cancelled", are usually the consequences.
2. **Read the status reason.** It often names the cause directly.
3. **Check the usual suspects:** parameter values, template syntax and indentation, a name that is already taken, and permissions.
4. **Change one thing, retry,** and record the symptom, the cause and the fix.

> **This is the troubleshooting order again**
> Confirm the account and Region first, then the identity and permissions, then the template's names and settings, and then read the stack's own events. The Events tab is the "service records" step for CloudFormation.

### Change Sets (concept)

A **Change Set** lets you **preview** what an update would do before you run it.

```mermaid
flowchart LR
    T["<b>Edited template</b><br/>or new parameter values"] --> CS["<b>Create a Change Set</b>"] --> R{"<b>Review it</b><br/>Add, Modify, Remove?<br/>Replacement?"}
    R -- "looks right" --> X["<b>Execute</b><br/>the update"]
    R -- "not what I meant" --> D["<b>Delete</b><br/>the Change Set"]

    style T fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style CS fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style R fill:#FFF8EF,stroke:#f0a040,stroke-width:2px,color:#14304d
    style X fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
    style D fill:#FFFFFF,stroke:#86a3bb,stroke-width:2px,color:#14304d
```

The Change Set lists, for each resource, whether it will be **added**, **modified** or **removed**, and whether it will be **replaced**. That is why it is safer than updating blind: you can catch an unexpected replacement or deletion before anything changes.

### Drift detection (concept)

Someone may change a resource by hand in the Console after the stack created it. That makes the real resource **drift** from the template. **Drift detection** compares each resource's actual settings with the template and reports the stack as **IN_SYNC** or **DRIFTED**. It is another reason to change infrastructure through the template and not by hand.

You only need to recognize Change Sets and drift detection in this module.

---

## 5. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Open a short YAML template and identify its Parameters, Resources and Outputs | Sections 1 and 2 |
| 2 | Review a sample bucket resource and identify its logical ID and type | Section 2, *Anatomy of a resource* |
| 3 | Deploy the small starter template as a stack | Section 3 |
| 4 | Review the stack status and events | Sections 3 and 4 |
| 5 | Change a simple parameter or tag, update the stack and observe | Section 3, *Updates* |
| 6 | Delete the stack and confirm its resources are removed | Section 3 |

For your write-up, what happens at each of create, update and delete, and where to look to see what happened, are the ideas most worth explaining in your own words. The final checkpoint, `cp3`, uses the same skills with a larger starter template.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

What does describing infrastructure in a CloudFormation template give a team that creating it by hand does not?

- A) A repeatable, reviewable description that can be kept in version control and used to create the same resources again
- B) Free AWS usage
- C) The ability to skip Security Groups
- D) A guarantee that nothing can ever fail

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

A template is repeatable, reviewable and versionable. Resources still cost money while they exist, and things can still fail.

</details>

### Question 2

In a template, what is a resource's **logical ID**?

- A) The ID AWS assigns to the real resource
- B) The name you give the resource inside the template, which other parts of the template can refer to
- C) The account ID
- D) The resource type, such as `AWS::S3::Bucket`

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

The logical ID is the template's name for the resource. The **type** says what it is, and the **physical ID** is the name or ID of the real resource.

</details>

### Question 3

One resource in a template refers to another with `!Ref`. How does CloudFormation use that?

- A) It ignores the reference
- B) It treats it as a dependency and creates the referenced resource first
- C) It creates both resources in a random order
- D) It deletes the referenced resource

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

References create dependencies. CloudFormation creates resources in dependency order, creates independent ones at the same time, and deletes in reverse.

</details>

### Question 4

A stack's creation fails. Where do you look first?

- A) The stack's Events tab, to find the first resource failure and read its status reason
- B) The Route 53 hosted zone
- C) The bucket's lifecycle rules
- D) The IAM user list

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

The Events tab is a timeline with a status reason for each step. Find the earliest `FAILED` event, because later ones are often just consequences.

</details>

### Question 5

Why is a Change Set safer than updating a stack blind?

- A) It makes the update free
- B) It skips the stack's Events
- C) It automatically fixes errors
- D) It shows which resources will be added, modified, removed or replaced before anything changes

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

A Change Set is a preview. You can spot an unexpected replacement or removal and decide whether to execute it or delete it.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [CloudFormation template anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)
- [EC2 instance configuration examples for CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/quickref-ec2-instance-config.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Infrastructure as Code (IaC)** | Describing infrastructure in a repeatable, version-controlled file |
| **CloudFormation** | The AWS service that turns a template into resources |
| **Declarative** | Describing the end result you want, not the steps to get there |
| **YAML** | A plain-text format where structure comes from indentation |
| **Template** | The file that describes the resources of a stack |
| **Stack** | The set of resources CloudFormation creates, updates and deletes together |
| **Parameters / Resources / Outputs** | The sections for input values, the resources to create and the values reported afterwards |
| **Logical ID** | The name of a resource inside the template |
| **Resource type** | What kind of resource it is, such as `AWS::S3::Bucket` |
| **Physical ID** | The identifier of the real resource that was created |
| **`!Ref` / `!GetAtt` / `!Sub`** | Intrinsic functions that return a value, return an attribute, or substitute into a string |
| **Dependency** | A resource that needs another to exist first |
| **Stack Events** | The timeline of what CloudFormation did, with status reasons |
| **Rollback** | Undoing a failed create or update to return to a stable state |
| **Change Set** | A preview of what an update would add, modify, remove or replace |
| **Drift detection** | Comparing the real resources with the template to find manual changes |
