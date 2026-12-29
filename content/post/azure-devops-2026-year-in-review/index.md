---
title: "Azure DevOps in 2026: Agents Join the Workflow, While the Platform Keeps Moving"
date: 2026-12-26
publishdate: 2026-12-26
tags: ["Azure DevOps", "DevOps", "GitHub Copilot", "AI"]
draft: false
teaser_video:
  src: "video/teaser.mp4"
  poster: "video/poster.jpg"
  title: "30-second overview of Azure DevOps in 2026"
  width: 1080
  height: 1920
---

If you use Azure DevOps, you have probably noticed that the conversation around it has changed. In 2026, several of the bigger announcements were about bringing AI agents into existing repositories and workflows. But the year was not only about AI: there were useful improvements to finding old work, seeing pull request progress, moving repositories, and reducing reliance on long-lived tokens.

I spend time in both Azure DevOps and GitHub, so I have been watching how the two platforms are meeting in the middle. Here are the updates that stood out to me as a year-end summary.

![Illustration of a board card with a linked pull request indicator](screenshots/boards-pr.svg)

## Azure DevOps gained a hosted connection for AI tools

In August, the Azure DevOps Remote MCP Server became generally available. MCP gives compatible AI assistants a structured way to access project context, and the remote service means teams can connect to a Microsoft-hosted endpoint rather than install and operate the server themselves. It uses Microsoft Entra authentication and can provide access to work items, repositories, pull requests, and pipelines.

That is a practical step beyond copying a work item description into a chat window. With the right client and permissions, an assistant can use the project context as part of its work. There are still client and identity requirements: the Azure DevOps organization needs to be backed by a Microsoft Entra tenant, and client support depends on the client's authentication capabilities. The local MCP server remains an option for clients that cannot yet use the remote endpoint.

I wrote earlier about [running GitHub Copilot CLI in Azure DevOps Pipelines](/post/running-github-copilot-cli-in-azure-devops-pipelines/), which is a more hands-on example of bringing an AI tool into a pipeline. The hosted MCP server is a different integration point: instead of one pipeline invoking a CLI, it makes Azure DevOps project context available to supported assistants.

![Diagram connecting an AI assistant to Azure DevOps project context through the Remote MCP Server](screenshots/remote-mcp.svg)

## Copilot started working with Azure Repos

In November, Microsoft announced a public preview of Azure DevOps integration in the GitHub Copilot app. The app can work with Azure Repos to create branches, make and commit changes, and open pull requests. Microsoft's broader announcement also described connecting the Remote MCP Server to use backlog context, while the initial app preview notes listed direct work-item workflows as planned improvements. Since this is a preview and the integration is evolving, I would check which parts are available in your client and organization rather than assume every workflow has rolled out.

That is a meaningful change for teams whose source code is in Azure Repos: they can try an agent workflow without first migrating their repository. It is still a preview, and the right permissions, client setup, and human review remain part of the picture. I would treat it as a new way to start and follow work, not as a reason to let an agent merge changes unattended.

Copilot Code Review for Azure Repos also moved to general availability in November. Teams can ask for a review or configure an automatic review through a branch policy. Copilot leaves inline comments and, where available, suggested changes. Administrators can set custom instructions and review effort levels, with usage billed through the Azure subscription linked to the organization.

One detail I appreciate is that Copilot does not approve a pull request or block a merge. The review can help surface issues, but the team still owns the approval decision. Usage-based billing also makes it sensible to start with a small number of repositories, monitor costs, and then decide whether a wider rollout is worthwhile.

GitHub Advanced Security for Azure DevOps had another agent-related update: Copilot Autofix entered public preview. It can propose fixes for dependency vulnerabilities and code-scanning alerts, then open a pull request for the team to review. That last part matters. A generated fix still needs the same build, test, and review process as any other code change.

![Illustration of a Copilot pull request suggestion followed by a team review](screenshots/azure-repos-review.svg)

## A few smaller improvements with day-to-day value

Not every useful release needs an agent in the name. Commit Search became generally available in July, letting people search commit titles and descriptions across the projects and repositories they can access. Filters for project, repository, author, and branch help narrow the results, and results can be sorted by commit time or relevance. If you have ever remembered the change but not the commit ID, this is a welcome way to search the history.

Azure Boards also added pull request annotations to work item cards. Seeing a linked pull request directly on the board gives a team a quick signal that work has moved into code review, without opening each item or switching over to Repos. It is a small improvement, but those small reductions in context switching add up over a sprint.

Earlier in the year, Azure Boards also opened a limited private preview for adding more existing fields as filters on backlog and Kanban boards. It is a smaller change, and availability was limited to organizations invited into the preview, but it addresses a familiar problem: the board is only useful if you can narrow it to the work your team is actually trying to discuss.

![Commit Search illustration showing title and description search with project, repository, author, and branch filters](screenshots/commit-search.svg)

## Migration became more incremental

