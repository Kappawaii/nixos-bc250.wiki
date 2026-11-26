This page covers two things the [README](https://github.com/Kappawaii/nixos-bc250) doesn't: **building the installer with Docker** (no Nix needed), and **connecting `/etc/nixos` on the board to git** so you can pull updates or keep your own changes in a fork.

---

## 1. Building the installer with Docker

Use this if the machine you build on has Docker but not Nix. Everything runs in the official `nixos/nix` container; the build cache is kept in a Docker volume (`nix-store`), so later builds are much faster.

**Requirements:** an x86_64 Linux machine (or a Mac/Windows machine with Docker Desktop; on Apple Silicon x86_64 is emulated and slow), about 20 GB of free disk space, and **up to 10 GB of RAM** if something has to be compiled. Most of the build is downloaded from the binary caches, but if a package isn't cached (for example after a `nix flake update`), compiling llama.cpp alone can use several GB.

### Get the config and fill in `private.nix`

```bash
git clone https://github.com/Kappawaii/nixos-bc250.git nixos-bc250 && cd nixos-bc250
cp private.example.nix private.nix && nano private.nix   # your user, SSH key, model...
```

See the README for what each field in `private.nix` does.

### Build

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

### If the build stops with "Killed signal terminated program cc1plus"

The compiler ran out of memory. Lower `cores` (try `--option cores 2`) and run the same command again: everything that already finished is kept in the `nix-store` volume, so it continues where it stopped.

### Free the space afterwards

```bash
docker volume rm nix-store
```

Only do this if you won't build again soon; the next build would then start from zero.

---

## 2. Connecting `/etc/nixos` to git

The installer copies the config files to `/etc/nixos` on the board, but not as a git repository. Connect it to git if you want to:

- **pull updates** from this repo, or
- **keep your own changes** in your own fork.

Your `private.nix` is never touched by these steps (git ignores it).

### Connect

Replace the URL with this repo's, or your fork's:

```bash
sudo chown -R $USER:users /etc/nixos
cd /etc/nixos
git init -b main
git remote add origin https://github.com/Kappawaii/nixos-bc250.git 2>/dev/null || git remote set-url origin https://github.com/Kappawaii/nixos-bc250.git
git fetch origin
git reset --hard origin/main
```

`git reset --hard` replaces the copied files with the exact versions from git. It doesn't touch `private.nix` or anything else git ignores. Use `origin/dev` instead of `origin/main` to follow the development branch.

If you'll make commits on the board, set your name and email once (they're stored in your home folder, not in the repo):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Getting updates

```bash
cd /etc/nixos
git pull
rebuild
```

Then check with `nixstatus`. If an update breaks something, `rollback` goes back to the previous build, and older builds are also selectable from the boot menu.

Read the release notes before updating: kernel updates in particular are treated as hardware events on the BC-250 (see **Current issues** in the README).

### Keeping your own changes

Fork the repo on GitHub, use your fork's URL in the **Connect** step, then commit and push as usual:

```bash
cd /etc/nixos
git add -A && git status    # private.nix must NOT be listed
git commit -m "My change"
git push
```

To bring in updates from this repo into your fork, add it as a second remote:

```bash
git remote add upstream https://github.com/Kappawaii/nixos-bc250.git
git pull upstream main
```
