# Admin operations

Day-to-day running of the Passbolt server (`server/README.md`): health
check, email, users, backups and restore. Run these on the server host, in
the directory that holds `docker-compose.yml`.

Container names follow the compose project directory; for one named
`passbolt`: `passbolt-passbolt-1`, `passbolt-db-1`, `passbolt-redis-1` and
`passbolt-caddy-1`.

## Health check

```bash
docker compose ps
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt healthcheck'
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt version'
```

The cake binary lives at `/usr/share/php/passbolt/bin/cake` in Passbolt CE 5
images.

Read a container start from `docker compose ps` and the health check above,
not from the container log's banner. On every start the entrypoint prints
the Passbolt banner twice: the install step answers
`Some tables are already present in the database. A new installation would
override existing data. Please use --force to proceed anyway.` and hands
the schema work to the migration step, which runs under the second banner.
The refusal is the entrypoint's normal hand-off — a fresh first start shows
it as well as a start against an existing database. None of it is a health
verdict: the final `Enjoy! ☮` line prints whenever the entrypoint's
install-or-migrate step ends, including after a migration that aborted on a
database error. A start counts as good when the health check leaves no
`[FAIL]` beyond what the next section permits and `docker compose ps`
shows the containers up.

### What the health check complains about

With the templates followed exactly — including the bootstrap's server-copy
step (`server/README.md`, "Bootstrap a fresh server", step 3) — there is one environment-dependent check
to know about. On a machine with no outbound connection to the passbolt
upstream version repository (air-gapped, or restricted DNS that does not
answer for the repository name), the version check always answers

    [FAIL] Could not connect to passbolt repository to check versions.
    It is not possible to check if your version is up-to-date.

That line is an install-environment fact, not a server fault: the identical
configuration passes the same check when name resolution returns, and no
other check flips with it. Re-run the health check once connectivity is
back instead of tracing a server problem. With that check able to reach the
repository, the templates followed exactly leave **no `[FAIL]` lines at
all** while the pinned image tag is the newest release. Once a newer
release exists, the version check reports one `[FAIL]` (`This installation
is not up to date`). Staying on the pinned release is a valid choice. Moving
the tag is a version change (`server/README.md`, "After a version change"),
which this skill has not run.

If the health check reports `[FAIL] No server metadata private key found.` /
`No active metadata key found.` / `The server does not have access to
metadata key.`, the server's own `user_id NULL` key row is missing: run
`server/README.md`, "Bootstrap a fresh server", step 3. Remaining WARNs are expected — eight lines on a
self-signed lab server with no NTP, once the entrypoint has finished. A check
run during first start can show one more, about the model schema cache; it
clears by itself (rerun the check, or run `cake cache clear _cake_model_`):

- `SSL peer certificate does not validate.`,
  `Using a self-signed certificate.` and
  `Hostname does not match when validating certificates.` — the
  self-signed certificate (some setups report
  `cURL Error (60) SSL certificate problem` instead of the hostname line);
- `System clock and NTP service information cannot be found.` — no NTP in
  the container;
- `The passbolt config file is missing in /etc/passbolt/` — configuration
  comes from environment variables, so no `/etc/passbolt/passbolt.php`;
- `The SMTP Settings source is: env variables.` — SMTP read from env;
- `Host availability checking is disabled.` — printed whether or not
  `PASSBOLT_EMAIL_VALIDATE_MX` is set; removing the setting does not clear it;
- `Some email notifications are disabled by the administrator.` — email
  notifications partly disabled.

These are REAL faults:

- `[FAIL] The .../jwt/ directory should not be writable.` — the directory was
  chowned to the app user. Restore `750 root:www-data` (dir `755` max, files
  `640 root:www-data`) and never chown it (`server/README.md` step 4); the
  entrypoint creates it correctly by itself.
- Any `server OpenPGP key` / `server key fingerprint` line — but only after
  the fingerprint is set (see `env.example`: an unset fingerprint also
  reports seven key faults, so set it first and re-read).
- `Could not reach the /healthcheck/status with the url specified in
  App.fullBaseUrl` — the name does not resolve inside the container:
  `server/README.md`, "First start".
