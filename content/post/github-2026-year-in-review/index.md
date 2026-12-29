---
title: "GitHub in 2026: A Year of Agents, New Workflows, and a Different Copilot Model"
date: 2026-12-26
publishdate: 2026-12-26
tags: ["GitHub", "GitHub Copilot", "DevOps", "AI"]
draft: false
teaser_video:
  src: "video/teaser.mp4"
  poster: "video/poster.jpg"
  title: "30-second overview of GitHub in 2026"
  width: 1080
  height: 1920
---

At the end of a year of blogging, I like to take a step back from individual tools and look at the bigger picture. GitHub shipped a lot in 2026, but to me, the main story is not a particular model or a new button in the editor. It is how quickly GitHub is turning from a place where we store code and review pull requests into a place where we can direct a team of agents doing software work.

That shift touched the command line, GitHub itself, VS Code, the Copilot app, and the way organizations think about cost and control. There were also meaningful changes in Actions and code security. This is not every changelog item from the year; it is the collection that, looking back, seems to say the most about where the platform is going. I have kept the main sections in announcement order so it is easier to see how the year unfolded.

## January: GitHub offered an agent building block

In January, GitHub announced the Copilot SDK in technical preview. It makes the agentic core behind Copilot CLI available for use in other applications. Developers can build on that instead of creating their own planning loop, tool handling, model routing, MCP integration, and streaming support. The initial SDK supported Node.js, Python, Go, and .NET.

This is not a feature most people will turn on in their editor. It is aimed at developers who want to build a custom tool or workflow on top of Copilot's agent capabilities. Still, it stood out to me as a shift from GitHub shipping only user-facing Copilot surfaces to exposing some of the underlying machinery for other applications.

## February: Copilot stepped outside the editor

One of the clearest early product signals came in February, when GitHub opened a public preview of Claude and OpenAI Codex as coding agents alongside Copilot. Agents could be started from GitHub, GitHub Mobile, and VS Code, assigned to issues or pull requests, and allowed to work asynchronously. Their proposed changes and activity stayed attached to the repository work for people to inspect.

That gives teams more room to compare approaches, but it does not make review optional. A second agent can be useful as another pair of eyes, not as an automatic approval stamp. The initial availability also had plan and enablement requirements, so this was not simply a switch every Copilot user could turn on.

GitHub also made [Copilot CLI generally available](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/) in February, bringing agentic work into the terminal. For me, that is a practical expansion: the terminal is already where many of us inspect repositories, run tests, and troubleshoot pipelines. This ties in with my earlier post on [using GitHub Copilot CLI from Azure DevOps Pipelines](/post/running-github-copilot-cli-in-azure-devops-pipelines/).

The CLI is more than a chat prompt that happens to live in a terminal. It can plan work, inspect and edit files, run commands, use agents and tools, and hand off longer tasks. That makes its boundaries especially important. A command-line agent can have access to the same working tree and local tools that I do, so I still want to know what it is going to change and which commands it is allowed to run.

![Illustration of a person directing Copilot CLI to inspect files, use tools, and propose changes](screenshots/copilot-cli.svg)

## June: new billing and a new way to automate reasoning tasks

One of the year's most consequential changes for day-to-day users took effect on June 1: monthly Copilot plans moved from premium request units to GitHub AI Credits. Usage is based on token consumption, including input, output, and cached tokens, using the published rates for each model. Base subscription prices stayed the same, but the way usage is measured and budgeted changed. Annual Pro and Pro+ subscribers remained on premium request billing until their plans expired rather than switching on June 1.

