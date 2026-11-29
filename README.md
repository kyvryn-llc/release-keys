# Kyvryn release keys

This repository is where Kyvryn publishes the fingerprints of the keys that sign
Sygnet releases, and the sha384 of every release tar it has signed. Use it to check a
Sygnet download before you install it.

**A release not listed here is not ours.** If a bundle's version, tar sha384 or signing
key fingerprint is missing from `releases.json`, or differs from it, do not install it,
and tell Kyvryn support.

## Why a separate repository

A Sygnet release bundle carries its own copy of the release key
(`anchors/release-trust-anchors.json`) and a list of fingerprints
(`anchors/CHECK-OUT-OF-BAND.txt`). Anyone who can replace the bundle can replace those
too, so a bundle cannot vouch for itself. This repository is a second channel, kept
apart from the download site and the file share that delivered the bundle. Every commit
here is signed, and GitHub shows each one as **Verified**. The full history is public, so
any change to a published value is visible to everyone.

## Files

| File | What it holds |
|---|---|
| `keys.json` | Each release signing key: its key id (`kid`), its `fingerprint`, its `status` and its dates. |
| `releases.json` | Each signed release: `version`, `date`, `tar_sha384`, the `kid` that signed it and that key's `fingerprint`. |
| `releases.txt` | The same releases, one line each, for printing or copying by hand. |

A key `fingerprint` is `sha384:` followed by 96 hex digits: the sha384 of the key's DER
public key. It is not the sha384 of an anchors file. A `tar_sha384` is the 96 hex digit
sha384 of the release tar, for example `hoc-controller-0.3.0.tar`.

Key `status` is one of:
- `current`: signs new releases.
- `retired`: no longer signs new releases; releases it signed earlier stay valid and stay
  listed.
- `revoked`: must not be trusted for anything. A release signed by a revoked key is not
  valid, even if it is listed.

Dates are UTC, in `YYYY-MM-DD` form.

## How to check a download

1. On a machine with internet access, open this repository and read the entry for your
   release in `releases.json` or `releases.txt`. Check that the latest commit shows
   **Verified**. If your install workstation has no internet access, carry the values
   across as text you print or copy; do not take them from the bundle.
2. On your install workstation, from the release bundle's directory, run:

       hoc-install verify-bundle <bundle directory> --anchor-fingerprint <fingerprint>

   with `<fingerprint>` the release's `fingerprint` value from this repository, for
   release 0.3.0:

       hoc-install verify-bundle <bundle directory> --anchor-fingerprint sha384:38eb176ee32fc5163210567e02049911fadbecb762149ebea8da9d1b0b82025e6365a130b2cc089dfa5a88aec8ed6a48

   It refuses unless the key that signed the tar has exactly that fingerprint. Exit 0
   means every check passed.
3. Compare the `tar sha384` line that `verify-bundle` prints with the release's
   `tar_sha384` here. They must be equal. Without the tools, `sha384sum
   hoc-controller-<version>.tar` prints the same value.

Release keys are ECDSA P-384 (ES384) and the release files use sha384, so these checks run
the same way on a workstation in FIPS mode.

## Support

Downloads, release notes and support: https://support.kyvryn.com
