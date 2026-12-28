---
name: sharecli
description: Share a page, doc or file as a link with the `share` CLI. Use to share, publish or host something, or to change a link shared earlier.
---

# sharecli

`share <path> --json` uploads to the user's own server and returns a link. Run `share --help` for every command and flag.

## Share

- Prefer one `.html` file with images inlined. For a folder, use relative asset paths (`img/a.png`, not `/img/a.png`). Share `.md` as-is: it renders as a styled page.
- Links are public and expire in 30 days unless the user says otherwise: "private" is `--private`, "keep it" is `--permanent`.
- Report the `url`, when it expires, and any `warnings` (skipped files, broken links). If private, add the `passcode` and `unlock_url` (opens without typing the passcode).

## Change

Update the existing share so its link stays the same: `share update <slug> <path> --json`. Find the slug with `share ls --json`. `share rollback <slug>` undoes an update.

`share rm <slug> --yes` deletes every version for good: confirm with the user first.

## When it fails

- Follow the `hint` in the JSON error.
- Command not found: `npm install -g @alesmartan/sharecli`.
- Unknown command or flag: the CLI is old, run `share upgrade --yes`.
- `not_configured`: ask the user which they want.
  - New server: `share setup`. It opens a Cloudflare login, so they must be at the machine. If it stops on R2, they enable R2 in the Cloudflare dashboard (needs a card, free tier is enough), then run it again.
  - Existing server: `share connect <url> --token <token>`. The token comes from `share config --reveal` on the machine that ran setup.
- Anything else: `share doctor`.