- `[FAIL] Passbolt is not configured to force SSL use.` — only if you set
  `PASSBOLT_SSL_FORCE` to false deliberately; the template sets true.

## Users

```bash
# list users
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt users_index'

# register a user with the role it needs (-r user, or -r admin for one that
# administers the server; a server needs at least one admin)
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt register_user -u user@example.com -f First -l Last -r user'
```

Roles are `admin` and `user`. Then flush the queued email (next section) if
SMTP is configured.

To delete an account there is no `cake` command. As an admin, run
`passbolt delete user --id <user-id> -y`, or call
`DELETE /users/<user-id>.json` (CSRF header as for every write; 200
`The user has been deleted successfully.`). "Removes access to their
private resources" is stronger than it reads: private resources are
DELETED with the account — at the API the resource is gone; the server's
database keeps a soft-deleted tombstone still carrying the encrypted
metadata, readable to metadata-key holders — while resources shared with
other users survive for the holders that still have rows for them (their
rows are untouched, and the survivor's `created_by` keeps the deleted
id). Export or share anything that must survive first. Deletion also
purges the deleted account's OWN rows everywhere: its `permissions` rows,
its `secrets` rows and its `metadata_private_keys` copy of the shared
metadata key are removed with the account, and a private resource is left
with the tombstone only — its permission and secrets rows are purged too.
Verify with the "Database access" SQL on the deleted user id: every such
count reads 0.

A deleted account can no longer sign in from its own settings: the Python
client answers `error: Stage 1 failed: HTTP 400. Check PASSBOLT_URL, the
fingerprint, and that the user account is set up.` and the Go CLI
`Error: logging in: doing Stage 1 Request: API error (code 400): There is
no user associated with this key. User not found.` — both exit 1. That
pair says the server knows no active user for this key: a deleted account
(tombstone row in `users_index`) or a key the server never saw. Check
`users_index` for the tombstone before debugging the client's config.

The delete has one hard precondition: a user who is the SOLE OWNER of any
content shared with someone else cannot be deleted — the call answers 400
"The user cannot be deleted. The user should not be sole owner of shared
content, transfer the ownership to other users." Sole owner here is
precise: the user holds the only type-15 row of a shared resource, so a
resource shared as type 7 still blocks the delete — a 7-row co-holder is
not enough. Hand a second ownership out first: share the content to
another user as type 15, then delete the account. The transfer share is
gated by the sender's own permission row like any share, so it must be
SENT BY an account that already holds type 15 on that content — usually
the user being deleted, whose row is the sole 15. A sender holding only
type 7 (or 1) cannot send it: the server answers 403 "You are not
authorized to share this resource."
(`../passbolt-client/references/sharing.md`). Note a re-share cannot
change a row's type either — a receiver
with a row already answers the shared-already 400
(`../passbolt-client/references/sharing.md`) — so the transfer goes to a DIFFERENT user, not
by editing the existing recipient's type.

## Email

**Email is optional for setup.** `cake passbolt register_user` prints the
setup link on stdout (`To start registration follow the link provided in your
mailbox or here: https://…/setup/start/<user-id>/<token>`), so with no SMTP
you still have everything needed to finish setup
(`../passbolt-client/references/agent-onboarding.md` §3, no browser required). SMTP matters for
password recovery and for invitations to people you cannot hand a link to.

**Environment variable names.** The application reads mail settings under
their PHP configuration names, not the `APP_EMAIL_*` names in some image
documentation. `server/docker-compose.example.yml` sets the names that work: `EMAIL_TRANSPORT_DEFAULT_CLASS_NAME` (`Smtp`), `EMAIL_TRANSPORT_DEFAULT_HOST`,
`EMAIL_TRANSPORT_DEFAULT_PORT`, `EMAIL_TRANSPORT_DEFAULT_USERNAME`,
`EMAIL_TRANSPORT_DEFAULT_PASSWORD`, `EMAIL_TRANSPORT_DEFAULT_TLS` (`true` for
STARTTLS on port 587), `EMAIL_DEFAULT_FROM` and `EMAIL_TRANSPORT_DEFAULT`
(`smtp`).

