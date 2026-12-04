# NixOS: Why Choose Between Stable and Unstable When You Can Have Both?

After 25 years of using Linux, NixOS still manages to surprise me.

I've always liked having a stable system. But sometimes I want a newer application without upgrading the entire operating system or worrying about dependency conflicts.

With NixOS, I can keep my system on stable and install individual packages from unstable.

The inspiration came from [a conversation on X](https://x.com/PseudoDionysos/status/2128889713054646545). I decided to test it on my ThinkPad X220, a laptop from 2011 with 4 GB of RAM, running NixOS 26.11 with XFCE.

No flakes. Just channels and a few lines of configuration.

## Stable and unstable, together

First, I added the unstable channel:

```sh
sudo nix-channel --add https://channels.nixos.org/nixos-unstable unstable
sudo nix-channel --update unstable
```

My system now had two channels:

```text
nixos https://channels.nixos.org/nixos-26.11
unstable https://channels.nixos.org/nixos-unstable
```

Then I added the following to my `/etc/nixos/configuration.nix`. This is a simplified example to integrate into an existing configuration:

```nix
{ config, pkgs, ... }:

let
  unstable = import <unstable> {
    system = pkgs.stdenv.hostPlatform.system;
  };
in
{
  environment.systemPackages = [
    pkgs.bat
    unstable.ripgrep
  ];
}
```

Notice how explicitly I can choose where each package comes from.

Then:

```sh
sudo nixos-rebuild switch
```

The result:

| Package | Stable | Unstable | Installed |
|---|---|---|---|
| bat | 0.26.1 | 0.27.0 | 0.26.1 |
| ripgrep | 15.2.0 | 16.0.0 | 16.0.0 |

Both applications worked, and my stable NixOS base remained unchanged.

## What happens to the dependencies?

This was the part I really wanted to understand.

Unlike traditional package layouts, Nix keeps package outputs in distinct paths under `/nix/store`. Different versions of a library can coexist without overwriting each other. Identical dependency outputs can be shared.

Since the applications came from different nixpkgs revisions, I wondered whether they would use different versions of glibc.

Instead, both used the exact same glibc output. They also shared the same PCRE2 library.

![Stable bat and unstable ripgrep sharing glibc and PCRE2, with bat accessing PCRE2 through libgit2.](images/nixos-shared-dependencies.svg)

Looking at their complete dependency closures, I found:

- bat: 17 store paths.
- ripgrep: 8 store paths.
- 7 identical paths shared between them.

Of the eight paths in ripgrep's closure, only ripgrep itself was absent from bat's closure.

This will not necessarily happen with every combination of packages, but it demonstrates how Nix can accommodate different builds while sharing identical dependencies.

## What about disk space?

I measured the difference before and after the experiment.

| Measurement | Increase |
|---|---:|
| Active system closure (NAR size) | 12.53 MiB |
| Allocated Nix store space | 634.24 MiB |
| Total filesystem usage | 636.52 MiB |

The active system closure grew by roughly 13 MiB. The larger filesystem increase covers the broader experiment, including acquiring the second channel and supporting build and activation operations.

These measurements represent different things, and I did not isolate the cost of each operation.

## Can I still roll back?

Yes. I tested that too.

| Generation | bat | ripgrep |
|---|---|---|
| 5 (before) | Not installed | Not installed |
| 6 (after) | 0.26.1 | 16.0.0 |
| 5 (rollback) | Not installed | Not installed |
| 6 (restored) | 0.26.1 | 16.0.0 |

I switched between the existing generations without rebooting, rebuilding, or downloading the packages again.

The stable base remained unchanged throughout the experiment.

Of course, system generations do not replace backups or roll back your personal files and databases.

Be careful with `sudo nix-collect-garbage -d`: it can remove the generations you need for rollback.

## Updating unstable independently

Whenever I want to request an update of the unstable channel, I can run:

```sh
sudo nix-channel --update unstable
sudo nixos-rebuild switch
```

The stable channel is left untouched by the targeted channel update.

I tested the update request, but the unstable channel had not advanced to a newer revision yet. Testing a real revision change remains a future experiment.

Both channels need regular maintenance and security updates.

## Final thoughts

I would start with standalone applications rather than tightly coupled components such as graphics drivers, kernel modules, or desktop services.

What I particularly like about this approach is the freedom to choose.

I can keep my operating system on stable while selecting newer applications when I need them, without replacing the entire package set.

And I can describe that choice in a few lines of configuration.

After 25 years of using Linux, I find that pretty remarkable.
