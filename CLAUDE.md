# CLAUDE.md

Public documentation for partners who integrate Bring. This repo is public, and so is everything in it: no secrets, internal links, customer names, unreleased features, how our backend works inside, or how we build and deploy. Describe only what a partner sees: requests, answers and behavior. This goes for this file, commits and pull requests too.

## Which file to edit

| File | Where to edit it |
|---|---|
| `docs/claim-api.md`, `docs/demo-store.md` | Here |
| `docs/cashback-portal.md` | In cashbackPortal: its `README.md` |
| `docs/bringweb3-sdk.md` | In chromeExtension: `extension-files/bringweb3-sdk/README.md` |

The last two are generated copies: never edit them here, the change would be overwritten. A change at the source does not show here at once.

## Rules

- There is no lint, build or test. Check that links between the files work.
- Partners build against these pages. Describe only what is live in production: confirm it with a dev when you are not sure.
- Do not document a breaking change without the old behavior and what to do about it.
