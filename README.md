# AEP Updates

Public AEP distribution and stable update subscriptions. This repository has an independent history and contains no application source, plain APKs, license records, VINs, or private signing material.

## Subscriptions

Each software and independent adaptation target has its own long-lived `enhancements.json`:

| Software | Target | Manifest path |
| --- | --- | --- |
| Multi-window desktop | Neta L 1.21 | `software/desktop/l-1.21/enhancements.json` |
| Multi-window desktop | Neta L 1.31 | `software/desktop/l-1.31/enhancements.json` |
| Multi-window desktop | Neta S EP40 1.10.4 | `software/desktop/s-ep40-1.10.4/enhancements.json` |
| Multi-window desktop | Neta S shooting brake EP41 1.0.0 | `software/desktop/s-ep41-1.0.0/enhancements.json` |
| Independent SystemUI (reserved) | Neta L 1.21 | `software/systemui/l-1.21/enhancements.json` |
| Independent SystemUI (reserved) | Neta L 1.31 | `software/systemui/l-1.31/enhancements.json` |
| Split-screen manager (reserved) | Initial target | `software/splitscreenmanager/default/enhancements.json` |

The subscription base is `https://raw.githubusercontent.com/pan-aaa/aep-updates/main/`.

Empty manifests mean no release is offered. Reserved subscriptions do not imply a working adaptation. Initial setup publishes no AEP or release. Future signed releases append to the existing subscription instead of changing its URL.

## Update contract

- One manifest contains only one author public-key fingerprint, enhancement ID, and target package identity.
- Different adaptations use separate subscriptions; signed compatibility conditions remain authoritative. L 1.21 and L 1.31 deliberately do not share a subscription.
- Multiple formal release IDs and increasing signed update times can coexist. Historical versions are not overwritten and clients must not silently downgrade.
- AEP files are stored once using Git LFS under their SHA-256 filenames. JSON is tracked by normal Git. No duplicate AEP copy is attached to GitHub Releases.
- Only approved formal releases enter automatic-update subscriptions. This is not a test-package archive.
- The update client must support the AEP self-hosted update protocol. Previously installed packages without a subscription address need a manual or center-provided upgrade first.
- Self-hosted distribution does not grant activation or prove vehicle compatibility. Existing authorization and installation requirements remain in effect.

New software or targets receive new stable paths. Changing the author, enhancement identity, package name, or adaptation contract requires a separate subscription; it must not replace a different identity at an existing address.
