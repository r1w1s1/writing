# `SLACKWARE` `GPG` `KEY` `BACKUP` `AND` `RESTORE`

## `OVERVIEW`

This document describes a simple and explicit method for backing up and restoring `GPG` keys on a Slackware system.

The approach uses standard GnuPG commands to export public and private keys, encrypts the private key before storage, and keeps backups in a private Git repository for safekeeping. This allows keys to be easily recovered on a new system or after a system reinstallation.

## `DESIGN` `GOALS`

- use standard GnuPG tooling
- keep backups human-readable and auditable
- avoid proprietary backup formats
- allow easy restoration on new machines
- keep private keys protected at all times

## `ASSUMPTIONS`

- Slackware is running on the system
- GnuPG is installed and configured
- Git is installed and configured
- the user has an existing `GPG` key
- the user has access to a private Git repository

## `BACKING` `UP` `GPG` `KEYS`

List available keys with full key IDs before exporting:

```sh
gpg --list-secret-keys --keyid-format LONG
```

Export the public key:

```sh
gpg --armor --export your-email@example.com > public.key
```

Export the private key using the full backup option to ensure all subkeys and metadata are included:

```sh
gpg --armor --export-secret-keys \
    --export-options export-backup \
    your-email@example.com > private.key
```

Export the trust database:

```sh
gpg --export-ownertrust > ownertrust.txt
```

Back up the revocation certificate. This certificate allows the key to be revoked on keyservers if it is ever compromised:

```sh
cp ~/.gnupg/openpgp-revocs.d/*.rev .
```

These commands generate the following files:

- `public.key`
- `private.key`
- `ownertrust.txt`
- `*.rev` (revocation certificate)

The private key must never be stored in plaintext. Encrypt it before storing anywhere:

```sh
gpg --symmetric --cipher-algo AES256 --output private.key.gpg private.key
```

Remove the plaintext private key immediately after encryption:

```sh
rm private.key
```

Verify the encrypted backup is readable before relying on it:

```sh
gpg --decrypt private.key.gpg > /dev/null
```

## `STORING` `KEYS` `IN` A `PRIVATE` `GIT` `REPOSITORY`

Clone the backup repository:

```sh
git clone git@git.sr.ht:~r1w1s1/gpg-backup
cd gpg-backup
```

Copy the files into the repository:

```sh
cp /path/to/public.key .
cp /path/to/private.key.gpg .
cp /path/to/ownertrust.txt .
cp /path/to/*.rev .
```

Add and commit:

```sh
git add public.key private.key.gpg ownertrust.txt *.rev
git commit -m "Backup GPG keys"
git push -u origin main
```

Only the encrypted private key should be stored. The plaintext private key must never be committed to any repository.

## `RESTORING` `GPG` `KEYS` `ON` A `NEW` `SYSTEM`

Clone the backup repository:

```sh
git clone git@git.sr.ht:~r1w1s1/gpg-backup
cd gpg-backup
```

Import the public key:

```sh
gpg --import public.key
```

Decrypt and import the private key:

```sh
gpg --decrypt private.key.gpg | gpg --import
```

Import the trust database:

```sh
gpg --import-ownertrust ownertrust.txt
```

In most cases, importing `ownertrust.txt` restores the trust level automatically. If `GPG` operations warn about untrusted keys, set ultimate trust explicitly:

```sh
gpg --edit-key your-email@example.com
```

```text
trust
5
quit
```

Import the revocation certificate into the keyring so it is available if needed:

```sh
gpg --import *.rev
```

Verify the key is available:

```sh
gpg --list-secret-keys --keyid-format LONG
```

Remove the cloned repository after restore to avoid leaving key material on disk:

```sh
rm -rf gpg-backup
```

## `REPOSITORY` `SECURITY`

- always use a private repository
- prefer `SSH` authentication
- never commit the plaintext private key
- restrict repository access to trusted users only
- enable two-factor authentication on the hosting provider where available

## `CONCLUSION`

Backing up `GPG` keys is essential for maintaining long-term access to encrypted data, password stores, and signed commits.

By encrypting the private key before storage and keeping backups in a secured private Git repository, Slackware users can maintain full control over their cryptographic material while ensuring reliable recovery when needed.

Last Modified: 2026-03-07 15:07:18 `UTC`
