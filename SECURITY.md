# Security

## Reporting a weakness
Report privately, never in a public issue, pull request or discussion, through a private security advisory:
https://github.com/jumpcheck/jumpcheck/security/advisories/new

Include what you found, how to reproduce it, and the impact as you see it. We agree a disclosure timeline with you
before anything is made public, and credit you if you want it.

### Response targets
- We acknowledge a report within 5 working days.
- For a confirmed weakness we give you a fix or a plan with dates within 30 days.

These are targets for a small project, not guarantees; if we need longer we say so and why.

## Supported versions
| Version | Supported |
|---|---|
| 0.1.x (preview) | yes, the latest patch release gets fixes |
| older | no |

## Scope
In scope: this repository's own code and how Jumpcheck composes its components. A weakness in an upstream component
goes to that project; tell us too if the composition makes it worse.

Out of scope here: the full threat model, the residual-risk register and any live deployment. They are kept with the
maintainer; ask privately if a report needs them.

## Status
Pre-release (0.1.x preview): not for production; formats may change before 1.0.
