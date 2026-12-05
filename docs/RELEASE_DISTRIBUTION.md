# CCV Core v1.0.0 distribution evidence

Status: owner-approved release published and verified, 2026-12-04:
[CCV Core v1.0.0](https://github.com/rdwr-alir0824/vision-cc-migrator/releases/tag/v1.0.0).
The annotated tag targets the built application revision; all twelve uploaded
asset SHA-256 digests match the locally verified distribution. Evidence was
committed at 09125395f3bd6fa52577cb688a6a3ae3ba0c2229 before publication.
The preparation evidence below and shipped supplemental metadata retain their
original preparation scope; later documentation does not replace the image or
the approved a97 documentation snapshot.
No image rebuild, application change, regression or migration qualification was
performed during this verification.

## Supplementary team kit housekeeping

The owner confirms successful manual appliance-local Linux read-only installer
preflight on Cyber Controller 10.15.0.2 using a separate isolated directory and
`./install.sh --check`. No execution transcript, measured exit code, duration or
log checksum was supplied. This is owner-confirmed evidence, not independently
observed execution, external-server qualification or Linux ZIP-extraction
certification.

The approved supplementary archive is `ccv-core-1.0.0-team-kit.zip`, 219,373
bytes, SHA-256
`07987bac300c0ee24ffa6aeb5f501a6b68236934cdde8cfc8e57eaec24cec803`.
Both entries of its independent `ccv-core-1.0.0-team-kit.SHA256SUMS` match the
archive and `ccv-core-1.0.0-team-kit.metadata.json` inventory sidecar. The approved
archive, guides, inventory and manifest retain their preparation-state wording;
this subsequent record supplies the owner-confirmed preflight result without
regenerating or replacing those files.

Publication access checks report that the existing repository and release are
public. Individual GitHub release assets cannot be restricted independently.
The owner therefore selected leaving the public release unchanged and
distributing the supplementary kit through a separately approved private
internal channel. No private destination has been supplied: no supplementary
upload or transfer is performed, and published supplementary checksum
verification remains pending. No permissions, original assets or history are
changed. Previously reported historical lab references remain in existing
history/original assets; current-file redaction does not erase those copies.

For internal distribution, transfer only the ZIP, its independent manifest and
the inventory sidecar through the owner-approved access-controlled channel.
Recipients obtain the expected ZIP checksum through a trusted owner channel,
then run `sha256sum -c ccv-core-1.0.0-team-kit.SHA256SUMS` with all three files in
one directory before following the included team installation guide.
The kit supplements application 1.0.0/schema 1.0 and the original built revision,
not a new release. All twelve original release assets remain unchanged.

Standard appliance application path: `/opt/radware/storage/scripts/ccv-core`.
External default application path: `/opt/ccv-core/app`, under an
administrator-configurable `DEPLOY_ROOT`. External-server installation and live
connectivity qualification remain deferred. See the
[housekeeping checkpoint](PROGRESS.md#team-close-003---final-housekeeping-and-private-distribution-disposition)
for the final evidence boundary and remaining distribution dependency.

## Immutable identities

| Item | Value |
|---|---|
| Application and image version | 1.0.0 |
| Migration package schema | 1.0 |
| Built application revision and proposed v1.0.0 tag target | 2a7d0da9389311dec8d8934991cd8a6dcb14afb6 |
| Approved published documentation revision | a97fa9c233d76ca3076f31d66a526e66ada6ddac |
| Docker image | ccv-core:1.0.0 |
| Image ID | sha256:2789e1fcb756113cf3d602674f02cd96aa39cc737e667a6ff5822c57c9694b4e |
| Approved Python base image ID | sha256:1027b00b5e347f838a953a6788820eaa24d51a61a13570020011bb85b86ae598 |

The documentation revision is not the image build revision. This evidence
record is a subsequent documentation-only update; it is not part
of either identified snapshot. Installing the image
still requires the clean Git checkout pinned to the built application revision.
Do not rebuild because newer documentation exists.

## Downloaded distribution SHA-256

The owner reported all three checksums passed on the appliance. The downloaded
files were independently hashed on Windows and matched every supplied value;
the accompanying SHA256SUMS contained exactly these three entries.

| File | Bytes | SHA-256 |
|---|---|---|
| ccv-core-1.0.0.tar | 122827264 | 76f31d260e23f9e85ab3fd85c46fd53ebaf447a0d5020d335d2551f6c284c059 |
| ccv-core-1.0.0-provenance.json | 3990 | ac0a33d74f2125fd435c9efd269b2bf77dc08e84be9110a7df41bb8fc02f57de |
| ccv-core-1.0.0-revision.txt | 41 | 4304508c506cfb3dc3d6b2cb9a88d8d0f60c5534dea8b01733c27728d2248b12 |

The image ID is the digest of the archived image configuration, not the digest
of the distribution tar. Checksums obtained through a trusted owner channel
were used as the reference; adjacent checksums alone do not authenticate files.

## Static archive and provenance verification

Without loading or running Docker:

- The archive contains exactly the ccv-core:1.0.0 image manifest.
- The archived image configuration SHA-256 equals the approved image ID.
- Image configuration and downloaded provenance agree. Version/revision labels
  match 1.0.0 and the built application revision; the base-image label matches
  the owner-approved base ID. Base ancestry was not independently reconstructed.
- Platform is linux/amd64, user is 10001:10001, workdir is /data, and entrypoint
  is python -m cc_vision_import.ccv.
- All seven archived layer SHA-256 digests match the image rootfs diff IDs.
- Provenance has no controller credentials, management addresses, runtime data
  mounts or custom runtime environment. Standard Python build metadata and
  generic Docker storage paths are retained without rewriting the approved file.

## Runtime evidence boundary

The owner reports successful CC 10.15.0.2 installation, isolated runtime
validation, actual SSH main-menu rendering and distribution export.
No appliance application-information or normal-offline-exit transcript was
included in the downloaded files. Those individual transcript checks are
unavailable, not independently passed. Image version/configuration were
verified statically; no workstation Docker execution is claimed.

These are image packaging/startup results, not a new live migration pass.
The previously qualified ccv-core:0.9.2 image and historical evidence are
preserved.

## Source and documentation assets

The existing final source artifacts were rehashed without regeneration:

| File | SHA-256 |
|---|---|
| ccv-core-1.0.0-source.bundle | 9e25c7ea85c15478baac2608acc032d33466f358e0aba5be290b4e25868f0748 |
| ccv-core-1.0.0-source.zip | 9f31902f802f78ee19ebb0f20c1f3e1eb323a3d365d22eb2f315c8f006d8bc8c |

The source manifest/revision hashes also match the preserved distribution.
Git bundle verification passed and its HEAD targets the built revision. All
168 ZIP file members match the corresponding committed Git blobs after
accounting for the archive's ccv-core-1.0.0/ prefix.

A separate documentation ZIP is exported from a97fa9c233d76ca3076f31d66a526e66ada6ddac,
including README and all committed docs, not from the dirty working tree.
It supplies the approved installation/operating guidance and both deployment
models. Prepared release notes/metadata provide this later distribution evidence
separately. Each distribution has its own revision reference and checksums.

## Publication scope and approval

Official published title: **CCV Core v1.0.0**. The annotated v1.0.0 tag
targets the built application revision, not documentation HEAD.

Appliance-local deployment retains its restricted evidence. External Linux
utility-server deployment is officially documented, but external installation
and live connectivity qualification are deferred, not passed. Ubuntu 22.04 and
24.04 LTS remain candidate external platforms.

Retained live migration evidence is Vision 5.4.9 to CC 10.15.0.2 against an
existing destination. QF-01/QF-02 remain accepted; QF-03/QF-04 and outstanding
QF-05 scenarios remain deferred. Clean Site/Device/LDAP creation, other product
directions, Device authentication, LDAP authorization, actual job execution and
live trusted-TLS qualification are not newly claimed.

See [release notes](RELEASE_NOTES.md), [compatibility](API_MATRIX.md) and
[final acceptance checklist](RELEASE_READINESS.md#final-owner-release-acceptance-checklist)
for all retained exclusions and operational/security limitations. Final approval
accepted that restricted scope and authorized the exact tag/release/assets.
Only explicitly selected image/source/documentation/manifest assets may be
published. Never include migration packages, credential files or protected
laboratory logs; do not recursively upload the downloads or runtime directory.
