# TripleTrail Enterprise releases

Ready-made binaries of **TripleTrail Enterprise**, the enterprise edition of
[TripleTrail](https://tripletrail.eu), an RDF triple store for spatial networks with GeoSPARQL and
routing built in. This repository holds no source code: each release on the
[releases page](https://github.com/Matdata-eu/tripletrail-enterprise-releases/releases) holds the
binaries, their checksums and their signatures.

The open core, with its source, its documentation and its own binaries, is
[Matdata-eu/tripletrail](https://github.com/Matdata-eu/tripletrail), under the Apache License 2.0.

## What the enterprise edition adds

The enterprise edition is the open core plus the governance features larger organisations need:
single sign-on, row-level policies, audit, a review workflow and domain shape packs. These
features need a **licence key**. Without one, the enterprise binary serves the open features
only, the same as the open-core binary.

To get a licence, see [tripletrail.eu](https://tripletrail.eu) or write to
[info@matdata.eu](mailto:info@matdata.eu).

The same edition is also published as a container image,
`ghcr.io/matdata-eu/tripletrail-enterprise`.

## Download

Each release `vX.Y.Z` has one archive per platform:

| Platform | Archive |
| --- | --- |
| Linux x86_64 | `tripletrail-enterprise-<version>-x86_64-unknown-linux-gnu.tar.gz` |
| Linux aarch64 | `tripletrail-enterprise-<version>-aarch64-unknown-linux-gnu.tar.gz` |
| macOS Apple silicon | `tripletrail-enterprise-<version>-aarch64-apple-darwin.tar.gz` |
| macOS Intel | `tripletrail-enterprise-<version>-x86_64-apple-darwin.tar.gz` |
| Windows x86_64 | `tripletrail-enterprise-<version>-x86_64-pc-windows-msvc.zip` |

Unpack the archive and put `tripletrail` (`tripletrail.exe` on Windows) somewhere on your `PATH`.
The archive also holds the licence terms, `NOTICE` and `THIRD_PARTY_LICENSES.md`.

`tripletrail --version` ends in `(enterprise)`. How to give the server its licence key, and what
happens when a licence expires, is in
[TripleTrail Enterprise](https://github.com/Matdata-eu/tripletrail/blob/main/docs/enterprise.md#the-licence-key);
everything else works as in the open core's
[user guide](https://github.com/Matdata-eu/tripletrail/tree/main/docs/guide).

## Check a download

Each release has `SHA256SUMS`. Check the archives you downloaded against it:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

Every file of a release, `SHA256SUMS` included, is also signed by the workflow that built it, with
[cosign](https://docs.sigstore.dev/cosign/system_config/installation/), keyless: the signature and
its certificate are in `<file>.sigstore.json` beside it. This checks that a file was built by the
TripleTrail Enterprise release workflow from a version tag:

```sh
cosign verify-blob SHA256SUMS \
  --bundle SHA256SUMS.sigstore.json \
  --certificate-identity https://github.com/Matdata-eu/tripletrail-enterprise/.github/workflows/release.yml@refs/tags/v<version> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

It prints `Verified OK`. Then check the archives against `SHA256SUMS` as above, or check an
archive directly by giving its name and its `.sigstore.json` in place of `SHA256SUMS`'s.

## Licence

The TripleTrail Enterprise binaries are proprietary and are not covered by the Apache License 2.0.
See [LICENSE](LICENSE). The open-source components built into them keep their own licences,
listed in `NOTICE` and `THIRD_PARTY_LICENSES.md` in each archive.

## Questions and problems

This repository only publishes releases. Report bugs in the open core at
[Matdata-eu/tripletrail](https://github.com/Matdata-eu/tripletrail/issues); for anything about the
enterprise edition or your licence, write to [info@matdata.eu](mailto:info@matdata.eu).
