# Passbolt server (Docker Compose)

> Templates only — no password, key, domain or address of a real
> installation.

Four containers: `passbolt` (the application), `db` (MariaDB), `redis` and
`caddy` (TLS proxy on ports 80 and 443). Everything persistent lives under
`./data/` in bind mounts.

## Prerequisites

- Docker and the compose plugin. Debian 13 (trixie) ships both as
  `apt install docker.io docker-compose docker-buildx`, as root or with
  `sudo` and `-y` for an unattended run (there is no
  `docker-compose-v2` package in Debian); Docker's own repository ships
  `docker-ce` plus the compose plugin.
- Your user in the `docker` group, with `docker run --rm hello-world`
  working as that user. Nothing puts a user in that group until you do:
  `sudo usermod -aG docker <user>`, then log out and back in (the group
  applies to new logins only), or prove it in the current session with
  `sg docker -c 'docker run --rm hello-world'`. A shell that started before
  the user was added (an ssh command, a long-running agent session) still
  lacks the group: prefix its docker lines the same way, or use
  `sudo docker`.
- Outbound HTTPS to pull the images.

**Container gotcha:** in a Debian 13 LXC, `apt` and other non-root network
clients fail with "Temporary failure resolving" while root resolves names
fine: `/etc` is mode `0700`, which stops non-root processes from reading
`/etc/resolv.conf`. Check with `stat -c '%a %n' /etc`, fix with
`chmod 755 /etc`, then test the very thing that failed: run your normal
(non-root) user's resolver with `getent hosts deb.debian.org` — that user
reading `/etc/resolv.conf` through the fix is the check, and no helper is
needed (`runuser -u nobody ...` exists only for a root shell).

## First start

1. Copy the templates:

   ```bash
   mkdir -p ~/passbolt && cd ~/passbolt
   REPO=~/passbolt-server        # your clone of this repo
   cp "$REPO"/server/docker-compose.example.yml docker-compose.yml
   cp "$REPO"/server/Caddyfile.example Caddyfile
   cp "$REPO"/server/env.example .env
   chmod 600 .env
   ```

2. Fill in `.env`: generate the three passwords and the JWT secret
   yourself, for example with `openssl rand -hex 32` each — do not use the
   placeholders.

