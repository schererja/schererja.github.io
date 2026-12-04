---
layout: post
title: "Are We Overengineering Software?"
date: 2026-12-07 00:00:00 -0800
description: "How overengineering, scope creep, technical debt, and AI can add unnecessary complexity to software, and why planning and focusing on the MVP matter."
categories: ["Engineering", "Architecture"]
tags: ["software engineering", "software architecture", "overengineering", "scope creep", "technical debt", "mvp", "ai"]
series: "The Engineering Notebook"
entry: 2
image:
  path: /assets/img/posts/engineering-notebook-002.svg
  alt: "Graph-paper notebook with pseudocode illustrating when to implement required features and when to add future features to the backlog."
  width: 1440
  height: 810
---

**The Engineering Notebook | Entry 002**  
*Software Engineering & Architecture*

One thing I've noticed throughout my career, especially at my last two jobs, is how easily software can become overly complicated.

With AI making it easier to develop software, I think we're starting to see some projects become overly complex much earlier in their development.

Just because we can build something doesn't necessarily mean we need to.

## How Did We Get Here?

I'll admit that I've overengineered software myself.

I think there are several ways we end up in this situation:

- **Intentional overengineering:** Designing for requirements or problems that don't exist yet.
- **Incremental complexity:** Continually adding features, abstractions, and dependencies as software evolves.
- **Accelerated complexity:** Developing functionality faster than we can properly evaluate and understand it.

Sometimes it isn't even intentional. It's just the natural progression of developing and iterating on software.

Along with that, scope creep starts to become an issue. We keep adding things that would be nice to have without going back and looking at what we originally needed to accomplish.

## Planning and the MVP

There's a quote that I think fits particularly well here:

*"Weeks of coding can save you hours of planning."*

One thing I try to focus on when starting a project is establishing a minimum viable product (MVP).

There might be a hundred different features that I would love to have in an application, but which ones actually solve the problems at hand?

I like to have a roadmap drawn out with future features and nice-to-haves that remain on the backlog.

Just because something isn't being developed today doesn't mean it won't be developed later.

There is a difference between designing software that can grow and building everything it might eventually need.

I think we need to spend more time understanding the difference between needs and wants.

## When Technical Debt Catches Up

One problem I've noticed is that companies don't always spend enough time reviewing the software they already have.

We move from one feature to another, one sprint to another, and continue building on top of decisions that may have been made years ago.

Technical debt continues to build until eventually something breaks, becomes difficult to maintain, or requires a significant amount of work to update.

Then we're left trying to find the time and resources to fix something that has been accumulating for years.

I think periodically reviewing our architecture and addressing technical debt should be a normal part of software development, not something we only do when it becomes a problem we can no longer ignore.

## Is AI Accelerating the Problem?

AI has made it easier to develop software, but I think we need to be careful about what we're developing and how quickly we're developing it.

If we're generating software faster than we can understand it, what happens when something goes wrong?

As a project grows, AI may struggle to understand the full context of the application and the reasons behind previous architectural decisions.

What happens when someone asks why something was designed a particular way, and the only answer we have is, "AI did it"?

Along with that, what would happen if we suddenly didn't have access to the AI tools we've become dependent on?

Could we still maintain the software?

I'm not against using AI. I think it's a fantastic resource, but it doesn't eliminate the need for planning, understanding, and maintaining what we build.

## Simplicity Comes With Experience

I think experience plays a large part in recognizing when something is becoming unnecessarily complicated.

Working at different companies has allowed me to see different approaches to solving similar problems, along with the long-term effects of those decisions.

I'm still learning this myself, especially when working on personal projects where it's easy to get excited about everything an application could eventually become.

Over time, I think we become better at recognizing not only what needs to be developed but also what doesn't.

Software development isn't always about how much we can build or how quickly we can build it.

Sometimes, we need to take a step back, look at what we're actually trying to accomplish, and determine if we're making things more complicated than they need to be.

---

**The Engineering Notebook**

Exploring software engineering, architecture, infrastructure, and the decisions behind building better systems.
