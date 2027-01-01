# xun 8 GiB build experiment

This repository contains source changes and host tests for [UniXNU-xun](https://github.com/LeSteakDePoulet/UniXNU-xun/tree/a42984a436c5483a2ccf80cf98e6a4e599fceaec) targeting iPadOS 17.7.11 (21H461). The device checkout is pinned to that commit. The changes cover the 56 MiB initrd allocation, memory map checks, Novatek contact decoding and verification of both system images. Apply xun.patch from the root of that revision with git apply.

The workflow is adapted from the upstream build. It uses standard Ubuntu and macOS runners on manual dispatch only. It takes a base64-encoded public PEM certificate for OpenSSL CMS. Never submit a private key. A fresh random test seed is generated on the runner. The two build outputs are encrypted before upload and expire after one day. No firmware or device data is included in this repository.

The tests exercise host code. Hardware boot, graphics, touch and storage are unverified. The outputs alone cannot install a system. Writing a userdata image destroys existing Android data.

See LICENSE for the upstream BSD-2-Clause-Patent terms.
