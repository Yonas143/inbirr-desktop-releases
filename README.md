# Inbirr Harness desktop downloads

Official Inbirr desktop test packages. [Choose your download](https://inbirr.tech/#downloads) or browse [release notes and SHA-256 checksums](https://github.com/Yonas143/inbirr-desktop-releases/releases).

| Platform | Version | Package | Validation status |
| --- | --- | --- | --- |
| Windows x64 | 0.1.4 | Portable ZIP | Architecture and archive checked; target-device execution pending; unsigned |
| Mac Apple Silicon | 0.1.4 | ZIP containing the app | Architecture, archive and ad-hoc signature checked; target-device execution pending; not notarized |
| Mac Intel | 0.1.4 | ZIP containing the app | Fresh native GUI greeting, model catalog and billing checked on the build Mac; ad-hoc signed and not notarized |

Version 0.1.4 displays backend model names and input/output prices. Use Account & settings → Reload available models to refresh the model menu after confirming a workspace-engine restart. Amazon Nova Lite remains the default. Existing accounts, credits and local history are retained; normal model usage is billed.

Extract the whole Windows ZIP to a short local folder and open Inbirr Harness.exe. On Mac, extract the ZIP and move Inbirr Harness.app to Applications. OS security warnings may appear. These packages have no signed automatic updater.

Create an account at https://inbirr.tech/harness/console, then sign in from the app through the browser. The app includes Node and connects to the existing Inbirr backend. No separate AWS account or model API key is needed. Model requests require internet and sufficient Inbirr credit; new accounts start at zero.

Windows and Apple Silicon sign-in, encrypted storage, local tools and chat still need execution on target devices. Cross-packaging does not establish these flows work on those devices.

The app uses DeepSeek Harness with Inbirr sign-in and backend integration. Dependency license notices are retained. This repository distributes packages and notes, without customer data or credentials.
