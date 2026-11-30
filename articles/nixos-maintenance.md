# NixOS Maintenance Quick Reference

As a long-time Linux user who recently adopted NixOS, I wanted a concise reference for everyday system maintenance — something practical, minimal, and easy to consult.

This quick reference covers the essential commands for maintaining a channel-based NixOS system.

## System Updates

Show the current NixOS version.

```sh
nixos-version
```

List configured system channels.

```sh
sudo nix-channel --list
```

Update system channels.

```sh
sudo nix-channel --update
```

Preview required builds and downloads.

```sh
sudo nixos-rebuild dry-build
```

Build and activate the updated system.

```sh
sudo nixos-rebuild switch
```

Update and rebuild in one step.

```sh
sudo nixos-rebuild switch --upgrade
```

## Configuration Management

Edit the system configuration.

```sh
sudo vim /etc/nixos/configuration.nix
```

Format the configuration (requires `nixfmt`).

```sh
sudo nixfmt /etc/nixos/configuration.nix
```

Validate configuration syntax.

```sh
nix-instantiate --parse /etc/nixos/configuration.nix >/dev/null
```

Evaluate the system configuration.

```sh
sudo nix-instantiate '<nixpkgs/nixos>' -A system
```

Build without activating.

```sh
sudo nixos-rebuild build
```

Build and activate the configuration.

```sh
sudo nixos-rebuild switch
```

## System Generations

List system generations.

```sh
sudo nixos-rebuild list-generations
```

Roll back to the previous generation.

```sh
sudo nixos-rebuild switch --rollback
```

Delete specific generations (verify generation numbers first).

```sh
sudo nix-env --profile /nix/var/nix/profiles/system --delete-generations 42 43 44
```

Refresh boot entries without rebuilding.

```sh
sudo /nix/var/nix/profiles/system/bin/switch-to-configuration boot
```

## Garbage Collection and Storage Optimization

Collect unreachable store paths while preserving generations.

```sh
sudo nix-collect-garbage
```

Delete old profile generations and collect garbage.

```sh
sudo nix-collect-garbage -d
```

Delete generations older than seven days and collect garbage.

```sh
sudo nix-collect-garbage --delete-older-than 7d
```

Deduplicate identical store files using hard links.

```sh
sudo nix-store --optimise
```

Check Nix store disk usage.

```sh
sudo du -sh /nix/store
```

Warning: Deleted generations are no longer available for rollback. Refresh boot entries after deleting system generations. Automatic age-based garbage collection may also remove older generations you intended to keep.

## References

I also contributed this quick reference to the official NixOS Wiki:

<https://wiki.nixos.org/wiki/NixOS_Maintenance_Quick_Reference>

Useful resources:

- NixOS Packages: <https://search.nixos.org/packages>
- NixOS Options: <https://search.nixos.org/options>
- NixOS Manual: <https://nixos.org/manual/nixos/stable/>

Keep it simple.