A quick question and a long-running agent task do not have the same resource profile, and usage-based accounting makes that difference visible. Copilot code reviews on private repositories also began consuming GitHub Actions minutes, in addition to AI Credits, as [GitHub outlined before the change](https://github.blog/changelog/2026-04-27-github-copilot-code-review-will-start-consuming-github-actions-minutes-on-june-1-2026/). For organizations, budgets and pooled usage became part of the Copilot conversation too. I would treat usage reporting and budget controls as part of deployment planning, not as something to look at only after an unexpected bill.

![Infographic showing how token usage relates to AI Credits and private-repository reviews also use Actions minutes](screenshots/copilot-billing.svg)

On June 11, [GitHub Agentic Workflows](/post/github-agentic-workflows-hits-public-preview-and-the-end-of-the-pat/) entered public preview. The idea is to describe a reasoning-based task, such as issue triage or CI failure analysis, in Markdown and compile it into a GitHub Actions workflow. The generated workflow runs within the Actions environment, so teams can use their existing runner groups and policies.

I wrote about trying this out in more detail earlier in the year. What I liked was that the prompt, permissions, and allowed outputs were visible in the repository rather than hidden in a separate service. At preview launch, GitHub also described read-only permissions by default, sandboxing, safe-output validation, and threat detection. It was an early example of a bigger question that kept coming up throughout 2026: not only what an agent can do, but how we inspect and constrain the work.

## October: from individual agents to a coordinated workflow

GitHub Universe in October was where the direction became hard to miss. GitHub presented the Copilot app as a place to direct work across agents and projects, rather than treating every task as a chat inside an editor. Copilot projects can run work across multiple repositories in parallel, while session continuity is intended to let a person follow the same cloud-agent work from different clients.

There is a useful distinction here. VS Code remains where I spend time editing and debugging. A central place to follow work becomes more valuable when there are several tasks running in the background, each with a branch, a pull request, and a decision waiting for me. The point is not to remove the developer from the process; it is to make it easier to see what needs the developer's attention.

GitHub also announced Copilot automations: cloud workflows that can be started manually, on a schedule, or in response to an event. Issue triage and code review are the sort of recurring tasks they are aimed at. The ability for an automation to suggest improvements based on previous outcomes is interesting, but I would keep a human review step around any proposed change to the workflow itself.

![Illustration of parallel agent tasks coming together for human review](screenshots/agent-sessions.svg)

The June Agentic Workflows preview reached general availability on October 28. The GA release added support for more runner setups, clearer budget forecasting, and more choices for models and agent isolation. The GitHub-hosted service is available across Free, Team, and Enterprise plans; using the default Copilot CLI engine to power a workflow still requires a Copilot license.

GitHub also announced Copilot code review Max as a deeper review option alongside Lite and Balanced. I see that as a response to the obvious follow-up question: if agents make it easier to produce pull requests, how do we keep the quality of what ships?

At Universe, GitHub announced that GitHub Enterprise customers could access Copilot features without buying a separate Copilot subscription, with AI usage billed through credits. The offering was available through GitHub Sales, with self-service described as coming later. Existing Copilot customers could remain on their current plans. That makes licensing a transition to check with an account team, not a blanket claim that every Enterprise customer has already moved to the new model.

There were notable changes outside Copilot as well. GitHub Actions workflow dependency lockfiles reached general availability. They pin the commits behind actions and their transitive dependencies while letting the workflow file keep readable version references. Administrators can require lockfiles, and Dependabot can update the matching lockfile entry when it updates an action. This makes the code that runs in CI more predictable, although a pinned dependency still needs to be reviewed for safety.

Actions also began scheduling eligible jobs across a broader, multi-cloud compute pool. The stated aim is more runner capacity and fewer capacity-related queues; some eligible Linux jobs can now run on AWS as well as Azure. This has a practical networking implication: teams that restrict outbound traffic by IP range need to review their allowlists rather than assume runners always come from one cloud provider.

![Diagram connecting a readable workflow reference to pinned action and transitive dependency commits](screenshots/actions-lockfile.svg)

![Diagram of a Markdown task compiled into an Actions workflow with output for review](screenshots/agentic-workflow.svg)

## December: more review options and another editor

By December, Copilot code review Max and Adaptive effort were generally available, as were scans for exposed secrets, dependency vulnerabilities, and license compliance. Adaptive selects a review depth based on the change, within the maximum effort an organization allows.

This is useful, but the added depth has a cost. GitHub's December notes estimate that Max reviews use substantially more AI credits than Lite or Balanced, and the new scan options need to be enabled. So I would not just turn every dial to maximum and hope for the best. I would decide which repositories and pull requests warrant deeper review, then check both the results and the usage.

![Review-effort dial showing Lite, Balanced, and Max with a note about Adaptive and human review](screenshots/copilot-review.svg)

Copilot also became generally available in Xcode's built-in coding assistant in December, with Xcode 27.3. That brings Copilot into Apple's native development environment without requiring the separate beta Xcode integration. If you work across different stacks, it is a reminder that the editor you use is becoming less of a boundary for where these capabilities show up.

## My take on the year

Taken together, these releases point toward GitHub trying to connect more of the software lifecycle: an issue can lead to agent work, that work can become a pull request, and review and automation can happen in the same platform. The agents are no longer limited to one model or one place, while GitHub is adding the controls and billing needed to manage them at team scale.

I am interested in the direction, but the practical test is still the same one I use for any developer tool: does it save time without making the work harder to understand or review? The best announcements this year were not just about asking an agent to write more code. They were about keeping the task, the changes, and the human decision-making connected.

If you want to follow the announcements in more detail, start with GitHub's posts on the [Copilot SDK](https://blog.github.com/news-insights/company-news/build-an-agent-into-any-app-with-the-github-copilot-sdk/), [Agent HQ](https://blog.github.com/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/), [Copilot usage-based billing](https://blog.github.com/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/), and [GitHub Universe 2026](https://blog.github.com/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/). The [Agentic Workflows preview announcement](https://github.blog/changelog/2026-06-11-github-agentic-workflows-is-now-in-public-preview/), [Agentic Workflows GA announcement](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/), [Actions lockfiles GA announcement](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/), [Copilot code review update](https://github.blog/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/), [Copilot in Xcode announcement](https://github.blog/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/), and the [GitHub Changelog](https://github.blog/changelog/2026/) are useful for availability details and smaller releases.

That is my quick look back at GitHub for 2026. Next up, I am looking at what changed in Azure DevOps, where the story was not only about bringing agents into existing workflows.

[![BuyMeACoffee](../images/buy_me_a_coffee.png)](https://www.buymeacoffee.com/pdtit)

Cheers!!

/Peter
