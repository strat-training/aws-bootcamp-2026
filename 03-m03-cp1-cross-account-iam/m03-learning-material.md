# Module 3: Cross-Account IAM Access

How an identity in one AWS account gets scoped access to a resource in another account, without creating permanent users there, and what to check first when it is denied.

> **Draft.** This material follows the draft `m03-brief.md`, which the trainer hasn't approved yet, so it may change.

> **Welcome back!**
> This is the study part of Day 4. It prepares you for the checkpoint that follows, where you build the access yourself. Read it top to bottom first, then keep it handy: jump to **Role Trust and AssumeRole** (section 2) or the **Glossary** (last page) while you work. This material explains the ideas. Your brief and checklist ask you to apply them and explain them in your own words.

| | |
|---|---|
| **Time** | Day 4, study part, about 2.0 hours. The checkpoint follows |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`** |
| **Brief** | `m03-brief.md`: objective, lab and deliverable |
| **Checklist** | `m03-tasks.md` (research tasks until the draft is approved) |
| **Next** | `cp1-brief.md`: the checkpoint that builds on this module |
| **Best practices** | The [daily habits](../00-best-practices/best-practices.md#habits-for-every-day) and the [IAM habits](../00-best-practices/best-practices.md#m02-iam-fundamentals), which cp1 leans on |

Your trainer hands over the brief, checklist and checkpoint for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Cross-Account Access Architecture | The two accounts, the elements of the flow, and why a role is used instead of permanent users | 3.1 |
| 2 | Role Trust and AssumeRole | The two sides that must agree before a role can be assumed | 3.2 |
| 3 | Cross-Account S3 Access and AccessDenied | How the role's permissions scope S3 access, and the first checks when access is denied | 3.3 |
| 4 | Reading the AWS Tutorial | How to get the most from the cross-account tutorial | 3.2 |
| 5 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

You should be comfortable with the trust policy and permissions policy from Module 2 before you start.

---

## 1. Cross-Account Access Architecture

Companies use many AWS accounts. A common situation: a development team works in one account, and the data or services they need live in another, for example a shared services account. The two accounts are separate boundaries, so by default neither can use the other's resources.

### The two accounts

| | Source account | Destination account |
|---|---|---|
| Also called | Originating or development account | Shared services account |
| What lives there | The **source identity**, the one that needs access | The **destination role** and the **S3 bucket** it may reach |
| Who decides what? | It decides who in *its* account may try to assume the role | It decides who is trusted and what the role may do |

### Why a role and not permanent users?

The platform team could create IAM users in the destination account for every developer. A role is better:

| With permanent users in the destination account | With a role the source identity assumes |
|---|---|
| Long-term credentials to store, rotate and eventually leak | Only temporary credentials that expire on their own |
| One more set of users to create, track and remove | No new users: access is granted to an existing identity |
| Access has to be removed user by user | The role's trust and permissions are controlled in one place |
| Activity is tied to a long-lived identity | Each session is traceable to the identity that assumed the role |

### The flow

```mermaid
flowchart LR
    subgraph A["Account A: source"]
        direction TB
        DEV["<b>Source identity</b><br/>(developer role)"]
        SRC["<b>Source-side permission</b><br/>allows sts:AssumeRole<br/>on the destination role"]
    end
    STS["<b>AWS STS</b><br/>AssumeRole"]
    subgraph B["Account B: destination"]
        direction TB
        ROLE["<b>Destination role</b><br/>trust policy +<br/>permissions policy"]
        S3[("<b>S3 bucket</b><br/>approved data")]
    end
    DEV -- "1. asks to assume" --> STS
    STS -- "2. temporary credentials" --> DEV
    DEV -. "3. acts as the role" .-> ROLE
    ROLE -- "4. scoped S3 access" --> S3

    classDef a fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    classDef b fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
    class DEV,SRC,STS a
    class ROLE,S3 b
    style A fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#2b5578
    style B fill:#F1F7F6,stroke:#0f766e,stroke-width:2px,color:#0f6f66