3. Create the folder, then put a certificate and its key for your server
   name at `./data/ssl/cert.crt` and `./data/ssl/cert.key` (nothing else
   in these steps creates the folder):

   ```bash
   mkdir -p data/ssl
   ```

   Put both files there before the first start. When a file the compose
   file mounts is missing, the container engine creates a folder in its
   place, and the proxy then cannot load the certificate until that folder
   is removed and the file put in its place.

   The certificate must be one your clients trust, issued for the name in `PASSBOLT_DOMAIN`. In a lab with no
   CA, a self-signed certificate is fine: generate it with openssl (include
   `subjectAltName=DNS:<name>`), call `curl -k`, and set
   `PASSBOLT_VERIFY_SSL=false` in the client config:

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
     -keyout data/ssl/cert.key -out data/ssl/cert.crt \
     -subj "/CN=<server name>" -addext "subjectAltName=DNS:<server name>"
   ```

4. Start and fix ownership:

   ```bash
   docker compose up -d
   sudo chown -R 33:33 data/app/gpg data/app/uploads data/app/gnupg/.gnupg
   sudo chmod 700 data/app/gnupg/.gnupg
   ```

   Run the `up -d` and chown lines immediately together, and let the
   container recover by itself — do not add a `docker compose restart
   passbolt` to this block. The failed first GPG write makes the first
   container cycle exit, compose's restart policy starts the next cycle
   automatically, and the cycle that then runs with the corrected ownership
   retries keygen and completes the whole first install — the database
   migrations included — on its own.
   That is why there is no restart to "apply" the fix: it would only land,
   at second or minute scale, between the entrypoint's steps. A restart
   that catches the entrypoint mid-install kills the migration run after
   the 10 s stop grace (SIGKILL, exit 137) and leaves a half-built
   database behind: some migrations applied, their phinxlog records
   missing — every later start then refuses with `Some tables are already
   present in the database. ... Please use --force` and the interrupted
   migration aborts with a table-already-exists error, while the container
   still shows `Up`. That state is not repairable for any later start or
   restart; the only way back is `admin.md`, "Reset to a fresh server".
   Let the first start take its minutes and judge completion in step 5 by
   the health check, not by the entrypoint banner (see `admin.md`,
   "Health check").

   The container runs as user 33: directories `docker compose` created as
   root make it fail on the first GPG write. The keyring also requires mode
   700 — without it the app crash-loops with `gpg: failed to create
   temporary file ... Permission denied` and `Restarting (2)` in
   `docker compose ps`.

   **Do not chown `data/app/jwt`.** The entrypoint generates the JWT keys
   itself and leaves the directory `750 root:www-data` — readable by the app,
   not writable, which is what the health check requires (`The .../jwt/
   directory should not be writable`). Chowning it to the app user is the
   only way to get that failure.

5. Check it:

   ```bash
   docker compose ps
   curl -k --resolve passbolt.example.com:443:127.0.0.1 https://passbolt.example.com/healthcheck/status.json
   ```

   (Use your own server name: `--resolve` needs no DNS, `-k` only for a
   self-signed certificate; for browsers and for the API clients on the host,
   add the name to `/etc/hosts` pointing at the proxy when there is no DNS.)

   In `docker compose ps` only `db` and `redis` carry healthchecks, so only
   they say `(healthy)`; `passbolt` and `caddy` show `Up`. Then run the real
   health check:

   ```bash
   docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
     '/usr/share/php/passbolt/bin/cake passbolt healthcheck'
   ```

   Expected failures with the shipped template are listed in `admin.md`
   ("What the health check complains about"); a server key fault is the one
   that matters.

   **Lab without DNS:** the app fetches its own `<PASSBOLT_DOMAIN>` URL from
   inside its container, so the name must resolve there too. Add to the
   `passbolt` service (no DNS needed):

   ```yaml
       extra_hosts:
         - "${PASSBOLT_DOMAIN}:host-gateway"
   ```

   (the container then reaches the proxy's published port on the host;
   recreate with `docker compose up -d`.) Without it the health check reports
   `Could not reach the /healthcheck/status with the url specified in
   App.fullBaseUrl` while `curl` from the host works — the name does not
   resolve inside the container.

6. Read the server key fingerprint from the keyring and record it with your
   server notes (it is commented out in the templates, so it is in neither
   the container environment nor the logs):

   ```bash
   docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
     'gpg --homedir /var/lib/passbolt/.gnupg --list-keys --with-colons' | grep -A1 '^pub'
   ```

   Then put it in `.env` **and uncomment the matching line in
   `docker-compose.yml`** — setting only `.env` has no effect, and leaving
   the fingerprint unset makes the health check report seven key faults
   (see `admin.md`).

Before you go on to "Bootstrap a fresh server" below, one machine-side
precondition has to exist: once the first account is set up, run
`../passbolt-client/references/client-setup.md`, sections 2–3 (venv,
local config, imported key) on this machine — the bootstrap's session
helper logs in with exactly that interpreter and key.

## Bootstrap a fresh server (organisation metadata key + v5)

Run this section signed in as an account with the **admin** role. An account
registered with `-r user` is refused at step 2 with `403 Access restricted to
administrators.` Register one with `-r admin` (`server/admin.md`, the
register line), or promote an account that already exists — from the server
host, with an existing administrator named as the acting one:

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt user_promote_to_administrator \
   -a "<admin-username>" -u "<user-username>"'
```

A newly registered or promoted account signs in only after its setup is
complete (`../passbolt-client/references/agent-onboarding.md`, §3).

Symptoms that this section fixes:

- `../passbolt-client/scripts/passbolt_api.py create` → `no shared metadata key on this server`
- API → `400 Resource creation/modification with encrypted metadata not allowed.`
- enabling the v5 flag → `400 Unable to save the metadata settings. An active
  metadata key could not be found, create a key first.`
- health check → `[FAIL] No server metadata private key found.` /
  `No active metadata key found.` / `The server does not have access to metadata key.`
  (these three appear only once at least one metadata key exists; a wiped
  server with zero metadata keys fails no health check — its symptoms are
  only the three create-side ones above)

A first user set up through the API path (`../passbolt-client/references/agent-onboarding.md` §3, no
browser wizard) skips upstream's automatic key generation: `GET
/metadata/keys.json` returns an empty body, `metadata_keys` has zero rows,
`allow_creation_of_v5_resources` stays false. The four steps below are in the
order the server accepts. All curl calls use `-k` on a self-signed lab (drop
it with real TLS), `-b cookies` and `-H "X-CSRF-Token: $CSRF"`.

**Session for the curl lines** — run AFTER the admin account is set up on
this machine (`../passbolt-client/references/client-setup.md` §2–3): the
helper performs a real login with that account. Use the venv interpreter
from that section (`~/.venvs/passbolt/bin/python`): the helper imports the
client skill's scripts from its INSTALLED folder
(`~/.hermes/skills/passbolt-client/scripts`) together with its libraries,
not from the source tree. Run it once from your server scratch directory:

```bash
~/.venvs/passbolt/bin/python - <<'EOF'
import os, sys
sys.path.insert(0, os.path.expanduser("~/.hermes/skills/passbolt-client/scripts"))
from passbolt_api import PassboltClient, load_config
load_config()
c = PassboltClient()
c.login()
c.session.get(c.base_url + "/resources.json")   # refreshes the csrfToken cookie
csrf = c.session.cookies.get("csrfToken")
if not csrf:
    sys.exit("no csrfToken cookie")
