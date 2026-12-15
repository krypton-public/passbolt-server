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
| `server/admin.md` | Health check, email, users, database access, no-escrow check, backups and restore |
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
   this skill, as sibling folders — after the first account exists: the
   client install needs that account and its key, so do it in this order:
   1. With no account on this machine yet, register the first account first:
      `references/accounts.md` (its setup uses the client skill's
      `../passbolt-client/references/agent-onboarding.md` page, readable
      from this repository before the copy exists).
   2. Then install the client skill: follow
      `../passbolt-client/README.md`, "Install the skill (you already have a
      Passbolt account)".
   With an account already on this machine, go straight to that install
   page. Pages here that name a client command run it from the
   client skill's folder.

## What was exercised, and what was not

The install, the metadata-key setup, the health check (its one version
FAIL on the pinned release and exactly the eight listed warnings),
accounts, the mail queue's test send, digest and queue select, and the
Redis health check change with its re-run first start were each run as
written on a clean machine against a lab server and checked by their
stated results. In the latest of those runs the Backups block ran as
written (the four socket-ignored tar lines, the checksum check) and the
Restore sequence ran end to end: an entry created before the backup read
back byte-identical afterwards, and one created after it was gone. All of
it on Passbolt CE 5.18.0, image `5.18.0-1-ce`: the release this skill is
designed for. A newer release was not run.

The paragraph on limiting who can reach the server (`server/README.md`) was
added after those runs: its rules were loaded in an isolated network
namespace and were not run on the lab server.

After an outside review, the Redis health check in the compose file was
changed. A first start with the changed file was then run on a clean
machine: the four services came up, the status address answered, Redis was
reported healthy on a check that signs in (the same check without a
password is refused), and the health check showed the key faults the pages
predict for a server whose key fingerprint is not set yet, with the eight
expected warnings. The steps after the first start (setting the fingerprint,
the metadata key) were not repeated on that machine.

Not run in the latest loop: the reset to a fresh server and the keyring
recovery (an earlier loop ran both as written; the latest loop only
syntax-checked the recovery page's blocks), `purge_email_queue`, a change
to a newer image version, and the steps that need a web browser (the
register link in `references/accounts.md`, and the browser setup path in
`../passbolt-client/references/agent-onboarding.md`).

## Security notes

- `.env`, the server key files and database dumps hold secrets. Mode 600,
  never committed, never in a directory a web server serves or a sync client
  copies.
- The server's OpenPGP keyring is changed by `gpg` runs inside the
  application container; do not run it there outside
  `server/keyring-recovery.md`.

## License

WTFPL-2.0 (Do What The Fuck You Want To Public License). See `LICENSE`.
