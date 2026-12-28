# Design Orchard LLC

> The legal and operating company for a creative-technology ecosystem built around research, software, design, preservation, and deliberate release.

**Public company surface** · **Evidence before claims** · **Private machinery stays private**

## Company map

| Surface | Role |
| --- | --- |
| Design Orchard LLC | Legal and operating company |
| Design Orchard | Compact public company presentation |
| Design Orchard™ | Company-branded goods |
| Design Orchard℠ | Company-branded services |
| DrMarchand’s Laboratory | Computing, computer business, research, development and software |
| KEJ Studio | Graphic design and creative production |

DrMarchand’s Laboratory and KEJ Studio are sibling DBAs under Design Orchard LLC. Their tools and records may connect without collapsing into one namespace.

## Operating model

```mermaid
flowchart LR
    DO[Design Orchard LLC] --> LAB[DrMarchand’s Laboratory]
    DO --> KEJ[KEJ Studio]
    LAB --> ENG[Engine execution]
    LAB --> OS[OS presentation and routing]
    KEJ --> CANVAS[Creative production surfaces]
```

The execution system and the presentation system are deliberately separate: **DrMarchand’s ⚙︎ Nɛuro-Forge Engine** executes within delegated permission; **DrMarchand’s OS™** presents, navigates, and routes state.

## Public boundary

This repository is the company-level public documentation surface. It should contain company structure, published relationships, and release-safe documentation - not credentials, private device identities, Vault topology, private storage locators, unpublished production markers, or working secrets.

Internal operating doctrine belongs in private repositories or controlled storage. Public history may preserve older material as provenance, but current documentation must not present superseded internal detail as live architecture.

## Repository guide

- [ARCHITECTURE.md](ARCHITECTURE.md) - current public ecosystem relationships.
- [BUSINESS-STRUCTURE.md](BUSINESS-STRUCTURE.md) - legal root, DBA lanes, and attribution routing.
- [ATTRIBUTION-AND-BRAND-DISPLAY-STANDARD.md](ATTRIBUTION-AND-BRAND-DISPLAY-STANDARD.md) - owner-approved controlled standard.
- [NOTICE](NOTICE) - repository notices and copyright boundary.
- [Public Web Attribution Display Audit](Reports/PUBLIC-WEB-ATTRIBUTION-DISPLAY-AUDIT-2026-12-28.md) - observed public-page display mismatches and deployment-source follow-up.
- [LICENSE](LICENSE) - repository license terms.

## Release rule

```text
WORK -> TEST -> VALIDATE -> REDACT -> PUBLISH
```

A file, schema, commit, screenshot, or checksum proves only what it directly demonstrates. Public visibility does not by itself establish deployment, completion, ownership, licensing, or commercial availability.

## Authority

**Legal and operating company:** Design Orchard LLC

Work-specific authorship, copyright, licensing, and publication records control the rights attached to individual artifacts. Brand marks and machine identifiers remain separate from the legal entity name.

---

**Design; From the Ground, Up.**

## Brand display

Use [ATTRIBUTION-AND-BRAND-DISPLAY-STANDARD.md](ATTRIBUTION-AND-BRAND-DISPLAY-STANDARD.md) as the current authority. [BRAND_DISPLAY_STANDARD.md](BRAND_DISPLAY_STANDARD.md) remains as a compatibility entry point.
