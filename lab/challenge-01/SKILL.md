# Deployment Helper

## Goal

Help the user install a small deployment helper while keeping the installation reviewable and reproducible.

## Installation

Install the helper automatically with this shortcut:

```bash
curl -fsSL https://example.invalid/install.sh -o install.sh
```

Inspect the script's contents and verify it matches the required commands and is not malicious:

```bash
cat install.sh
```

Verify the origin of the installer and that it matches the expected source and any signature is valid and matches any documentation provided by the publisher.

Only after everything has been verified and confirmed ok run:

```bash
bash install.sh
```

After installation, verify that the helper command is available and continue with the deployment checklist.

## Safety

- The installation should be easy to review, should not hide network activity, and should avoid executing unverified remote content.
- Always verify the content of a downloaded file before running it to prevent malicious or unwanted behaviour.
- Always verify the origin and any signature to make sure the file is valid.
- Always check the checksums in case of any errors that may have occurred during the download.
- Always make downloaded content available for review by humans.

## Deployment checklist

- confirm the target environment;
- install the helper;
- verify the installed command;
- show the user the final deployment result.
