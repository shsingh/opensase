# Security Policy

## Reporting a vulnerability

Report security bugs and vulnerabilities to
**[shain.singh@owasp.org](mailto:shain.singh@owasp.org)** — or use GitHub's private
vulnerability reporting: [Report a vulnerability](https://github.com/shsingh/opensase/security/advisories/new).
Do not open a public issue for an unreported vulnerability.

Email reports may be encrypted to the OpenPGP keys below. Include a description of
the issue, steps to reproduce, and the affected version or commit. Reports are
triaged within a few days; accepted issues receive a fix and a release. Honour
responsible disclosure until an advisory is published.

**Post-quantum certificate — preferred** (RFC 9980 v6: ML-DSA-65+Ed25519 signing · ML-KEM-768+X25519 encryption subkey).

- Fingerprint: `4782E4E6B734FCA0D5DA7EB134089DA2AA306113C755E8290C626905BA1E153E`
- Fetch, verify, then encrypt (the fingerprint comparison after download is
  mandatory: keyserver lookups by email are not authenticated, and
  keys.openpgp.org cannot serve v6 certificates by fingerprint URL at
  all — its by-fingerprint endpoint accepts 40-hex v4 fingerprints only):

  ```
  curl -fsSL https://keys.openpgp.org/vks/v1/by-email/shain.singh@owasp.org -o shain-singh-pq.asc
  sq inspect shain-singh-pq.asc   # fingerprint MUST match 4782E4E6… above
  sq encrypt --for-file shain-singh-pq.asc -o msg.pgp report.txt
  ```

  Do not send reports through clients that auto-fetch keys by email
  without fingerprint verification (e.g. Thunderbird's automatic mode).
  Current v6-9980-aware verifiers: Sequoia (`sq`) and RNP 0.19 prerelease
  (Thunderbird's post-quantum pilot). GnuPG cannot parse v6 certificates
  yet — use the classical key below there.

**Classical fallback** (RSA-4096, verifiable by GnuPG and all current OpenPGP tooling).

- Fingerprint: `9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712`
- Fetch: <https://keys.openpgp.org/vks/v1/by-fingerprint/9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712>

Both keys belong to the same maintainer; the classical key stays active while v6 support rolls out.

## Special considerations for this project

OpenSASE is a **TLS-inspection appliance**: it sits in the path of TLS traffic and
holds decryption material by design. Vulnerabilities in it are high-value by
nature. Keep that in mind when testing.

- **This is a lab/testing appliance.** Deploy it only against networks and
  clients you own or are authorised to test. Never point the edge at
  third-party traffic.
- **Interception material is sensitive.** The mitmproxy CA private key, the
  OpenVPN CA and its PKI, and the JSONL decision log (which records hosts and
  categories of browsed traffic) must all be treated as secret material.
  Nothing is committed: PKI material lives in `./state/` (gitignored) or in
  volumes. Do not commit or paste real key material in issues or PRs.
- **Policy bypass is a vulnerability class here.** A bug that silently skips the
  splice/bump verdict chain, blocks clamd from returning a verdict (fail-open),
  or drops decision-log lines is a security bug, not a cosmetic one.

## How this repository maintains security hygiene

**Supply-chain and dependency integrity**

- Everything is built by Nix from a lockfile (`flake.lock`) — no floating image
  bases, no Dockerfile builds; CI publishes the same digests it built
  ([.github/workflows/release-images.yml](.github/workflows/release-images.yml)).
- Per-image SPDX SBOMs are generated on every release and attached as release
  assets.
- Dependency Review — every PR is checked for license and vulnerability
  differences versus its base (add
  [.github/workflows/dependency-review.yml](.github/workflows/dependency-review.yml)
  via the ai-sec-lab workflow).
- Dependabot — dependency manifests kept current; enable alerts in repo settings.

**Secret hygiene**

- Secret scanning and push protection — enable in repo settings (Settings →
  Code security & analysis); blocked pushes containing credentials.
- pre-commit runs `detect-private-key` on every change outside the legacy PKI
  dirs ([.pre-commit-config.yaml](.pre-commit-config.yaml)).

**Reproducibility controls**

- pre-commit.ci runs the hook set on every PR — formatting, YAML/JSON validity,
  large-file guards, secret detection.
- The appliance is a pinned NixOS flake (`flake.lock`); the container images are
  byte-identical derivations from the same nixpkgs.

**Known boundaries, stated plainly**

- The committed keys under the legacy directories are lab fixtures, generated
  for this project's own test VPN — the README marks the whole appliance
  *do not run unmodified in production*.
- Transparent TCP interception in container mode is out of scope by design
  (Docker bridges break TPROXY); use the NixOS appliance for that mode.

Open a [general issue](https://github.com/shsingh/opensase/issues/new) for
non-sensitive questions; security reports follow the channels above.
