# gms-debloter-
Smali diffs, build scripts, SHA-256 hashes, and logcat notes for GMS-free Android app testing (no raw APKs). Discord: https://discord.gg/VmXBWdKD4


# THE GMS DEBLOTER

Collaborative patch notes, Smali diffs, build scripts, `SHA-256` hashes, and `logcat` receipts for testing GMS-free Android app behavior.

- **Discord:** https://discord.gg/REPLACE_WITH_INVITE
- **Owner:** `muhammadmmb3-svg`
- **No binaries:** Zero raw APKs, DEX dumps, re-signed builds, or pirated uploads.

## Repo Layout

- `docs/matrix.md` — Target compatibility matrix (`package`, `versionCode`, input `SHA-256`, status)
- `patches/` — Diffs and Smali stub edits organized by package/version
- `scripts/` — Local build, diff, and hash-check helpers for Termux / `aShell`

## Rules & Submission Format

Every patch or bug report must include:
1. **Package name** and **`versionCode`**
2. **Untouched baseline `SHA-256`**
3. **What was stubbed/hooked** (e.g., Smali diff, manifest/hook target)
4. **`logcat` crash trace** (`AndroidRuntime`, `NoClassDefFoundError`, `gms`, `firebase`)
5. **Honest status tag:** `boots`, `partial`, or `dead`

## Reality Check

- Non-root testing (`aShell` / Shizuku + Termux) hits hard ceilings on **Play Integrity**, hardware-backed DRM, and cert-locked OAuth.
- Heavy targets like YouTube, YT Music, and Spotify break often across updates—expect churn and `partial`/`dead` entries.

