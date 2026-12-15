# Accounts: register, check, hand off, delete

The server-side half of giving a user (a person, an agent or a script) a
Passbolt account. The machine-side half — the user's own key and finishing
setup without a browser
(`../passbolt-client/references/agent-onboarding.md`, sections 1 and 3),
and the client setup (`../passbolt-client/references/client-setup.md`) —
is the client skill.

Run these on the server host, in the directory that holds
`docker-compose.yml`. Container names follow the compose project directory;
for one named `passbolt`: `passbolt-passbolt-1`.

## Register an account

On a brand-new server the first account is your own. Its key is made on
your machine with section 1 of
`../passbolt-client/references/agent-onboarding.md` — that block is
written for an agent account, so for this machine's FIRST account rewrite
it before running it:

- Replace every path that points into the `agent/` subdirectory with the
  flat first-account path: `…/hermes-passbolt/agent/passphrase.txt` becomes
  `~/.config/hermes-passbolt/passphrase.txt`, and
  `…/hermes-passbolt/agent/private-key.asc` becomes
  `~/.config/hermes-passbolt/private-key.asc`. The `agent` subdirectory
  creation line then has nothing to create and goes away.
- Replace the uid (`agent-name (agent account) <agent@example.com>`)
  with this account's own uid in BOTH lines of the block that carry it — the
  key generation line and the fingerprint line — so each names exactly one
  key; changed in the fingerprint line alone, the block stops with
  `gpg: error reading key: No secret key`.

Its setup is then finished without a browser as in section 3 of the same
page. That section reads the server's address from the client's local
config file; on a machine that has none yet, its note says which step
creates it.

Register the user with the role it needs:

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt register_user -u agent@example.com -f Agent -l Name -r user'
```

Use `-r admin` only for an account that administers the server. **The command
prints the setup link directly:**

```
To start registration follow the link provided in your mailbox or here:
https://passbolt.example.com/setup/start/<user-id>/<token>
```

The link carries a one-time token, and it now sits in the terminal and in the shell history of the account that ran the command. Save that link: the user's setup needs no email when it is at hand. The token at the end of the link is UUID-shaped (dashes included): copy it whole, because a pattern that stops at the first dash yields a truncated token and the setup POST then fails with a bare 4xx that names nothing useful (the parse that works is in the client skill: `../passbolt-client/references/agent-onboarding.md`, §2). If you DO
want the email sent (SMTP configured), flush the queue; otherwise skip it
(`server/admin.md`, "Email"):

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt email_digest send'
```

The user id is in the link (`/setup/start/<user-id>/<token>`); the server-side
listing also shows it (`server/admin.md`, "Users").

## Check that a setup completed

The account stays pending until its setup is completed. The two checks — the
account is active, and its register token is consumed — are in the client
skill, with the commands: `../passbolt-client/references/agent-onboarding.md`,
section 3.

With the setup completed, the machine-side tools come next:
`../passbolt-client/references/client-setup.md`, sections 2–3 (venv, local
config, imported key). Every later API step against this server from this
machine — the session helper of `server/README.md`, "Bootstrap a fresh
server", included — logs in with that interpreter and that key.

## Give an account the shared metadata key

A new account holds no copy of the organisation's shared metadata key and
cannot read shared entries until an admin hands it one, once. The check that
says whether a copy is needed, and the two commands, are in the client skill:
`../passbolt-client/references/agent-onboarding.md`, section 5. Run the check
as the new account, not as the admin (the client page shows how a second
account is addressed); the two commands run as the admin, which is the
account that hands the copy over. The server keeps one copy per account
and metadata key, so a second attempt answers
`400 The metadata private keys could not be created.`

When a user's key changes after the copy was made, the copy no longer
decrypts. That repair removes the account's stale rows on the server first;
`../passbolt-client/references/sharing.md` shows the SQL step.

## Delete an account, or restore a deleted one

- Deleting: the command, what is deleted with the account, and the sole-owner
  refusal are in `server/admin.md`, "Users". Withdrawing the account's
  shares first, and removing its key from its machine, are in the client
  skill (`../passbolt-client/references/agent-onboarding.md`, "6. Offboarding").
- A deleted account can be registered again under the same address, with a
  new key; after a whole-server reset the same key stays valid. Both cases:
  `../passbolt-client/references/agent-onboarding.md`, "7. Restoring a
  deleted account".
