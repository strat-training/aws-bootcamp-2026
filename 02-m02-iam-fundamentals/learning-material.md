# Module 2: IAM Fundamentals

Who or what is making a request, what it is allowed to do, and the difference between *who may assume a role* and *what the role may do*.

> **Welcome back!**
> IAM is the part of AWS that decides who can do what, so almost everything else in the bootcamp depends on it. Read this top to bottom on Day 3. After that, keep it handy: jump to **How AWS Decides** (section 2) or the **Glossary** (last page) when a request is denied and you need to think it through. This material explains the ideas. Your brief and checklist ask you to apply them using a training role, a sample policy and a policy test, and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 3, about 6.75 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. IAM itself is global, but check the Region before you create anything else |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for m02](../00-best-practices/best-practices.md#m02-iam-fundamentals) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Identities: Users, Groups and Roles | The three kinds of identity, temporary versus long-term credentials, and least privilege | 2.1 |
| 2 | Policies: Allow, Deny and Policy Types | How to read a policy, and how AWS decides allow or deny | 2.2 |
| 3 | Trust, Permissions and AWS STS | Why a role has two kinds of policy, and how role assumption works | 2.3 |
| 4 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. Identities: Users, Groups and Roles

**AWS Identity and Access Management (IAM)** controls who can sign in (authentication) and what they are allowed to do (authorization). Every request to AWS is made by a **principal**: a person, an application or an AWS service acting on someone's behalf.

### The three identity types

| Identity | What it represents | Credentials | Typical use |
|---|---|---|---|
| **IAM user** | One person or application, created in an account | Long-term: a password and optionally access keys | Rarely needed in this bootcamp; modern setups prefer roles |
| **IAM group** | A collection of IAM users, so you manage permissions once for many users | None of its own. A group is not a principal and can't sign in | Giving a team the same permissions |
| **IAM role** | An identity with permissions that anyone *allowed to* can **assume** for a short time | Temporary, issued when the role is assumed | People signing in through a company portal, AWS services (such as EC2 or Lambda), and other accounts |

### Long-term versus temporary credentials

| | Long-term credentials | Temporary credentials |
|---|---|---|
| Examples | A user's password or access key | Credentials from a role session |
| Lifetime | Until someone changes or deletes them | Expire after a short time, often an hour |
| If leaked | Usable until someone notices and removes them | Stop working on their own |
| Who they identify | Whoever holds them, so they are easy to share by accident | A specific session you can trace |

Temporary credentials have three parts: an access key ID, a secret access key and a **session token**. Because they expire, roles with temporary credentials are the safer default, and that is why this bootcamp never asks you to create access keys.

### Least privilege

**Least privilege** means giving an identity only the permissions it needs for its job, and nothing more. A role that can only read one bucket can do far less damage, by mistake or by theft, than one that can do everything. Start narrow and widen only when a real task needs it.

> **Why not share one set of keys?**
> Shared long-term keys can't tell you who did what, can't be taken away from one person without breaking everyone, and often end up pasted into places they shouldn't be. Individual identities and short-lived sessions fix all three problems.

---

## 2. Policies: Allow, Deny and Policy Types

A **policy** is a JSON document that lists what is allowed or denied. IAM attaches permissions to identities (and resources) through policies.

### Reading a policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::example-reports-bucket/*"
    }
  ]
}
```

*An illustration only. Your sample policy will be different.*

| Element | What it says | In this example |
|---|---|---|
| `Version` | The policy language version | Always `2012-10-17` in practice |
| `Statement` | The list of rules | One rule |
| **`Effect`** | `Allow` or `Deny` | Allow |
| **`Action`** | The API operations the rule is about, written `service:Operation` | Reading objects from S3 |
| **`Resource`** | What the actions apply to, written as ARNs | Every object in one bucket |
| `Condition` (optional) | Extra requirements, such as a source IP or a required tag | Not used here |
| `Principal` (resource-based policies only) | Who the rule applies to | Not used in an identity policy |

You read a statement as a sentence: *"Allow this identity to do these actions on these resources."*

### How AWS decides: allow or deny

```mermaid
flowchart TD
    Q(["A request arrives"]) --> D{"Does any policy<br/>explicitly Deny it?"}
    D -- "Yes" --> X(["DENIED"])
    D -- "No" --> A{"Does a policy<br/>explicitly Allow it?"}
    A -- "Yes" --> OK(["ALLOWED"])
    A -- "No" --> I(["DENIED<br/>(implicit deny)"])

    style Q fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style D fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style A fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style X fill:#FDECEC,stroke:#b94040,stroke-width:2px,color:#b94040
    style I fill:#FDECEC,stroke:#b94040,stroke-width:2px,color:#b94040
    style OK fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#14304d