```

*A simplified view of the flow in the checkpoint's reference architecture. The numbers show the order of events.*

| Element | What it is | Account |
|---|---|---|
| **Source identity** | The role or user that needs access | Source |
| **Source-side permission** | An identity-based permission that lets the source identity ask to assume that one role | Source |
| **AssumeRole and temporary credentials** | The request to STS and the short-lived credentials it returns | Between the two |
| **Destination role** | The role with a trust policy and a limited permissions policy | Destination |
| **S3 bucket** | The approved data the role is allowed to reach | Destination |

---

## 2. Role Trust and AssumeRole

For a source identity to assume a role in another account, **both accounts have to agree**. If either side is missing, the request is denied.

| Side | Account | What it must say | Where it lives |
|---|---|---|---|
| **Trust** | Destination | "This principal is allowed to assume this role" | The role's **trust policy** |
| **Permission to ask** | Source | "This identity is allowed to call `sts:AssumeRole` on that exact role" | An **identity-based policy** on the source identity |

> **Why two sides?**
> Inside one account, an Allow in either the identity's policy or the resource's policy can be enough. Across accounts, neither account may be left out: the destination must say it trusts you, and your own account must say you may ask. This is a security feature, not a quirk.

### The trust policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<SOURCE-ACCOUNT-ID>:role/<SOURCE-ROLE-NAME>" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

*The shape of a trust policy with placeholders. Your checkpoint's starter files show the real structure you work from.*

| Part | What it means |
|---|---|
| `Principal` | The **trusted principal**: who is allowed to assume the role. Naming one specific role is narrower than naming a whole account |
| `Action` | `sts:AssumeRole`, the API call that requests the role's credentials |
| `<SOURCE-ACCOUNT-ID>` | The 12-digit ID of the source account |

> **"Root" in an ARN**
> `arn:aws:iam::<ACCOUNT-ID>:root` means "the account as a whole", not the root user. A trust policy that names it trusts every identity in that account that has been given permission to assume the role, which is much broader than naming a single role.

### The source-side permission

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::<DESTINATION-ACCOUNT-ID>:role/<DESTINATION-ROLE-NAME>"
    }
  ]
}
```

*An identity-based policy in the source account. Note that the `Resource` is the destination role's exact ARN.*

### Temporary credentials

When the request succeeds, STS returns an access key ID, a secret access key, a **session token** and an **expiry time**. The source identity then makes S3 requests *as the destination role*. In the Console this is called switching roles. On the command line it is a role assumption that returns the credentials, or a profile that does the assumption for you. Either way, the credentials are short-lived and nothing permanent is created in the destination account.

---

## 3. Cross-Account S3 Access and AccessDenied

### The role's permissions policy decides what is possible