open(".csrf", "w").write(csrf)
os.chmod(".csrf", 0o600)
with open("cookies", "w") as fh:
    fh.write("# Netscape HTTP Cookie File\n")
    for ck in c.session.cookies.jar:
        lead = "TRUE" if (ck.domain or "").startswith(".") else "FALSE"
        fh.write("\t".join([ck.domain or "", lead, ck.path or "/",
                            "TRUE" if ck.secure else "FALSE",
                            str(int(ck.expires or 0)), ck.name, ck.value]) + "\n")
os.chmod("cookies", 0o600)
print("session exported")
EOF
URL=https://your-server.example.com
umask 077
echo "$URL" > .url
```

Each later block re-reads what it needs from files in this directory
(`.csrf`, `.url`, `org-fpr.txt`, `keyid.txt`), so the blocks work in one
shell or in separate calls (each terminal call is a fresh shell).

**Step 1 — generate the organisation metadata key on YOUR machine — never
inside the app container (the skill's second rule).** If a Backups-restore
(`server/admin.md`, "Restore") may later bring the previous server back over
this one — a restore is legitimate over a freshly wiped-and-bootstrapped
stack too — the PREVIOUS organisation key is the live key again after it,
and this bootstrap is what destroys its local material: step 1 removes it
from this machine's keyring and the generate block below overwrites
`metadata-key-passphrase.txt` and `org-fpr.txt`; steps 2–3 overwrite
`keyid.txt`, `org-priv.asc` and `org-pub.asc`. If that restore is a
possibility, copy the five files to a safe place first — they are the OLD
organisation key — and after such a restore re-import its secret half with

```bash
SAVED_DIR=/root/passbolt-key-backup   # wherever the five saved files went
gpg --batch --pinentry-mode loopback \
  --passphrase-file "$SAVED_DIR/metadata-key-passphrase.txt" \
  --import "$SAVED_DIR/org-priv.asc"
```

(a bare `--import` of a passphrase-protected secret key answers
`error sending to agent: Inappropriate ioctl for device` and lands only the
public half), then put the five files back in this directory.

Precondition: `gpg --list-secret-keys metadata@example.com` must list no
key (GnuPG 2.4 also prints `gpg: error reading key: No secret key` and
exits 2: that is the clean state, not a problem). A key left by a failed
attempt makes GnuPG answer
`A key for "Metadata Key (org) <metadata@example.com>" already exists`, and
would pair the OLD key with the NEW passphrase file below. Remove it first,
with that attempt's passphrase file:

```bash
gpg --batch --yes --pinentry-mode loopback \
  --passphrase-file ./metadata-key-passphrase.txt \
  --delete-secret-and-public-key \
  $(gpg --list-secret-keys --with-colons metadata@example.com | awk -F: '/^fpr/{print $10; exit}')
```

Then generate:

```bash
head -c 48 /dev/urandom | base64 | tr -d '\n' > ./metadata-key-passphrase.txt
chmod 600 ./metadata-key-passphrase.txt
gpg --batch --pinentry-mode loopback --passphrase-file ./metadata-key-passphrase.txt \
  --quick-generate-key "Metadata Key (org) <metadata@example.com>" rsa3072 sign,cert 0

# Select THIS key BY UID. A bare first-fingerprint idiom grabs the admin key
# instead (it is guaranteed to be in the keyring — the envelope below is
# encrypted TO it), and the next line then fails with
# "gpg: Key generation failed: Bad passphrase".
MFP=$(gpg --list-secret-keys --with-colons metadata@example.com | awk -F: '/^fpr:/{print $10; exit}')
gpg --batch --pinentry-mode loopback --passphrase-file ./metadata-key-passphrase.txt \
  --quick-add-key "$MFP" rsa3072 encr 0
