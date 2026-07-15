# WCSD FOG / FOS fork guide

This document is for people in the department who fork or maintain these trees. Upstream FOG Project docs still apply for general contribution; this page covers **only** WCSD policy and repo layout.

## Related repositories

| Repo | Role |
|------|------|
| [wcsdfogproject](https://github.com/ambiancesb/wcsdfogproject) | FOG web UI, installer, services (PHP) — branch `WCSD-FOG-*` |
| [wcsdfos](https://github.com/ambiancesb/wcsdfos) | FOG OS (initrd/kernels) — **disk selection policy lives here** |

Clone them as siblings so the installer can find local artifacts:

```text
Coding Projects/
  wcsdfogproject/
  wcsdfos/
    dist/          # init.xz, bzImage, … after build-patched-release.sh
```

## Imaging policy (short)

1. Never image USB / removable / portable disks.
2. **PXE Deploy Image** (boot menu): FOS prompts for the target disk (`askdisk=1`).
   This can override Host Primary Disk for that run only. Web-queued tasks stay silent.
3. Else if Host / Group Primary Disk (or `FOG_NONREG_DEVICE`) is set → image **only** that disk.
4. Else auto-detect the OS boot disk (EFI BootCurrent/BootOrder → ESP → fallback).

Full decision write-up: `wcsdfos/docs/adr/0008-wcsd-primary-boot-disk-only.md`.

## Finding WCSD changes

```bash
# In either repo:
rg 'WCSD:' 
```

Changelogs:

- `wcsdfogproject/CHANGELOG.md`
- `wcsdfos/CHANGELOG.md`

## UI branding

The web UI identifies as **WCSD FOG** via `FOG_NAME` in `packages/web/lib/fog/system.class.php` (navbar, login, browser title, About/version). Upstream credit/donate links stay FOG Project.

## Rebuild / publish FOS (after editing `funcs.sh`)

```bash
cd wcsdfos
./build-patched-release.sh latest    # writes dist/
./publish-release.sh wcsd-primary-disk   # needs gh auth
```

Without GitHub auth, FOG installs from the sibling `wcsdfos/dist` or `WCSD_FOS_DIST=/path/to/dist`.

## Installer note

`lib/common/functions.sh` → `downloadfiles()` points at `ambiancesb/wcsdfos` releases and falls back to local dist. Do not point it back at `FOGProject/fos` unless you intentionally drop WCSD disk policy.

## UI: Host Primary Disk

Optional override for **web-queued** and other automatic imaging. Prefer the disk **serial**. Leave empty to use OS boot-disk auto-detection. Setting a USB serial will fail (USB is filtered before match).

Boot-menu **Deploy Image** always offers an interactive disk list in FOS (USB excluded), even when Primary Disk is set.

## Legacy BIOS

Machines without EFI cannot use BootOrder/ESP detection; FOS falls back to largest/first non-removable disk. Pin Host Primary Disk (serial) for those hosts.
