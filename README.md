<p align="center">
  <a href="https://cobaltstage.com"><img src="https://cobaltstage.com/icon-512.png" width="96" height="96" alt="Cobalt Stage"></a>
</p>

<h1 align="center">Cobalt Stage</h1>

<p align="center">Your school’s own live classroom.</p>

<p align="center">
  <a href="https://cobaltstage.com">Website</a> &nbsp;&nbsp;
  <a href="https://docs.cobaltstage.com">Documentation</a> &nbsp;&nbsp;
  <a href="https://docs.cobaltstage.com/install/">Install guide</a>
</p>

Teach with slides, a shared board, exercises and group work. Students open a link and join, with nothing to install. It works with Moodle, without an extra plugin.

<p align="center">
  <a href="https://cobaltstage.com"><img src="https://cobaltstage.com/preview.png" width="720" alt="A lesson about the water cycle in Cobalt Stage"></a>
</p>

## Install

You need a server with Ubuntu or Debian, 2 GB of memory and 8 GB of free disk, and a name that points to it. Then run one command:

```sh
curl -fsSL https://cobaltstage.com/install.sh | sh
```

It asks a few questions, then takes care of Docker, the secure address and nightly backups. If the server already has another classroom, keep both or replace it.

## What you find here

This repository holds the releases of Cobalt Stage. Its source code is private.

| File | For |
| - | - |
| `cobaltstage-linux-amd64` | Servers with an Intel or AMD processor |
| `cobaltstage-linux-arm64` | Servers with an ARM processor |
| `SHA256SUMS` | Checking that a download arrived whole |
| `THIRD-PARTY-LICENSES` | The licenses of the parts from others |

The setup fetches the images `ghcr.io/cobaltstage/server` and `ghcr.io/cobaltstage/media` by itself.

## License

Free for everyone on their own server, at any size. The [license](LICENSE.md) has the terms.

## Report a problem

Open an [issue](https://github.com/CobaltStage/cobaltstage/issues) and write what you did and what you saw. Leave out names, links to classes and passwords. For a security problem, use [a private report](https://github.com/CobaltStage/cobaltstage/security/advisories/new).