echo "$MFP" > org-fpr.txt    # kept on disk: later blocks read it from here
```

**Step 2 — register the key (POST /metadata/keys.json).** The payload is the
org fingerprint + org PUBLIC key, with the private half's envelope
(`MetadataCleartextPrivateKeyForm`) encrypted to your admin key. Two example
values must be edited before any line here runs: the
`URL=https://your-server.example.com` line of the session block above (it is
what `.url` ends up holding), and the
`"domain": "https://your-server.example.com/"` string inside the heredoc
below — heredocs in this block are single-quoted (`'EOF'`) and expand no
variables, so that value is used exactly as written; the step 3 heredoc
carries the same string and gets the same edit. Run this block with the
example domain left in place and the key registers with a domain that does
not match the server, silently baked into the stored envelope.

```bash
CSRF=$(cat .csrf); URL=$(cat .url); MFP=$(cat org-fpr.txt)
export ADMIN_FPR="<40-hex admin fingerprint>"    # gpg --list-keys <admin email>
export ADMIN_ID="<admin user uuid>"              # ~/.venvs/passbolt/bin/python ~/.hermes/skills/passbolt-client/scripts/passbolt_api.py me

gpg --batch --pinentry-mode loopback \
  --passphrase-file ./metadata-key-passphrase.txt --armor \
  --export-secret-keys "$MFP" > ./org-priv.asc
gpg --armor --export "$MFP" > ./org-pub.asc

# The variables are read with os.environ: a quoted heredoc ('EOF') gets no
# shell expansion, so the program cannot see plain $ADMIN_FPR.
python3 - <<'EOF'
import json, os, subprocess
admin_fpr, admin_id = os.environ["ADMIN_FPR"], os.environ["ADMIN_ID"]
org_fpr = open("org-fpr.txt").read().strip()
envelope = {"object_type": "PASSBOLT_METADATA_PRIVATE_KEY",
            "domain": "https://your-server.example.com/",   # base URL, trailing slash
            "armored_key": open("org-priv.asc").read(),
            "fingerprint": org_fpr,
            "passphrase": open("metadata-key-passphrase.txt").read().strip()}
enc = subprocess.run(["gpg", "--batch", "--yes", "--trust-model", "always",
                      "--encrypt", "--armor", "-r", admin_fpr],
                     capture_output=True, text=True, input=json.dumps(envelope), check=True)
json.dump({"fingerprint": org_fpr,
           "armored_key": open("org-pub.asc").read(),
           "metadata_private_keys": [{"user_id": admin_id, "data": enc.stdout}]},
          open("keys_payload.json", "w"))
print("payload built")
EOF

curl -k -s -b cookies -H "X-CSRF-Token: $CSRF" \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data-binary @keys_payload.json "$URL/metadata/keys.json"
# -> 200; verify: GET /metadata/keys.json body non-empty, metadata_keys = 1
KEYID=$(curl -k -s -b cookies "$URL/metadata/keys.json" | python3 -c \
  'import json,sys; print(json.load(sys.stdin)["body"][0]["id"])')
echo "$KEYID" > keyid.txt   # a UUID — step 3 needs it (not the fingerprint)
```

**Step 3 — give the server its own copy** (needed while
`zero_knowledge_key_share` is false, the default — without it the health
check still reports `The server does not have access to metadata key.`, the
last of the three metadata FAILs above; step 2 clears the first two). Same
envelope as step 2,
encrypted to the SERVER's public key (`./data/app/gpg/serverkey.asc`):

```bash
CSRF=$(cat .csrf); URL=$(cat .url); KEYID=$(cat keyid.txt)
# The server's public key is not in your keyring yet — import it (public
# half only), and take its fingerprint from the file so no uid is guessed
# (the image's default uid is configurable, so an address in a doc would be
# wrong on someone else's server):
COMPOSE_DIR=~/passbolt   # the directory holding docker-compose.yml
gpg --import "$COMPOSE_DIR/data/app/gpg/serverkey.asc"
export SERVER_FPR=$(gpg --show-keys --with-colons "$COMPOSE_DIR/data/app/gpg/serverkey.asc" 2>/dev/null | \
  awk -F: '/^fpr/{print $10; exit}')

python3 - <<'EOF'
import json, os, subprocess
envelope = {"object_type": "PASSBOLT_METADATA_PRIVATE_KEY",
            "domain": "https://your-server.example.com/",
            "armored_key": open("org-priv.asc").read(),
            "fingerprint": open("org-fpr.txt").read().strip(),
            "passphrase": open("metadata-key-passphrase.txt").read().strip()}
enc = subprocess.run(["gpg", "--batch", "--yes", "--trust-model", "always",
                       "--encrypt", "--armor", "-r", os.environ["SERVER_FPR"]],
                      capture_output=True, text=True, input=json.dumps(envelope), check=True)
# JSON null (Python None), NOT the string "None": the string is refused with
# 400 "The request data is invalid."
json.dump({"user_id": None, "data": enc.stdout}, open("server_copy.json", "w"))
print("server copy built")
EOF

curl -k -s -b cookies -H "X-CSRF-Token: $CSRF" \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data-binary @server_copy.json "$URL/metadata/keys/$KEYID/private"
# -> 200. The path takes the metadata key's UUID ($KEYID from step 2), never
#    the fingerprint (400 "The metadata key identifier should be a UUID.").
#    "Accept: application/json" is required — without it the controller
#    answers an HTML error page. The null user_id becomes the SQL NULL row
#    the health check wants.
```

