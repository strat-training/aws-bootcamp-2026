# Module 4: S3 and Cloud Storage

Buckets and objects, versioning, who may read what, and why a public website bucket is a deliberate exception rather than a default.

> **Welcome back!**
> Amazon S3 is one of the oldest and most widely used AWS services, and the next checkpoint is built on it. Read this top to bottom on Day 5. After that, keep it handy: jump to **Access Control** (section 3) or the **Glossary** (last page) when you work with a bucket. This material explains the ideas. Your brief and checklist ask you to apply them in a training bucket and to explain them in your own words.

| | |
|---|---|
| **Time** | Day 5, about 6.75 hours |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`**. A bucket lives in one Region, so check the Console before you create it |
| **Brief** | `brief.md`: objective, lab and deliverable |
| **Checklist** | `tasks.md`: research, build and verify tasks |
| **Write-up** | `write-up-template.md`: copy it to `write-up.md` and fill it in as you go |
| **Best practices** | [Habits for m04](../00-best-practices/best-practices.md#m04-s3-and-cloud-storage) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and write-up template for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Buckets, Objects and Keys | How S3 stores data, and the choices you make when you create a bucket | 4.1 |
| 2 | Versioning, Encryption and Lifecycle | Keeping old versions, encryption by default, and moving or expiring data (concepts) | 4.2 |
| 3 | Access Control: Block Public Access and Bucket Policies | The safeguards that keep a bucket private, and how a policy scopes access | 4.3 |
| 4 | Static Website Hosting and the Production Alternative | What changes for a public website, and why production does it differently | 4.4 |
| 5 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

---

## 1. Buckets, Objects and Keys

**Amazon S3 (Simple Storage Service)** is object storage: you store files as *objects* in containers called *buckets* and retrieve them over the web. It is designed to be very durable and to scale without you managing any servers.

| Concept | What it is |
|---|---|
| **Bucket** | A container for objects. It lives in one Region |
| **Object** | One stored item: the data itself plus metadata. A single object can be up to 5 TB |
| **Object key** | The object's name inside the bucket, such as `photos/2026/cat.jpg`. The key identifies the object |

### A flat space that looks like folders

S3 has no real folders. A key such as `photos/2026/cat.jpg` is just a name, and `photos/2026/` is a **prefix**. The Console shows prefixes as folders to make browsing easy.

```mermaid
flowchart LR
    B[("<b>Bucket</b><br/>my-training-bucket<br/>Region: ap-southeast-1")]
    B --> O1["photos/2026/cat.jpg"]
    B --> O2["photos/2026/dog.jpg"]
    B --> O3["index.html"]

    style B fill:#F3F6FA,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    style O1 fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style O2 fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
    style O3 fill:#FFFFFF,stroke:#86a3bb,stroke-width:1px,color:#14304d
