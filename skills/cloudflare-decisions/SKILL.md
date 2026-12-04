---
name: cloudflare-decisions
description: Decide on Cloudflare's Developer Platform before building. Use when choosing, adding or moving a Cloudflare service (Workers, D1, R2, KV, Queues, Workflows, Durable Objects, Containers, Workers AI, Tunnel), placing data, designing background jobs or file intake, modelling cost, planning failure recovery, or judging whether Cloudflare fits at all.
---

# Cloudflare decisions

A decision here is a choice that is costly to reverse: which service, where data lives, how
work survives failure. This skill runs one procedure for every such decision and ends in a
written record.

Two sources, two jobs:

- **The book** "Architecting on Cloudflare" (Jamie Lord, https://architectingoncloudflare.com/)
  supplies the questions and trade-offs. It is independent and opinionated; its author's
  employer is a Cloudflare partner (disclosed in its introduction). Fetch chapters live as
  full text (`/markdown/chapter-NN.md`); keep its text out of repos and out of this skill.
- **Cloudflare's docs** (https://developers.cloudflare.com/) are the authority for every
  limit, price, API name and beta/GA status. Product names in the book count as leads until
  the docs confirm them.

## Procedure

1. **Find the standing decision.** Read the repo's decision log and ADRs (its `AGENTS.md` or
   `CLAUDE.md` says where). A recorded decision stands until its "reconsider when" trigger
   fires. Done when you can say whether this question is new, decided, or reopened.
2. **Read the chapters.** Pick every matching row in the chapter index and download
   `https://architectingoncloudflare.com/markdown/chapter-NN.md` to a scratch file (a
   fetch tool that summarises a page hands you a summary, and the HTML page is far larger).
   List its headings, then read every section that bears on the decision, whole. Add
   chapter 26 for any commitment the project cannot easily leave. Done when you can list
   the trade-offs the book names for this choice, each with its chapter and section.
3. **Verify the facts.** List each limit, price, API name and feature status the decision
   rests on, and confirm each one in Cloudflare's docs, noting the URL and today's date. If
   Cloudflare's own skills or docs tool are installed, use them to find the page. Most doc
   pages also serve plain text at `<page URL>/index.md`: read the exact figure there instead
   of trusting a summary. Done when every
   fact on the list has a docs URL beside it, or is marked "unverified" in the record.
4. **Run the checks.** Read [CHECKS.md](CHECKS.md) and apply every check whose trigger
   matches the design. Done when each matching check is either satisfied or named as an
   accepted risk.
5. **Design it twice** when two or more services could do the job (a recurring job as Cron
   Trigger, Queue or Workflow; state in D1 or a Durable Object). Write each option out as
   a complete design from its own chapter and verified facts before comparing; when
   sub-agents are available and the decision is large, give each option its own. Compare
   on limits, cost, failure behaviour and how much the rest of the code must know.
6. **Prototype the awkward part.** Build the largest query, the limit most likely to bite, or
   the failure path, locally, before committing. Done when the awkward part has run, with
   its result written down. If building it needs the owner's yes first, name the experiment
   and its pass condition in the record and mark the decision "untested".
7. **Record it** in the repo's decision log, in your own words: the choice, the reason, the
   alternatives, chapter and docs URLs, the date checked, and the trigger that would reopen
   it. Mark it `proposed`; the project's owner accepts it.

Reading account state is fine. Changing an account (a deploy, a new resource, a setting, a
paid plan) needs the owner's yes each time.

If [PROJECTS.md](PROJECTS.md) exists beside this file, read the section for the current
project before step 2: it holds that project's standing choices and open questions.

## Chapter index

| Ch  | Title                                        | Read when deciding                                                      |
| --- | -------------------------------------------- | ----------------------------------------------------------------------- |
| 01  | The Cloudflare Developer Platform            | Orientation: what a Worker is, the platform model                       |
| 02  | Strategic Assessment                         | Whether Cloudflare fits this workload at all                            |
| 03  | Workers: The Core Compute Primitive          | CPU, memory and request-lifetime limits; how to structure a Worker      |
| 04  | Full-Stack Applications                      | Serving a site plus an API; SSR, static assets, frameworks              |
| 05  | Local Development, Testing, and Debugging    | The dev loop, test strategy, the local-versus-production gap            |
| 06  | Building with Coding Agents                  | How an agent should explore the platform and turn doubt into experiments |
| 07  | Durable Objects: Stateful Compute at the Edge | Per-entity coordination, strongly consistent state, WebSockets          |
| 08  | Workflows: Durable Execution                 | Multi-step jobs that must survive failure or wait for a person          |
| 09  | Queues: Asynchronous Processing              | Buffering independent jobs, retries, duplicates, dead letters           |
| 10  | Containers: Beyond V8 Isolates               | Work that will not fit in an isolate (native code, headless browser)    |
| 11  | Realtime: Audio and Video at the Edge        | Live audio or video                                                     |
| 12  | Choosing the Right Storage                   | D1, R2, KV, Durable Object storage or an external database              |
| 13  | D1: SQLite at the Edge                       | D1 limits, indexing, migrations, transactions, restore                  |
| 14  | R2: Object Storage Without Egress Fees       | Files and uploads; staging an upload before accepting it                |
| 15  | KV and Hyperdrive                            | Cached read models; keeping an external Postgres                        |
| 16  | The AI Stack on Cloudflare                   | Whether any AI belongs on Cloudflare or with an outside provider        |
| 17  | Workers AI: Inference at the Edge            | Hosted inference trade-offs                                             |
| 18  | Building RAG Applications                    | Retrieval over your own documents                                       |
| 19  | AI Agents and Advanced Patterns              | Agent design; separating a model's proposal from permission to act      |
| 20  | Cost Modelling and Optimisation              | What a unit of work costs and how cost grows with use                   |
| 21  | Observability and Operations                 | Logs, traces and job records needed to diagnose a failure               |
| 22  | Security, Compliance, and Deployment         | Secrets, least privilege, private networks and Tunnel, deploy, rollback |
| 23  | Designing for Failure and Recovery           | Partial failure, safe repeats, restore, what "correct" means afterwards |
| 24  | Architectural Patterns and Reference Designs | Checking a design against known patterns                                |
| 25  | Multi-Tenant and Platform Architectures      | Customer accounts, tenant isolation, running customers' code            |
| 26  | When Not to Use Cloudflare                   | The limits catalogue; read before any hard-to-reverse commitment        |
| 27  | Migration Playbooks                          | Moving an existing system; coexistence and rollback                     |
| 28  | Building on Cloudflare                       | The book's closing principles                                           |

Titles checked against the book on 2026-12-04. The book's own index for agents,
https://architectingoncloudflare.com/llms.txt, is the source of truth for chapter addresses.
