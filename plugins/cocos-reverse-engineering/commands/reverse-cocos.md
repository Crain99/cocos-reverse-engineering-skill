---
allowed-tools: Bash, Read, Glob, Grep, Write, Edit
description: Detect, decrypt, and decompile a Cocos Creator 2.x / 3.x game build
user-invocable: true
argument-hint: <path to Cocos Creator build directory or archive>
argument: path to a Cocos Creator build (optional)
---

# /reverse-cocos

Reverse engineer a Cocos Creator game build end-to-end: detect the engine version, decrypt `.jsc` scripts if needed, and rebuild an editable project.

## Instructions

You are starting the Cocos Creator reverse engineering workflow. Follow these steps:

### Step 1: Get the target

If the user provided a path as an argument, use that. Otherwise, ask them for the path to the build directory (or archive).

If the path ends in `.zip`, `.7z`, `.rar`, `.war`, or `.apk`, extract it first:
- `.zip` / `.war` → `unzip -q <file> -d <tmpdir>`
- `.7z` / `.rar` → `7z x <file> -o<tmpdir>` (requires `p7zip`)
- `.apk` → a Cocos game inside an APK is usually under `assets/` in the APK. Unzip and point at that subdirectory.

### Step 2: Check and install dependencies

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/check-deps.sh
```

Parse the output for `INSTALL_REQUIRED:` and `INSTALL_OPTIONAL:` lines.

**If required dependencies are missing**, install them:
```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/install-dep.sh node
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/install-dep.sh cc-reverse
```

If `install-dep.sh` exits 2, it's printing manual instructions — show them to the user and stop.

Re-run `check-deps.sh` until it's green.

### Step 3: Detect the project layout

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/detect-project.sh <path>
```

Capture the `ENGINE=` and `ENCRYPTED=` lines. Report the detected version to the user before proceeding — if it's "unknown", ask them whether to force `--version-hint 2.3.x`, `2.4.x`, or `3.x`.

### Step 4: Decrypt JSC (if needed)

If `ENCRYPTED=yes`:

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/find-jsc-key.sh <path>
```

If a `KEY=` line is produced, pass it through to the next step. If none is found, ask the user:
1. Do they have the key from the original developer / a previous reverse pass?
2. If not, proceed without decryption — `cc-reverse` will still recover assets and scripts from any non-encrypted parts.

Do **not** run external key-crackers or brute-force attempts. The skill is for authorised inspection only.

### Step 5: Run the reverse pass

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/unpack-cocos.sh -o <output> -k <key-if-any> <path>
```

For 3.x projects, consider `--bundle main` first for a faster smoke test before running on all bundles.

If the script fails with `无法检测到有效的Cocos Creator项目结构` / cannot detect project layout, pass `--version-hint 3.x` (or 2.4.x) explicitly. Re-read the detector output — you probably pointed at a parent directory rather than the build root.

### Step 6: Summarise and catalogue

After the unpack completes:

1. Read `<output>/RECOVERY_REPORT.md`.
2. Run the asset counter:
   ```bash
   bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/find-assets.sh <output>/assets
   ```
3. Report to the user:
   - Engine version
   - Number of scenes / prefabs / scripts / textures / audio clips / Spine / DragonBones / other
   - Any asset types with zero recovery (often means that type isn't yet supported by `cc-reverse` → direct the user to upgrade or write a custom handler).
   - The entry scene name (from `settings`) so they know what to open first in Cocos Creator.

### Step 7: Offer next steps

- **Open in editor**: "The recovered project opens in Cocos Creator <detected-version>. The entry scene is `<name>`."
- **Inspect a specific asset**: "Point me to a scene/prefab and I'll trace its component tree and referenced assets."
- **Extract specific SDK usage**: "Shall I find all third-party SDK calls (ads, analytics, IAP)?"
- **Document APIs**: If the game talks to a backend, "I can search for HTTP calls and document the endpoints."

Refer to the full skill documentation in `${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/SKILL.md`.
