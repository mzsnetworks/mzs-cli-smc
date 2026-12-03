# Published — 2026-12-09-dr-is-a-staffing-plan

**Preset:** Business — all four platforms on the MZS account.
**Scheduled:** Wed Dec 9 (2026-12-09) at 4:00 PM **EST** (`2026-12-09T21:00:00Z`) on every platform.
**Submitted:** 2026-12-02 via Blotato MCP. All four accepted, no failures.

| Platform | Account | Page | Media | Submission ID | Status |
|----------|---------|------|-------|---------------|--------|
| LinkedIn | `26694` | company page `94095464` | full 10-slide carousel | `5b543a50-1aff-44f9-8b14-6c86b9b3b501` | SCHEDULED |
| Facebook | `38836` | page `779757178552278` | 16:9 hero (`smc-1796265746935-0.jpg`) | `294df5b1-01c0-4226-9517-0fd845aea604` | SCHEDULED |
| Instagram | `55865` | — | full 10-slide carousel | `46197c76-66e1-4cad-a1c6-9a336410af8c` | SCHEDULED |
| X | `21162` | — | 16:9 hero (single, not thread) | `124626b4-402d-4a5f-bd59-3cc5892deb76` | SCHEDULED |

**Verified before publish** with `tools/check-renders.py`: zero failures, zero warnings. Company page
subaccount `94095464` confirmed on `26694` this run and `pageId` passed explicitly. All ten slides were
uploaded via presigned URL and fetched back byte-identical to the local PNGs. Slides rendered after the
webfont fix in `tools/render-carousel.mjs` (Cormorant Garamond + Lato confirmed by eye).