Once the source identity has assumed the role, it is judged by the **role's permissions policy**, not by its original permissions. That policy is where access is **scoped**: only the actions needed, on only the approved bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<BUCKET-NAME>"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<BUCKET-NAME>/*"
    }
  ]
}
```

*An illustration with placeholders. The actions your checkpoint needs come from your brief and your instructor.*

| Detail | Why it matters |
|---|---|
| Two Resource forms | `arn:aws:s3:::bucket` is the bucket itself (listing), and `arn:aws:s3:::bucket/*` means the objects in it (reading, writing) |
| Only the needed actions | Anything not allowed is denied by default |
| A bucket policy may also apply | The bucket is a resource with its own policy, so check it too when access is denied |

### The expected negative test

A scoped role should refuse everything outside its policy. Proving that an action *outside* the role's permissions is **denied** is as important as showing the allowed action works. A role that allows everything isn't scoped.

### When access is denied

The beginner troubleshooting guide lists these first checks. Follow the usual order: account and Region first, then identity and permissions, then the resource's name and configuration.

| Symptom | First checks |
|---|---|
| **AssumeRole returns AccessDenied** | The active source identity, the source permission for the exact role ARN, the destination trust policy, and the account IDs |
| **S3 upload or download is denied** | The bucket name, the object key, the identity's permissions, the bucket policy, and whether you are using the expected account |

Two habits help:

- **Read the error message.** It usually names the action that was refused and the ARN of the identity and resource involved.
- **Ask which account owns the thing you are checking.** In a cross-account setup, the same-looking policy can live in either account, so know which one you are looking at.

In your lab you will note, for each check, *where* it is made: which account, and which policy or setting.

---

## 4. Reading the AWS Tutorial

The primary guide for the checkpoint is AWS's tutorial, [Delegate access across AWS accounts using IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html). In this stage you only read it. The build happens in the checkpoint.

Tips for reading it:

- Keep your **two accounts** in mind. For every step, ask: *which account am I in, and what is being created or changed?*
- Keep a running list of the pieces: the role, its trust policy, its permissions policy, and the permission in the source account.
- Match the tutorial's names to the ones in your checkpoint's reference architecture, so you can see which element each step creates.
- The tutorial may use example names and a console flow. Your instructor's starter files and your sandbox's sign-in method take priority where they differ.

---

## 5. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Name each element of the reference architecture and its account | Section 1 |
| 2 | Identify the trusted principal, actions, resource and placeholders in the starter policies | Sections 2 and 3 |
| 3 | Read the AWS tutorial and record each step's account and policy | Sections 2 and 4 |
| 4 | Note where each first check for an AccessDenied is made | Section 3 |
| Optional | Read the supplementary cross-account article | Section 1 |

When you are ready, the checkpoint `cp1-brief.md` asks you to build this yourself.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

Why does a platform team usually let a developer assume a role in the destination account instead of creating a permanent IAM user there?

- A) Roles are free and users cost money
- B) A role gives access through temporary credentials that expire, with no new long-term credentials to store or leak
- C) Users can't access S3
- D) Roles can access any account without a trust policy

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

A role avoids long-term credentials and extra users to manage, and every session expires on its own. Roles still need a trust policy.

</details>

### Question 2

Which policy says *who is allowed to assume* the destination role?

- A) The role's trust policy
- B) The role's permissions policy
- C) The S3 bucket's lifecycle configuration
- D) The source account's budget

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

The trust policy names the trusted principal. The permissions policy says what the role can do after it has been assumed.

</details>

### Question 3

For a cross-account `AssumeRole` to succeed, which statement is true?

- A) Only the destination trust policy needs to allow it
- B) Only the source identity's policy needs to allow `sts:AssumeRole`
- C) Neither policy is needed if the account IDs match
- D) Both accounts have to agree: the destination trusts the principal, and the source identity is allowed to assume that role

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

Across accounts, both sides are required. The trust policy in the destination and the permission in the source account must both allow the request.

</details>

### Question 4

After assuming the role, a developer can read objects but a delete is refused. What is the most likely explanation?

- A) The role's permissions policy doesn't allow that action, so it is denied by default
- B) The trust policy has expired
- C) STS has reached its daily limit
- D) The source account's Region was changed

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

Once the role is assumed, only its permissions policy matters. Actions it doesn't allow are denied. This is the expected result of a properly scoped role.

</details>

### Question 5

What is the difference between the Resources `arn:aws:s3:::my-bucket` and `arn:aws:s3:::my-bucket/*`?

- A) There is none, they are interchangeable
- B) The first is the bucket's Region and the second its account
- C) The first refers to the bucket itself (for example, listing it) and the second to the objects in it (for example, reading them)
- D) The first is for public buckets and the second for private ones

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

Bucket-level actions such as listing use the bucket ARN, and object-level actions such as reading use the `/*` form. A policy often needs both.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [Tutorial: Delegate access across AWS accounts using IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html) (the primary guide)
- [Cross-Account Access Explained](https://medium.com/@varun.thantry07/aws-cross-account-access-explained-securely-share-resources-across-aws-accounts-c254c93993c5) (optional pre-reading)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Cross-account access** | Letting an identity in one AWS account use a resource in another |
| **Source account** | The account the request starts from, where the source identity lives |
| **Destination account** | The account that owns the role and the resource being reached |
| **Source identity** | The role or user that needs access |
| **Destination role** | The role in the destination account that the source identity assumes |
| **Trust policy** | The policy on a role that says who may assume it |
| **Trusted principal** | The identity, account or service named in a trust policy |
| **`sts:AssumeRole`** | The action that requests a role's temporary credentials |
| **Source-side permission** | The identity-based permission that lets the source identity assume the destination role |
| **Temporary credentials** | Short-lived credentials (key ID, secret and session token) that expire automatically |
| **Permissions policy** | The policy on a role that says what it may do once assumed |
| **Scoped access** | Access limited to only the actions and resources needed |
| **AccessDenied** | The error returned when a request isn't allowed |
