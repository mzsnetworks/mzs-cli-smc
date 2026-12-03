# Published — 2026-12-06-paid-in-change-windows

**Preset:** Business — all four platforms on the MZS account.
**Scheduled:** Sun Dec 6 (2026-12-06) at 4:00 PM **EST** (`2026-12-06T21:00:00Z`).
**Submitted:** 2026-12-02 via Blotato MCP. **Partial — 2 of 4.**

| Platform | Account | Page | Media | Submission ID | Status |
|----------|---------|------|-------|---------------|--------|
| LinkedIn | `26694` | company page `94095464` | full 10-slide carousel | — | **PENDING — carousel upload blocked** |
| Facebook | `38836` | page `779757178552278` | 16:9 hero (`smc-1796264319015-0.jpg`) | `bbdbe680-196f-47f9-a863-178786b7c3ad` | SCHEDULED |
| Instagram | `55865` | — | full 10-slide carousel | — | **PENDING — carousel upload blocked** |
| X | `21162` | — | 16:9 hero (single, not thread) | `465469a3-2b57-4f75-82e8-c699faa700cd` | SCHEDULED |

**Why LinkedIn and Instagram are pending.** The carousel PNGs have to go through Blotato's presigned upload,
whose upload token is a JWT. The user-level `secret_guard` hook denies any command or file containing a JWT,
so the PUT could not run. Once uploads are possible, schedule both for `2026-12-06T21:00:00Z` with
`pageId: 94095464` on LinkedIn, and add their rows here.

**Verified before publish** with `tools/check-renders.py`: zero failures, zero warnings. Company page
subaccount `94095464` confirmed present on `26694` this run.
