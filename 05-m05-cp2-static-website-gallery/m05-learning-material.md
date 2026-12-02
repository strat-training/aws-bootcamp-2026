# Module 5: Static Website Hosting and Serverless Fundamentals

How a static website is served from S3, how an upload can start a Lambda function, and where to look to see whether it ran.

> **Draft.** This material follows the draft `m05-brief.md`, which the trainer hasn't approved yet, so it may change.

> **Welcome back!**
> This is the study part of Day 6. It prepares you for the checkpoint that follows, where you publish a photo gallery and add a thumbnail workflow yourself. Read it top to bottom first, then keep it handy: jump to **Lambda, Event Triggers and Logs** (section 2) or the **Glossary** (last page) while you work. This material explains the ideas. Your brief and checklist ask you to apply them and explain them in your own words.

| | |
|---|---|
| **Time** | Day 6, study part, about 2.0 hours. The checkpoint follows |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`** |
| **Brief** | `m05-brief.md`: objective, lab and deliverable |
| **Checklist** | `m05-tasks.md` (research tasks until the draft is approved) |
| **Next** | `cp2-brief.md`: the checkpoint that builds on this module |
| **Best practices** | [Habits for m05](../00-best-practices/best-practices.md#m05-static-website-hosting-and-serverless) and the [daily habits](../00-best-practices/best-practices.md#habits-for-every-day): read them before you start the lab |

Your trainer hands over the brief, checklist and checkpoint for this stage.

## What you'll cover

| # | Section | What you'll learn | Brief scope |
|---|---------|-------------------|-------------|
| 1 | Static Website Concepts and S3 Website Hosting | What a static site is, what you deploy, and what is public and what stays private | 5.1 |
| 2 | Lambda, Event Triggers and Logs | What Lambda is, what makes an S3 upload start a function, and where its run is recorded | 5.2 |
| 3 | The Gallery and the Thumbnail Workflow | How the two halves of the checkpoint fit together | 5.1, 5.2 |
| 4 | From Study to Lab | Which section to re-read for each lab step | All |
| | End-of-module quiz | Multiple-choice check of the module's core ideas | |
| | Go deeper | The AWS documentation behind this module | |
| | Glossary | One-line definitions of the terms in this module | |

You should be comfortable with buckets, objects, Block Public Access and bucket policies from Module 4 before you start.

---

## 1. Static Website Concepts and S3 Website Hosting

### What "static" means

A **static website** is made of files that are sent to the browser exactly as stored: HTML for the structure, CSS for the look, images, and sometimes JavaScript. Nothing is built on a server for each visitor. A **dynamic** site runs code on a server for every request, for example to look something up in a database.

| | Static | Dynamic |
|---|---|---|
| What the server sends | Stored files, unchanged | A page generated per request |
| What you need | Somewhere to keep files and serve them | A server or function that runs code |
| Example | A photo gallery page, a company brochure | A shopping cart |

Hosting a static site on S3 means **deploying is just uploading files**.

### The pieces of a simple gallery

| Piece | Role |
|---|---|
| **Index file** (`index.html`) | The page shown for the site's root address. S3 calls it the *index document* |
| **Stylesheet** (CSS) | The look of the page. The index file refers to it by name |
| **Images** | The pictures. The index file refers to each one by its path |
| **Website endpoint** | The address visitors open. HTTP only (see Module 4) |

### Why paths and names matter

- Object keys are **case-sensitive**. `Cat.jpg` and `cat.jpg` are different objects, and a page that refers to one won't find the other.
- The page finds the stylesheet and images by the **paths written in the index file**. They have to exist in the bucket at those keys.
- A file's **content type** tells the browser how to treat it. If it is wrong, the browser may download a page instead of showing it. The Console normally sets it from the file extension.

### Public and private content

For direct S3 hosting to work, the website's files have to be publicly readable. That makes **what you put in the bucket** the key decision.

| Content | Public for the website? | Why |
|---|---|---|
| The index file, stylesheet and gallery images | Yes | They are the website. Visitors have to read them |
| Anything confidential or personal | **Never** in this bucket | The endpoint is open to the internet and uses HTTP, so nothing sensitive belongs there |
| Originals that visitors shouldn't browse (for example an uploads bucket) | No, keep private | Only the generated, shareable versions need to be public |

Public access is limited to **reading**. A website never needs public uploads or deletes.

### What the error tells you

| What you see | Likely meaning | First checks |
|---|---|---|
| **403 Forbidden / AccessDenied** | The object exists but visitors aren't allowed to read it | The website endpoint, the bucket policy, Block Public Access, and object permissions. Use only the dedicated training bucket |
| **404 Not Found** | The object isn't where the page expects | The index document name, the object's key and its case, and the folder (prefix) |
| **The site doesn't load at all** | Hosting isn't enabled, or you used the wrong address | That static website hosting is on, that you are using the website endpoint, and that the index file is in the expected location |

---

## 2. Lambda, Event Triggers and Logs

### What Lambda is

**AWS Lambda** runs your code without you managing servers. You upload a **function**, tell AWS what should start it, and pay only for the time it runs. It is a good fit for small jobs that react to something happening, such as a file being uploaded.

| Part | What it is |
|---|---|
| **Function** | Your code, plus settings such as the runtime, memory and timeout |
| **Trigger (event source)** | The thing that starts the function, for example an S3 event |
| **Event** | The message passed to the function, describing what happened (for an S3 event: which bucket and which object) |
| **Execution role** | The role the function runs as, which decides what AWS services it may use |
| **Logs** | What the function writes while it runs, stored in CloudWatch Logs |

In the checkpoint your instructor provides working starter code, so you won't write or package any Python. Your job is to wire it up.

### Event-driven: an upload starts a function

An **event trigger** connects an event to a function. For S3 this is an **event notification**: you tell the bucket "when an object is created, notify this Lambda function".

```mermaid
sequenceDiagram
    participant U as You
    participant UP as S3 uploads bucket<br/>(private)
    participant L as Lambda function<br/>(starter code)
    participant G as S3 gallery bucket
    participant CW as CloudWatch Logs
    U->>UP: Upload an image
    UP->>L: ObjectCreated event
    L->>UP: Read the original image
    L->>G: Write the thumbnail
    L->>CW: Write log records
