# Using this project

How to work on the Pocket DS LineageOS port on a machine, move it to another one (a VM, for
example), and publish a build. Everything starts from the project folder (the one that holds
`build.sh`, `Customization/`, `src/`, `OTA/`, `Backup/`).

## 1. What is where

| Folder | In git? | Can be rebuilt? |
|---|---|---|
| `Customization/` (device tree, patches, apps, scripts, docs) | yes | it is the source |
| `src/` (LineageOS, ~276 GB with a build) | no | yes: `./build.sh --sync`, then `--copy` re-applies every patch |
| `OTA/Full`, `OTA/Incremental` | no | yes, and each release is on GitHub (`Ayaneo-PocketDS-Lineage-Releases`) |
| `OTA/Work` (`Current`, `Compare`, `History`, `Restore`) | no | partly: `History/<version>` (target files of the published releases) is what makes the small `-from-<version>` packages; lost = those versions download the full package |
| `Backup/` (raw dumps of the original console) | no | **never**: the only copy of the original firmware, keep it somewhere else too |
| `Account/` (SSH key, GitHub token, identity) | no (ignored) | no: keep a copy in a password manager |
| `logs/`, `swapfile`, `.claude/` | no | yes / machine specific |

## 2. Set up a new machine (VM)

1. Copy the whole project folder **with its permissions and `.git`**:

   ```bash
   rsync -a --exclude swapfile /old/Ayaneo-Pocket-DS/  newvm:/path/Ayaneo-Pocket-DS/
   ```

   Anything can be left out and fetched again (`src/`, `OTA/Work`), but not `Backup/` or `Account/`.
   Only the code is needed to start: `git clone` works too, then copy `Account/` and `Backup/`
   by hand (they are not in git).

2. Tools: `Customization/scripts/check-prereqs.sh` lists what is missing and how to install it
   (`repo`, `git`, `git-lfs`, `rsync`, `python3`, `curl`, `gh`, `adb`/`fastboot`...).

3. Credentials, once per copy:

   ```bash
   bash Account/setup.sh
   ```

   It points this repository at `Account/id_ed25519_nolar` (local `core.sshCommand`, the path is
   worked out when git runs: the folder can be anywhere), sets the commit name and e-mail,
   `origin = git@github.com:Nolar-Hack/Ayaneo-PocketDS-Lineage.git`, logs `gh` in with
   `Account/gh_token`, and tests the connection. It writes nothing in `~/.ssh` or in the global
   git configuration.

4. Memory: the Soong analysis needs ~47 GB (RAM + swap). Create a swapfile on the new machine
   (see `Customization/README.md`), do not copy the old one.

5. USB (only to flash or use EDL): pass the console's USB port through to the VM (Proxmox:
   *Hardware → Add → USB Device*). Check with `lsusb`: `05c6:9008` is EDL, the others are
   adb/fastboot.

### If the key or the token stops working

* SSH: `ssh -i Account/id_ed25519_nolar -o IdentitiesOnly=yes git@github.com` must answer
  "Hi Nolar-Hack". If not, the public key `Account/id_ed25519_nolar.pub` is no longer in
  GitHub → Settings → SSH keys.
* `gh`: `gh api user --jq .login` must print `Nolar-Hack`. Otherwise `gh auth login`, then
  `gh auth token --user Nolar-Hack > Account/gh_token` and `chmod 600 Account/gh_token`.
* Both are secrets: never commit `Account/` (it is in `.gitignore`), revoke the key or token on
  GitHub if the folder leaks.

## 3. Build

```bash
./build.sh --help                  # everything starts here
./build.sh --all                   # sync + copy + extract + build, raises the version by one
./build.sh --copy --build          # after a change in Customization/ (patches are re-applied)
./build.sh --analyze               # fast configuration check, no compilation
```

* Settings of a machine: `Customization/pocketds.local.conf` (ignored by git), over
  `Customization/pocketds.conf`: `JOBS`, `SYNC_JOBS`, `MEM_HIGH`, `MEM_MAX`, `OTA_KEEP_RELEASES`...
* Patches: one patch per feature in `Customization/patches/<project>/NNNN-name.patch`, edited in
  place; `Customization/scripts/patches.sh status|check` shows what is applied. Never edit
  `src/` by hand: a change that is not a patch is lost on the next clean re-apply.
* A release build is made **without** `--bringup` (the publish script refuses it).
* `check-updates.sh` tells if KernelSU Next, Obtainium, TurnipZ or the Emulation Pack have a
  newer release.

## 4. Packages and release

The end of a build makes `OTA/Full/<name>-full.zip` and `OTA/Incremental/…-incremental.zip`
(plus the `-from-<version>` ones, for the `OTA_KEEP_RELEASES` last published releases) and
`OTA/update.json`.

```bash
Customization/scripts/publish-release.sh            # asks before publishing; --yes to skip
```

It creates the tag `v<version>` in `Ayaneo-PocketDS-Lineage-Releases` and marks
`OTA/Work/History/<version>` as published. Then commit and push the code:

```bash
git add -A && git commit -m "Version X.Y.Z: …" && git push origin main
```

## 5. Flash and recover

* `Customization/scripts/flash.sh` (fastbootd; `--slot a|b|current`, default the active slot;
  `--update` flashes only the images that changed, data kept). Do not run `set_active` by hand
  in fastbootd: it once applied despite an error and left the console on an unbootable slot.
* `edl-backup.sh` before any write: it dumps the boot chain of the console in EDL.
  `edl-restore.sh` and `restore-stock.sh` put the original back from `Backup/`.
* More about the device: [device-facts.md](device-facts.md).
