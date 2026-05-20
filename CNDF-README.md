# CNDF Terminal Works — FreeRDP fork

This is a fork of [FreeRDP](https://github.com/FreeRDP/FreeRDP) tracking
**3.26.0** plus a small set of patches needed for shipping FreeRDP inside
[CNDF Terminal Works](https://github.com/CNDF-WORK/cndf-terminal) (macOS).

The patches live as individual commits on top of the upstream
`release-3.26.0` tag so they can be reviewed, blamed, and rebased onto
future FreeRDP releases (3.19+, ...) one by one. They are also designed
to be portable to upstream PRs without CNDF-specific dependencies.

## Branch layout

| Branch | Base | Purpose |
|---|---|---|
| `cndf-3.26.0` | upstream `release-3.26.0` (tag) | Active branch consumed by `scripts/build-freerdp.sh` in cndf-terminal. Bump to `cndf-3.19.0` on the next FreeRDP upgrade. |

## Patches (in commit order on `cndf-3.26.0`)

1. **`cndf: suppress SDL3 'Connection is being established' splash`**
   - File: `client/SDL/SDL3/dialogs/sdl_connection_dialog{,_wrapper}.cpp`
   - Turns `show / update / setVisible / handleShow` methods into early-return no-ops.
   - Removes the connection splash modal that adds nothing on top of our Swift-side launch UX.
   - Upstream PR potential: low (cosmetic preference of one downstream).

2. **`cndf: advertise file-clipboard support in SDL3 frontend (Mac→Win paste)`**
   - File: `client/SDL/SDL3/sdl_clip.cpp`
   - Adds the missing `cliprdr_file_context_set_locally_available(_file, TRUE)` call so the
     SDL3 frontend advertises `CB_STREAM_FILECLIP_ENABLED` to the server (the X11 frontend
     already does this in `xf_cliprdr.c:2552/2567/2583`).
   - Enables Mac → Windows file copy/paste via cliprdr. The file-handling code path
     (`mime_is_file`, `FileGroupDescriptorW`, `ReceiveFormatDataRequestHandle`) is already
     wired in `sdl_clip.cpp` — only the advertise was missing.
   - Upstream PR potential: **high** — no macOS-specific code, just enables an existing
     code path. Would benefit every SDL3 FreeRDP user on macOS.

## How to upgrade to a newer FreeRDP

```bash
git fetch upstream  # or re-add upstream remote pointing at FreeRDP/FreeRDP
git checkout -b cndf-3.19.0 release-3.19.0
git cherry-pick <commit-A> <commit-B>
# fix conflicts, push, then bump cndf-terminal's scripts/build-freerdp.sh
```

## Build-side knobs

The consuming repo (`cndf-terminal`) sets in `scripts/build-freerdp.sh`:

```bash
FREERDP_REPO="${FREERDP_REPO:-https://github.com/DanivosYoun/freerdp-fork.git}"
FREERDP_TAG="${FREERDP_TAG:-cndf-3.26.0}"
```

Both can be overridden via env to point at vanilla upstream for A/B comparison.

## License

Inherits Apache-2.0 from upstream FreeRDP. CNDF patches are released under
the same license.
