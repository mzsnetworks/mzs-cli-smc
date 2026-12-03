# Published — 2026-12-11-if-you-trusted-your-data

**Preset:** Business — all four platforms on the MZS account.
**Scheduled:** Fri Dec 11 (2026-12-11) at 4:00 PM **EST** (`2026-12-11T21:00:00Z`) on every platform.
**Submitted:** 2026-12-02 via Blotato MCP. All four accepted, no failures.

| Platform | Account | Page | Media | Submission ID | Status |
|----------|---------|------|-------|---------------|--------|
| LinkedIn | `26694` | company page `94095464` | full 10-slide carousel | `4b8d48b3-6455-4f0b-ac67-2db552a4cdb2` | SCHEDULED |
| Facebook | `38836` | page `779757178552278` | 16:9 hero (`smc-1796265746939-1.jpg`) | `6e8eb8e3-f4e7-4e70-9145-6ef99c81401b` | SCHEDULED |
| Instagram | `55865` | — | full 10-slide carousel | `333ddee5-f17e-45b4-8b5a-715e8defdfdb` | SCHEDULED |
| X | `21162` | — | 16:9 hero (single, not thread) | `ffd43f4f-f008-4d8a-9d1f-99803eba4832` | SCHEDULED |

**Verified before publish** with `tools/check-renders.py`: zero failures, zero warnings. Company page
subaccount `94095464` confirmed on `26694` this run and `pageId` passed explicitly. All ten slides were
uploaded via presigned URL and fetched back byte-identical to the local PNGs. Slides rendered after the
webfont fix in `tools/render-carousel.mjs` (Cormorant Garamond + Lato confirmed by eye).
