# code-server for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[code-server](https://github.com/coder/code-server) — VS Code
running in the browser, with an integrated terminal and
extensions from Open VSX — for TerraMaster NAS devices
running TOS 7.0+.

Single container, no external database. Packaged from the
official code-server container image,
`codercom/code-server:4.149.0`. The TOS data folder is the
home directory and workspace.

## License

code-server is licensed under the **MIT** license; see
`upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

Password login is on by default: on first start a random
password is generated and written to
`.config/code-server/config.yaml` in the TOS data folder;
read it there to sign in. Anyone who can sign in gets full
access to the workspace files and a terminal, and the
interface is plain HTTP, so use it only on a trusted LAN
and do not expose it beyond the LAN. Back the data folder
up with the rest of the NAS data and keep it private, as it
contains the login password and your files.

Only the web interface port is published (18140 → 8080).

## Package contents

The submitted package (`code-server-fe2131art.tar.gz`,
attached to this repository's Releases) follows the TOS 7
Application Development Guide: `config.ini`,
`code-server-fe2131art.lang`, `code-server-fe2131art.svg`
and `docker-compose.yml` at the archive root. Rebuild it
deterministically with:

```bash
python3 build_packages.py
```

## Support

- code-server project:
  https://github.com/coder/code-server
