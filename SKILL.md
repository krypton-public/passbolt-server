---
name: passbolt-server
description: "Install, run, back up, restore or repair a self-hosted Passbolt server."
version: 1.1.11
author: public-ai-skills contributors
license: WTFPL-2.0
platforms: [linux]
metadata:
  hermes:
    tags: [passbolt, server, docker, tls, backups, gpg]
---

# Passbolt server administration

Running a Passbolt Community Edition server from the templates in this
skill: four containers (the application, the database, a cache and a TLS
proxy), everything persistent under one data directory.

**Designed for:** Passbolt Community Edition 5.18.0, image
`passbolt/passbolt:5.18.0-1-ce`. Every page in this skill was run against
that release. Newer releases exist; these pages have not been run on them.

Nothing instance-specific lives in this skill: names, addresses, passwords
and keys come from your own `.env` file, which you create and never commit.
Using a vault — reading, creating and sharing secrets — is the sibling skill
`passbolt-client`.

## When to use

- A Passbolt server has to be installed, or started again on a new host
- The health check reports failures, or mail is not leaving
- A user has to be registered, deleted or restored
- Backups have to be made, checked or restored
- The server's OpenPGP keyring was lost or its key changed
- The server name, certificate or reverse proxy changes

Not for: a hosted Passbolt service, or anything inside a vault (that is
`passbolt-client`).

## Rules

1. **Templates only.** `server/env.example`, `server/docker-compose.example.yml`
   and `server/Caddyfile.example` hold placeholders. Real values live in your
   `.env` (mode 600) beside the compose file, never in this skill.
2. **Never run `gpg` inside the application container.** It changes the
   server keyring. It belongs only in a deliberate keyring recovery
   (`server/keyring-recovery.md`). Key work on a user's machine stays on
   that machine.
3. **Pin the image version.** The compose file reads the tag from `.env`.
   After a version change, run the health check
   (`server/README.md`, "After a version change").
4. **Back up before you change anything, and prove the backup.** A backup
   that was never restored is a hope. The backup covers more than the
   database: take the whole data directory and keep the dump with it
   (`server/admin.md`, "Backups").
5. **Keep `.env`, key files and database dumps out of any directory** a web
   server serves or a sync client copies (`server/admin.md`, "Never do").
6. **Run server commands on the server host,** in the directory that holds
   `docker-compose.yml`. Each terminal call is a fresh shell: variables set in
   one call do not exist in the next, so a page that hands a value across
   steps writes it to a file.
7. **Check the vault through a client.** A repaired or restored server is
   proven when an account signs in and reads an entry. That needs the client
   skill, `../passbolt-client/SKILL.md`.
8. **Never enable account recovery or SSO.** A recovery flow puts a wrapped
   copy of a user's private key on the server, and SSO moves sign-in onto a
   server-side trust path; the vault depends on private keys living only on
   the machines of their users. This is an AI-managed service: whoever holds
   server admin must never gain a path to a user's key. Lost keys are
   re-keyed, never recovered through the server. `server/admin.md`,
   "No key escrow", carries the check that proves nothing is escrowed.

## Pages

| Page | What it covers |
|---|---|
| `server/README.md` | Install and first start; the one-time setup of the organisation metadata key that makes new-style resources shareable; ports and files |
| `server/admin.md` | Health check and what it complains about; email and the mail queue; users; database access; the no-escrow check; backups and restore; reset to a fresh server; writing the `.env` |
| `server/keyring-recovery.md` | Recovering when the server's OpenPGP keyring was lost or its key changed |
| `references/accounts.md` | Registering an account, checking its setup, handing over the shared metadata key, deleting and restoring |
| `references/reverse-proxy-and-tls.md` | One canonical address; certificates; proxy versus backend TLS; clients cache the server key |
| `references/server-key-regeneration.md` | Checking whether the server key changed, and clearing the copy a client stored |

How to read a path in these pages: one that carries a directory
(`server/…`, `references/…`) is relative to this skill's folder; a bare file
name is relative to the folder of the page that names it;
`../passbolt-client/…` names the sibling skill.

## Verification

Do not report success without each check's criterion.

1. **Health check:** `cake passbolt healthcheck` (`server/admin.md`) prints
   no `[FAIL]` line. The one expected exception is the version line (`This
   installation is not up to date`), which appears on the pinned release
   once a newer one exists. Warnings are listed in that page.
2. **Containers:** `docker compose ps` lists the four services as up.
3. **An account signs in:** with the client skill,
   `~/.venvs/passbolt/bin/python scripts/passbolt_api.py me` (run from the
   client skill's folder) prints the account's username and id.
4. **The shared key exists:** `GET /metadata/keys.json` answers with one
   key (`server/README.md`, "Bootstrap a fresh server").
5. **A restore is real:** an entry created before the backup reads back
   identical after the restore (`server/admin.md`, "Restore").
