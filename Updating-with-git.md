How to **connect `/etc/nixos` on the board to git**, to pull updates from this repo or keep your own changes in a fork.

## Why

The installer copies the config files to `/etc/nixos` on the board, but not as a git repository. Connect it to git if you want to:

- **pull updates** from this repo, or
- **keep your own changes** in your own fork.

Your `private.nix` is never touched by these steps (git ignores it).

## Connect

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

## Getting updates

```bash
cd /etc/nixos
git pull
rebuild
```

Then check with `nixstatus`. If an update breaks something, `rollback` goes back to the previous build, and older builds are also selectable from the boot menu.

Read the release notes before updating: kernel updates in particular are treated as hardware events on the BC-250 (see **Current issues** in the README).

## Keeping your own changes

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
