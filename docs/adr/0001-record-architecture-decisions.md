# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-03
- **Deciders:** Rudric Cheonwi (owner), Claude Code (pair programmer)

## Context

CloudLift is built incrementally over eleven phases, largely with an AI pair programmer, and is meant to be
read later by people who were not present: hiring managers, clients, and future-me. Many choices in it are
trade-offs that are not obvious from the code alone — single NAT Gateway in lab mode, an SSE-S3 exception for
ALB logs, CodeDeploy rather than ECS-native blue/green, the EC2/Fargate split. Without a record, the reasoning
is lost and the choices look arbitrary or get silently reversed in a later phase.

`CLAUDE.md` guardrail 9 already requires an ADR for every meaningful choice; this ADR defines the format.

## Decision

We record architecturally significant decisions as **Architecture Decision Records** in `docs/adr/`, using
the lightweight format described by Michael Nygard
(<https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>).

- **File name:** `NNNN-kebab-case-title.md`, numbered sequentially, never reused.
- **Sections:** Status, Date, Deciders · Context · Decision · Alternatives considered · Consequences.
  "Alternatives considered" is mandatory for anything with a credible alternative and should compare them on
  the axes that matter here: cost, security, operability, failure behaviour, and lab teardown time.
- **Status values:** Proposed → Accepted → (Deprecated | Superseded by NNNN). Accepted ADRs are immutable apart
  from status changes; a change of mind is a new ADR that supersedes the old one.
- **When:** in the same branch/PR as the change it justifies, so reviewers see decision and code together.
- **Significant means:** a new AWS service, a security or encryption exception, a cost-driven compromise,
  a deviation from `docs/PROJECT_SPEC.md`, a change to the network plan, or anything an interviewer might
  reasonably ask "why did you do it this way?".

## Alternatives considered

- **No formal records; rely on commit messages and PR descriptions.** Zero overhead, but reasoning is
  scattered and hard to find, and the showcase README cannot link to it.
- **A single `DECISIONS.md` log.** Easy to start, but grows unwieldy, invites in-place edits that erase
  history, and produces noisy diffs.
- **Heavier templates (MADR full, arc42).** More structure than a single-owner lab needs.

## Consequences

- Each phase that makes a significant choice adds an ADR; the phase is not done without it.
- The README's "Key decisions" section links to ADRs instead of re-explaining them.
- Small overhead per decision, paid back when defending the design in interviews.
- Planned ADRs at kickoff: 0002 single NAT in lab mode · 0003 ALB-logs SSE-S3 exception ·
  0004 EC2 vs Fargate split · CodeDeploy vs ECS-native blue/green · worker→rewards authentication ·
  hosted zone in bootstrap · no WAF on the HTTP API (numbers assigned when written).