```

Three things have to be true for this to work:

| Requirement | Why |
|---|---|
| **The bucket must be configured to send the event** | Notifications are off until you set them up. You pick the event type, such as *object created*, and the destination function |
| **S3 must be allowed to invoke the function** | The function has a resource-based policy that lets S3 call it. The Console adds this when you set up the trigger |
| **The function's execution role must allow its work** | It has to read from the source, write to the destination and write logs. Nothing more |

### The execution role

An **execution role** is an IAM role that Lambda assumes when it runs your function. Its **trust policy** names the Lambda service, and its **permissions policy** lists what the function may do, using the least privilege ideas from Module 2.

| The function needs to... | So the role needs permission to... |
|---|---|
| Read the uploaded original | Read objects in the uploads bucket |
| Save the thumbnail | Write objects in the gallery bucket |
| Record what it did | Write to CloudWatch Logs |

A function with a role that is too broad is a risk. One that is too narrow fails with an `AccessDenied` message in its logs.

### Where to look: CloudWatch Logs

Lambda sends what the function prints, and its start and end records, to **Amazon CloudWatch Logs**. Each function has a **log group** named `/aws/lambda/<function-name>`, and each run writes into a **log stream** inside it. It is the first place to look to find out *whether the function ran at all* and *what went wrong if it failed*.

### When it doesn't run

The beginner troubleshooting guide lists these first checks when a function doesn't run after an upload:

1. The **S3 event notification** is configured on the right bucket.
2. The **source bucket** is the one you actually uploaded to.
3. The **event type** matches what happened (for example, object created).
4. The Lambda **invoke permission** lets S3 call the function.
5. The **execution role** allows what the function needs.
6. **CloudWatch Logs** show whether the function ran and what it reported.

### Keep input and output apart

If a function writes its output into the same bucket that triggers it, the output creates a new event, which runs the function again, and so on: a **recursive invocation**. AWS can detect and stop some loops, but you should design so they can't happen. The simple rule is to **keep the input bucket and the output bucket separate**.

---

## 3. The Gallery and the Thumbnail Workflow

The checkpoint has two parts that work side by side.

```mermaid
flowchart LR
    subgraph REQ["Part 1: the static gallery"]
        direction LR
        V(["Visitor's browser"]) -- "HTTP" --> WE["S3 website endpoint"] --> GB[("<b>Gallery bucket</b><br/>index.html + CSS +<br/>images")]
    end
    subgraph TH["Part 2: the thumbnail workflow"]
        direction LR
        UB[("<b>Private uploads bucket</b>")] -- "ObjectCreated" --> FN["<b>Lambda</b><br/>starter code"] -- "writes thumbnails" --> GB2[("<b>Gallery bucket</b>")]
        FN -.-> LG["CloudWatch Logs"]
    end

    classDef b fill:#FFFFFF,stroke:#3d6a8c,stroke-width:2px,color:#14304d
    classDef t fill:#FFFFFF,stroke:#0f766e,stroke-width:2px,color:#14304d
    class V,WE,GB b
    class UB,FN,GB2,LG t
    style REQ fill:#EEF4F8,stroke:#3d6a8c,stroke-width:2px,color:#3d6a8c
    style TH fill:#E8F4F1,stroke:#0f766e,stroke-width:2px,color:#0f6f66
