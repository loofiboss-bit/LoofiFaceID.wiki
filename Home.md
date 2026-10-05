# LoofiFace-ID (KFaceAuth)

## Current release

[KFaceAuth 5.2.1](https://github.com/loofiboss-bit/LoofiFaceID/releases/tag/v5.2.1)
is the stable Fedora 44/KDE Plasma 6 package release for an explicit,
logged-in-session local profile and comparison workflow. Stable release status
does not qualify face comparison for login or other security decisions.

The v5.2.0 source RPM could not rebuild in a clean COPR build because the
standard spec omitted `systemd-devel`, which provides the `libudev` development
files. v5.2.1 includes that build requirement, and its published SRPM passed
[COPR build 11075253](https://copr.fedorainfracloud.org/coprs/build/11075253/).
The Fedora 44 COPR repository now lists `kfaceauth-5.2.1-1.fc44`.

Install the standard COPR package:

```bash
sudo dnf copr enable loofitheboss/loofifaceid
sudo dnf install kfaceauth
systemsettings kcm_kfaceauth
```

## Product and security boundary

- Camera frames are used for the explicit local workflow; images are not saved.
- The ordinary package does not configure or activate PAM, SDDM, sudo, Polkit,
  or a system authentication service.
- The separate PAM package is opt-in, disabled by default, unsupported, and
  unqualified for login. Password authentication remains the PAM fallback.
- No PAD, liveness, ISO/IEC 30107-3, accuracy, or authentication-performance
  qualification is claimed.
- The historical v5.0.0 release claims have been withdrawn. Its tag and assets
  remain unchanged for provenance; see the [published correction](https://github.com/loofiboss-bit/LoofiFaceID/releases/tag/v5.0.0).

## Limited runtime report

On 2026-10-05, a user reported that face authentication worked for both SDDM
login and Plasma lock-screen unlock on their everyday computer; no separate
qualification machine is available. The tested build, attempt counts, negative
cases, and password-fallback behavior were not recorded. This is a smoke report
only; experimental PAM remains unsupported and the full qualification remains
open. See the [release qualification](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/RELEASE-QUALIFICATION-V5.2.md).

## Documentation

- [Project README](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/README.md)
- [English user guide](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/USER-GUIDE.md)
- [Svensk användarguide](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/ANVANDARGUIDE-SV.md)
- [Release qualification and current gate status](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/RELEASE-QUALIFICATION-V5.2.md)
- [Hardware and accessibility qualification](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/HARDWARE-QUALIFICATION.md)
- [Release checklist](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/RELEASE-CHECKLIST.md)
- [Threat boundary](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/docs/THREAT-BOUNDARY.md)
- [Changelog](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/CHANGELOG.md)

## Fedora package channel

[loofitheboss/loofifaceid COPR](https://copr.fedorainfracloud.org/coprs/loofitheboss/loofifaceid/)
provides the standard package. The opt-in authentication subpackage is not
part of COPR. Follow the [Fedora packaging guide](https://github.com/loofiboss-bit/LoofiFaceID/blob/main/packaging/fedora/README.md)
for package contents and developer builds.
