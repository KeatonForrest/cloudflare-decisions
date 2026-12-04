# cloudflare-decisions

An agent skill for making architecture decisions on Cloudflare's Developer Platform before
any code is written: which service, where data lives, how work survives failure.

It gives a coding agent one procedure for every such decision:

1. Find the standing decision in the repo's decision log.
2. Read the matching chapters of [Architecting on Cloudflare](https://architectingoncloudflare.com/).
3. Verify every limit, price and feature status in [Cloudflare's docs](https://developers.cloudflare.com/).
4. Run the checks in [`CHECKS.md`](skills/cloudflare-decisions/CHECKS.md).
5. Design it twice when two services could do the job.
6. Prototype the awkward part.
7. Record the decision, with sources and the date checked.

## Example

[A home machine sending records to a Workers app](examples/home-hub-to-worker.md): one
real decision, step by step, including the parts that were not done.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```
npx skills add KeatonForrest/cloudflare-decisions
```

Or copy `skills/cloudflare-decisions/` into your agent's skills folder (for Claude Code,
`~/.claude/skills/`).

## What it needs

- Web access, to fetch book chapters and Cloudflare docs live.
- A place where your project records decisions (a decision log or ADR folder).
- Optional: Cloudflare's own agent skills, which the procedure uses for fact-checking when
  they are installed.

## Project notes

Put a `PROJECTS.md` beside `SKILL.md` to hold your own projects' standing choices and open
questions. The skill reads it when present. It is git-ignored here.

## Sources and credit

The trade-offs come from "Architecting on Cloudflare" by Jamie Lord. This skill links to the
book and contains none of its text. The book is independent of Cloudflare, and so is this
skill. Facts in `CHECKS.md` were confirmed against Cloudflare's docs on the date the file
states; confirm again before relying on one.

## License

MIT