For organizations considering a move from Azure Repos to GitHub Enterprise Cloud with data residency, Enterprise Live Migrations reached general availability in November. The service synchronizes repository changes while developers can keep working, then lets a team start the final cutover when it is ready. Git LFS support was also added.

This is not a migration of all Azure DevOps functionality. The documented scope is repository-related content such as Git history, pull request metadata, and supported branch policies. It does not migrate work items, pipelines, releases, wikis, test artifacts, or Azure Artifacts. The useful point is that a repository move can be staged while teams continue using Azure Boards and Azure Pipelines where they still fit.

I see that as a more realistic enterprise path than treating migration as one big weekend project. Teams can move code while retaining the pieces of Azure DevOps they still depend on.

## Pipelines added a native Apple Silicon option

For teams building Apple applications, Azure Pipelines added arm64 macOS agents in public preview through its pay-as-you-go GitHub-hosted Agents pool. The preview includes macOS 26 images and Xcode 27 labels, in standard and larger sizes. Running on Apple Silicon means testing on the same processor architecture used by current Apple devices, rather than relying on Intel hardware to emulate arm64.

There is a billing distinction to keep in mind: these agents are metered by the minute, unlike the established Azure Pipelines pool's parallelism-based model. Teams have to enable the GitHub-hosted Agents pool and opt in to use it; existing pipeline jobs do not automatically switch pools. I like that this brings another workload type into Azure Pipelines, but I would make the pool and cost difference explicit in any YAML change or team documentation.

![Illustration of an ARM64 chip and the GitHub-hosted Agents pool for Azure Pipelines](screenshots/apple-silicon.svg)

## Authentication got more attention

Security and identity were another important theme. Microsoft announced an [Azure DevOps service connection](https://devblogs.microsoft.com/devops/you-can-now-use-the-azure-devops-service-connection-instead-of-a-pat-or-build-session-token/) for pipelines that uses Microsoft Entra workload identity instead of a PAT or build-session token. In December, updated guidance described organization policies that can restrict who creates PATs, as well as the retirement of global PATs: existing global PATs stop working on January 27, 2027.

That deadline is close enough to deserve a place on any team's migration checklist. The guidance recommends moving pipelines to service connections and using Microsoft Entra-based options for other integrations where possible. This is less flashy than an agent, but reducing long-lived credentials is the kind of maintenance that can prevent a very unpleasant incident later.

The service connection announced in August is a concrete step in that direction. It uses a Microsoft Entra service principal or managed identity with workload identity federation, rather than requiring a PAT to be created, stored, and rotated. It can be scoped to the pipeline or task, and the authentication attempts are recorded in the Azure DevOps audit log. The service connection itself was announced as a preview feature, so teams should check the current release status and the prerequisites before planning a broad migration.

![Diagram of a pipeline accessing Azure DevOps through a service connection and Microsoft Entra workload identity](screenshots/workload-identity.svg)

## My take on Azure DevOps in 2026

The broad direction is clear: Azure DevOps is making its work items, repositories, and pipelines more accessible to AI-assisted tools, and GitHub Copilot is reaching teams without requiring them to move their source code first. Meanwhile, search, board visibility, repository migration, and authentication improvements keep addressing the everyday work around the code.

For me, the important distinction is between access and autonomy. Connecting an assistant to Azure DevOps can give it useful context; it does not mean every action should be automatic. The previews and usage-based features are worth testing, but I would start with a narrow scope, watch permissions and cost, and keep pull-request review and deployment decisions with the people responsible for them.

For the original announcements, see Microsoft's posts on the [Azure DevOps Remote MCP Server](https://devblogs.microsoft.com/devops/azure-devops-remote-mcp-server-ga/), [Copilot in the GitHub Copilot app](https://devblogs.microsoft.com/devops/azure-devops-integration-with-the-github-copilot-app-public-preview/), [Copilot Code Review for Azure Repos](https://devblogs.microsoft.com/devops/copilot-code-reviews-for-azure-repos-is-generally-available/), [Commit Search](https://devblogs.microsoft.com/devops/find-any-commit-in-seconds-commit-search-comes-to-azure-devops/), [Enterprise Live Migrations](https://devblogs.microsoft.com/devops/elm/), [Apple Silicon agents](https://devblogs.microsoft.com/devops/apple-silicon-and-xcode-27-images-availabile-in-pay-as-you-go-preview/), [additional Azure Boards filters](https://devblogs.microsoft.com/devops/azure-boards-additional-field-filters-private-preview/), and [reducing PAT usage](https://devblogs.microsoft.com/devops/reduce-pat-usage-in-azure-devops-2026-refresh/). The [Azure DevOps Blog](https://devblogs.microsoft.com/devops/) and [release notes](https://learn.microsoft.com/azure/devops/release-notes/) are the best places to follow updates as they roll out.

That wraps up my look back at Azure DevOps for the year. There is plenty here to explore, but I am most interested to see how these agent integrations mature once more teams have tried them on real work.

[![BuyMeACoffee](../images/buy_me_a_coffee.png)](https://www.buymeacoffee.com/pdtit)

Cheers!!

/Peter
