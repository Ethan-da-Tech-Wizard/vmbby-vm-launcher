# Security Policy

## Supported Versions

Security fixes are applied to the latest release on the `main` branch.

| Version | Supported |
| ------- | --------- |
| `0.1.x` (`main`) | Yes |

## Trust Model

`vmbby` is a local, single-user Linux CLI and GTK4 launcher for QEMU/KVM virtual machines.

- **Local execution boundary:** `vmbby` runs with the invoking user's privileges, exposes no network servers, and requires no root daemon.
- **Trusted inputs:** The local user's configuration file (`$XDG_CONFIG_HOME/vmbby/config`), disk images (`$XDG_DATA_HOME/vmbby`), ISO paths passed on the CLI, and host binaries (`qemu-system-x86_64`, `qemu-img`, `python3`) are treated as trusted local inputs.
- **Process invocation:** Subprocesses are spawned directly via argument vectors rather than through a shell, and `$PATH` executable checks are performed in pure Rust without shelling out.
- **QMP socket isolation:** The QEMU Machine Protocol (QMP) Unix domain socket and PID file are placed under `$XDG_RUNTIME_DIR/vmbby` (user-private tmpfs on standard systemd/Linux desktops). If `XDG_RUNTIME_DIR` is unset, `vmbby` falls back to `/tmp/vmbby`; users on multi-user hosts should ensure `XDG_RUNTIME_DIR` is set.
- **Minimal supply chain:** The Rust binary uses only the Rust standard library (`[dependencies]` is empty).

## Reporting a Vulnerability

If you discover a security vulnerability in `vmbby`, please report it privately using GitHub Private Vulnerability Reporting:

- **Report privately:** https://github.com/Ethan-da-Tech-Wizard/vmbby-vm-launcher/security/advisories/new

Please include:
1. A clear description of the issue and potential impact.
2. Steps to reproduce or a minimal proof of concept.
3. Any relevant environment details (Linux distribution, QEMU version, Rust toolchain version).

Please do not open public GitHub issues for undisclosed security vulnerabilities.