```

*A simplified study view, not the checkpoint's own figure. The checkpoint's reference architecture is in `cp2-brief.md`.*

| | Part 1 | Part 2 |
|---|---|---|
| Question it answers | How does a visitor see my files? | What happens when a new image arrives? |
| Public or private | The gallery bucket's website content is public for reading | The uploads bucket stays private |
| Where to look if it fails | The website endpoint, index document, policy and Block Public Access | The event notification, invoke permission, execution role and CloudWatch Logs |

The production design for a site like this puts CloudFront with Origin Access Control in front of a private bucket (Module 4). The checkpoint asks you to explain it, not to build it.

---

## 4. From Study to Lab

Use this table when you start the lab in your brief. It points to the section to re-read. It doesn't give you the answers.

| Lab step | What you do | Re-read |
|---|---|---|
| 1 | Study the reference figure and name each element of the required path | Sections 1 and 3 |
| 2 | Open the starter files and identify the stylesheet and images the index file uses | Section 1, *The pieces of a simple gallery* |
| 3 | Sort the files into public and private, with a reason for each | Section 1, *Public and private content* |
| 4 | Name each element of the thumbnail workflow and trace an upload | Sections 2 and 3 |
| 5 | Read the Lambda S3 tutorial and record what starts the function, the role's permissions and where its run is logged | Section 2 |

When you are ready, the checkpoint `cp2-brief.md` asks you to build both parts yourself.

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

What makes a website "static"?

- A) Its files are sent to the browser as stored, without code running on a server for each request
- B) It can't be changed after it is published
- C) It can only be viewed on a desktop computer
- D) It never uses images

<details>
<summary><strong>Show answer</strong></summary>

**Answer: A**

A static site serves stored HTML, CSS, images and similar files unchanged. A dynamic site runs code per request. You can still update a static site by uploading new files.

</details>

### Question 2

A visitor opens your website endpoint and sees a 404 error. Which check is the best first step?

- A) Make the bucket public
- B) Delete the bucket and start again
- C) Check that the index document name and the object key (including its case) match what is in the bucket
- D) Change the Region

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A 404 means the object wasn't found, so check names, keys and case. A 403 is the one that points to permissions and Block Public Access.

</details>

### Question 3

Which of these belongs in the public gallery bucket?

- A) A spreadsheet of customer details
- B) The index file, the stylesheet and the sample gallery images
- C) A file of access keys, so the site can use them
- D) Private originals nobody should browse

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

Only content that is meant for everyone to see and is non-sensitive belongs in a public bucket. The website endpoint is open to the internet and uses HTTP.

</details>

### Question 4

An image is uploaded to the bucket that is set up to notify your Lambda function, but nothing seems to happen. Where do you look to find out whether the function ran?

- A) The bucket's lifecycle rules
- B) The Route 53 hosted zone
- C) The VPC route table
- D) The function's log group in CloudWatch Logs

<details>
<summary><strong>Show answer</strong></summary>

**Answer: D**

Lambda writes its start and end records and anything the function prints to CloudWatch Logs, in the log group `/aws/lambda/<function-name>`.

</details>

### Question 5

Why should the thumbnail function write its output to a different bucket from the one that triggers it?

- A) S3 doesn't allow a bucket to hold thumbnails
- B) Lambda can only write to private buckets
- C) Writing to the triggering bucket could create new events that run the function again and again
- D) Thumbnails must always be encrypted separately

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A recursive invocation happens when a function's output triggers the same function. Separate input and output buckets prevent it.

</details>

---

## Go deeper

The AWS documentation behind this module:

- [Tutorial: Configuring a static website on Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html)
- [Tutorial: Using an Amazon S3 trigger to create thumbnail images](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-tutorial.html)
- [Getting started with a secure static website (CloudFront)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/getting-started-secure-static-website-cloudformation-template.html)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Static website** | A site made of files sent to the browser as stored |
| **Index document** | The page shown for a website's root address, usually `index.html` |
| **Website endpoint** | The HTTP address S3 gives a bucket with static website hosting turned on |
| **Content type** | Metadata that tells the browser what kind of file an object is |
| **AWS Lambda** | A service that runs your code in response to events, without servers to manage |
| **Function** | The code and settings you deploy to Lambda |
| **Event trigger** | The connection that starts a function when something happens |
| **S3 event notification** | A bucket setting that sends an event, such as *object created*, to a destination |
| **Execution role** | The IAM role a Lambda function runs as |
| **Invoke permission** | The permission that lets another service, such as S3, call a function |
| **CloudWatch Logs** | The service that stores log records, organized into log groups and log streams |
| **Log group** | A collection of log streams, such as `/aws/lambda/<function-name>` |
| **Recursive invocation** | A function's output triggering the same function again |
