---
allowed-tools: Bash, Read, Grep, Glob
description: Recover the XXTEA key used to encrypt .jsc files in a Cocos Creator build
user-invocable: true
argument-hint: <path to Cocos Creator build directory>
argument: path to a Cocos Creator build (optional)
---

# /find-jsc-key

Search a Cocos Creator build for the XXTEA key used to encrypt its `.jsc` scripts. This is a focused lookup — use `/reverse-cocos` for the full workflow.

## Instructions

### Step 1: Get the target

If the user passed a path, use it. Otherwise ask.

### Step 2: Run the key finder

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/find-jsc-key.sh <path>
```

It searches:
- **2.x builds**: `main.js`, `src/main.js` for `xxteaKey`, `encryptKey`, `XXTEA_KEY`, and literal UUID-shaped strings.
- **3.x builds**: `src/settings.json` (`assets.encrypted`), `application.js`, `cocos-js/` bundled scripts.
- Byte-array keys: `[0x61, 0x62, ...]` style definitions — the script reconstructs them into strings.

Output is one or more `KEY=<value>` lines on stdout. Non-`KEY=` lines are diagnostic.

### Step 3: If no key found

Candidates aren't always obvious. Ask the user:
1. Whether they've seen the key in any developer-shipped docs or SDK strings.
2. Whether the game uses a native XXTEA wrapper (look for `jsb_xxtea` references — in that case the key may be inside the native binary, which is out of scope for this text-based lookup).
3. Try `grep -rE '[0-9a-f]{8}-[0-9a-f]{4}' <path>/main.js <path>/src/` — sometimes the key is a bare UUID literal not matched by the main patterns. Show the user the candidates and let them pick.

### Step 4: Verify the key

If a `KEY=` was produced, verify it by decrypting one `.jsc` file:

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/cocos-reverse-engineering/scripts/unpack-cocos.sh --scripts-only -k <key> -o /tmp/cc-verify <path>
```

Then read a few lines from one of the recovered `.js` files under `/tmp/cc-verify/assets/Scripts/`. If it looks like valid JavaScript (not random bytes), the key is correct.

### Step 5: Pass the key onward

Print the key back to the user in a clearly labelled block so they can copy it, and suggest:

> Now run `/reverse-cocos <path>` — the key will be picked up automatically, or you can pass `-k <key>` to the unpack script directly.
