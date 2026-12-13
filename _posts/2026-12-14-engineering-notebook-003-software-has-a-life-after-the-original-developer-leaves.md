---
layout: post
title: "Software Has a Life After the Original Developer Leaves"
date: 2026-12-13 06:00:00 -0800
description: "Why documentation, shared knowledge, the bus factor, and hands-on understanding matter long after software is delivered."
categories: ["Engineering", "Architecture"]
tags: ["software engineering", "maintainability", "documentation", "bus factor", "technical debt", "ai"]
series: "The Engineering Notebook"
entry: 3
image:
  path: /assets/img/posts/engineering-notebook-003.svg
  alt: "Engineering notebook sketch of a software handoff, contrasting knowledge concentrated in one developer with knowledge shared across a team."
  width: 1440
  height: 810
---

**The Engineering Notebook | Entry 003**

One thing I think we sometimes forget as software engineers is that the software we're developing today may still be running long after we've left the company.

The decisions we make today could become someone else's problems five, ten, or even twenty years from now.

Having worked on enterprise software that has existed for more than 18 years, I've gained an appreciation for what it means to maintain software over an extended period of time. It has also changed how I approach developing new software.

## The House of Cards

I've worked with software where certain parts of the application felt like a house of cards. Making what appeared to be a relatively minor change could cause something completely unexpected to break elsewhere.

One of my biggest frustrations when inheriting software is the lack of documentation.

There have been many times throughout my career when I've questioned why something was implemented a certain way, only to eventually discover there was a legitimate reason behind it.

Unfortunately, those reasons weren't always documented.

Reading code can tell us what an application is doing, but it doesn't necessarily tell us why it's doing it that way.

Not every line of code needs a comment, but important business rules, architectural decisions, and unexpected behaviors deserve some explanation.

Future developers shouldn't have to spend hours rediscovering information that someone else already knew.

## The Bus Factor

There's a concept in software engineering known as the bus factor. It represents the minimum number of people who could suddenly become unavailable before a project is seriously disrupted.

I think it's incredibly important to have multiple people within a company who understand how its software works.

This isn't just about protecting the company when a developer leaves. It's also about providing better customer service, troubleshooting problems more efficiently, and sharing different perspectives.

Some companies provide developers with time to document software, share knowledge, and address technical debt. Others are so focused on delivering new functionality that these responsibilities continually get pushed aside.

With AI becoming more prevalent, I think we need to consider another form of dependency.

What happens when multiple developers are responsible for an application, but none of them understands it well enough to troubleshoot it independently of AI?

Having more developers doesn't necessarily reduce that risk if they're all dependent on the same tool.

## Understanding Software Versus Summarizing It

One of the things I've always enjoyed about software development is getting into an existing application, stepping through the code, and figuring out how everything works.

AI can provide summaries of software, and I think that can be a valuable resource. However, a summary doesn't always provide the same level of understanding that comes from investigating the software yourself.

I've also seen discussions suggesting that knowing specific programming languages is becoming less important because AI can generate code in those languages.

I don't entirely agree.

Understanding a programming language goes beyond knowing its syntax. It's about understanding its behavior, resource management, error handling, and how to troubleshoot problems.

Those skills still matter when something goes wrong.

## Are We Creating More Software Than We Can Support?

There is a significant amount of attention being placed on how quickly we can develop software.

Developing software faster is great, but every new feature and application becomes something that potentially needs to be maintained and supported for years.

Imagine a customer is experiencing a critical problem and needs a resolution as soon as possible.

If your team doesn't understand the underlying software, where do you start?

You may find yourself relying more heavily on AI just to understand the application before you can effectively troubleshoot the problem. Along with the time involved, this could introduce additional costs and dependencies.

And what happens if AI is suddenly unavailable?

I think companies need to consider whether their ability to understand, maintain, and support software is keeping pace with their ability to develop it.

Otherwise, we may be exchanging short-term development productivity for long-term maintenance and support costs.

## Developing for the Next Developer

Maintaining older software has made me think more carefully about the decisions I make when developing new applications.

I think more about documentation, readability, architectural consistency, and how someone else might approach maintaining what I've built.

Testing is another area where I know I can continue to improve myself.

As software engineers, we shouldn't measure our work solely by how quickly we deliver functionality. We should also consider how easily that functionality can be understood, maintained, and supported.

If you left your company tomorrow, how easily could another developer maintain the software you've written?

We may never meet the developers who eventually inherit our work.

But that doesn't mean we shouldn't be thinking about them today.

---

**The Engineering Notebook**

Exploring software engineering, architecture, infrastructure, and the decisions behind building better systems.
