# Server keyring recovery

The most common Passbolt server failure: the server's OpenPGP keyring was
lost (usually a container recreated with its keyring not on a volume) while
the config fingerprint still points at the old key.

This procedure is for a server whose data you still have. It replaces the
server key, so every user's stored copy of the shared metadata key must be
re-encrypted (step 7).

## Symptoms

- Clients fail at the first login step with HTTP 500
- Health check: "The server key fingerprint doesn't match the one defined in
  config", or "The server public key is not in the keyring"
- Container logs: "The OpenPGP server key defined in the config cannot be
  used to decrypt" — the same wording heads the health check's
  `[FAIL] Unable to decrypt the metadata private key data.` line, so read it
  from the health check output before reaching for the container logs.

On CE 5.18 losing ONLY the runtime keyring under `data/app/gnupg/.gnupg` is
not enough to produce these: the running app re-imports the server key from
the key files in `/etc/passbolt/gpg` (the bind-mounted `data/app/gpg`) and
the users' public keys from the database at runtime. The symptoms require
the key files in `data/app/gpg` to be lost or changed (e.g. a stale
fingerprint after a reinstall), or to be removed together with the keyring.

## 1. Confirm the cause

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c 'gpg --list-secret-keys --with-colons' | grep '^fpr'
docker exec passbolt-passbolt-1 env | grep PASSBOLT_GPG_SERVER_KEY_FINGERPRINT
```

A list without the configured fingerprint confirms it. If the keyring
directory is missing from the compose file's volumes, add the `gnupg` volume
from `server/docker-compose.example.yml` first — otherwise the next recreate
loses the key again.

## 2. Generate a new server key in the container

Run GnuPG as the web user (`www-data`), never as root, inside the container:

```bash
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c '
gpg --batch --generate-key <<EOF
%no-protection
Key-Type: RSA
Key-Length: 3072
Name-Real: Passbolt Server Key
Name-Email: passbolt@example.com
Expire-Date: 0
%commit
EOF
'
# Select the fingerprint BY UID: list-secret-keys accepts a uid filter, and
# the first fpr: of the filtered listing is the matched key's PRIMARY
# fingerprint. The whole-keyring last fpr: can be a SUBKEY's (a subkey lists
# right after its primary) and would then be baked into .env.
NEW_FP=$(docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  'gpg --list-secret-keys --with-colons passbolt@example.com' | awk -F: '/^fpr/{print $10; exit}')
echo "$NEW_FP"
# Exactly one secret key must carry that name, or the line above picked the
# first one listed, which is not then necessarily the new key:
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  'gpg --list-secret-keys --with-colons passbolt@example.com' | grep -c '^sec'
echo "$NEW_FP" > new-fpr.txt   # later steps may run in DIFFERENT shells: a
                               # shell variable does not survive the fence, and
                               # an empty $NEW_FP in step 3 makes --export ""
                               # concatenate EVERY keyring key into one file
```

## 3. Export the key to the persistent files

```bash
cd ~/passbolt      # the directory holding docker-compose.yml (where First start put it)
sudo cp data/app/gpg/serverkey.asc data/app/gpg/serverkey.asc.bak
sudo cp data/app/gpg/serverkey_private.asc data/app/gpg/serverkey_private.asc.bak
NEW_FP="$(cat new-fpr.txt)"   # the fingerprint via the FILE: this fence may
                              # run in a fresh shell, where step 2's variable
                              # did not survive
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c "gpg --armor --export $NEW_FP" | \
  sudo tee data/app/gpg/serverkey.asc > /dev/null
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c "gpg --armor --export-secret-keys $NEW_FP" | \
  sudo tee data/app/gpg/serverkey_private.asc > /dev/null
sudo chown 33:33 data/app/gpg/serverkey.asc data/app/gpg/serverkey_private.asc
rm new-fpr.txt   # spent: step 5 puts the fingerprint into .env (and the
                 # value is echoed again on any step-2 re-run)
```

## 4. Put the keyring on the volume

`data/app/gnupg/.gnupg` is the bind mount the RUNNING app container holds.
Removing and re-creating it while the container holds the mount either tears
the live mount away (the container's gpg then fails with `No such file or
directory`) or, on hosts where the kernel refuses to delete a busy mount
point (`Device or resource busy`), nests the fresh copy INSIDE the still
mounted directory. Stop the app container first:

```bash
docker compose stop passbolt
docker cp passbolt-passbolt-1:/var/lib/passbolt/.gnupg /tmp/passbolt-gnupg-fresh
sudo rm -rf data/app/gnupg/.gnupg
sudo cp -r /tmp/passbolt-gnupg-fresh data/app/gnupg/.gnupg
sudo chown -R 33:33 data/app/gnupg/.gnupg
sudo rm -rf /tmp/passbolt-gnupg-fresh
```

Then remove the leftover GnuPG 1.x files: GnuPG 2 re-attempts migrating an
old `secring.gpg` on every start, and the entrypoint stops on any error, so a
damaged one crash-loops the container before the web server starts.

```bash
sudo rm -f data/app/gnupg/.gnupg/secring.gpg data/app/gnupg/.gnupg/secring.gpg~
sudo rm -f data/app/gnupg/.gnupg/S.gpg-agent*
```

## 5. Set the new fingerprint in the config

Set `PASSBOLT_GPG_SERVER_KEY_FINGERPRINT` to the new fingerprint in `.env`
and uncomment the line in `docker-compose.yml`. If a
`docker-compose.override.yml` exists, set it there too: the override wins
silently over the main file.

## 6. Recreate the container, then import the users' public keys

The server encrypts login tokens to each user's public key, so import every
user who must be able to log in. The imports only work once the copied
keyring is mounted — until the recreate they answer `Total number processed:
0` (`no writable keyring found`), so recreate the container FIRST and import
afterwards:

```bash
docker compose up -d --force-recreate passbolt
sleep 10
```

```bash
gpg --armor --export "<user key fingerprint>" | \
  docker exec -i passbolt-passbolt-1 su -s /bin/bash www-data -c 'gpg --import'
