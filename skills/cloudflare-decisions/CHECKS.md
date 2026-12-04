# Checks

Each check has a trigger, the rule, the book chapter that argues it, and the Cloudflare doc
that states the fact. Facts were confirmed in Cloudflare's docs on 2026-12-04; confirm again
when a decision rests on one.

## Writes that must land together (D1)

- **Trigger:** one logical change spans several D1 statements (a parent row and its children).
- **Rule:** send them in one `batch()`. A batch is one SQL transaction: if a statement fails,
  the whole batch rolls back. Separate `run()` calls each commit alone.
- **Sources:** ch. 13; https://developers.cloudflare.com/d1/worker-api/d1-database/

## Large integers (D1)

- **Trigger:** an ID, counter or timestamp may exceed `Number.MAX_SAFE_INTEGER` (2^53 − 1).
- **Rule:** store it as `TEXT`. D1 holds 64-bit integers, but the Worker binding takes and
  returns JavaScript numbers and has no BigInt support, so larger values lose precision.
  Declare tables `STRICT` so stored types match the schema.
- **Sources:** ch. 13; https://developers.cloudflare.com/d1/worker-api/ (Type conversion)

## Work that can arrive twice

- **Trigger:** a Queue consumer, a Workflow step, a webhook, a client retry, or a file import.
- **Rule:** give each unit of work a stable identity chosen by the sender, and make the
  receiver's write keyed on it (primary key or idempotency key), so a repeat changes nothing.
  Decide up front what different content under the same identity means (a revision, or a
  conflict). Queues deliver at least once.
- **Sources:** ch. 9, 23; https://developers.cloudflare.com/queues/reference/delivery-guarantees/

## Taking in a file or an outside record

- **Trigger:** an upload, an import, or data pushed by a device or another system.
- **Rule:** land it in a staging area first, under an operation ID. It becomes "accepted"
  only through a separate, durable, confirmed step (validation, and a person's yes where the
  data changes someone's record). Until then nothing reads it as true. Staged items expire.
- **Sources:** ch. 14, 23

## Reaching a machine on a private network

- **Trigger:** a Worker needs data from a home, office or on-premise machine.
- **Rule:** prefer the machine sending outbound to a Worker endpoint; it needs no inbound
  path and works with a machine that is often off. A Tunnel plus a Workers VPC Service
  binding (one host and port per binding) lets the Worker call in, but only while the
  machine is on, and Workers VPC is in beta: check its status first. Cloudflare's baseline
  for a tunnel is a `cloudflared` replica on two dedicated hosts, each with 4 GB RAM and 4
  CPU cores; a single small machine gives no redundancy.
- **Sources:** ch. 22; https://developers.cloudflare.com/workers-vpc/;
  https://developers.cloudflare.com/tunnel/platform/system-requirements/

## A proposal is separate from permission

- **Trigger:** a model, agent or automated job produces something that will be shown as fact
  or will change stored data.
- **Rule:** its output is a proposal held apart from accepted data. A different step, with
  its own narrower credentials, accepts it. No code path lets the proposer write accepted data.
- **Sources:** ch. 19, 22

## The local-versus-production gap

- **Trigger:** a decision rests on behaviour seen only in local development.
- **Rule:** name which limits local dev enforces differently (CPU time, database size,
  latency between Worker and D1, consistency across locations) and test those on a deployed
  preview before the decision is recorded as verified.
- **Sources:** ch. 5, 26
