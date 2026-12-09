# passbolt-server

> **This skill contains no secrets or private identifiers.** Everything
> instance-specific comes from your own `.env` file, which you create and
> never commit.

Run a self-hosted Passbolt server from templates (this skill is its own
repository; the client skill is a separate repository installed beside this
one): the skill page
(`SKILL.md`), the install and admin pages, the recovery pages, and the
three server templates. Using a vault is the sibling skill
`passbolt-client`.

| Path | What it is for |
|---|---|
| `SKILL.md` | The skill: when to use it, the rules, the pages, how to verify |
| `server/README.md` | Install and first start; setting up the organisation metadata key; ports and files |
| `server/admin.md` | Health check, email, users, database access, backups and restore |
| `server/keyring-recovery.md` | Recovering the server's OpenPGP keyring |
| `server/env.example` | Every setting you fill in, copied to `.env` beside the compose file |
| `server/docker-compose.example.yml` | The four services, with every secret taken from `.env` |
| `server/Caddyfile.example` | TLS proxy in front of the application |
| `references/` | Accounts, the reverse proxy and certificates, the server key |

## Install the skill

1. Put the skill where your agent loads skills (run from this folder):

   ```bash
   mkdir -p ~/.hermes/skills/passbolt-server
   cp -r README.md SKILL.md LICENSE references server ~/.hermes/skills/passbolt-server/
   ```

2. Install the server with `server/README.md`, "First start". It copies
   the templates from this folder into its own working directory, so the
   skill itself is never edited.

3. A server is proven through a vault, so install `passbolt-client` beside
   this skill, as sibling folders. When you have no account yet, start with
   `references/accounts.md`; with one, follow
   `../passbolt-client/README.md`, "Install the skill (you already have a
   Passbolt account)". Pages here that name a client command run it from the
   client skill's folder.

## What was exercised, and what was not

The install, the metadata-key setup, the health check, accounts, the mail
queue, backups, a restore over a running server, a reset to a fresh server
and the keyring recovery were each run as written on a lab server and
checked by their stated results before this skill was split from a single
skill that also held the client pages. Since the split only paths changed:
the pointers into the client skill, and three command paths, which now name
the installed client skill. Two additions were made after the lab runs: the
paragraph on limiting who can reach the server in `server/README.md`, which
states what was checked for it, and this skill's own `SKILL.md` and
`README.md`. The split form itself has not yet been run again on a clean
machine. Not run at all: a change to a newer image version, and any step
that needs a web browser.

## Security notes

- `.env`, the server key files and database dumps hold secrets. Mode 600,
  never committed, never in a directory a web server serves or a sync client
  copies.
- The server's OpenPGP keyring is changed by `gpg` runs inside the
  application container; do not run it there outside
  `server/keyring-recovery.md`.

## License

WTFPL-2.0 (Do What The Fuck You Want To Public License). See `LICENSE`.
