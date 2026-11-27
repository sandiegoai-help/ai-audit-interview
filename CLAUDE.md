# AI Audit Interview — Project Manager Context

## What This Project Is

An interactive AI-powered business audit interview system for
sandiegoai.help. A prospective client is guided through a conversational
interview that gathers information about their business operations —
lead handling, response times, follow-up processes, staffing patterns —
to identify where AI automation would have the highest impact.

The interview mechanism is similar to Sabia in structure: a chat-based
AI interaction with a defined persona and purpose. The persona here is
not an instructor but a business analyst — asking the right questions,
listening for operational gaps, and building a picture of the business
as the conversation unfolds.

## Status

**Very rough draft.** Concept and vision documented. No interface built.
No persona defined. No development has begun. This project folder exists
to hold the idea and provide a Claude Code instance context when
development begins.

## Eventual Destination

A live page on sandiegoai.help — likely under `/audit/` or a similar
path. Serves as an interactive intake mechanism that:
- Qualifies prospective clients before a discovery call
- Gathers operational detail that makes the first human conversation
  more productive
- Connects naturally to existing services (Lead Leak Audit, Practice
  Gap Audit, Instant Response System)

## Relationship to Existing Services

sandiegoai.help already offers:
- Lead Leak Audit ($297 one-time) — identifies where leads are being lost
- Practice Gap Audit ($297 one-time) — identifies operational inefficiencies

The audit interview is the interactive front-end to those services.
Rather than a static quiz, it is a conversational discovery that ends
with a recommendation and a path to purchase.

## Relationship to Sabia

Sabia is an AI instructor persona for a course. The audit interviewer
is a business analyst persona for a sales and discovery process. Same
mechanism (chat interface + Claude API + defined persona). Different
purpose, audience, and voice entirely.

Both draw on the same Lambda/API Gateway infrastructure pattern being
developed in ai-foundations-lab.

## GitHub

sandiegoai-help account — `git@github-sdaih:sandiegoai-help/ai-audit-interview.git`
Remote not yet connected.

## Standing Rules

- Verify work before committing: run it, render it, or otherwise confirm the actual result before offering it for commit — precondition for asking, not a substitute for the user's sign-off. See `~/OVERSEER-MANUAL.md` → "Verify Before Committing" (2026-07-22).
- No file deletions without explicit instruction from the user
- No permanent changes without confirmation
- Advise first — this is a concept project until the user initiates development
