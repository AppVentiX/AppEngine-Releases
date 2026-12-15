# AppEngine releases

AppventiX AppEngine turns an installer (MSI or EXE) into a tested package: a signed MSIX package, an MSIX App Attach image, or an AppventiX AppGo package. It runs each conversion in an isolated Hyper-V worker machine on Windows.

This repository holds the releases and the public issue tracker. It holds no source code.

## Download

The newest release is always at this address:

https://github.com/AppVentiX/AppEngine-Releases/releases/latest/download/AppventiX-AppEngine.zip

For another version:

1. Open [Releases](../../releases).
2. Download `AppventiX-AppEngine.zip` from the release that you want.
3. Extract the zip. It holds the installer `AppventiX-AppEngine-<version>.msi` and `AppventiX-AppEngine-<version>.msi.sha256`, the SHA-256 hash of the MSI.
4. Check the MSI before you install it (see below).

The release notes of each release also give the SHA-256 hash of the MSI.

## Check the download

Check the hash in PowerShell. The result must equal the hash in the `.sha256` file and in the release notes. Case is not a difference.

```powershell
Get-FileHash .\AppventiX-AppEngine-<version>.msi -Algorithm SHA256
```

Check the signature. The status must be `Valid`, and the signer must be `CN=AppVentiX B.V., O=AppVentiX B.V., L=Heiloo, S=Noord-Holland, C=NL`.

```powershell
Get-AuthenticodeSignature .\AppventiX-AppEngine-<version>.msi | Format-List Status, SignerCertificate
```

Do not install a file that fails one of these checks.

## Pre-releases

A pre-release is a version that AppventiX publishes before its release, so that you can test it. GitHub marks it as a pre-release.

The product shows a pre-release only when you tick **Also show pre-releases** in **Settings > Product updates**. The option is off by default.

## Documentation

- [AppEngine documentation](https://docs.appventix.com/AppEngine/)
- [Troubleshooting](https://docs.appventix.com/AppEngine/troubleshooting/)
- [Error codes](https://docs.appventix.com/AppEngine/error-codes/)

## Report a problem

Before you open an issue:

1. Read [Troubleshooting](https://docs.appventix.com/AppEngine/troubleshooting/), and look up the `AP-` code in [Error codes](https://docs.appventix.com/AppEngine/error-codes/).
2. Ask an AI assistant that is connected to AppEngine why the job failed. See [Why did a job fail?](https://docs.appventix.com/AppEngine/mcp-prompts/#why-did-a-job-fail) and [AI agents (MCP)](https://docs.appventix.com/AppEngine/mcp/).
3. Still a problem? Select the failed job on the **Jobs** screen and click **Report a problem**. AppEngine drafts the issue for you. See [Report a problem](https://docs.appventix.com/AppEngine/troubleshooting/#report-a-problem).

- **An application does not package or start:** open an [issue](../../issues/new/choose) with the application form. Give the application, its source, the `AP-` error code and the job ID.
- **Other bug:** open an issue with the bug form. Give the version, the `AP-` error code and the job ID.
- **Documentation problem:** open an issue with the documentation form.
- **Feature request:** open an issue with the feature form.
- **Question, licence or activation:** e-mail support@appventix.com. Do not open a public issue for a licence.
- **Anything private:** do not put it in a public issue. This covers support bundles, licence files, installers, certificates and logs with names of your systems. Use the private route below.
- **Security problem:** read [SECURITY.md](SECURITY.md).

A support bundle is redacted, but it stays private. Send it only through the private route:

- **Small files** (up to 20 MB): e-mail them to support@appventix.com. Put the issue number in the subject.
- **Large files**, such as installers: e-mail support@appventix.com with the issue number. We send you a private upload link.