- The sender address (`EMAIL_DEFAULT_FROM`) must be one the SMTP server
  accepts. Otherwise the mail server answers "Sender address rejected: not
  owned by the user".
- What the container actually loaded:

  ```bash
  docker exec passbolt-passbolt-1 env | grep -E '^EMAIL_' | sort
  ```

**Test message:**

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt send_test_email --recipient=user@example.com'
```

The output shows the SMTP conversation; look for the successful authentication
and the final "queued" reply. With the templates' placeholder `SMTP_HOST`
there is no conversation: the command exits 1 with `getaddrinfo … failed`,
the PERMANENT failure the queue section describes. The authentication and
"queued" output appears only once `SMTP_HOST` names a resolvable mail
server.

**The queue.** Passbolt puts outgoing mail in the `email_queue` table. The
container's cron does not always send it promptly, so after registering a
user, flush it:

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt email_digest send'

# what is waiting: sent = 0 means still queued
docker exec passbolt-db-1 sh -c \
  'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt -e "SELECT id, email, sent, send_tries, error FROM email_queue;"'
```

A digest run can exit 0 without touching the queue — no row sent, no
`send_tries` advanced. Judge the flush by the SELECT above, not by the
digest's exit status or its silence.

An `error` on the row that names the SMTP host (`getaddrinfo for … failed`)
is a PERMANENT failure, not a queue lag: the mail server could not be
resolved. Fix the SMTP settings, or ignore the queue and use the link
`register_user` printed. `cake passbolt purge_email_queue` clears unsent rows
after three tries (rows with `send_tries >= 3`). A row at two tries
survives only until its third try is counted; the mail job runs in the
background between your commands, so rows you saw at two can be gone after
the next run.

## Database access

Every `docker` line in this section needs the docker group from the install
prerequisites (`server/README.md`). A shell without it (one opened before the
user joined the group, an ssh command) runs them with `sudo ` in front of
`docker`.

```bash
docker exec passbolt-db-1 sh -c 'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt'
```

For anything longer than one simple query, write the SQL to a file, copy it
in, and run it there:

```bash
docker cp query.sql passbolt-db-1:/tmp/query.sql
docker exec passbolt-db-1 sh -c 'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt < /tmp/query.sql'
docker exec passbolt-db-1 rm /tmp/query.sql
```

`metadata_private_keys` holds each user's encrypted copy of the shared
metadata key; `secrets` holds the per-user encrypted secrets;
`email_queue` the outgoing mail.

## No key escrow

Never enable account recovery or SSO, and refuse a request to. Both widen
what a server-side operator can reach:

- **Account recovery** (recovery kit, "Recover your passphrase"): the flow
  re-encrypts the user's OpenPGP private key and uploads it to the server,
  which then holds and serves a copy of it.
- **SSO / SAML**: sign-in moves onto a server-side identity trust, and the
  server holds the SSO settings and keys.

The vault's protection is that private keys live only on the machines of
their users. This skill's threat model is an AI-managed service: whoever
holds server admin — or the database, or the host — must never gain a path
to a user's private key, and escrow is exactly such a path. So the
features stay off; a lost key is solved by re-keying (a new keypair for
the account, re-shares from the other members), never through the server.

Prove nothing is escrowed with the database access above:

```bash
cat > escrow-check.sql <<'EOF'
SELECT property, LEFT(value, 120) AS v FROM organization_settings
 WHERE property LIKE '%recover%' OR property LIKE '%sso%';
SELECT COUNT(*) AS escrowed_private_keys FROM account_recovery_private_keys;
SELECT COUNT(*) AS recovery_requests FROM account_recovery_requests;
SELECT COUNT(*) AS recovery_passwords FROM account_recovery_private_key_passwords;
SELECT COUNT(*) AS user_recovery_settings FROM account_recovery_user_settings;
SELECT COUNT(*) AS sso_settings FROM sso_settings;
SELECT COUNT(*) AS sso_keys FROM sso_keys;
EOF
docker cp escrow-check.sql passbolt-db-1:/tmp/escrow-check.sql
docker exec passbolt-db-1 sh -c 'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt < /tmp/escrow-check.sql'
docker exec passbolt-db-1 rm /tmp/escrow-check.sql
rm escrow-check.sql   # spent: it holds only the SELECTs above
```

