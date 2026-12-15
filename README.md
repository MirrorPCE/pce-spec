# PCE Interface Specification

> *What a PCE needs from the operating system*

> **RFC v0.1 (draft)** — Request for Comments. Issues welcome.  
> Mirror Project · [mirrorpce.com](https://mirrorpce.com)

## What is a PCE?

**PCE — Personal Cognitive Exoskeleton**: an AI that works for you, with your
data kept on your own phone, and you can see what it did with your things.

**Positioning**: We are not an OS. We are not another agent platform.
A PCE does not compete with the OS, with agents, or with the cloud —
it stands beside the user. It works alongside the tools you already use.
**Strengthen everything, replace nothing.**
The only test: *sovereignty and memory belong to the user.*

## The Six Criteria

A system qualifies as a PCE only if it meets all six:

| # | Criterion | Meaning |
|---|-----------|---------|
| 1 | User-owned | The agent is yours; it exists without any vendor account |
| 2 | Can run on your phone | Can run a small model on your own phone; a cloud model only if you add your own key |
| 3 | Remembers what you told it | It remembers what you told it, in your own words |
| 4 | Privacy you can check | Privacy you can check: nothing leaves until you open the door; each door can be closed |
| 5 | Cross-ecosystem neutral | Not locked to any vendor's ecosystem |
| 6 | Runs on hardware you already own | Android 12 or newer, a phone you already own |

## Form

Android phone.

## What this repository is

This spec defines **what a personal AI needs from the phone**.
See [SPEC.md](SPEC.md).

It is published as an open RFC. Open an issue to comment on any section.

## Related Repositories & Three-Layer Licensing

- **Interface Contract (`MirrorPCE/router-api`)**: Narrow Kotlin interfaces (`MirrorRouter`, `MirrorPilot`), JSON Schemas (`https://mirrorpce.com/schemas/`), safety tiers, and `FallbackRouter` / `FallbackPilot` — licensed under **Apache License 2.0**.
- **Reference Implementation — Mirror Origin (`镜·始`, codename *Kawagebo*)**: Source-available Android app (`Android 12+`), in stabilization under **PolyForm Noncommercial 1.0.0** + Additional Permission (free for personal use; commercial use requires written permission from `contact@mirrorpce.com`).
  *Kawagebo* is the sacred peak of the Meili range that no one may summit; we borrow the name in tribute — a guardian that exists **only to carry you across into the AI era**（只为渡你入AI新时代）.
- **Closed-Source Companion Dual Engines (`Mirror-Router` + `Mirror-Pilot`)**: Owned and maintained by **JadeAurum (玉可金)** as permanently closed-source proprietary engines authorized for official Mirror Origin releases (no standalone free binary SDK distribution).

## License

- Specification text (this repository): **CC BY-NC 4.0** — see [LICENSE.md](LICENSE.md).
- Narrow interface contract: **Apache License 2.0** — see `MirrorPCE/router-api`.
- Reference implementation: **PolyForm Noncommercial 1.0.0** + Additional Permission.

---
*Mirror Project · [mirrorpce.com](https://mirrorpce.com) · 2026*
