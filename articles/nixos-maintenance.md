# NixOS Maintenance Quick Reference

As a long-time Linux user who recently adopted NixOS, I wanted a concise reference for everyday system maintenance — something practical, minimal, and easy to consult.

This quick reference covers the essential commands for maintaining a channel-based NixOS system.

## System updates

**`nixos-version`** — Show the current NixOS version.

**`sudo nix-channel --list`** — List configured system channels.

**`sudo nix-channel --update`** — Update system channels.

**`sudo nixos-rebuild dry-build`** — Preview required builds and downloads.

**`sudo nixos-rebuild switch`** — Build and activate the updated system.

**`sudo nixos-rebuild switch --upgrade`** — Update and rebuild in one step.

## Configuration management

**`sudo vim /etc/nixos/configuration.nix`** — Edit the system configuration.

**`sudo nixfmt /etc/nixos/configuration.nix`** — Format the configuration (requires nixfmt).

**`nix-instantiate --parse /etc/nixos/configuration.nix >/dev/null`** — Validate configuration syntax.

**`sudo nix-instantiate '<nixpkgs/nixos>' -A system`** — Evaluate the system configuration.

**`sudo nixos-rebuild build`** — Build without activating.

**`sudo nixos-rebuild switch`** — Build and activate the configuration.

## System generations

**`sudo nixos-rebuild list-generations`** — List system generations.

**`sudo nixos-rebuild switch --rollback`** — Roll back to the previous generation.

**`sudo nix-env --profile /nix/var/nix/profiles/system --delete-generations 42 43 44`** — Delete specific generations (verify generation numbers first).

**`sudo /nix/var/nix/profiles/system/bin/switch-to-configuration boot`** — Refresh boot entries without rebuilding.

## Garbage collection and storage optimization

**`sudo nix-collect-garbage`** — Collect unreachable store paths while preserving generations.

**`sudo nix-collect-garbage -d`** — Delete old profile generations and collect garbage.

**`sudo nix-collect-garbage --delete-older-than 7d`** — Delete generations older than seven days and collect garbage.

**`sudo nix-store --optimise`** — Deduplicate identical store files using hard links.

**`sudo du -sh /nix/store`** — Check Nix store disk usage.

Warning: Deleted generations are no longer available for rollback. Refresh boot entries after deleting system generations. Automatic age-based garbage collection may also remove older generations you intended to keep.

## References

I also contributed this quick reference to the official NixOS Wiki:

<https://wiki.nixos.org/wiki/NixOS_Maintenance_Quick_Reference>

Useful resources:

- NixOS Packages: <https://search.nixos.org/packages>

- NixOS Options: <https://search.nixos.org/options>

- NixOS Manual: <https://nixos.org/manual/nixos/stable/>

Keep it simple.
