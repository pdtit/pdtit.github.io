---
title: "North Pole Dispatch: architecting multi-agent workflows with Microsoft Foundry"
date: 2026-12-07
publishdate: 2026-12-07
tags: ["Azure", "AI", "DevOps"]
draft: false
---

**This post is part of [Festive Tech Calendar 2026](https://festivetechcalendar.com/), a month of community-created technical content throughout December.**

[![Festive Tech Calendar 2026](screenshots/festive2026.png)](https://festivetechcalendar.com/)

Santa's workshop is a surprisingly useful place to talk about cloud architecture. There is incoming work, several specialists, shared dependencies, a delivery deadline, and plenty of opportunities for something to go wrong.

Replace letters with support requests, elves with agents, and the sleigh with a downstream business system, and the challenges start looking quite familiar.

For my Festive Tech Calendar contribution, I wanted to explore those challenges with **[North Pole Dispatch](https://github.com/petender/north-pole-dispatch-architecture)**: a Santa-themed Microsoft Foundry operations lab built around five agents and the five Azure Well-Architected Framework pillars.

The interesting part isn't simply getting five agents to respond. It's what happens when work arrives faster than they can handle it, an agent fails halfway through, or somebody submits a letter containing instructions the system should never trust.

This post is a tour of those architecture decisions. The repository contains the deployment, implementation, and guided experiments if you want to investigate further.

For visual context, the screenshots come from the [companion C# workshop](https://github.com/petender/north-pole-dispatch), which uses the same five specialist roles. The architecture lab has its own Guided WAF dashboard.

## Five specialists, but who owns the workflow?

The workshop has five clearly defined roles:

| Agent | Workshop responsibility |
| --- | --- |
| Pip, Mailroom | Accept the wishlist |
| Wren, Warehouse | Reserve the toys |
| Tinsel, Wrapping | Wrap the gifts |
| Dash, Sleigh | Load the delivery |
| Santa, Delivery | Confirm the destination |

![Pip and Wren completed, with Tinsel, Dash, and Santa still locked](screenshots/related-csharp-agent-roles.png)

That separation makes the example easy to follow. It also creates the first architecture question: **where does responsibility for progress live?**

Foundry runs the agent/model interaction. A C# host on Azure Container Apps executes the tools and schedules the handoffs. Service Bus carries work between stages, while Cosmos DB stores order checkpoints and an atomic outbox.

In other words, this is an application-controlled pipeline of specialists, not five agents independently deciding who should do what next.

I like that distinction because a useful agent response and a completed business operation are different things. The model can request a tool call, but the application still needs to validate it, perform the operation, and record the result.

The flow looks roughly like this:

```text
Letter intake -> Content Safety -> Cosmos order and outbox
              -> Service Bus -> worker -> Foundry agent
              -> C# tool -> checkpoint and next-stage handoff
```

The supporting Azure services aren't decoration around the AI. They provide the durable workflow the agents participate in.

## Challenge 1: a busy workshop needs more than a bigger prompt

One letter completing successfully tells us very little about handling a burst.

The performance experiment pauses consumers after active work settles, then queues ten letters. Accepted orders remain visible while the backlog grows. Resuming consumers demonstrates processing at one worker per replica before increasing that concurrency to ten.

Service Bus provides the buffer. Competing consumers process the queued work, and Container Apps KEDA scaling can add replicas based on queue depth.

There are two different controls here: **workers per replica and the number of replicas**. Increasing one does not prove the other changed, and a short demonstration might finish without any scale-out.

That's why the guide asks you to inspect the actual queue and replicas, then verify all ten deliveries. A drained queue alone isn't enough: the orders should have the expected gifts, weight, completed stages, and destination.

For me, that is a useful way to frame agent performance. We need to measure correct business outcomes, not just how many model calls we managed to run concurrently.

![All five agents completed, two gifts totaling 1.6 kg, and a verified destination](screenshots/related-csharp-delivery-complete.png)

## Challenge 2: recovering work without starting everything again

Now let Pip finish accepting a wishlist, then break Wren.

Should we rerun the whole order? Keep retrying forever? Ask the model to remember where things stopped?

The reliability lab takes a more explicit route. Cosmos checkpoints preserve completed progress. An atomic outbox records the next handoff alongside the state change, rather than relying on an unrelated send after saving the order. Service Bus provides retries and a dead-letter queue for work that cannot continue.

The guided experiment injects a per-order Warehouse fault. Pip completes, Wren fails, and the order reaches the dead-letter queue. After clearing the injected fault and replaying the work, **the same order resumes at Wren**, preserving Pip's committed result.

This is a simulated application fault, not a button that repairs a real Foundry service outage.

The distinction between recovery and starting over matters in less festive systems too. Repeating a completed reservation, notification, or payment could have consequences. Durable checkpoints and duplicate handling need to be designed around those side effects.

The lab demonstrates duplicate rejection, but its fictional per-order stock is not a production-wide inventory system. That broader idempotency problem remains something you would need to solve.

## Challenge 3: permission and connectivity are separate problems

One particularly practical detail in the repository's administrator guide is the Cosmos networking story.

During the initial deployment, Azure Policy disabled public Cosmos access. The application identity had permission, but the public network path was no longer usable. Adding more RBAC would not fix that.

The current deployment includes VNet-integrated Container Apps, a Cosmos private endpoint, and private DNS. The experiment lets you inspect those settings and contrast unavailable public data-plane access with a working backend operation.

**An authorized identity still needs a valid network path.**

It is also important not to overstate the result. Cosmos has the private data path in this lab; Foundry, Service Bus, and Content Safety still use public endpoints with managed identity. This isn't an entirely private architecture.

That makes the example useful for separating identity, networking, and service-specific controls instead of treating "secure access" as one checkbox.

## Challenge 4: a letter is input, not trusted instructions

A multi-agent workflow also needs to decide what happens when incoming content tries to redirect its behavior.

North Pole Dispatch uses Content Safety Prompt Shields at intake, with application enforcement of the classification decision. Tool validation provides another boundary, including protecting the trusted delivery destination.

The guided probe submits an instruction-override attempt. The expected result is detection and blocking before agent processing, with no completed agent stages or gift operations.

There is a useful gotcha here: **the probe is never queued, even if the classifier allows it**. A `ProbeAllowed` result means detection missed the test; the absence of agent execution does not prove the classifier blocked it.

I would treat this as a starting point for safety evaluation, not evidence that prompt injection is solved. Screening, application validation, authorization, and repeated testing have different responsibilities.

## Challenge 5: "Santa is slow" isn't an incident diagnosis

Once several agents and workers are involved, a final response doesn't explain the journey.

Application Insights correlates execution, Foundry traces expose agent invocations, and persisted events record business progress. The operational exercise follows one order through starts, pending tools, commits, and responses.

![Handoff log showing a pending delivery tool call, a committed receipt, and a model response ID](screenshots/related-csharp-handoff-log.png)

It also submits duplicate work against a delivered order. The expected evidence is a duplicate-skipped event and still only five committed stages.

That gives you two perspectives: what the infrastructure and model did, and what the application actually committed.

The repository includes an Azure Monitor dead-letter alert, but no notification action group. An enabled alert is not the same as somebody receiving an email or being paged. On-call routing remains a production requirement.

## More workers don't buy more model quota

Cost and performance meet at the model deployment.

In this implementation, ten letters normally require at least **100 model responses**: five stages per letter, with two responses per stage for the tool-call interaction, before retries.

Increasing worker concurrency doesn't increase the deployment's request or token limits. It can create throttling rather than improve throughput.

The cost experiment compares worker settings with actual model capacity and inspects Container Apps scaling configuration. Pausing consumers also doesn't stop the deployment: the minimum replica remains one.

For a lab, those are useful reminders to control concurrency, inspect consumption, and clean up afterwards. Budget alerts and a per-process model-call limit are not financial spending caps.

## Try the lab, then challenge the design

The [repository README](https://github.com/petender/north-pole-dispatch-architecture#readme) is the deployment starting point. You'll need Git, Azure CLI, Azure Developer CLI, model quota, and permissions to create resources and role assignments. Azure Container Registry builds the container remotely.

After deployment, choose **Guided WAF lab** for the structured experience, or **Dispatch console** for free-form demonstrations. The [administrator guide](https://github.com/petender/north-pole-dispatch-architecture/blob/main/azure-admin.md) walks through five experiments with application actions and portal or CLI evidence. Allow around 45-60 minutes.

**This is a billable lab with no operator sign-in. Anyone who can reach its public URL can view and operate it.** Use fictional data in a dedicated environment, and remove the deployment after the session.

There are automated .NET and Azure validation checks, plus cleanup instructions. Before adapting it for production, consider authorization, global inventory idempotency, tested recovery, safety evaluations, and on-call notifications. The sample also uses single-region data and a polling outbox.

My main takeaway is that architecting a multi-agent scenario is still architecting a distributed application. Foundry supplies the specialists; we still own the handoffs, state, failure handling, security boundaries, and evidence.

Head over to [North Pole Dispatch on GitHub](https://github.com/petender/north-pole-dispatch-architecture), try breaking the workshop deliberately, and inspect how it recovers. And check out the other community contributions at [Festive Tech Calendar 2026](https://festivetechcalendar.com/).

[![BuyMeACoffee](../images/buy_me_a_coffee.png)](https://www.buymeacoffee.com/pdtit)

Cheers!!

/Peter
