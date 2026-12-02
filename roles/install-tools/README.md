This role will be used to install and config tooling that doesn't come default within Kali Linux.

## Task files
| File | Purpose |
|---|---|
| `install-apt.yml` | apt update/upgrade, remove unofficial docker, install apt packages |
| `github-repos.yml` | Clone repos into `/opt` (SharpCollection, CredSpray, wesng) |
| `github-releases.yml` | Install pwndbg and rustscan `.deb` releases, download `auto_ghidra.py` to `/opt/auto_ghidra` |
| `pipx-tools.yml` | Install impacket, NetExec, Certipy, bloodhound-ce (as `target_user`) |
| `aliases.yml` | Add `ghidra_auto` / `lsa` aliases to `~/.zshrc` and `~/.bash_aliases` |
| `bloodhound.yml` | Deploy BloodHound CE via docker compose in `/opt/bloodhound` |

Release versions are pinned in `defaults/main.yml`. `target_user` / `target_home` are set in the play (`main.yml`).