This import is the public half only, so it needs no passphrase flags.
Importing a passphrase-protected SECRET key needs
`--batch --pinentry-mode loopback --passphrase-file <file>` as well: a bare
`--import` of the secret half lands only the public half and answers
`error sending to agent: Inappropriate ioctl for device`. The org-key
re-import in step 1's restore note uses exactly those flags.

**Step 4 — enable v5 (only after step 2: the server refuses it before an
active key exists).** The endpoint requires all 14 settings keys, top-level —
a wrapped `{"settings": …}` or single-flag payload answers
`400 Could not validate the settings.`:

```bash
CSRF=$(cat .csrf); URL=$(cat .url)
curl -k -s -b cookies "$URL/metadata/types/settings.json" > settings.json
python3 - <<'EOF'
import json
d = json.load(open("settings.json"))
s = d.get("body", d)   # GET wraps as {header, body}; POST wants the 14 keys bare
s["allow_creation_of_v5_resources"] = True
json.dump(s, open("settings-put.json", "w"))
EOF
curl -k -s -b cookies -H "X-CSRF-Token: $CSRF" \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  --data-binary @settings-put.json "$URL/metadata/types/settings.json"
# -> 200
```

Then `passbolt_api.py create` works and the health check is back to zero
[FAIL] lines from the metadata checks (a release newer than the pinned tag
adds one of its own, `This installation is not up to date`; see the health
check page in `server/admin.md`). Store the org key passphrase with your other credentials — in
Passbolt itself once the vault works. The run leaves key material and a
session in this directory (`org-priv.asc`, `keys_payload.json`,
`server_copy.json`, `metadata-key-passphrase.txt`, `.csrf`, `cookies`): keep
it out of any repo or sync, and delete what you no longer need.

## After a version change

This skill was written and run for image tag `5.18.0-1-ce`. A move to
another tag is a version change, and no version change has been run on these
pages.

- `.env` pins the image tag (`PASSBOLT_IMAGE_TAG`). Pin it: `latest` tags
  move without a record of what changed.
- Before moving to a new tag, read the release notes for the application
  and the PHP base image. After the move, check the PHP version in the
  container:

  ```bash
  docker exec passbolt-passbolt-1 php -v
  ```

  A PHP security fix needs an image rebuild even when the Passbolt version
  did not change.

## Ports and the proxy

- Caddy publishes 80 and 443. The application container has no published
  port; it is reached only through Caddy.
- Passbolt serves absolute URLs built from `APP_FULL_BASE_URL`. Set it to
  your server name, with `https://`, and reach the server only by that name
  (`references/reverse-proxy-and-tls.md`).
- To let Caddy obtain a certificate by itself instead of using your files,
  remove the `tls` line and the mounted certificate files from the Caddyfile
  and the compose file — the server name must then be reachable from the
  internet.

Limit who can reach it. The server has no route for the internet unless you
give it one: no port forward on your router. On the host, let only the
machines that need the server reach port 443. This ruleset, as a file, does
that for one client subnet; it was loaded as written in an isolated network
namespace on a Linux host, and was not run on the lab server the rest of this
page was exercised on:

```
table ip passbolt_guard {
  chain input {
    type filter hook input priority 10; policy accept;
    tcp dport 443 ip saddr { 192.0.2.0/24 } accept
    tcp dport 443 drop
  }
}
```

Replace `192.0.2.0/24` with the range your clients use, add every agent host
to it, and load it with your distribution's way of keeping firewall rules
across reboots. The same rules exist for other firewalls; what matters is an
explicit allow list with everything else dropped.

## Files

| File | Purpose |
|---|---|
| `docker-compose.example.yml` | the four services, with every secret taken from `.env` |
| `Caddyfile.example` | TLS proxy: site block, default server name, proxy to the app |
| `env.example` | every setting you fill in |
| `admin.md` | health check, email, users, backups and restore |
| `keyring-recovery.md` | recovering from a lost server OpenPGP keyring |
