# Asset recovery patterns

Patterns and commands for navigating a recovered Cocos Creator project to find specific assets, trace dependencies, and document what's inside.

## Scene inventory

### 2.x

```bash
# All scenes in the recovered project
find <output>/assets/Scene -name '*.fire'

# Scenes registered in settings (authoritative order)
grep -oE '"launchScene":\s*"[^"]+"' <output>/src/settings.js
grep -oE '"scenes":\s*\[[^]]+\]' <output>/src/settings.js
```

### 3.x

```bash
# All scenes per bundle
find <output>/assets -name '*.scene'

# Launch scene
jq -r '.launch.launchScene' <output>/src/settings.*.json

# Scenes in a bundle's config
jq '.scenes' <output>/assets/main/config.json
```

## Prefab dependency tracing

Scenes reference prefabs by UUID. Given a scene, list every prefab it references:

```bash
# 2.x — __uuid__ values in a .fire file
grep -oE '"__uuid__":\s*"[a-f0-9-]+"' <output>/assets/Scene/MainScene.fire | sort -u

# 3.x — depend uuids in an IFileData. SharedUuids is position 1 in the array.
jq '.[1]' <output>/assets/main/import/<2>/<uuid>.json
```

Then look up the asset by UUID in `cc-reverse`'s recovered file tree — all recovered assets are named by either their original name (2.x with `_name`) or by UUID.

## Sprite frame → texture mapping

Every `cc.SpriteFrame` references a `cc.Texture2D` (2.x) or a `cc.ImageAsset` (3.x). The meta file written by `cc-reverse` records the `rawTextureUuid`:

```bash
# Find the texture a sprite frame uses
grep -rA1 '"<sprite-name>":' <output>/assets/Texture/*.meta \
  | grep rawTextureUuid
```

If the texture UUID doesn't exist on disk, the sprite frame was pointing at an asset in another bundle — unpack that bundle (`--bundle <name>`).

## Audio catalogue

```bash
# Duration / format summary (requires ffprobe)
for f in <output>/assets/Audio/*; do
  ffprobe -v quiet -of json -show_format "$f" \
    | jq -r "[\"$f\", .format.format_name, .format.duration] | @tsv"
done
```

## Animation clip inspector

```bash
# List tracks and event points in a 2.x .anim file
jq '{name: ._name, sample, speed, tracks: .curveData | keys}' \
  <output>/assets/Animation/<name>.anim
```

## Spine / DragonBones

Validate what was recovered:

```bash
# Spine — each skeleton needs json + atlas + png(s)
ls <output>/assets/Spine/<name>*

# DragonBones — _ske + _tex + texture
ls <output>/assets/DragonBones/<name>*
```

If only the JSON is present and no PNG, the texture lived under a different UUID in another bundle — re-run without `--bundle` restrictions.

## Script inventory

### 2.x

```bash
# Top-level user scripts
ls <output>/assets/Scripts/*.ts | wc -l

# Inventory grouped by common prefix (detects namespaces / SDK packs)
ls <output>/assets/Scripts/*.ts \
  | xargs -n1 basename \
  | awk -F_ '{print $1}' \
  | sort | uniq -c | sort -rn | head -20

# Find all require() calls — shows third-party deps
grep -hoE "require\(['\"][^'\"]+['\"]\)" <output>/assets/Scripts/*.ts \
  | sort -u
```

### 3.x

Source recovered from `src/chunks/*.js` is **ES5 JavaScript** (compiled from TypeScript). Common patterns to scan for:

```bash
# Classes declared with __extends
grep -rnE '__extends\(\s*([A-Za-z_][A-Za-z0-9_]*)\s*,' <output>/assets/Scripts/

# Modules exported via System.register dependencies
grep -rnE 'System\.register\(\[([^]]+)\]' <output>/assets/Scripts/

# Component decorators compiled from @ccclass('X')
grep -rnE '_a\.register\s*=\s*function\|CCClass\.[A-Za-z]+' <output>/assets/Scripts/
```

## Third-party SDK detection

Cocos games commonly ship these SDKs — spotting them up-front narrows your analysis:

| SDK | Signature to grep |
|---|---|
| AppLovin MAX | `MaxAds`, `MaxAdsEvents`, `AppLovinMAX` |
| Unity Ads | `UnityAdsPlugin`, `UnityAds.init`, `UADS` |
| Google AdMob | `AdMob`, `admob`, `com.google.android.gms.ads` |
| IronSource | `IronSource`, `ironSrc`, `IronSourceEvents` |
| GameAnalytics | `GameAnalytics`, `gameanalytics`, `GA_EVENT` |
| Firebase | `firebase.`, `FirebaseApp`, `FirebaseMessaging` |
| Bugly | `Bugly`, `CrashReport`, `bugly-sdk` |
| Cocos Analytics | `cc.analytics`, `cocos.analytics` |
| Facebook | `FB.`, `FacebookSDK`, `com.facebook` |

```bash
# Broad SDK sweep
grep -rlE 'AppLovin|UnityAds|AdMob|IronSource|GameAnalytics|Firebase|Bugly|FacebookSDK' \
  <output>/assets/Scripts/
```

## HTTP endpoint extraction

Cocos games often use `cc.loader.load`, `cc.assetManager.loadRemote`, or `XMLHttpRequest` / `fetch` directly.

```bash
# Base URLs
grep -rnEo 'https?://[A-Za-z0-9./_?=&%+-]+' <output>/assets/Scripts/ \
  | sort -u

# API endpoint helpers
grep -rnE 'XMLHttpRequest|fetch\(|axios\.|cc\.loader\.load|assetManager\.loadRemote' \
  <output>/assets/Scripts/

# Common custom HTTP wrappers
grep -rnE 'HttpClient|NetManager|NetMgr|RequestManager|APIManager' \
  <output>/assets/Scripts/
```

## Asset documentation template

For each noteworthy asset, record:

```markdown
### <asset name> (<class>)

- **UUID**: `<uuid>`
- **Path**: `assets/<bundle>/<native-path>`
- **Referenced by**: <scene/prefab names>
- **Dependencies**: <other UUIDs this asset references>
- **Notes**: <anything unusual — custom components, large size, unrecoverable data>
```

For scenes, add:

```markdown
### <Scene name>

- **Root node count**: <n>
- **Total nodes**: <n>
- **Components used**: <class names, frequency>
- **Prefabs instantiated**: <list>
- **Sprites / textures**: <count>
```

## Finding "unknown" assets

`find-assets.sh` reports unknown asset types at the end of its output. For each unknown:

1. Open the import JSON and look at `SharedClasses[0]` (3.x) or `data[0].__type__` (2.x).
2. Look up that class in the engine source (`cocos/` tree for 3.x, `cocos2d/` for 2.x).
3. If it's a recognised class, write a handler and register it:
   ```js
   // cc-reverse.config.js (or a custom src/core/handlers/ file)
   resourceProcessor.registerHandler('sp.SkeletonAnimation', (data, uuid, ctx) => {
     // emit files…
   });
   ```
4. If it's a custom project-defined class, the data is only meaningful inside the original scripts — keep the raw JSON and rely on the recovered `.ts`/`.js` to understand it.
