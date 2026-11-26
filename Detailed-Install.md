How to **build the installer ISO with Docker**, on a machine that doesn't have Nix. For everything else (what to put in `private.nix`, installing, first boot), see the [README](https://github.com/Kappawaii/nixos-bc250).

To pull updates on the board after installing, see [Updating with git](Updating-with-git).

Everything runs in the official `nixos/nix` container; the build cache is kept in a Docker volume (`nix-store`), so later builds are much faster.

**Requirements:** an x86_64 Linux machine (or a Mac/Windows machine with Docker Desktop; on Apple Silicon x86_64 is emulated and slow), about 20 GB of free disk space, and **up to 10 GB of RAM** if something has to be compiled. Most of the build is downloaded from the binary caches, but if a package isn't cached (for example after a `nix flake update`), compiling llama.cpp alone can use several GB.

## Get the config and fill in `private.nix`

```bash
git clone https://github.com/Kappawaii/nixos-bc250.git nixos-bc250 && cd nixos-bc250
cp private.example.nix private.nix && nano private.nix   # your user, SSH key, model...
```

See the README for what each field in `private.nix` does.

## Build

```bash
docker run --rm --privileged --memory 10g \
  -v "$PWD":/config -v nix-store:/nix nixos/nix sh -c '
  nix --extra-experimental-features "nix-command flakes" build path:/config#autoinstallIso \
    --print-build-logs --out-link /tmp/result \
    --option sandbox true --option max-jobs 1 --option cores 4 \
    --option extra-substituters "https://neoney.cachix.org https://kappawaii.cachix.org" \
    --option extra-trusted-public-keys "neoney.cachix.org-1:bsFaTdG04tfzci0osGfosbRX8KX94Ih/2hU0HpJ+qRM= kappawaii.cachix.org-1:4OjsK6+MXtp3oQIB3zLT18bmvCE8Yc7KBnAlK5IQijk=" &&
  cp -rL /tmp/result/iso /config/iso-out'
```

The ISO ends up in `iso-out/` next to the config (about 2 GB). Then continue with the README's **Install** step (write it to a USB stick in DD mode).

What the options do:

| Option | Why |
|---|---|
| `--privileged` | Nix builds each package in an isolated sandbox, which needs extra permissions inside Docker |
| `--memory 10g` | Caps the container's RAM. If a compile needs more, only the build fails, instead of the whole host freezing |
| `max-jobs 1`, `cores 4` | One package at a time, 4 compile threads. Raise `cores` if you have plenty of RAM; lower it if the build gets killed |
| `path:/config` | Makes Nix see `private.nix`, which git ignores |
| the two caches | Pre-built kernel, llama.cpp and other heavy parts, so you download instead of compiling for hours |

## If the build stops with "Killed signal terminated program cc1plus"

The compiler ran out of memory. Lower `cores` (try `--option cores 2`) and run the same command again: everything that already finished is kept in the `nix-store` volume, so it continues where it stopped.

## Free the space afterwards

```bash
docker volume rm nix-store
```

Only do this if you won't build again soon; the next build would then start from zero.
