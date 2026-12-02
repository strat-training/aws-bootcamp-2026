# Best Practices Handout

The habits that keep a sandbox safe, cheap and tidy, from your first sign-in to the last checkpoint, with a short checklist for each module.

> **Start here**
> Read this once before you start m01, then keep it open. It is about *how you work*, not about AWS concepts. The concepts are in each module's study guide, and the labs and write-ups are still your own work. Start with **Habits for every day**, which applies from your first sign-in. Then, before each module, read the short section for that module in **Habits by module**.

| | |
|---|---|
| **Time** | About 15 minutes to read once, then a few minutes before each module |
| **When** | Before m01, then before each module and checkpoint |
| **Region** | Do everything in **Asia Pacific (Singapore), `ap-southeast-1`** |
| **Applies to** | m01 to m10 and the three checkpoints |
| **Study guides** | Each module's `learning-material.md` explains the ideas behind these habits. Every guide links back to its section here |

## What's in this handout

| Part | What it gives you | Use it when |
|---|---|---|
| [Habits for every day](#habits-for-every-day) | Six habits and a day-one checklist that apply to every module | Before m01, and whenever you start a new day |
| [Habits by module](#habits-by-module) | A short table and checklist for each module, m02 to m10 | Before you start that module's lab |
| [Habits for the checkpoints](#habits-for-the-checkpoints) | Which habits each checkpoint leans on | Before cp1, cp2 and cp3 |

---

## Habits for every day

These come from m01 and stay true for the whole bootcamp. The ideas behind them are explained in the [m01 study guide](../01-m01-aws-fundamentals/learning-material.md).

| Habit | What to do |
|---|---|
| **Look before you create** | Check the account, Region and identity every time you sign in and every time you switch Region. The Region should be Asia Pacific (Singapore), `ap-southeast-1`. Run `aws sts get-caller-identity` when in doubt |
| **Never use or share long-term credentials** | Don't use root credentials. Don't create access keys. Don't paste keys, tokens or account secrets into chats, screenshots or documents. Use the sign-in method your instructor gives you |
| **Redact before you share** | When you add screenshots or command output to your write-up, black out anything sensitive. Account IDs and ARNs are not secrets, but a good habit is to share only what a reader needs |
| **Stay in the sandbox and in the budget** | Use only the approved small sizes, in one Region. Use non-sensitive training content only |
| **Clean up as you go** | Tag what you create, and remove it at the end of each lab unless your instructor says to keep it |
| **Write it down when something breaks** | Note the symptom, the cause and the fix. When you are stuck, work down the seven-step order in [section 5 of the m01 guide](../01-m01-aws-fundamentals/learning-material.md#5-the-troubleshooting-order) |

**Day-one checklist**

- [ ] Account, Region (Singapore) and identity checked before creating anything
- [ ] No root credentials and no long-term access keys
- [ ] Only approved small resource sizes
- [ ] Resources tagged and cleaned up at the end of each lab
- [ ] Symptom, cause and fix written down when something breaks

---

## Habits by module

m01 is covered above. m03 has no section of its own: it is a reading stage for cp1, so use the m02 habits and the daily habits (see [Habits for the checkpoints](#habits-for-the-checkpoints)).

### m02: IAM Fundamentals

Study guide: [`02-m02-iam-fundamentals/learning-material.md`](../02-m02-iam-fundamentals/learning-material.md)

| Habit | What to do |
|---|---|
| **Use roles and temporary credentials** | Sign in with the method your instructor gives you. Don't create IAM users or access keys for the sandbox, and don't share credentials |
| **Grant the least that works** | When you read or write a policy, ask what the *smallest* set of actions and resources is that makes the task work |
| **Test before you trust** | Use the policy simulator (or the example your instructor provides) to check one request that should be allowed and one that should be denied. A policy that only ever allows hasn't been tested |
| **Read the denial** | An `AccessDenied` message usually names the action and the resource that were refused. Start from that, then decide whether the problem is trust, permissions or something else |

- [ ] I know who is making the request (the principal)
- [ ] I can name the action and the resource
- [ ] I know whether the problem is trust (can't assume) or permissions (can't do)
- [ ] No IAM users, no long-term access keys, no shared credentials

### m04: S3 and Cloud Storage

Study guide: [`04-m04-s3-and-cloud-storage/learning-material.md`](../04-m04-s3-and-cloud-storage/learning-material.md)

| Habit | What to do |
|---|---|
| **Name buckets carefully, and keep names boring** | Add a unique element so the name is free, and keep personal or sensitive information out of it |
| **Leave protections alone unless you are told otherwise** | Never switch off Block Public Access on a bucket outside the training exercise, and never at the account level |
| **Treat "public" as a decision** | Public read for non-sensitive site files in a dedicated bucket is a deliberate choice. Public write or delete is never needed |
| **Clean up in the right order** | Empty the bucket, including any old versions, before you delete it. Keep or delete it as your instructor says |

- [ ] Unique bucket name, in the Singapore Region
- [ ] Only non-sensitive training content
- [ ] Block Public Access untouched outside the training exercise
- [ ] Bucket emptied (including old versions) before it is deleted
- [ ] Kept or deleted as your instructor says

### m05: Static Website Hosting and Serverless

Study guide: [`05-m05-cp2-static-website-gallery/m05-learning-material.md`](../05-m05-cp2-static-website-gallery/m05-learning-material.md)

| Habit | What to do |
|---|---|
| **Scope public access as tightly as the job allows** | One dedicated training bucket, non-sensitive sample files only, public **read** only. Never relax protections on another bucket |
| **Keep originals private** | Only the content visitors are meant to see goes in the public bucket |
| **Give a function only what it needs** | Check the execution role: read the source, write the destination, write logs |
| **Check the logs first** | When an event-driven workflow seems silent, the log group tells you whether the function ran |

- [ ] Only non-sensitive sample content in the public bucket
- [ ] Public access limited to reading, with no public upload or delete
- [ ] Input and output buckets kept separate
- [ ] Execution role limited to the access the function needs
- [ ] Everything emptied and removed as your instructor says

### m06: Networking Fundamentals

Study guide: [`06-m06-networking-fundamentals/learning-material.md`](../06-m06-networking-fundamentals/learning-material.md)

| Habit | What to do |
|---|---|
| **Open only what the job needs** | Allow the specific port the exercise needs (HTTP for a web page). Never open administration ports such as SSH to the entire internet |
| **Think in layers** | When a connection fails, work from the outside in: address, route, firewall at the subnet, firewall at the instance, then the application |
| **Read, don't guess** | Inspect the VPC, subnet, route table and Security Group in the Console and write down what you find before you change anything |

- [ ] Account and Region checked before looking for a VPC
- [ ] I can name the CIDR range, the subnet and its AZ
- [ ] I know why a subnet is public (the route), not just that it is
- [ ] Only the ports the exercise needs are open

### m07: Compute Fundamentals

Study guide: [`07-m07-compute-fundamentals/learning-material.md`](../07-m07-compute-fundamentals/learning-material.md)

| Habit | What to do |
|---|---|
| **Launch small and terminate on time** | One small instance, the approved size, and terminate it after testing unless told otherwise. A public IPv4 address and running compute both cost money |
| **Open only what the job needs** | HTTP for the lab, and never SSH to the entire internet |
| **Don't store keys on instances** | Use an IAM role for AWS permissions, and Session Manager for shell access |
| **Read the logs before guessing** | If the page doesn't load, check the status checks and the User Data output |

- [ ] Approved AMI and a small instance type
- [ ] In the prepared public subnet (or the approved default VPC)
- [ ] HTTP allowed, SSH not open to the entire internet
- [ ] Status checks passed before testing
- [ ] Instance terminated afterwards, unless designated for reuse

### m08: Monitoring and Operations

Study guide: [`08-m08-monitoring-and-operations/learning-material.md`](../08-m08-monitoring-and-operations/learning-material.md)

| Habit | What to do |
|---|---|
| **Know where to look** | Numbers over time: CloudWatch metrics. Detailed messages: CloudWatch Logs. Who changed something: CloudTrail Event history |
| **Set alarms on something that matters** | An alarm is only useful if its threshold and its notification target are chosen on purpose |
| **Clean up monitoring too** | Log groups and alarms cost money while they exist. Remove what you created for the lab when you no longer need it |
| **Write down what you learned** | A short note of the symptom, the cause and the fix turns one problem into a reusable skill |

- [ ] I know whether my question is about performance (CloudWatch) or about who did what (CloudTrail)
- [ ] Account and Region checked before I look
- [ ] One change at a time, then retest
- [ ] Alarms and log groups from the lab removed when done

### m09: AWS Services and Architecture Overview

Study guide: [`09-m09-aws-services-and-architecture/learning-material.md`](../09-m09-aws-services-and-architecture/learning-material.md)

| Habit | What to do |
|---|---|
| **Name the requirement before the service** | Write one sentence about what the system must do. Then pick |
| **Compare in pairs** | Putting two similar services side by side (RDS and DynamoDB, SQS and SNS) shows what each is *for* |
| **Justify in a sentence** | A recommendation isn't complete until you can say *why*: which requirement it meets |
| **Remember the cost** | Every managed service runs on AWS hardware you are billed for. Include cost when you compare options |

- [ ] Requirement written first
- [ ] I can say what each service is for in one sentence
- [ ] I can compare RDS with DynamoDB and SQS with SNS
- [ ] My recommendation names the requirement it satisfies

### m10: Infrastructure as Code and CloudFormation Fundamentals

Study guide: [`10-m10-iac-and-cloudformation/learning-material.md`](../10-m10-iac-and-cloudformation/learning-material.md)

| Habit | What to do |
|---|---|
| **Treat the template as the source of truth** | Change infrastructure by editing the template and updating the stack, not by editing resources by hand |
| **Read before you run** | Look at the template's parameters, resources and outputs before you deploy it. For an update, know whether a change replaces a resource |
| **Start from the Events tab** | When something fails, the first failure and its status reason are usually the fastest route to the cause |
| **Delete the stack, then confirm** | Deleting the stack removes its resources. Check that they are really gone, and empty any S3 bucket first if it has objects |

- [ ] Spaces for indentation, never tabs
- [ ] Parameters, Resources and Outputs identified before deploying
- [ ] First `FAILED` event found and its reason read
- [ ] One change at a time, then update and observe
- [ ] Stack deleted and its resources confirmed removed

---

## Habits for the checkpoints

A checkpoint checks the work of the modules before it, so it leans on the habits of those modules, plus the daily habits above. Read the sections listed before you start.

| Checkpoint | Checks the work of | Read these habits first |
|---|---|---|
| **cp1** The Account Access Challenge | m02, m03 | [Every day](#habits-for-every-day), [m02](#m02-iam-fundamentals) |
| **cp2** The Cloud Photo Gallery | m04, m05 | [Every day](#habits-for-every-day), [m04](#m04-s3-and-cloud-storage), [m05](#m05-static-website-hosting-and-serverless) |
| **cp3** One-Click Infrastructure | m07, m10 | [Every day](#habits-for-every-day), [m07](#m07-compute-fundamentals), [m10](#m10-infrastructure-as-code-and-cloudformation-fundamentals) |

Two things the checkpoint briefs ask for in so many words:

- **cp1:** don't create permanent users in the destination account, don't create or share long-term access keys, never use root credentials, and keep credentials out of everything you hand in.
- **cp2:** keep public access limited to this training bucket and to reading, with nothing public that can be uploaded or deleted, and no confidential or personal information in any bucket.