```

Three rules cover most cases:

1. **Everything is denied by default.** If nothing allows a request, it is denied (an *implicit deny*).
2. **An explicit Allow** lets a request through.
3. **An explicit Deny always wins** over any Allow.

### Policy types

| Type | Attached to | Answers | Example |
|---|---|---|---|
| **Identity-based policy** | A user, group or role | What can this identity do? | A policy on a role that allows reading one bucket |
| **Resource-based policy** | A resource | Who can use this resource, and how? It names a `Principal` | An S3 bucket policy |

Other kinds exist, such as permissions boundaries and organization-wide service control policies. They only ever *limit* what the others allow, and you will meet them later.

> **Two doors, one decision**
> When both an identity-based and a resource-based policy are involved in the same account, an Allow in either can be enough. Across accounts, both sides have to agree. You will see this in the next module.

### The IAM Policy Simulator

The **IAM Policy Simulator** lets you test whether a policy would allow or deny a chosen action on a chosen resource, without making a real request. Pick an identity (or paste a policy), choose actions and resources, and run the simulation. It is a quick way to see one allowed and one denied result and to find out *which statement* caused it. It tests policy logic, so it doesn't prove the real service will accept the call for other reasons.

---

## 3. Trust, Permissions and AWS STS

A role needs to answer two separate questions, so it has two kinds of policy.

| Question | Policy | Where it lives |
|---|---|---|
| **Who may assume this role?** | The **trust policy** | A resource-based policy attached to the role. It names the **trusted principal** |
| **What may someone do once they have assumed it?** | The **permissions policy** | An identity-based policy attached to the role |

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

*An illustration of a trust policy that lets the EC2 service assume a role. Your starter trust policy will name a different trusted principal.*

In a trust policy, the `Principal` is the **trusted principal**: the identity, account or service that is allowed to call `sts:AssumeRole` for this role. The role's permissions policy never says who can use it, and the trust policy never says what the role can do.

### AWS STS and role assumption

**AWS Security Token Service (STS)** issues short-lived credentials. When an identity **assumes** a role, STS checks the trust policy and, if the caller is trusted, returns temporary credentials for that role.

```mermaid
sequenceDiagram
    participant P as Principal<br/>(user, role or service)
    participant S as AWS STS
    participant R as Role
    P->>S: AssumeRole (role ARN)
    S->>R: Is this principal trusted?
    R-->>S: Trust policy says yes
    S-->>P: Temporary credentials<br/>(key ID, secret, session token, expiry)
    P->>R: Make requests as the role
    Note over P,R: Requests are judged by the role's<br/>permissions policy, not the original identity's
