# Public Web Attribution Display Audit

**Date:** 2026-12-28  
**Scope:** Publicly crawlable Design Orchard and Atlas pages; repository domain-package metadata  
**Status:** Findings recorded; production site changes NOT deployed

## Observed public presentation

### designorchard.net

The public homepage identifies Design Orchard LLC as the root company and Design Orchard as the public identity. It displays “Design Orchard™” in the page title/brand header while the page primarily presents the company ecosystem and its two operating branches. The content does not clearly establish that the page context is an offering of goods.

**Finding DO-WEB-001 — Review mark context.** Under the owner-approved rule, use plain “Design Orchard” for compact organizational presentation; use “Design Orchard™” for goods and “Design Orchard℠” for services. The homepage title/header should be reviewed and likely use the plain organizational form unless a specific goods offering is being identified.

### atlas.designorchard.net

The Atlas page lists “KEJ Studio™” as a primary organizational branch and describes it as a creative, media, design, and production branch.

**Finding DO-WEB-002 — Branch label uses goods mark without goods context.** The branch identity should be displayed as “KEJ Studio” in the organizational map. Use “KEJ Studio™” when identifying goods and “KEJ Studio℠” when identifying services. The current branch label should be reviewed and corrected in the website source.

### DrMarchand’s Laboratory and KEJ Studio websites

The public crawler and repository inspection did not establish the editable source tree or deployment path for all live pages. The domain-package folders in the DesignOrchard.LLC repository explicitly describe themselves as documentation/source coordinates, not the public website itself.

**Finding DO-WEB-003 — Source/deployment mapping incomplete.** Do not edit a live page until its authoritative source repository, build process, hosting target, and rollback mechanism are confirmed.

## Approved interpretation

- Legal entity: Design Orchard LLC.
- Compact company header: Design Orchard.
- Company goods: Design Orchard™.
- Company services: Design Orchard℠.
- Laboratory legal DBA: Design Orchard LLC d/b/a DrMarchand’s Laboratory.
- Laboratory compact reference: DrMarchand’s Laboratory.
- Preferred Laboratory software/goods brand: DrMarchand’s Lab⚛︎ratory™.
- KEJ Studio legal DBA: Design Orchard LLC d/b/a KEJ Studio.
- KEJ compact branch reference: KEJ Studio.
- KEJ goods: KEJ Studio™.
- KEJ services: KEJ Studio℠.

## Evidence and change boundary

Public observations were made from the crawlable pages at:
- https://designorchard.net/
- https://atlas.designorchard.net/

Repository domain-package metadata is in:
- https://github.com/DrMarchand/DesignOrchard.LLC/tree/main/DesignOrchard.net
- https://github.com/DrMarchand/DesignOrchard.LLC/tree/main/drmarchandslaboratory.com
- https://github.com/DrMarchand/DesignOrchard.LLC/tree/main/kejstudio.com

No production web page, server file, DNS record, hosting configuration, or deployment target was changed during this audit. Findings are recommendations for the next source-to-deployment mapping pass.
