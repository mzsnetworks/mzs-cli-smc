# Published — 2026-12-06-paid-in-change-windows

**Preset:** Business — all four platforms on the MZS account.
**Scheduled:** Sun Dec 6 (2026-12-06) at 4:00 PM **EST** (`2026-12-06T21:00:00Z`).
**Submitted:** 2026-12-02 via Blotato MCP. All four accepted, no failures (Facebook and X first; LinkedIn and Instagram later the same evening, once the carousel upload was unblocked).

| Platform | Account | Page | Media | Submission ID | Status |
|----------|---------|------|-------|---------------|--------|
| LinkedIn | `26694` | company page `94095464` | full 10-slide carousel | `feaa1825-eaa2-46b7-95b6-f05fa79146a3` | SCHEDULED |
| Facebook | `38836` | page `779757178552278` | 16:9 hero (`smc-1796264319015-0.jpg`) | `bbdbe680-196f-47f9-a863-178786b7c3ad` | SCHEDULED |
| Instagram | `55865` | — | full 10-slide carousel | `dca1ac38-9e64-40e2-b9e7-c622925a4b23` | SCHEDULED |
| X | `21162` | — | 16:9 hero (single, not thread) | `465469a3-2b57-4f75-82e8-c699faa700cd` | SCHEDULED |

**Why LinkedIn and Instagram went later.** The carousel PNGs go through Blotato's presigned upload, whose
token is a JWT, and the user-level `secret_guard` hook denied any command containing one. The user patched the
hook on 2026-12-02 to exempt storage upload tokens (payload limited to `url`, `upsert`, `scope: upload`, `iat`,
`exp`); every other JWT is still blocked. All ten slides were then uploaded and fetched back byte-identical to
the local PNGs before submission.

**Verified before publish** with `tools/check-renders.py`: zero failures, zero warnings. Company page
subaccount `94095464` confirmed present on `26694` this run.
