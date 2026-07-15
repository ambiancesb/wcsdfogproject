# WCSD FOG changelog

Department-specific changes on top of upstream [FOGProject/fogproject](https://github.com/FOGProject/fogproject) (1.5.x / `WCSD-FOG-*` branches).

Imaging policy is enforced in the sibling [wcsdfos](https://github.com/ambiancesb/wcsdfos) repo. See that project’s `CHANGELOG.md` and `docs/adr/0008-wcsd-primary-boot-disk-only.md` for FOS details.

Search the tree for the marker `WCSD:` to find patched call sites.

## [Unreleased] — WCSD-FOG-0.1.0.a

### Imaging / FOS integration

- Installer downloads kernels/inits from `ambiancesb/wcsdfos` instead of `FOGProject/fos`.
- Prefers a local sibling `wcsdfos/dist/` (or `WCSD_FOS_DIST`) when GitHub releases are unavailable.
- Host/Group **Primary Disk** UI help: prefer disk serial; empty = FOS auto-detects OS boot disk; USB never imaged.
- Boot-menu **Deploy Image** passes `askdisk=1` so FOS prompts for the target disk; web-queued tasks stay automatic. Task name `BootMenuDeploy` (registration still uses `AutoRegTask`).
- UI product name **WCSD FOG** (`FOG_NAME`): navbar, login, browser title, About/version chrome.

### Documentation

- README / CLAUDE.md: WCSD imaging policy and related-repo layout.
- `docs/WCSD.md`: forker guide (clone pairs, rebuild/publish FOS, policy summary).
- This changelog and a WCSD section in `Release Notes.MD`.

### Files touched (this fork)

| Path | Change |
|------|--------|
| `lib/common/functions.sh` | FOS download URLs + local dist fallback |
| `packages/web/lib/fog/system.class.php` | `FOG_NAME` = WCSD FOG |
| `packages/web/management/other/index.php` | Navbar / title / footer brand |
| `packages/web/lib/pages/processlogin.class.php` | Login heading |
| `packages/web/commons/text.php` | `$foglang` product strings |
| `packages/web/lib/pages/fogconfigurationpage.class.php` | About/version headings |
| `packages/web/status/mainversion.php` | About AJAX version copy |
| `packages/web/lib/fog/bootmenu.class.php` | `askdisk=1` for BootMenuDeploy / falseTasking |
| `packages/web/lib/pages/hostmanagementpage.class.php` | Primary Disk help text |
| `packages/web/lib/pages/groupmanagementpage.class.php` | Primary Disk help text |
| `packages/web/commons/schema.php` | `FOG_NONREG_DEVICE` help aligns with WCSD policy |
| `README.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `docs/WCSD.md`, `CHANGELOG.md`, `Release Notes.MD` | Docs |
