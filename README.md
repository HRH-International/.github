# HRH International

This is where HRH International keeps the code for its own software. Everything here is private and for HRH only.

## What is here

| Repository | What it is | Where it runs |
|---|---|---|
| [Olympus-Next](https://github.com/HRH-International/Olympus-Next) | HRH's own platform, being built to replace Odoo: orders, purchase orders, the warehouse, stock, records and credit notes | Vercel and Supabase |
| [hrh-website](https://github.com/HRH-International/hrh-website) | The HRH website | Cloudflare |

## New here?

- **Olympus:** read the [README](https://github.com/HRH-International/Olympus-Next#readme), then [getting started](https://github.com/HRH-International/Olympus-Next/blob/main/docs/getting-started.md).
- **A new Claude session on Olympus:** read [START_HERE.md](https://github.com/HRH-International/Olympus-Next/blob/main/START_HERE.md) first.

## How we work on Olympus

- **Every change goes through a pull request.** Nobody changes `main` directly, because whatever is merged there goes live.
- **The owner reviews and merges.** Claude builds, and never merges.
- **All checks must be green** before a merge, with proof of what was tested.

## Keep it safe

- **No passwords, keys or tokens in the code.** They live in the settings of the service that uses them.
- **No real customer or supplier names, prices, order numbers or email addresses** in the code, in examples or in pull requests. Use made-up ones.
- **Shared a password or key by mistake?** Tell the owner straight away so it can be replaced. Deleting it is not enough.
- **Only add people who need access,** and remove them when they no longer do.
