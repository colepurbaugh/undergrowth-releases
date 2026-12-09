# Undergrowth releases

Signed releases of Undergrowth, which runs farms, greenhouses and boats from
computers that share with each other with no internet needed. This repository
holds the releases and the scripts that install them; there is no source code
of Undergrowth here. How to install is in the guide,
[undergrowth-docs](https://github.com/colepurbaugh/undergrowth-docs).

## The install scripts

Each is run by one line pasted from the guide, and downloads the newest release.

| Script | Pasted into | Does |
|---|---|---|
| `get-undergrowth.ps1` | PowerShell on a Windows PC | Installs Undergrowth for this user |
| `get-undergrowth.sh` | A terminal on a Linux computer | Installs Undergrowth as a service |
| `get-pi-card.ps1` | PowerShell on a Windows PC | Puts Undergrowth on a Raspberry Pi OS card |

## The releases

Each release has one bundle for each kind of computer:

| File | For |
|---|---|
| `undergrowth-<version>-win-x64.tar.gz` | Windows PCs |
| `undergrowth-<version>-linux-x64.tar.gz` | Linux computers |
| `undergrowth-<version>-pi-arm64.tar.gz` | Raspberry Pis (goes on the card) |
| `undergrowth-<version>.apk` | Android phones and tablets |
| `prepare-card.ps1`, `firstboot.sh`, `undergrowth.txt` | Making a Pi's card (with a Pi bundle) |
| `latest.json` | The list Undergrowth reads to find new versions |

## How Undergrowth uses them

An Undergrowth computer on the internet looks here once a day, unless that is
switched off on its Data page. It fetches the bundles the computers in its
clusters can use and hands them on to those that are offline. Nothing is
installed until someone presses **Update**.

## Why they can be trusted

Every bundle is signed with Undergrowth's release key, inside the file's own
gzip header, so each one is still an ordinary `.tar.gz`. Undergrowth refuses any
bundle whose signature doesn't check out against the public key it carries, or
whose contents differ in any byte from what was signed. It doesn't matter where a
bundle came from: here, another computer or a USB stick.

The release key's public half (Ed25519, base64url):

    3GiJpy8opFDypBUADkHWWiPnRe79FuRqUqsEVRKVStI
