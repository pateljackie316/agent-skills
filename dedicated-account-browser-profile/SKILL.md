---
name: dedicated-account-browser-profile
description: Keep a secondary account signed in across agent browser tasks by giving it a dedicated named browser profile, checking the network exit before sign-in or signup, and reusing the stored session instead of asking for the password again.
---

# Dedicated Account Browser Profile

Use this when an AI agent drives a cloud browser and a secondary account
(a spare Google account, a test account, a work account) must stay signed
in across tasks without mixing with the main account.

## Open every task for that account in its own profile

- Create one dedicated, named browser profile for the secondary account,
  and open every browser task for that account in that profile.
- Look up the profile's actual id before starting a task; do not assume
  the profile name is the id your browser tool expects.
- Keep the secondary account out of the default profile and keep main
  accounts out of the dedicated profile, so cookies and account-chooser
  entries never mix.
- Write down the profile name and the account-separation rule in your
  agent's notes, and check those notes before each task. Record a newly
  created profile only after it is verified working.

## Check the exit before sign-in or signup

- A profile isolates cookies; it does not bind or change the exit IP.
  Never promise the same IP on the next task.
- Before a first sign-in, a signup, or a sensitive account action, check
  the current exit region and any proxy/hosting flags from inside the
  dedicated profile.
- Report the exit check with its limits: a clean flag does not prove the
  address is exclusive, and a region mismatch can still trigger account
  verification.
- Ask the user before a location or onboarding choice that should match
  the exit, and carry the approved choice into the same browser task.

## Seed the session once and verify it

- Seed the session once in the dedicated profile through the secure
  sign-in flow or user takeover. The user enters the password or code
  through that flow, never in chat.
- Skip optional account-setup prompts during seeding, and change no
  account settings unless the user asked for that change.
- Verify the signed-in account on the account page (for a Google
  account, https://myaccount.google.com/) inside the same profile
  before reporting that the cookie is stored.
- Later tasks in the same profile should reuse the session — with the
  limit that the provider can still expire, revoke, or re-verify it.

## Reuse the session without a password card

- Prefer the site's "Continue with Google" or account-chooser path
  inside the dedicated profile when the account is already signed in
  there.
- If an email-and-password card appears for a site where the signed-in
  account path can authorize the same task, first verify the card really
  belongs to the current task and site; only then tell the user to
  ignore it and redirect the browser task to the signed-in path. A card
  you cannot attribute is treated as a real verification prompt.
- When a site asks for a password again, re-verify the session in the
  dedicated profile first; reseed only that profile, and only when the
  provider has expired or revoked the session.
- Keep each site's session in the same dedicated profile after its first
  sign-in, so later tasks for that account open already signed in.

## Alternatives

- If a fresh password sign-in is blocked as automated, a headed local
  Chrome profile bound to that account is a separate fallback — keep it
  distinct from the cloud browser profile.
- If the task only needs mail, calendar, docs, or drive access, an OAuth
  connector is cleaner than a browser session.
- If the cloud exit keeps triggering verification, route through the
  user's own browser, where the account is already signed in.
