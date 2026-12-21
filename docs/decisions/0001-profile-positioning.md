# 0001: Position the profile as "AI Systems Builder"

**Status:** Proposed (December 2026)

## Context

Bolaji is targeting AI engineering roles.
He is not a traditional software engineer, but he has designed and shipped 20+ agent systems and skills, most of them in private repos.
The old profile README was GitHub's default starter text.

## Options considered

1. Developer-style profile: language badges, stats cards, project screenshots.
2. Executive-style profile: resume summary, titles and outcomes.
3. AI systems builder: lead with how his agent systems are designed, backed by executive scale and infrastructure roots.

## Decision

Option 3.
It shows engineering judgment (architecture, evaluation, guardrails, version control) that reviewers look for, and it is honest about a non-traditional path.

## Trade-offs accepted

- No GitHub stats cards for now: public commit volume is still low and would undercut the story.
- Builds are described at capability level only, because the repos are private and some belong to employers or clients.

## How to reverse

Edit `README.md` and `assets/` on a new branch and merge through a PR.
Previous versions stay in git history.

## Guardrails

- Public facts only about Per Scholas. No internal goals or figures that aren't already public.
- No client data, pricing or confidential details from Shared Lane or Infoteklogistics.
- No email address or phone number.