```

By default, temporary credentials from `AssumeRole` last one hour, and a role's maximum session length can be set higher by an administrator. When they expire, the principal assumes the role again.

### Why the difference matters when something is denied

| What you see | The question to ask | Where to look |
|---|---|---|
| You can't **assume** the role | Am I trusted? | The role's **trust policy** (and, across accounts, your own permission to call `sts:AssumeRole`) |
| You assumed the role, but an action is **denied** | Is the action allowed for the role? | The role's **permissions policy** (and any resource-based policy on the target) |

Mixing these up is the most common beginner IAM mistake. Adding more permissions never fixes a trust problem, and editing the trust policy never fixes a missing permission.

---

## 4. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Inspect the training role and review its attached permissions | Section 1 and the *Permissions policy* row in section 3 |
| 2 | Open the sample policy and identify its Effect, Action and Resource | Section 2, *Reading a policy* |
| 3 | Test one allowed and one denied request | Section 2, *How AWS decides* and *The IAM Policy Simulator* |
| 4 | Review the starter trust policy and identify the trusted principal | Section 3 |
| Optional | Walk through a role-assumption flow, if your instructor enabled it | Section 3, *AWS STS and role assumption* |

For your write-up, the difference between trust and permissions is the idea most worth explaining in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

Which IAM identity is designed to be assumed and gives temporary credentials?

- A) An IAM user
- B) An IAM group
- C) An IAM role
- D) The root user

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A role has no password or permanent keys. A trusted principal assumes it and receives temporary credentials. Users hold long-term credentials, and a group is only a collection of users.

</details>

### Question 2

In an IAM policy statement, what does the `Resource` element specify?

- A) Whether the statement allows or denies
- B) The operations being controlled
- C) The things the actions apply to, such as a bucket or object, written as ARNs
- D) The account that owns the policy

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

`Effect` is allow or deny, `Action` is the operation, and `Resource` is what the action applies to.

</details>

### Question 3

An identity has one policy that allows `s3:GetObject` on a bucket and another that explicitly denies it. What is the result?

- A) Allowed, because Allow is checked first
- B) Allowed, because the newer policy wins
- C) Allowed, but only for objects created today
- D) Denied, because an explicit Deny always overrides an Allow

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

An explicit Deny beats any Allow. If nothing allows a request at all, it is denied by default (an implicit deny).

</details>

### Question 4

A colleague has the right S3 permissions on a role but gets an error when they try to assume it. Which policy do you check first?

- A) The role's trust policy, to see whether the colleague's identity is a trusted principal
- B) The role's permissions policy, to add more S3 actions
- C) The bucket's lifecycle rules
- D) The Region's service quotas

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

Being able to assume a role is controlled by the trust policy. The permissions policy only matters after the role has been assumed.

</details>

### Question 5

What does AWS STS return when a trusted principal assumes a role?

- A) A permanent IAM user for that principal
- B) A copy of the principal's password
- C) A new account ID
- D) Temporary credentials that expire, including a session token

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

STS issues short-lived credentials (access key ID, secret access key and session token). When they expire, the principal assumes the role again.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Testing IAM policies with the IAM Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **IAM** | The AWS service that controls who can sign in and what they can do |
| **Principal** | A person, application or service that makes a request |
| **IAM user** | An identity with long-term credentials for one person or application |
| **IAM group** | A collection of IAM users that share permissions. Not a principal |
| **IAM role** | An identity with permissions that a trusted principal can assume for a short time |
| **Least privilege** | Granting only the permissions needed for the job |
| **Long-term access key** | A credential that doesn't expire until someone removes it. Not used in this bootcamp |
| **Temporary credentials** | Short-lived credentials (key ID, secret and session token) that expire automatically |
| **Policy** | A JSON document that lists what is allowed or denied |
| **Effect / Action / Resource** | The parts of a statement: allow or deny, which operations, on what |
| **Identity-based policy** | A policy attached to a user, group or role |
| **Resource-based policy** | A policy attached to a resource that names who may use it |
| **Implicit deny** | The default result when nothing allows a request |
| **Trust policy** | The resource-based policy on a role that says who may assume it |
| **Permissions policy** | The policy on a role that says what it may do once assumed |
| **Trusted principal** | The identity, account or service named in a trust policy |
| **AWS STS** | The service that issues temporary credentials when a role is assumed |
