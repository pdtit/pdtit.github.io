---
title: "DevOps Agent Skills: a practical catalog for everyday cloud tasks"
date: 2026-12-06
publishdate: 2026-12-06
tags: ["DevOps", "Azure", "Azure DevOps", "GitHub", "GitHub Copilot", "AI"]
draft: false
---

If you have been following my recent posts, you probably noticed that GitHub Copilot has become a regular part of how I work. I've shared experiments with [transforming ARM templates into Bicep](../using-github-copilot-agent-mode-to-transform-arm-templates-to-bicep/) and even built [a dashboard to understand Copilot usage](../tracking-github-copilot-usage-with-self-hosted-grafana-dashboards/). I enjoy finding out where these tools can help with something concrete, beyond generating another code snippet.

For DevOps, that raises an interesting question: **how much of our day is actually spent writing YAML, versus figuring out why something isn't working?**

Searching pipeline logs. Checking whether a service connection has the right permissions. Comparing configurations. Collecting the commits, test results, and approvals behind a release. None of that is particularly glamorous, but it is real engineering work.

Those repeatable tasks are the focus of my **[DevOps Agent Skills catalog](https://petender.github.io/ms-devops-agent-skills/)**: a community gallery with 58 reusable skills covering Azure DevOps, GitHub, and Azure.

![DevOps Agent Skills portal showing learning collections, category filters, and tool filters](screenshots/devops-agent-skills-portal.png)

## Why I wanted a catalog, not another prompt list

What interests me here is moving from a one-off conversation to a workflow I can inspect, reuse, and improve.

Asking an agent to "investigate my failed pipeline" is a starting point. But which run should it inspect? What should it compare against? How should it distinguish an application failure from a temporary dependency outage? And should it be allowed to rerun anything?

Those details matter more than how confidently the agent writes its answer.

The purpose of the site is to make that task-specific guidance accessible. You can find a scenario, read the instructions, look at a worked example, and bring the skill into a compatible agent client. Rather than starting from a blank chat every time, you have a documented procedure to work from.

I also wanted the material to be useful for learning. A practical scenario gives us something to investigate and discuss, not just a definition of what agentic DevOps might mean.

## What is a skill in this context?

The catalog follows the [Agent Skills open standard](https://agentskills.io/). At its core, a skill is a folder containing a `SKILL.md` file, with a name and description in YAML frontmatter and agent-facing instructions in the body. Supporting scripts, references, and sample assets can sit alongside it when needed.

Think of it as packaging the procedure, not just the opening prompt.

For an operational scenario, that procedure describes:

- When the skill applies and what is outside its scope.
- Which inputs, tools, and read permissions are needed.
- What evidence the agent should collect.
- How to present findings and uncertainty.
- Which actions require explicit approval.
- How to verify an approved change.

The portable format is supported by compatible clients including GitHub Copilot and Claude. **Portable instructions do not mean identical capabilities**, though. Your client still needs the appropriate integrations, authentication, and permissions to access Azure DevOps, GitHub, or Azure.

A skill does not create that access, and it should not pretend an investigation succeeded when the required logs or APIs are unavailable.

## What you can explore

The catalog spans nine categories: **CI / Pipelines, Infrastructure as Code, Containers, Kubernetes, Security / DevSecOps, Observability, Release, Incident Response, and FinOps**.

There are authoring scenarios for pipelines, Bicep modules, Dockerfiles, and Kubernetes manifests. But the operational scenarios are what I particularly want to highlight:

- Investigating failed pipelines and unhealthy runners or agent pools.
- Reviewing access, service connections, and repository policies.
- Diagnosing Azure private endpoint DNS problems and AKS scheduling issues.
- Assessing infrastructure drift and deployment impact.
- Auditing backup coverage and planning isolated restore drills.
- Reviewing artifact retention, cloud costs, and temporary environments.
- Gathering release evidence and turning incidents into engineering follow-up.

That makes the site relevant to cloud administrators, DevOps engineers, platform teams, SREs, and security practitioners. You don't need to work across all three platforms to find a useful starting point.

The portal lets you search and filter by category, tool, level, and collection. If browsing 58 skills feels like too much, there are focused collections such as **New to CI/CD**, **AKS from zero**, **DevSecOps starter**, and **Platform engineer track**.

## A concrete example: investigating a failed pipeline

Take the [Azure DevOps Failed Pipeline Investigator](https://petender.github.io/ms-devops-agent-skills/skills/ado-failed-pipeline-investigator/).

Its scope is deliberately narrow: investigate a specific failed run, not redesign the pipeline. It asks for the organization, project, pipeline and run IDs, branch, and a recent successful comparable run.

From there, the instructions guide the agent to find the first causally failing task, collect a short redacted log excerpt, compare the successful run, and inspect relevant source or template changes. Findings should separate confirmed causes, supported hypotheses, and things that remain unproven.

The worked example is hypothetical: package restore fails with HTTP 503, while a comparable run on the same revision succeeds and the package service reports an outage. That supports proposing an approved retry after recovery. A compiler error introduced by a commit calls for a repair instead.

**A green retry alone is not proof that we found the root cause.**

That distinction is exactly why structured instructions are useful. The expected output is a compact incident brief with evidence, hypotheses, an owner-routed action, approval requirements, and verification steps. It gives the engineer something to review rather than just a reassuring paragraph.

## Read-only first, not unchecked automation

I'm interested in agents helping with operational work. I'm much less interested in giving them broad permissions and hoping for the best.

The operational skills start read-only. Rerunning pipelines, changing access, deleting artifacts, modifying resources, or performing restore operations requires explicit approval within the defined scope.

These instructions are not a replacement for platform controls. Least-privilege identities, protected environments, approval gates, and your organization's policies still need to enforce the boundaries.

Read access also deserves care. Logs can contain credentials or sensitive application data. Use an approved environment, redact evidence, and don't broaden permissions simply because an agent encounters an access error.

My preferred starting point would be one small investigation in a non-production environment, with a clear question and an output I can check myself.

## The trainer and learner side

The [trainer view](https://petender.github.io/ms-devops-agent-skills/trainer/) is an important part of the project for me. Each new scenario includes agent-facing instructions, a worked example, and trainer notes with objectives, exercises, and discussion questions. Trainer pages also include prerequisites, demo guidance, and common pitfalls.

That creates a useful classroom exercise: let the agent investigate, then ask learners to challenge its conclusion. Which evidence supports it? What is missing? Would the proposed action require approval? How would we verify it?

For anyone working through [AZ-401: Design and Implement Microsoft Agentic DevOps Solutions](https://learn.microsoft.com/en-us/training/courses/az-401t00), the catalog provides additional hands-on scenarios to explore alongside the course. It is a community resource, not a replacement for the official training material.

## Give it a try

You can [explore the portal](https://petender.github.io/ms-devops-agent-skills/), download a skill, and follow your client's instructions for installing it. Read the prerequisites and approval boundaries before connecting it to an environment.

The [source repository](https://github.com/petender/ms-devops-agent-skills) is open for browsing and contributions. Better examples, clearer verification steps, and lessons from real environments are all useful ways to improve the material.

For me, the goal isn't to have an agent take over DevOps. It's to make the repetitive investigation work more structured, while keeping engineering judgment and operational control with us.

**Which recurring cloud or DevOps task would you hand to an agent first?**

[![BuyMeACoffee](../images/buy_me_a_coffee.png)](https://www.buymeacoffee.com/pdtit)

Cheers!!

/Peter
