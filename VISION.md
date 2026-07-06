# AI Audit Interview — Vision

*Founded: 2026-07-01 | Status: Rough draft concept*

## The Problem It Solves

A prospective client lands on sandiegoai.help. They are interested but
not yet sold. They don't know exactly where their business is losing
leads or time, and neither does Diego until after a discovery call.
The audit interview bridges that gap — gathering the operational picture
before the first human conversation, so that conversation is diagnostic
and specific rather than exploratory and generic.

## How It Works (Concept)

A prospective client clicks into the audit interview from sandiegoai.help.
An AI interviewer — with a defined professional persona — opens a
conversation and begins asking questions:

- How do you currently handle a new lead that comes in after hours?
- How long does it typically take your team to follow up?
- What happens to a lead if no one responds within the first hour?
- How many appointments per week does your business need to be healthy?

The questions adapt based on answers. A business that says "we respond
within 15 minutes" gets different follow-up questions than one that says
"someone checks the inbox in the morning." The interview is not a static
form — it listens and adjusts.

At the end, the client receives a summary of what was discussed and a
recommendation for which service addresses their most significant gap.
That recommendation connects directly to a service page or booking path.

## The Interviewer Persona

Not yet defined. Distinct from Sabia. Professional, direct, businesslike.
Makes the prospective client feel heard and understood rather than sold
to. The goal is insight, not pressure. The sale follows naturally from
a client who feels their problem was accurately diagnosed.

## Connection to the Broader Ecosystem

- Feeds sandiegoai.help's existing service offerings
- Uses the same Lambda/API Gateway pattern as the Sabia chat interface
- Output (client answers + recommendation) could eventually feed a CRM
  or trigger an automated follow-up sequence (aligned with the services
  sandiegoai.help sells)
- Long-term: the interviewer's output could pre-populate a Lead Leak
  Audit report, making the paid audit faster to deliver

## What Gets Built First (When Development Begins)

1. Define the interviewer persona — name, voice, professional style
2. Write the core question flow — the conversation arc from open to
   recommendation
3. Build a static scripted mockup (same pattern as Sabia chat preview)
4. Get Diego's reaction before wiring any backend
5. Wire Lambda/API Gateway once the conversation arc is approved

## Open Questions

- Does the interviewer have a name and visual identity, or is it
  presented as a San Diego AI HELP tool without a named persona?
- What industries does the v1 interview cover? (All four verticals, or
  one to start?)
- Where does the interview output go? Email to Diego? Stored somewhere?
  Displayed to the client?
- Is there a paywall or friction point, or is the interview fully free
  to start?
