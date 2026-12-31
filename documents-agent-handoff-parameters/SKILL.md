---
name: documents-agent-handoff-parameters
description: Write a technical handoff for another implementing agent as official parameters and measured data only, with unproven claims kept separate and no design guidance unless explicitly requested.
---

# Agent Handoff Parameters Document

## When to apply

- Apply this when the reader is another implementing agent, or when the requester asks for official parameters and measured data.
- Default to parameters only for that reader unless design, architecture, or implementation guidance is explicitly requested. A capable implementing agent usually needs the facts, not a second design opinion layered on top of them.
- Keep any chat summary inside the same boundary: describe only what the document contains.

## Write only parameters and measurements

- Include official parameters with the source page and the date checked: endpoints, authentication shape, limits, prices, quotas, and credential types.
- Include your own measured data with the conditions that produced it: request and response shape, status, cost, elapsed time, sample size, and model or account tier.
- Define each timing metric before reporting it. Split first event from first content when a stream emits reasoning or progress events first — the two numbers answer different questions.
- Label the provenance of every claim: official, measured, official-and-unmeasured, or unproven. Keep unproven claims in their own section instead of blending them into the parameters.
- Leave out architecture, scheduling, rate-limit design, configuration recommendations, failover plans, checklists, rollback plans, and compliance or risk sections unless they were asked for.
- Leave secret values out of the document. Describe only the credential type and where it is created.
- One exception to leaving things out: limits involving credentials, payment, irreversible actions, or compliance red lines are parameter facts, not design guidance. State them even when they were not asked for — omitting them does not keep the document clean, it makes it unsafe to implement from.

## Check absence claims before writing them

- Search the official documentation for indirect routes before writing that a capability has no API — including estimate, preview, usage, and balance fields on other endpoints. A capability often hides as a field on an endpoint named for something else.
- When the search comes up empty, write "not found in the sources searched" and name those sources, instead of stating that the capability does not exist.
- Label an official route you could not run as official-and-unmeasured, and include the smallest request the reader can use to verify it.

## Update the same document

- Revise the same file when a correction or a new measurement arrives, and say in chat which claim changed and what replaced it.
- Scan the headings before delivering and remove any section that tells the reader how to design or build the system.

## Alternatives

- Check the conversation for who the reader is first; ask one short question only when the audience is unclear and the answer would change whether guidance belongs in the document.
- When both are wanted, offer the design guidance as a separate document so the parameters file stays clean for the implementing agent.
