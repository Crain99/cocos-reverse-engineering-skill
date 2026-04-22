# Cocos Creator 逆向工程 — Claude Code 插件

[English](README.md) · 简体中文

一个 Claude Code 插件，用于逆向分析 **Cocos Creator 2.x 和 3.x** 游戏构建：自动识别引擎版本、解密 XXTEA 加密的 `.jsc` 脚本、重建资源图谱（场景 / 预制体 / SpriteFrame / 音频 / 动画 / Spine / DragonBones / 材质 / 网格），并输出可直接用 Cocos Creator 编辑器打开的工程目录。

底层由 [`cc-reverse`](https://github.com/Crain99/cc-reverse)（Node.js CLI）驱动。

## 能做什么

- **自动识别**：从构建产物目录推断引擎系列（2.3.x / 2.4.x / 3.x）。
- **解密 JSC**：自动从 `main.js` / `application.js` 提取 XXTEA 密钥，支持 gzip 压缩变体，能还原以字节数组形式存储的密钥。
- **脚本恢复**：2.x 的 `project.js` 模块包被拆分为独立 `.ts` 文件；3.x 的 SystemJS chunks 恢复为 `.js`。
- **资源恢复**：场景、预制体、SpriteFrame、音频、动画、Spine、DragonBones，全部生成正确的 `.meta` 文件，确保编辑器能打开。
- **Bundle 感知（3.x / 2.4-bundle）**：逐个解包 `main`、`internal`、`resources`、自定义 bundle、子包（subpackages），按 `config.json` 还原原始项目路径。
- **CCON 二进制解码**：支持 `.cconb` / `.ccon` v1 格式。
- **IFileData 源格式反序列化**：把构建后的压缩 tuple 还原为编辑器源格式（`{__type__, ...}` 带 `{__id__}` / `{__uuid__}` 引用），Pack 内资源也会被拆出独立文件。
- **资源编目**：按类型统计、查找 HTTP 接口、识别打包进去的 SDK（AppLovin / UnityAds / Firebase / Bugly 等）。

## 前置依赖

**必需：**
- Node.js 16+
- [`cc-reverse`](https://github.com/Crain99/cc-reverse) — 通过 `npm install -g cc-reverse` 全局安装

**可选（推荐）：**
- `unzip` / `7z` — 解压游戏归档包
- `jq` — 查看 3.x 的 `settings.json` / `config.json`
- `ffmpeg` — 转换恢复出来的音频

完整安装步骤见 [setup-guide.md](plugins/cocos-reverse-engineering/skills/cocos-reverse-engineering/references/setup-guide.md)。

## 安装

### 方式一：从 GitHub 安装（推荐）

在 Claude Code 中执行：

```
/plugin marketplace add Crain99/cocos-reverse-engineering-skill
/plugin install cocos-reverse-engineering@cocos-reverse-engineering-skill
```

### 方式二：从本地克隆

```bash
git clone https://github.com/Crain99/cocos-reverse-engineering-skill.git
```

然后在 Claude Code 中：

```
/plugin marketplace add /本地路径/cocos-reverse-engineering-skill
/plugin install cocos-reverse-engineering@cocos-reverse-engineering-skill
```

## 使用方式

### 斜杠命令

```
/reverse-cocos path/to/build
/find-jsc-key path/to/build
```

`/reverse-cocos` 跑完整流程：依赖检查 → 识别版本 → 解密 → 解包 → 编目。
`/find-jsc-key` 只做 XXTEA 密钥定位，适用于只想验证是否加密的场景。

### 自然语言触发

下面这些说法会自动激活本插件：

- "逆向这个 Cocos Creator 游戏"
- "解包这个 cocos 构建"
- "从 cocos-js 项目里提取资源"
- "找这个 APK 里的 XXTEA 密钥"
- "把这个 Cocos 3 构建里的场景拆出来"

### 手动运行脚本

每个步骤都是独立可跑的 bash 脚本：

```bash
SKILL=plugins/cocos-reverse-engineering/skills/cocos-reverse-engineering

# 依赖
bash $SKILL/scripts/check-deps.sh
bash $SKILL/scripts/install-dep.sh cc-reverse

# 版本识别
bash $SKILL/scripts/detect-project.sh path/to/build

# 密钥提取
bash $SKILL/scripts/find-jsc-key.sh path/to/build

# 完整解包
bash $SKILL/scripts/unpack-cocos.sh -o recovered path/to/build

# 资源编目
bash $SKILL/scripts/find-assets.sh recovered/assets
```

## 仓库结构

```
cocos-reverse-engineering-skill/
├── .claude-plugin/
│   └── marketplace.json                       # 市场注册
├── plugins/
│   └── cocos-reverse-engineering/
│       ├── .claude-plugin/
│       │   └── plugin.json                    # 插件清单
│       ├── skills/
│       │   └── cocos-reverse-engineering/
│       │       ├── SKILL.md                   # 5 阶段工作流
│       │       ├── references/
│       │       │   ├── setup-guide.md
│       │       │   ├── cc-reverse-usage.md
│       │       │   ├── cocos2x-format.md
│       │       │   ├── cocos3x-format.md
│       │       │   ├── jsc-decryption.md
│       │       │   └── asset-recovery-patterns.md
│       │       └── scripts/
│       │           ├── check-deps.sh
│       │           ├── install-dep.sh
│       │           ├── detect-project.sh
│       │           ├── find-jsc-key.sh
│       │           ├── unpack-cocos.sh
│       │           └── find-assets.sh
│       └── commands/
│           ├── reverse-cocos.md
│           └── find-jsc-key.md
├── LICENSE
├── README.md                                  # 英文版
└── README.zh-CN.md                            # 中文版（本文）
```

## 参考资料

- [cocos-engine GitHub 仓库](https://github.com/cocos/cocos-engine) — 3.x 格式的权威来源
- [cc-reverse](https://github.com/Crain99/cc-reverse) — 本插件底层驱动的 Node.js 工具
- [Cocos Creator 官方文档](https://docs.cocos.com/creator/manual/)
- [cocoscreatorjscdecrypt](https://github.com/luckyaibin/cocoscreatorjscdecrypt) — JSC 解密实现参考

## 免责声明

本插件仅用于**合法用途**：

- 找回用户自己丢失的工程源码
- 安全研究 / 授权的渗透测试
- 适用法律允许的互操作性分析（如 EU 软件指令 2009/24/EC、美国 DMCA §1201(f)）
- 教学用途和 CTF 比赛

**你需要为自己的使用行为负责**，确保符合当地法律、软件许可协议和平台规则。未经授权对他人软件进行逆向分析可能违反版权法或反规避技术保护措施的法规。拿不准的时候，请联系版权持有者或放弃。

作者不对误用本工具造成的后果承担任何责任。

## 许可协议

MIT — 见 [LICENSE](LICENSE)。
