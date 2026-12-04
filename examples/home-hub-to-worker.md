# Worked example: getting records from a home machine into a Workers app

A real decision run through the procedure on 2026-12-04, with project names removed. It
shows what each step produced, including the parts that were not done.

**The question.** A small machine in someone's home records measurements and serves them
from a read-only local API. A Workers + D1 app, used through an AI chat, should get each
finished record. How do they connect?

## 1. Standing decision

An ADR already proposed a Tunnel with Cloudflare Access in front of the home machine's
API. Status: proposed, never activated. The decision log listed "transport to the app" as
open. So: reopened, with one candidate on file.

## 2. Chapters

| Chapter and section | Trade-off it names |
|---|---|
| 22, Private network connectivity | A tunnel needs no inbound listener, but losing it removes the path; test what the app does when the connector is unavailable |
| 22, VPC services | A Service binding limits the destination by construction; a Network binding needs policy as well |
| 14, User-generated content upload pattern | Upload completion and publication are separate states; bind publication to the exact bytes validated |
| 23, Give each fact an authority; Preserve identity across retries | One store owns the decision; the sender's stable identity is what makes a repeat safe |
| 26, The lock-in spectrum | How hard each option is to leave |

## 3. Facts verified in Cloudflare's docs (2026-12-04)

| Fact | Source |
|---|---|
| Workers VPC is in beta | https://developers.cloudflare.com/workers-vpc/ |
| Tunnel baseline: a replica on two dedicated hosts, 4 GB RAM and 4 cores each | https://developers.cloudflare.com/tunnel/platform/system-requirements/ |
| Request body limit for a Worker on a Free or Pro zone: 100 MB | https://developers.cloudflare.com/workers/platform/limits/ |
| D1: a string, BLOB or row is at most 2 MB | https://developers.cloudflare.com/d1/platform/limits/ |
| D1 `batch()` is one transaction; a failure rolls back the batch | https://developers.cloudflare.com/d1/worker-api/d1-database/ |
| Access service tokens authenticate machines with two headers, under a Service Auth policy | https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/ |

Unverified: the number of free Zero Trust seats (carried over from the earlier ADR).

## 4. Checks

| Check | Result |
|---|---|
| Reaching a machine on a private network | Points at outbound sending: the machine is one small host that is often off |
| Taking in a file or an outside record | Applies to the outbound option: stage first, accept in a separate confirmed step |
| Work that can arrive twice | Satisfied by the existing contract: owner ID plus record ID; different bytes are a revision |
| Writes that must land together | The accepted record and its child rows go in one `batch()` |
| Large integers | Open: confirm no ID in the record exceeds 2^53 − 1 |
| A proposal is separate from permission | The person confirms in chat before anything is accepted |
| The local-versus-production gap | Nothing deployed yet; recorded as untested |

## 5. Two designs

**A. The app calls in (Tunnel + Access).** `cloudflared` on the home machine, an Access
application with a service token, and the home API validating the Access token itself.

- Works only while the machine is on and online; otherwise the caller gets an error.
- One host, below Cloudflare's two-host baseline, so no redundancy.
- New code on the home machine: a second listener, token validation, an identity map, an
  audit log. New account setup: a zone hostname, Access, a tunnel.
- The app must know which hostname belongs to which person.
- The app holds nothing until it asks, and always reads the current record.

**B. The machine sends out (an inbox).** The person runs a send command; the machine
POSTs the record and its SHA-256 to the app. The app stages it in a D1 inbox table, the
person confirms in chat, and the app imports it in one batch.

- Works with a machine that is off afterwards; no inbound path, tunnel or hostname.
- A record is far below the 2 MB row limit, so staging needs no new storage service.
- A repeat send is safe by record identity. Acceptance is bound to the staged SHA-256, so
  a re-send between staging and confirming cannot swap the bytes.
- New code in the app: one endpoint, one table, one confirm action, expiry of unconfirmed
  rows. New code on the machine: a sender and a stored credential.
- It changes the contract's wording: the machine now offers records, where before the app
  only asked. The app still decides what is accepted.

**Comparison.** B needs less of Cloudflare, fails more gently and keeps the home machine
unreachable. A gives live reads, which nothing needs yet.

## 6. Prototype

Not run: both sides need the owner's yes before any build. The experiment is recorded
instead. Awkward part: a second send with different bytes arriving between staging and
confirmation. Pass condition: the confirm step accepts only the bytes whose SHA-256 the
person was shown, and the later send appears as a separate pending revision.

## 7. Record

> **Proposed, untested (2026-12-04).** Send records outbound from the home machine to an
> inbox in the app; the person confirms before import. The Tunnel design stays on file,
> not activated. Reopen when the app needs to read records that were never sent, or when
> Workers VPC leaves beta. Sources: chapters 14, 22, 23, 26 and the doc pages above.
