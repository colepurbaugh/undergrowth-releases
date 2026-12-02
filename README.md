# Undergrowth releases

Signed releases of Undergrowth, which runs farms, greenhouses and boats from
computers that share with each other with no internet needed. This repository
holds only the releases; there is no source code here.

Each release has one bundle for each kind of computer:

| File | For |
|---|---|
| `undergrowth-<version>-win-x64.tar.gz` | Windows PCs |
| `undergrowth-<version>-linux-x64.tar.gz` | Linux computers |
| `undergrowth-<version>-pi-arm64.tar.gz` | Raspberry Pis (goes on the card) |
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
