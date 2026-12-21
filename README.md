<p align="center">
  <img src="https://raw.githubusercontent.com/FRANORDE/ZrinkOS/main/pjassets/zrinkos-banner.svg" alt="ZrinkOS" width="640">
</p>
<p align="center"><sub>(ZirinkOS is the pronounce)</sub></p>

# ZrinkOS-Install

**The ZrinkOS installer and release-bundle fork.**

> **Status: pre-alpha (0.1).** There is no installable ZrinkOS release yet and
> no ZrinkOS installer hook yet. Do not run the upstream ReCasaOS install
> command expecting ZrinkOS.

This repository is **ZrinkOS-Install**, the installer fork of
[ReCasaOS/CasaOS-Install](https://github.com/ReCasaOS/CasaOS-Install), itself
the installer and release bundle for ReCasaOS (a maintained distribution of
[IceWhaleTech/CasaOS](https://github.com/IceWhaleTech/CasaOS)). The main
project repository is [FRANORDE/ZrinkOS](https://github.com/FRANORDE/ZrinkOS).

- [ZrinkOS](https://github.com/zrinkos/ZrinkOS) — core service
- [ZrinkOS-UI](https://github.com/zrinkos/ZrinkOS-UI) — dashboard
- [ZrinkOS-Install](https://github.com/zrinkos/ZrinkOS-Install) — this repository: installer and release pipeline

At this stage the fork tracks upstream ReCasaOS/CasaOS-Install and has no
functional source changes yet. Before any ZrinkOS release exists, the release
pipeline, component pins, download URLs, telemetry defaults/branding and the
installer flow must be wired to ZrinkOS components and documented on their own
terms.

> **ZrinkOS fork.** ZrinkOS is an independent project, not affiliated with,
> endorsed by, or sponsored by Shanghai IceWhale Technology Limited or the
> ReCasaOS project. Report problems with this fork at
> [zrinkos/ZrinkOS/issues](https://github.com/zrinkos/ZrinkOS/issues). CasaOS and
> the CasaOS logo are marks of Shanghai IceWhale Technology Limited; the name is
> used only to say what this software is a fork of.

## Upstream reference

The inherited installer, release pipeline and documentation are those of
ReCasaOS/CasaOS-Install; see the upstream repository and
[docs.recasaos.org](https://docs.recasaos.org) for how upstream's installer and
release process work. Those instructions describe ReCasaOS, not ZrinkOS.

## Licence

Apache License 2.0 — see [LICENSE](LICENSE). Upstream attribution and the
ZrinkOS modification notice are in [NOTICE](NOTICE). CasaOS is the work of
IceWhale and its contributors; ReCasaOS is the work of the ReCasaOS
contributors. Their copyright notices are retained.

*Modified by ZrinkOS on 2026-12-21: replaced the upstream ReCasaOS README with
this fork README. See [NOTICE](NOTICE).*
