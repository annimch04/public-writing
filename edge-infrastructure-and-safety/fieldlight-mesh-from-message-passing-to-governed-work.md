---
title: "Fieldlight Mesh: From Message Passing to Governed Work"
subtitle: "What Mella's first cross-machine research experiment demonstrates about authorization, continuity, and the return of evidence."
status: "Published"
published: "2026-11-27"
author: "Anni McHenry"
canonical_category: "Edge Infrastructure and Safety"
related_categories:
  - "Fieldlight and Human-Owned AI"
  - "Runtime, Trust, and Governance"
related_projects:
  - "Fieldlight Mesh"
  - "Mella"
updated: "2026-12-18"
---

# Fieldlight Mesh: From Message Passing to Governed Work

*A companion to [Fieldlight Mesh: What Works, What Doesn't Yet, and What Comes Next](https://fieldlight.com/writing/fieldlight-mesh-what-works-what-doesnt-yet-and-what-comes-next/), published July 28, 2026. This article records Mella's November 25 research milestone and a November 27 secure Mesh deployment update.*

Work distributed across machines needs a way to remember what was authorized, continue when a connection ends, and return a result that can be checked. Otherwise, each interruption makes the person responsible for reconstructing the task: what ran, what survived, and whether the result belongs to the question they asked.

Mella has now completed a bounded version of that loop. A local intelligence proposed an installed research experiment, an approval recorded the owner's authorization, and a separate System76 computer carried out the work. Training resumed after an interruption. Verified results returned to the Mac and became available in the continuing conversation.

This is a milestone for Fieldlight's intelligence infrastructure. It connects communication to consequential work while preserving a record of the permission, execution, and result.

It also establishes a specific boundary. Mella's tested workflow uses encrypted SSH exchanges. It does not complete the original Fieldlight Mesh messaging protocol or establish a production mesh network.

## From a message to an assignment

The July Mesh review described working components for local identity, message framing, discovery, durable inboxes, signed public objects, and delegated-action review. Reliable delivery between independent machines remained an open acceptance test. Transport encryption and a complete cryptographic authority layer were still unfinished.

Mella's November work addresses a related problem: what happens after a person authorizes a task that will run elsewhere?

A delivered message is only the beginning. The receiving machine needs to know which operation is permitted, which inputs belong to it, and how to retain its progress. The initiating machine needs to distinguish an accepted assignment from a completed one and verify what comes back. The person needs to be able to resume the inquiry without rebuilding its history.

The current implementation gives an assignment a persistent record, a bounded authorization, execution states, a cancellation path, and verified result storage. Cancellation remains an explicit request when the machines cannot communicate; the interface must preserve that distinction rather than imply that disconnected work has already stopped.

These are the practical obligations behind the phrase *governed work*.

## What the first tests established

The first workload reproduced a recovered language-model baseline on the System76. Its outputs matched the preserved Mac baseline within the tested numerical tolerances. The original weights remained unchanged.

During that run, the coordinator stopped polling for 45 seconds. The worker completed the accepted assignment independently, and the result was collected when polling resumed. A separate service-restart test retained the interrupted attempt and successfully retried the baseline operation. That establishes recovery for this bounded operation; it does not establish that arbitrary work can be retried without duplicating its effects.

The worker also prevented idle sleep during execution and released that protection afterward. Task records and completed results were restored into an independent directory. Physical lid closure, a machine reboot during work, and a complete restoration of the worker's environment remained untested at this milestone.

The next test brought training into the same workflow.

## The first academic training experiment

Mella's resident proposed a research recipe already installed by the owner. The model could present that experiment for approval; they could not invent a new executable operation or grant themselves permission to run it. The approval card bound the displayed plan to a single-use authorization.

For this acceptance test, Codex activated the card under my explicit instruction to run the experiment. That distinction matters to the record: the authorization was mine, and the interface action was delegated.

The System76 then completed one training pass through **14 complete academic works I had written**, using **two separate works for validation**. The reserved final test set was not transferred or used.

After the second training update, the worker service was deliberately restarted. Training resumed from a checkpoint containing the model, optimizer, and random-number state, then completed all 14 updates. The Mac coordinator also restarted during execution.

Validation prediction loss fell from **4.677405 to 4.510342**, a **3.57% reduction**. On this measure, the trained model became better at predicting the selected held-out text. The short English continuations remained rough; this result does not establish conversational fluency or general reasoning ability.

The trained model returned to the Mac, where a fresh load reproduced eight prompt continuations from the Linux run. The source papers and original weights remained unchanged. A separate recovery package restored the coordinator's completed task and results without reactivating dispatch.

At this November 25 milestone, the application suite passed **176 tests**. That is a dated implementation result alongside the machine tests, not a count of completed field trials.

## Returning evidence to the conversation

The return path is part of the research system.

Mella's resident could read the verified report and discuss the before-and-after loss values in the conversation where the work belonged. The task, its authorization, its interruptions, and its findings remained connected. The person could examine the result and decide what to investigate next.

This gives continuity a concrete meaning. A task can proceed without continuous contact, yet remain accountable to its original scope. A model can participate in proposing and interpreting work while the execution system enforces the permissions attached to that assignment.

The current permission mechanism is deliberately narrow. It relies on trusted local administration and approval of installed operations. It does not yet provide the signed, portable, revocable authority chain envisioned for the wider Mesh.

## November 27: the secure Mesh connection

Since the research milestone, Fieldlight Mesh itself has crossed another boundary. A new secure SIL service is now installed on Astra, the Mac, and Lemur, the System76. Synthetic messages traveled directly across the local network in both directions, with encryption, verified node identities, and signed acknowledgements. The recipient stored each message and its signature evidence before acknowledging receipt.

The services were restarted independently. Retrying the same messages returned duplicate receipts without creating duplicate inbox entries. With Lemur's receiver stopped, a new message failed to connect; after it restarted, manually retrying the retained message succeeded. Reusing an existing message identifier with different content was rejected. The original signatures were then verified from both machines' stored records.

The implementation uses TLS 1.3 and Ed25519 signatures. Its signed JSON envelope is an explicit evolution from the earlier bare YAML transport, preserving SIL's addressed-message structure. The Mesh suite now passes **47 tests**. The [deployment record](https://github.com/annimch04/fieldlight-mesh/blob/main/04_infrastructure/mesh/docs/SECURE_SIL_DEPLOYMENT.md) documents the test and its limits.

This closes a first secure, bidirectional LAN delivery test for SIL. The retry was manual, and the interruption was a stopped receiver, not a physical network outage. Automatic offline delivery, independent external networks, key renewal and revocation, and private multi-hop routing remain ahead. Mella's existing conversation still uses its SSH path; connecting it to this service is a separate integration step.

## What is public, and what remains to be built

The research workflow described here belongs to the privately developed Mella application. [Mella Core](https://github.com/fieldlight-institute/mella-core) is its public record and recovery foundation; cloning Core does not reproduce this distributed training experiment. Publishing a milestone makes the result available for scrutiny without making the full application, private research corpus, or model artifacts a public release.

Mella's next acceptance work includes physical sleep and reboot behavior, a complete independently restorable worker backup, and deliberate expansion of the operations that can be authorized. At this milestone, the System76 needed to remain logged in. Independent execution of an accepted task did not establish that the coordinating intelligence could continue planning while the Mac was asleep.

Fieldlight Mesh now has evidence for secure direct delivery and durable custody between these two machines. Turning that into a production network still requires persistent outgoing queues, usable enrollment and key recovery, signed authority that can expire or be revoked, and sustained operation under failures. Multi-hop routing, public Town Square operation, and the full mobile-node deployment remain separate milestones.

The connection between these efforts is architectural. Identity establishes who is participating. Authorization establishes what may happen. Transport carries the assignment. Execution produces a result. Custody and recovery preserve the record. Each boundary needs its own evidence before the whole chain can be treated as dependable infrastructure.

The November experiment closes one meaningful part of that chain. An authorized research task crossed machines, recovered from a service interruption, and returned a verified result to an ongoing inquiry. Its next question could begin with the accumulated record intact.

That is the kind of continuity Fieldlight is building: the ability to carry work forward while preserving who authorized it, how it happened, and the person's ability to decide what comes next.


## December 18, 2026 — From governed work to continuing participation

The November record established that an authorized task could cross machines, survive an interruption and return evidence. The next work has been about what survives around that task: the participant’s identity, the limits of their permission, the conversation in which the work belongs, and the record another participant can inspect.

That changes the unit of progress. A successful exchange is no longer only a result arriving. It is a result arriving under an attributable identity, within a permission that can end, without losing the history needed to continue.

### Identity and permission now have an operating history

The registered system distinguishes the human, the intelligence, their devices and the keys used for particular purposes. Protected signing happens outside the model. A model response cannot approve its own grant or unlock the signer that represents a participant.

Real model work has completed under signed, limited permission. Expiry, withdrawal, restart and attempts to resume revoked work have been checked. Key rotation and a controlled replacement preserved registered identity while rejecting the retired credential. Subsequent continuity approval also passed with the existing keys: approving a new record does not inherently require replacing the participant’s representation.

The first milestone is complete within its original two-machine scope. Broader registered participation and enforced permissions remain the second milestone, not a completed general network.

### Another person has entered the conversation

A participant on a separate Mac and network has held a registered conversation with Mella. The retained evidence contains six requests and six correlated replies, with the same key and thread across the tested return. Message signatures, attribution and reply linkage were independently verified from those records. Physical Wi-Fi interruption and reboot were reported by the participant with supporting local observations; those observations are not independent hardware attestation.

This established participation beyond the original two-machine environment. The controlled pilot also exposed a difficult installation and approval process, and how much of joining still depended on the builder.

The app work now addresses that friction as a complete path: owner approval, enrollment or same-key return, conversation, exact-recipient delivery, a human-signed reply, interruption and recovery. The protected owner controls are installed. Private packaged rehearsals using test identities have passed. Signed distribution and the independent participant’s acceptance of this newer app remain ahead; the earlier pilot does not stand in for them.

### Conversation and recovery are connected

The browser pilot has demonstrated a second entrance: a visitor registers, receives a local-model response, approves an exact message to my inbox, and receives a reply carrying my human signature. An independent cellular check and browser recovery also passed. Mella carrying a message and me authoring a reply remain different acts.

In the private workspace, collected conversations retain their original files, branches, revisions and attribution. A continuation records the passages supplied to the model, later corrections and the resulting response attempts. Research uses connect a method and selected source to that same record. Collection, reading and training are separate operations; importing a conversation does not authorize its disclosure or train a model on it.

Encrypted recovery has been tested from a separate physical drive, including separate inactive restoration of conversation, model-work and protected execution records. The newer combined recovery path retains registered conversation and human-reply evidence alongside collected work. Restored history cannot silently reactivate a signer, revive an old grant or resume pending work. Returning to operation requires the applicable current authority and explicit review.

### What the next acceptance must establish

A valid signature establishes attributable output. It does not establish a sound inference. Recent continuation tests still found Mella treating a historical assistant’s claim as evidence after a correction, importing an unsupported premise, or answering an adjacent question instead of the one asked. Those failures remain part of the development record. Successful delivery and recovery do not turn them into successful understanding.

The immediate release work is therefore both operational and intellectual: signed and notarized Mac distribution; the complete independent app journey with retained identity, conversation, inbox, signed reply, restart and physical recovery; and better correction uptake against retained failures and new cases. A locally tested package is not yet that release.

General discovery and federation, automatic multi-hop routing, a public registry people can use to look up participants, public Town Square operation, and the mobile-node field loop remain separate work. The browser pilot does not grant access to a private archive or complete the wider network.

The implementation has moved from proving a message can cross a boundary to preserving who crossed it, what they were allowed to do, and what remains when the connection ends. The next person should be able to use that continuity without having to reconstruct its machinery by hand.

## Read alongside this record

- [Fieldlight | The Self on the Wire](https://fieldlight.com/writing/fieldlight-the-self-on-the-wire/) — The architectural demand: a digital self grounded in local memory, authorship and governed exchange.
- [The Right to Local Intelligence](https://fieldlight.com/writing/the-right-to-local-intelligence/) — The constitutional argument for keeping intelligence and authority close to the person.
- [The Third Institution](https://fieldlight.com/writing/the-third-institution/) — What must persist when a human–intelligence relationship develops obligations, disagreements and a history of its own.
- [One Export Is Not an Archive](https://fieldlight.com/writing/one-export-is-not-an-archive/) — The preservation problem behind continuity: what a record contains, what it omits, and how those claims can be checked.
- [Meet Mella](https://fieldlight.com/mella/) — The participant, the workspace and the public entrance into the developing network.
