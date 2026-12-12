# Paddlewheel API docs

API reference for the three Paddlewheel products, one Markdown file each. Every API needs a key from that product's dashboard.

| Product | What it does | Docs |
|---|---|---|
| Postbound | Send and receive email | [postbound.md](postbound.md) |
| Loon | Manage VPS and game servers (beta) | [loon.md](loon.md) |
| UserCue | Feedback boards, roadmap and changelog | [usercue.md](usercue.md) |

## Where the content comes from

Each file is built from that product's own docs, and the source repo and commit are noted at the top of the file.

| File | Source |
|---|---|
| `postbound.md` | `Paddlewheel-Inc/postbound-docs`, `content/docs/` |
| `loon.md` | `Paddlewheel-Inc/loon-client`, `docs/api/openapi.json` |
| `usercue.md` | `Paddlewheel-Inc/usercue-docs`, `src/docs/api.mdx` |

When an API changes, update the product docs first, then copy the change here and bump the commit in the file's source comment.
