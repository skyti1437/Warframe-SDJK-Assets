# Warframe-SDJK-Assets

[Warframe-SDJK-Bot](https://github.com/skyti1437/Warframe-SDJK-Bot)（AstrBot Warframe 插件）的按需下载资源分发仓。

## 为什么仓库里只有 README？

本仓库仅用作 **GitHub Releases 二进制资产分发仓**。字体包与大型数据压缩包体积较大，不提交到 Git 代码历史中，全部作为附件托管在 [Releases](https://github.com/skyti1437/Warframe-SDJK-Assets/releases) 页面，主分支仅保留本说明文件。

## 使用方式（无需手动克隆或提前下载）

- **内置语言开箱即用**：简体中文（`cn`）与英文（`en`）已内置在插件主包中，不需要额外下载语言包。
- **按需拉取，不会一次性下载所有语言**：
  - `fonts-sc-enhanced`（简体中文增强字体）与 `wiki-intro`（Wiki 长文资料包，需开启长文功能）在插件默认开启 `asset_auto_download` 时会由后台按需自动拉取；下载完成前自动使用内置基础字体或简卡，不阻塞使用。
  - `locale-tc`（繁体中文语言包）与 `fonts-tc`（繁体中文字体包）默认**不会**给不使用繁中的实例下载；需要繁体中文时在插件 Web 管理面板一键点击安装即可（启用繁中并首次渲染繁中卡片时也会自动补拉 `fonts-tc`）。
- **离线 / 镜像环境**：插件对所有资产包都会执行严格的文件大小与 SHA-256 校验。若运行环境无法直连 GitHub，可在插件配置中设置 `asset_mirror_base_url` 镜像前缀，或从 Releases 手动下载对应版本的 ZIP 文件，通过插件 Web 管理面板的「离线导入」功能上传。

## 命名与版本规则

- **Release Tag（如 `assets-v1.0.0`、`assets-v1.1.0`）**：资产仓的发布批次号。
- **ZIP 文件名（`<pack_id>-<包自身版本>.zip`）**：由插件内置清单 `core/data/asset_packs.json` 精确锁定下载地址、字节数与 SHA-256。新批次中首次发布的资源包自身版本从 `1.0.0` 起算（例如 `assets-v1.1.0` 下的 `locale-tc-1.0.0.zip` 与 `fonts-tc-1.0.0.zip`）。

## 已发布资源包

| 资源包 ID | 说明 | 发布批次 | 文件名 | 大小 | 拉取策略 |
| --- | --- | --- | --- | ---: | --- |
| `fonts-sc-enhanced` | 简体中文增强字体（Noto Sans CJK SC） | `assets-v1.0.0` | `fonts-sc-enhanced-1.0.0.zip` | 33,444,683 B | 后台按需自动拉取 / 面板安装 |
| `wiki-intro` | Wiki 完整长文资料包（中/英） | `assets-v1.0.0` | `wiki-intro-1.0.0.zip` | 5,575,250 B | 开启长文后按需自动拉取 / 面板安装 |
| `locale-tc` | 繁体中文界面、术语与指令包 | `assets-v1.2.0` | `locale-tc-1.1.0.zip` | 2,219,122 B | 仅 Web 面板按需安装 |
| `fonts-tc` | 繁体中文字体（Noto Sans CJK TC） | `assets-v1.1.0` | `fonts-tc-1.0.0.zip` | 33,442,019 B | 面板安装 / 繁中出图时自动补拉 |

## 许可说明

- `fonts-sc-enhanced` 与 `fonts-tc` 包含的 Noto Sans CJK 字体遵循 **SIL Open Font License 1.1**（详见各自压缩包内的 `OFL.txt`）。
- `wiki-intro` 整理的词条说明分别源自 [wiki.warframe.com](https://wiki.warframe.com/)（**CC BY-NC-SA 3.0**）与[灰机 Warframe 中文维基](https://warframe.huijiwiki.com/)（**CC BY-NC-SA 4.0**），遵循署名—非商业性使用—相同方式共享许可。
- `locale-tc` 术语对照基于 Digital Extremes 官方游戏客户端繁体中文文本整理，遵循 Warframe Fan Content 非商业内容规范，不构成官方认可或关联。
