# AWS 2-Week Bootcamp: Your Study Materials

This repo holds everything you read to learn: one study guide for each module, plus a short handout on how to work
safely in the sandbox. The course is self-paced, so these guides are your lectures. Your trainer hands over your
briefs, checklists and write-up templates stage by stage. The course runs for 10 working days, and you do everything
in the training sandboxes in **Asia Pacific (Singapore), `ap-southeast-1`**.

## Start here

1. **Read the [best-practices handout](00-best-practices/best-practices.md).** It takes about 15 minutes. It covers the
   habits that keep a sandbox safe, cheap and tidy, with a short checklist for each module. Keep it open.
2. **Day 1 is onboarding and sandbox access.** Confirm you can sign in to your sandboxes, check your identity and
   Region, and get comfortable with the Console and CloudShell. The modules start on Day 2.
3. **From Day 2, follow the table below.** Each day names the study guide to read and the brief to work from.

## How each stage works

1. **Read the study guide top to bottom.** It explains the ideas and shows small examples. You don't need to memorize
   anything. After the first read, use it as a reference: jump to a section or the glossary when you need a refresher.
2. **Get the brief.** Your trainer hands it over for each stage. It sets out your objective, the lab and what to hand
   in.
3. **Work through the checklist.** `tasks.md`, handed over with the brief, lists the research, build and verify tasks
   for the lab, in order.
4. **Write it up as you build.** Copy `write-up-template.md` to `write-up.md` and fill it in as you go, not afterwards.
5. **Check yourself.** The guide ends with a five-question quiz, with the answers hidden under each question.
6. **Get it reviewed.** Your trainer reviews your build and your write-up, and you revise from their feedback.

The guides teach concepts only. They don't give lab answers, so the lab and the write-up stay your own work. The
"From Study to Lab" section of each guide points you to the section to re-read for each lab step.

## Your course map

Each folder here is named after its stage. Your trainer hands over the brief for the stage with the same name.

| Day | Stage | Study guide | Your brief | About |
| --- | --- | --- | --- | --- |
| Before Day 2 | Best practices handout | [`best-practices.md`](00-best-practices/best-practices.md) | | 15 min |
| 2 | m01: AWS Fundamentals | [guide](01-m01-aws-fundamentals/learning-material.md) | `brief.md` | 6.75 h |
| 3 | m02: IAM Fundamentals | [guide](02-m02-iam-fundamentals/learning-material.md) | `brief.md` | 6.75 h |
| 4 | m03: Cross-Account IAM Access, then **Checkpoint 1** | [guide](03-m03-cp1-cross-account-iam/m03-learning-material.md) | `m03-brief.md`, then `cp1-brief.md` | 2.0 h, then 4.75 h |
| 5 | m04: S3 and Cloud Storage | [guide](04-m04-s3-and-cloud-storage/learning-material.md) | `brief.md` | 6.75 h |
| 6 | m05: Static Website Hosting and Serverless, then **Checkpoint 2** | [guide](05-m05-cp2-static-website-gallery/m05-learning-material.md) | `m05-brief.md`, then `cp2-brief.md` | 2.0 h, then 4.75 h |
| 7 | m06: Networking Fundamentals | [guide](06-m06-networking-fundamentals/learning-material.md) | `brief.md` | 3.25 h |
| 7 | m07: Compute Fundamentals | [guide](07-m07-compute-fundamentals/learning-material.md) | `brief.md` | 3.5 h |
| 8 | m08: Monitoring and Operations | [guide](08-m08-monitoring-and-operations/learning-material.md) | `brief.md` | 1.5 h |
| 8 | m09: AWS Services and Architecture Overview | [guide](09-m09-aws-services-and-architecture/learning-material.md) | `brief.md` | 1.25 h |
| 8 | m10: Infrastructure as Code and CloudFormation | [guide](10-m10-iac-and-cloudformation/learning-material.md) | `brief.md` | 4.0 h |
| 9 to 10 | **Checkpoint 3**: One-Click Infrastructure | Use the m07 and m10 guides | `brief.md` | 13.5 h over two days |

The hours are estimates to help you plan your day. Two stages, m03 and m05, are still drafts: their guides carry a
draft note at the top, and they may change before you reach them. Your trainer will tell you if they do.

## What is inside a guide

| Part | What it gives you |
| --- | --- |
| **Header table** | The day, the time, the Region, and the names of your brief, checklist and write-up template |
| **What you'll cover** | The sections of the guide, and which scope item in your brief each one supports |
| **Numbered sections** | The concepts, with tables, diagrams and short examples |
| **From Study to Lab** | For each lab step, the section to re-read. It doesn't give answers |
| **End-of-module quiz** | Five multiple-choice questions, with the answers hidden until you open them |
| **Go deeper** | The AWS documentation behind the module |
| **Glossary** | One-line definitions of the module's terms |

## Checkpoints

There are three checkpoints, at the end of Day 4, Day 6 and Days 9 to 10. Only the checkpoints are graded, and each is
assessed on its own. You get one of three results: **PASS**, **RETRY REQUIRED** (you get focused feedback and a chance
to show it again) or **NOT YET DEMONSTRATED**. Each checkpoint brief says what you need to pass.
Checkpoints don't have a guide of their own. They check the work of the modules before them: Checkpoints 1 and 2 use the
guides in their own folders, and Checkpoint 3 draws on the m07 and m10 guides.

## Check IDs

Each check in a brief has an ID. A module's lab checks look like `DoD-m07.4`, the fourth clause of the `m07` lab. A
checkpoint's look like `DoD-cp1.2`. The same ID appears in your brief, in your checklist and in the evidence in your
write-up, so you can follow one check from start to finish.

## Good to know

- **Always work in Asia Pacific (Singapore), `ap-southeast-1`.** Check the Region shown in the Console before you
  create anything.
- **When something doesn't work,** write down the symptom, the cause and the fix. The seven-step troubleshooting order
  is in [section 5 of the m01 guide](01-m01-aws-fundamentals/learning-material.md#5-the-troubleshooting-order).
- **Use only the sandboxes you are given.** Don't use a personal or production account, don't create or share
  long-term access keys, and don't put confidential or personal information in anything you build.
- **Clean up at the end of each lab,** as your brief and your instructor say.