```

*Each key is the full name. "Folders" are only a way of reading the prefix.*

### Decisions when you create a bucket

| Decision | What to know |
|---|---|
| **Name** | Bucket names are **globally unique** across all AWS accounts, 3 to 63 characters, using lowercase letters, numbers and hyphens. Add a unique element so your name isn't already taken, and don't put anything sensitive in a name |
| **Region** | A bucket stays in the Region you pick. The Region affects latency, cost and where the data legally resides |
| **Protections** | New buckets start private, with Block Public Access on. Leave that alone unless the exercise says otherwise |

### Working with objects

You can **upload** and **download** objects in the Console, the CLI or by code. Uploading the same key again replaces the object, unless versioning is on (next section). An S3 operation is billed by storage used and by the number of requests, so empty and delete test data when you are done.

---

## 2. Versioning, Encryption and Lifecycle

### Versioning

**Versioning** keeps every version of an object in the same bucket, so you can recover from an overwrite or a delete.

| | Versioning off (default) | Versioning on |
|---|---|---|
| Upload a new file with an existing key | Replaces the object | Creates a **new version**. The old one is kept |
| Delete an object | Gone | A **delete marker** hides it, and earlier versions remain |
| Storage | One copy | Every version is stored and billed |

Key points:

- Each version gets a **version ID**. In the Console, turn on **Show versions** in the object list to see them.
- Once you enable versioning you can only **suspend** it, not return the bucket to the unversioned state.
- Versioning costs extra storage, so it is worth it when losing or overwriting data would hurt, and less useful for throwaway data.

### Encryption by default

S3 encrypts new objects **at rest** by default (with keys that S3 manages), so you don't have to turn it on. Stronger options exist, such as keys you control through AWS Key Management Service. Encryption at rest protects the stored data. It is not a substitute for access control.

### Lifecycle rules and storage classes (concepts only)

A **lifecycle rule** automates what happens to objects as they age: move them to a cheaper **storage class**, or delete them after a set time (including old versions). It addresses the problem of storage that grows forever.

| Storage class | In one line |
|---|---|
| **S3 Standard** | Frequently accessed data. The default |
| **S3 Intelligent-Tiering** | Moves data between access tiers automatically when access patterns are unknown |
| **S3 Standard-IA / One Zone-IA** | Infrequently accessed data at a lower storage price, with a retrieval charge |
| **S3 Glacier classes** | Archive storage, from instant retrieval to very low-cost long-term archive |

You will not configure lifecycle rules or storage classes in this module. You only need to know what they are for.

---

## 3. Access Control: Block Public Access and Bucket Policies

S3 is private by default, and several layers work together to keep it that way.

| Layer | What it does |
|---|---|
| **Block Public Access (BPA)** | A safety switch that overrides policies and ACLs so a bucket (or a whole account) can't be made public by accident. Four settings cover public ACLs and public policies. It is on by default for new buckets |
| **Bucket policy** | A resource-based policy attached to the bucket that says which principals may do which actions on which objects |
| **IAM policies** | Identity-based policies that say what a user or role may do |
| **ACLs** | An older mechanism. New buckets disable them, and policies are preferred |

### A bucket policy that scopes access

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReportsRoleRead",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/ReportsReader" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-training-bucket/reports/*"
    }
  ]
}
```

*An illustration only. Your sample bucket policy will be different.*

Compare it with the identity policies from Module 2: a bucket policy has a **`Principal`**, because it is attached to the resource and has to say *who*. A statement whose principal is `"*"` means **everyone**, including anonymous users. That is exactly what makes content *public*.

### Private versus public content

| | Private | Public |
|---|---|---|
| Who can read it | Only principals you allow | Anyone on the internet |
| Typical content | Anything not meant for everyone | Website files and images meant for everyone |
| Default | Yes | Never. It takes deliberate changes |

> **Before making anything public, ask**
> ☐ Is this content safe for the whole internet to see?
> ☐ Is it in a dedicated training bucket that holds nothing else?
> ☐ Is access limited to **reading** only the needed objects, with no public writing or deleting?
> ☐ Am I changing only this bucket, and not an account-level or other bucket's protection?

If the answer to any of these is no, don't make it public.

---

## 4. Static Website Hosting and the Production Alternative

S3 can serve a **static website**: files that don't change per request, such as HTML, CSS, JavaScript and images, served exactly as stored.

### The website endpoint

When you enable **static website hosting** on a bucket, S3 gives it a **website endpoint**, a web address based on the bucket name and Region. You also choose an **index document** (the page to show for the root address) and, optionally, an error document.

| Fact | Detail |
|---|---|
| Protocol | The website endpoint supports **HTTP only**, not HTTPS |
| Access | For the site to work for visitors, the content must be publicly readable |
| Different from the private bucket | The bucket's normal (REST) endpoint stays private unless you change it. The website endpoint behaves like a web server |

### What changes for direct hosting

Turning a private bucket into a directly hosted website touches three areas:

| Area | Change |
|---|---|
| **Hosting setting** | Static website hosting is turned on, with an index document |
| **Block Public Access** | The setting that blocks public bucket policies has to allow a public policy, for this bucket only |
| **Bucket policy** | A policy has to allow public reading of the site's objects |

### The production alternative: CloudFront with Origin Access Control

```mermaid
flowchart LR
    subgraph D["Direct website endpoint: training use"]
        direction LR
        U1(["Browser"]) -- "HTTP" --> W["S3 website endpoint"] --> B1[("Bucket<br/>public read")]
    end
    subgraph P["Production pattern"]
        direction LR
        U2(["Browser"]) -- "HTTPS" --> CF["<b>CloudFront</b><br/>caches content at<br/>edge locations"] -- "Origin Access Control" --> B2[("Private bucket<br/>Block Public Access on")]
    end

    style D fill:#FFF8EF,stroke:#f0a040,stroke-width:2px,color:#a8620c
    style P fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#0f6f66
    style U1 fill:#FFFFFF,stroke:#86a3bb,color:#14304d
    style U2 fill:#FFFFFF,stroke:#86a3bb,color:#14304d
    style W fill:#FFFFFF,stroke:#f0a040,stroke-width:2px,color:#14304d
    style B1 fill:#FFFFFF,stroke:#f0a040,stroke-width:2px,color:#14304d
    style CF fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
    style B2 fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
```

