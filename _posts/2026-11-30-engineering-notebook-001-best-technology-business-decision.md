---
layout: post
title: "The Best Technology Isn’t Always the Best Business Decision"
date: 2026-11-30 00:00:00 -0800
description: "Why the best technical option is not always the best business decision, and why engineering time, maintainability, and even AI should be treated as resources."
categories: ["Engineering", "Architecture"]
tags: ["software engineering", "software architecture", "csharp", "dotnet", "engineering decisions", "maintainability", "performance", "developer productivity"]
series: "The Engineering Notebook"
entry: 1
image:
  path: /assets/img/posts/engineering-notebook-001.webp
  alt: "Graph-paper notebook cover for Entry 001 with a technology trade-off table, scoring pseudocode, and an architecture sketch."
  width: 1440
  height: 810
---

**The Engineering Notebook | Entry 001**  
*Software Engineering & Architecture*

As software engineers, we naturally get excited about technology. A new programming language, a faster framework, or an architectural pattern that promises to solve problems we've encountered throughout our careers.

But the technology that excites us the most isn't necessarily the technology that makes the most sense for the business.

There's a difference between evaluating technology as a developer and evaluating it as someone responsible for the long-term success of a software product.

Sometimes, going back to the basics is important.

## Choosing the Right Technology

At one of my previous jobs, we were developing a brand-new system and had the opportunity to decide what technology we wanted to use.

While we could have gone with something newer at the time, such as Go or Rust, we decided to stick with C# and the established .NET ecosystem.

We had something stable, with long-term support options, that we knew could easily integrate with our existing systems. Along with that, we were building something that could continue to be supported after I left the company. It also made it easier to find developers within the industry who could work on the software.

Could we have developed the system in another language? Absolutely. But what would we have gained from doing so, and how much additional time would it have taken?

## Make It Work, Make It Right, Make It Fast

We spend a lot of time comparing programming languages, frameworks, memory consumption, and execution speeds. What I don't think we spend enough time comparing is the actual programming time and effort required to develop the same product.

Consider a hypothetical example:

| Consideration | Technology A | Technology B |
|---|---|---|
| Response time | 5 ms | 20 ms |
| Required response time | Under 100 ms | Under 100 ms |
| Development time | 6 months | 3 months |
| Developer familiarity | Limited | Extensive |

Both technologies meet the requirements of the application. Is the additional performance worth another three months of development?

What else could we have accomplished during those three months?

Not everyone needs the fastest technology.

I would rather get a system working, make sure it is designed well, and then start looking at where we actually have performance issues.

We could spend a considerable amount of time optimizing everything at the beginning of a project, only to find out that most of those optimizations were never needed.

## Engineering Resources

When we talk about resources in software development, we often discuss CPU, memory, storage, and infrastructure.

Engineering time is also a resource, and so is AI.

Learning new languages, working with unfamiliar frameworks, and developing functionality that might already exist in another ecosystem all take time.

AI can help reduce some of that effort. I've personally found it extremely helpful when troubleshooting issues that I might not have been able to easily figure out on my own.

However, I don't think AI needs to be the go-to solution for everything. We still need to understand what is being developed, verify that it works, and be able to maintain it afterward.

Just like any other resource, we should consider where AI provides an actual benefit.

Sometimes, we just need to focus on the job that needs to get done.

## Thinking Beyond Ourselves

There's a programming quote that I think fits well into this discussion:

*"Always code as if the person who ends up maintaining your code is a violent psychopath who knows where you live."*

While humorous, there is an important point behind it.

We aren't always going to be the people maintaining the software we develop. That needs to be considered not only when writing code but also when selecting languages, frameworks, and other technologies.

This doesn't mean we should stop experimenting. I actually think more companies should provide developers with time during their working hours to learn and try new things. Not every sprint needs to be 100% focused on delivering features.

There are also times when a different technology makes sense simply because it has better libraries or capabilities for what we're trying to accomplish.

I'm not against using newer technologies. I enjoy learning them myself. I just think there needs to be a reason behind the decision beyond wanting to use something new.

Not every application needs to be the fastest, and not every new system needs to use the latest technology.

I think we need to consider how efficiently we develop software just as much as we consider how efficiently it runs.

---

**The Engineering Notebook**

Exploring software engineering, architecture, infrastructure, and the decisions behind building better systems.