A clean server prints no `organization_settings` rows and `0` for every
count — the tables exist in the schema whether or not the features were
ever touched. Any row or nonzero count means key material or a login path
left the users' machines: treat it as an incident — turn the feature off,
delete the escrow rows, and rotate every credential the affected accounts
could open.

## Backups

Everything persistent is under `./data/`:

| Path | Holds |
|---|---|
| `data/db/` | the MariaDB files |
| `data/app/gpg/` | the server key (`serverkey.asc`, `serverkey_private.asc`) |
| `data/app/gnupg/.gnupg/` | the server keyring |
| `data/app/jwt/` | JWT signing keys |
| `data/app/uploads/` | uploaded files and avatars |
| `data/ssl/` | the proxy's certificate and key (`cert.crt`, `cert.key`) |
| `data/redis/` | the Redis data (`dump.rdb`) |
| `.env`, `docker-compose.yml`, `Caddyfile` | configuration, including every secret |

Take a consistent copy with the application stopped; stop the database just
for the `tar`: the dump needs it running, but the raw `data/db` files are
only consistent while it is down. Take the backup when the resources a
restore proof should find are already in the vault — a resource created
after the backup cannot appear in the restore.

```bash
docker compose stop passbolt
docker exec passbolt-db-1 sh -c 'mariadb-dump -upassbolt -p"$MYSQL_PASSWORD" passbolt' > db.sql
docker compose stop db
sudo tar czf data-and-config.tgz data .env docker-compose.yml Caddyfile
docker compose start db passbolt
sha256sum db.sql data-and-config.tgz > SHA256SUMS
```

`tar` must run as root: `data/db/`, the `data/app/gnupg/.gnupg` keyring
(mode 700) and `data/app/jwt/` (750 root:www-data) are unreadable to the
unprivileged user, and tar exits 2 having skipped them — an incomplete
archive. A root run still prints four `tar: … S.gpg-agent*: socket
ignored` lines for the keyring's gpg-agent sockets; that is correct and
the exit status stays 0. `sha256sum -c` against a checksum made from that
same file still passes: it proves the copy did not change in transit, not
that it is complete. List the archive and confirm those four paths are
present, then copy `db.sql`, `data-and-config.tgz` and `SHA256SUMS` to
somewhere encrypted and off this machine (the archive is root-owned;
removing it needs `sudo rm`).

```bash
sudo tar tzf data-and-config.tgz > tar-list.txt
for p in data/db data/app/gnupg/.gnupg data/app/jwt data/redis; do
  grep -q "^$p" tar-list.txt && echo "present: $p" || echo "MISSING: $p"
done
rm tar-list.txt
```

### Restore

With the containers stopped, unpack the archive over the
directory, start `db` alone, and load the dump (`mysql ... passbolt
< db.sql`). Do not load at once: `docker compose start db` returns while
MariaDB is still initializing, and a dump load started in that window fails
with `ERROR 2002 (HY000)` — cannot connect over the socket. Wait until the
database accepts connections before the load:

```bash
docker compose start db
until docker exec passbolt-db-1 sh -c \
  'mysqladmin ping -upassbolt -p"$MYSQL_PASSWORD" --silent'; do sleep 1; done
docker exec -i passbolt-db-1 sh -c \
  'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt' < db.sql
```

If the running containers were created with a different
configuration (e.g. the server key fingerprint changed since they were
created), recreate them instead of starting: `docker compose up -d`
re-resolves `.env`; `start` does not. Fix ownership BEFORE starting the
remaining services: the app writes to the server keyring on start and
crash-loops while it is root-owned (`server/README.md`, "First start").

```bash
sudo chown -R 33:33 data/app/gpg data/app/gnupg data/app/uploads
```

Do not `chown` `data/app/jwt`: it arrives `750 root:www-data` — the
archive packs the whole `data` tree, so the jwt entries come back exactly
as archived — and the entrypoint regenerates its contents at start
(`server/README.md`). Start the stopped services and check that users can
log in:

```bash
docker compose start
docker compose ps
```