In production, the bucket stays **private**. **Amazon CloudFront**, a content delivery network, serves the site, and **Origin Access Control (OAC)** lets only that CloudFront distribution read the bucket.

| | Direct website endpoint | CloudFront with OAC |
|---|---|---|
| Bucket | Public read | Private, with Block Public Access on |
| Protocol | HTTP only | HTTPS |
| Speed | Served from the bucket's Region | Cached at edge locations near visitors |
| Fit | Quick training exercises | Production sites |

You use the direct endpoint in the bootcamp because it is the simplest way to see the idea. You only need to explain why production does it differently.

---

## 5. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Create a uniquely named training bucket | Section 1 |
| 2 | Upload and download sample files in the Console | Section 1 |
| 3 | Enable versioning and upload a revised version of a file | Section 2 |
| 4 | Inspect Block Public Access and a sample bucket policy | Section 3 |
| 5 | Identify the settings that would change for direct website hosting | Section 4 |

For your write-up, why public access has to be carefully scoped (sections 3 and 4) is the idea most worth explaining in your own words.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

What is an S3 object key?

- A) The password that protects an object
- B) The encryption key used to store it
- C) The name of the object within its bucket, such as `photos/2026/cat.jpg`
- D) The Region where the bucket lives

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

The key identifies an object in a bucket. Folder-like parts are only prefixes of the key.

</details>

### Question 2

You upload a new file to a versioned bucket using the key of an existing object. What happens?

- A) The old object is overwritten and lost
- B) The upload fails because the key exists
- C) The bucket is renamed
- D) A new version is created and the previous version is kept

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

With versioning on, S3 stores each upload as a separate version with its own version ID.

</details>

### Question 3

Which statement about Block Public Access is correct?

- A) It is a safety setting that stops a bucket from being made public by accident, and it is on by default for new buckets
- B) It makes every object in a bucket public
- C) It only applies to objects uploaded by the root user
- D) It encrypts the bucket

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

Block Public Access overrides policies and ACLs that would otherwise expose a bucket. Public hosting needs this protection relaxed for one deliberate training bucket only.

</details>

### Question 4

What makes a bucket policy statement apply to everyone, including anonymous visitors?

- A) A `Resource` ending in `/*`
- B) A `Principal` of `"*"`
- C) An `Action` of `s3:ListBucket`
- D) A bucket name that is globally unique

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

A resource-based policy names who it applies to. A principal of `"*"` means everyone, which is what makes the content public.

</details>

### Question 5

Why isn't the S3 website endpoint the preferred production design?

- A) It supports only HTTP and needs public read access. Production sites commonly keep the bucket private and use CloudFront with Origin Access Control
- B) It costs ten times more than CloudFront
- C) It can't serve HTML files
- D) It only works in the root account

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

The website endpoint doesn't support HTTPS and requires public content. CloudFront with OAC keeps the bucket private, adds HTTPS and caches content near visitors.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [Tutorial: Configuring a static website on Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html)
- [Access management in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-management.html)
- [Using versioning in S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Amazon S3** | AWS's object storage service |
| **Bucket** | A container for objects that lives in one Region and has a globally unique name |
| **Object** | One stored item: data plus metadata |
| **Object key** | The name of an object within its bucket |
| **Prefix** | The leading part of a key that the Console shows as a folder |
| **Versioning** | Keeping every version of an object in the bucket |
| **Delete marker** | A placeholder that hides a deleted object while earlier versions remain |
| **Default encryption** | S3 encrypting new objects at rest automatically |
| **Lifecycle rule** | An automatic rule that moves or deletes objects as they age |
| **Storage class** | A pricing and access tier for stored objects |
| **Block Public Access** | A safety setting that prevents a bucket or account from being made public |
| **Bucket policy** | A resource-based policy attached to a bucket |
| **Static website hosting** | Serving a bucket's files as a website through a website endpoint |
| **Website endpoint** | The address S3 gives a bucket for static website hosting. HTTP only |
| **CloudFront** | A content delivery network that caches content at edge locations |
| **Origin Access Control (OAC)** | Lets only a CloudFront distribution read a private S3 bucket |