```

Then:

```bash
docker exec passbolt-passbolt-1 env | grep PASSBOLT_GPG
docker exec passbolt-passbolt-1 su -s /bin/bash www-data -c \
  '/usr/share/php/passbolt/bin/cake passbolt healthcheck'
```

## 7. Re-encrypt the server's metadata key copy

The row in `metadata_private_keys` with no user (`user_id IS NULL`) was
encrypted with the old server key, which the new key cannot read. A user who
holds their own copy rebuilds it:

```python
import json, os, subprocess, sys, tempfile
sys.path.insert(0, os.path.expanduser("~/.hermes/skills/passbolt-client/scripts"))
from passbolt_api import PassboltClient, load_config

load_config()
c = PassboltClient()
c.login()

# my copy of the shared metadata private key, read from the database
sql = "SELECT data FROM metadata_private_keys WHERE user_id='%s' AND metadata_key_id='<metadata-key-id>';" % c.user_id
with tempfile.NamedTemporaryFile("w", suffix=".sql", delete=False) as f:
    f.write(sql); sql_path = f.name
subprocess.run(["docker", "cp", sql_path, "passbolt-db-1:/tmp/q.sql"], check=True)
os.unlink(sql_path)
raw = subprocess.run(
    ["docker", "exec", "passbolt-db-1", "sh", "-c",
     'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt -N -B < /tmp/q.sql'],
    capture_output=True, text=True, check=True).stdout
subprocess.run(["docker", "exec", "passbolt-db-1", "rm", "/tmp/q.sql"], check=True)
blob = raw.strip().replace("\\n", "\n")          # dumps show newlines as literal \n

envelope = c.decrypt_pgp(blob)                   # the whole envelope, unchanged
c.gpg.import_keys(open("<path>/data/app/gpg/serverkey.asc").read())
enc = c.gpg.encrypt(envelope, recipients=["<new server fingerprint>"], always_trust=True)
assert enc.ok, enc.status

sql = ("UPDATE metadata_private_keys SET data=0x%s "
       "WHERE user_id IS NULL AND metadata_key_id='<metadata-key-id>';"
       % str(enc).encode().hex())
with tempfile.NamedTemporaryFile("w", suffix=".sql", delete=False) as f:
    f.write(sql); sql_path = f.name
subprocess.run(["docker", "cp", sql_path, "passbolt-db-1:/tmp/q.sql"], check=True)
os.unlink(sql_path)
subprocess.run(["docker", "exec", "passbolt-db-1", "sh", "-c",
                'mysql -upassbolt -p"$MYSQL_PASSWORD" passbolt < /tmp/q.sql'], check=True)
subprocess.run(["docker", "exec", "passbolt-db-1", "rm", "/tmp/q.sql"], check=True)
print("server copy re-encrypted")
```

There may be more than one row with `user_id IS NULL` (the health check's
FAIL text names only the first of them); the `UPDATE` above rewrites every
row of the one metadata key it names. A server that holds more than one
metadata key (an older one kept after a change) has such rows for each of
them: list the keys and repeat the step for each one.

```sql
SELECT DISTINCT metadata_key_id FROM metadata_private_keys WHERE user_id IS NULL;
```

The script `../passbolt-client/scripts/passbolt_share.py fix-metadata-key` repairs a user's
copy the same way (`../passbolt-client/references/sharing.md`).

A passphrase-protected SECRET key imports only with the loopback flags, the
same rule section 1 of `../passbolt-client/references/agent-onboarding.md` states for
exports: `gpg --batch --pinentry-mode loopback --passphrase-file <file>
--import <file>`; a bare `--import` lands only the public half and answers
`error sending to agent: Inappropriate ioctl for device` on the secret half.
This matters when the org key's `org-priv.asc` returns to this machine,
e.g. after a restore over a bootstrapped server (`server/README.md`'s
bootstrap note has you keep the five files for that).

## 8. Verify

- Health check shows no key errors.
- `~/.venvs/passbolt/bin/python ~/.hermes/skills/passbolt-client/scripts/passbolt_api.py me` answers for a user.
- A user's browser extension signs in; browsers that cached the old server
  key need site data cleared: `references/server-key-regeneration.md`.

## Preventing a repeat

- Keep the keyring on the volume
  (`./data/app/gnupg/.gnupg:/var/lib/passbolt/.gnupg`); re-check it after any
  change to the compose file.
- Back up `data/app/gpg` and `data/app/gnupg` with the database
  (`admin.md`).
- Run GnuPG in the container only as the web user; root-owned files in the
  keyring break it.
