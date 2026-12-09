# Server key regeneration: diagnosis

This page only diagnoses a replaced server key and repairs clients; to
generate a replacement server key follow `server/keyring-recovery.md`.
A lost server private key alone is not a dead end: that procedure replaces
it with a fresh key and re-encrypts the server's copy of the shared
metadata key from a user's own copy (its step 7, which the database
supplies). Only the key file `serverkey_private.asc` lost together with
the database leaves nothing to rebuild from.

Each Passbolt client stores the server's OpenPGP key on first use. If the
key is replaced, clients holding the old one fail authentication, differently
per browser. Clear the stored key on the client: no network or DNS change is
involved.

## Check whether the server key changed

On the server host, in the key files' directory
(`server/docker-compose.example.yml` mounts `./data/app/gpg`):

```bash
ls -la data/app/gpg/
gpg --show-keys data/app/gpg/serverkey.asc
```

Two different fingerprints — the key file in use against a backup of the
previous one — mean the key was regenerated, e.g. by a container reinstall
when the keyring was not on a volume (`server/keyring-recovery.md`).

## Clear the stored key on the client

For a browser:

1. Clear the site data for the Passbolt server address.
2. Remove and reinstall the Passbolt browser extension, which clears its own
   storage.
3. Sign in again. The client fetches the current server key.

The Go CLI and Python client keep no server key beyond GPG's: remove the old
one from the keyring (`gpg --batch --yes --delete-keys <old fingerprint>`)
if a stale copy is still trusted, then log in again.

## If the key did not change

One fingerprint only means the server key is not the cause: check where the
client resolves the server name (`references/reverse-proxy-and-tls.md`) and
which server the account was created on.