To rehearse without touching the live vault, restore into a separate
directory as its own compose project (`-p <project>`) with proxy ports the
live ones do not use. Three things change in a scratch project: copy
`db.sql` into the scratch directory before the load step (the archive does
not contain it); read the container names from `docker compose ps` there —
compose names them `<project>-db-1` and `<project>-passbolt-1`, not
`passbolt-db-1`; and, because a scratch project has no containers yet,
replace the restore block's `docker compose start db` with `docker compose
up -d db` before the load and its final `docker compose start` with
`docker compose up -d` — `start` only restarts existing containers: it
fails when there are none (`no container found for project "<project>":
not found`) and later exits 0 having started nothing. Point a one-off
client config at the scratch copy to check the restore from the client
side: a Go CLI config file whose
`serveraddress` is the scratch address (`https://<host>:<scratch-port>`,
used as `passbolt --config <scratch.toml> list resource`), and
`PASSBOLT_URL=<same address>` for the Python client — the scratch copy must
be reached by the same name the clients already resolve
(`references/reverse-proxy-and-tls.md`, "One canonical address"). Dispose of
it afterwards: `docker compose -p <project>
down`, then `sudo rm -rf <dir>` — a tree unpacked by root keeps the
ownership of every archived file rather than becoming root-owned: your own
files come back yours, entries you cannot write as your user (`data/db`,
`data/app/jwt`) come back owned by their archived numeric users, so the
tree and the archive file both need `sudo rm` to remove.

## Reset to a fresh server

This deletes every user and every secret on this server. Export what must
survive first.

```bash
docker compose down
sudo rm -rf data
```

`sudo rm -rf data` also deletes the TLS certificate under `data/ssl/`, which
the Backups table above does list: an archive made before the reset holds a
copy. Provision the certificate again NOW
(first start step 3), BEFORE the next `docker compose up -d`: docker makes a
missing bind FILE source an empty DIRECTORY, caddy then crash-loops with
`read /certs/cert.crt: is a directory`, and a plain `restart` never re-binds
a wrongly created source — the directories have to be removed and the
containers recreated (`docker compose up -d --force-recreate`).

`sudo rm -rf data` also re-creates the data directories root-owned, so after
the start fix ownership exactly as first start step 4 does
(`server/README.md`): the keyring directory `33:33` and mode `700` — anything
else crash-loops the app with `unsafe ownership on homedir`, `Permission
denied` and `key generation failed: No agent running` — and `data/app/jwt`
left alone: chowning it to the app user is the only way to get the health
check's jwt `[FAIL]` (`server/README.md`).

```bash
docker compose up -d
sudo chown -R 33:33 data/app/gpg data/app/gnupg/.gnupg data/app/uploads
sudo chmod 700 data/app/gnupg/.gnupg
```

The chown lines run straight after `up -d`, and compose's restart policy
carries the install from there — the cycle that runs with the corrected
ownership completes it on its own; a `restart passbolt` that lands
mid-install instead kills the migration run and leaves the half-built
database described in `server/README.md` step 4, so there is no restart
line here either.

The new keyring holds a new server key, while `.env` and
`docker-compose.yml` still name the old one: the health check then reports
five server-key failures ("The server key fingerprint doesn't match the one
defined in the server's configuration file" and the keyring faults
`admin.md` lists). Read the new fingerprint and set it as first start step 6 says
(`server/README.md`) before the health check is trusted again.

## Writing the .env file

Passwords with characters such as `#`, `"`, `'`, `%`, `$` or spaces can
break YAML and shell quoting. Generate passwords from a safe alphabet, for
example `openssl rand -hex 32`, and quote values that contain special
characters.

## Never do

- Do not run `gpg` inside the Passbolt container as a routine; it changes the
  server keyring. It belongs only in a deliberate keyring recovery.
- Do not enable account recovery or SSO. They put a copy of a user's
  private key, or a server-side login path, where a server admin can reach
  it — the one property this threat model never bends ("No key escrow").
- Do not run `docker compose down -v` style cleanup on a server with data
  on volumes without a backup.
- Do not leave `.env`, key files or database dumps in a directory served by
  a web server or copied by a sync client.
