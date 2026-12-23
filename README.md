# DSH 发布验证插件

[![Validate plugin](https://github.com/caLye0414/dsh-hello-plugin/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/caLye0414/dsh-hello-plugin/actions/workflows/validate.yml)

> `dsh-hello-plugin` 是 [DSH Plugin Workbench](https://github.com/caLye0414/dsh-plugin-workbench) 的第一个端到端验收插件：用它验证“独立公开仓库 → 标签 → GitHub Actions → Release → 下载校验”的完整流程。

## 简介

一个最小、无害的 DSH 发布验证 bundle。它只声明插件身份、双语界面元数据和图标，用来证明生成的归档是一个结构完整、可以被 DSH 识别的插件包，而不是只把源码压缩了一次。

**它不实现业务功能**：不注册工具、钩子或服务，不读写文件，不访问网络，也不改变对话、模型上下文或用户数据。如果你需要一个真实功能的起点，请使用 Workbench 的 `dsh-plugin new` 创建自己的插件，而不是把本仓库当作功能模板。

## 功能

- 独立公开仓库 `caLye0414/dsh-hello-plugin`，每次发布都有独立的 Git 标签和 Release。
- 符合当前 starter 约定的 DSH bundle：`package.json` → `dsh.bundle.patch` → `cordis.patch.yml` 注册一行插件。
- 英文标题 **DSH hello plugin**、中文标题 **DSH 发布验证插件**，中英文描述和原创发布主题图标。
- 安装后仅增加 Plugin Manager 中的元信息条目，可在同一入口禁用或移除。
- 每次版本发布自动归档安装 ZIP、版本化 README、CHANGELOG、LICENSE、版本说明、发布清单和 SHA-256 校验。

## 当前版本

| 项目 | 值 |
| --- | --- |
| 版本 | `v0.1.0` |
| DSH 兼容范围 | `^0.3.0-rc.5` |
| 规范校验参考版本 | DSH `0.3.0-rc.5` |
| 安装包 | [`dsh-hello-plugin-v0.1.0.zip`](https://github.com/caLye0414/dsh-hello-plugin/releases/tag/v0.1.0) |
| 许可证 | MIT |

## 安装

DSH 插件是一个 bundle 目录，不是 `.app` 或 `.dmg` 应用。公开版本保存在 [Releases](https://github.com/caLye0414/dsh-hello-plugin/releases)，不需要克隆源码即可获取成品。

### 从 GitHub Releases 下载

打开 [`v0.1.0`](https://github.com/caLye0414/dsh-hello-plugin/releases/tag/v0.1.0)，下载该版本的全部附件；或者在已登录 GitHub CLI 的终端执行：

```bash
gh release download v0.1.0 \
  --repo caLye0414/dsh-hello-plugin \
  --dir dsh-hello-plugin-release

cd dsh-hello-plugin-release

# macOS
shasum -a 256 -c SHA256SUMS.txt
# Linux
sha256sum -c SHA256SUMS.txt

unzip dsh-hello-plugin-v0.1.0.zip
```

`SHA256SUMS.txt` 覆盖其余全部附件，因此请先把该版本的全部附件下载到同一个目录再校验。ZIP 解压后得到 `dsh-hello-plugin/` 目录。

### 添加到 DSH

1. 打开 DSH 的 **Plugins（插件）** 页面。
2. 点击 **Add plugin（添加插件）**。
3. 选择解压得到的 `dsh-hello-plugin` 文件夹（里面有 `package.json` 的那一层）。
4. 查看标题、描述、图标与详情页；本插件没有后续配置。

这是用于验收发布流程的示例插件，不是必须安装的组件。是否长期保留在你的 DSH Profile 中由你决定。升级时请先看新版 CHANGELOG，再选择新版本解压目录安装。

## 使用说明

安装后可在 Plugins 页面看到：

- 英文标题：**DSH hello plugin**；中文标题：**DSH 发布验证插件**。
- 描述：用于验证公开 GitHub 发布流程的最小无害插件，不改变工具、对话或数据。
- 详情页：本 README（bundle 未单独声明 `meta.detail`，由 DSH 回退到包内 README）。

它不会给助手增加新工具，也不会弹窗、改写消息或启动后台进程。若你期望它“做一件事”，请改用真正的功能插件；本插件的用途是验证发布包和插件目录是否可被识别。

## 兼容性

- DSH：`^0.3.0-rc.5`，声明在 `package.json` 的 `engines.dsh`，由 DSH 在安装/加载时检查。
- 发布校验参考当前运行的 DSH `0.3.0-rc.5` 的 bundle 约定；如果 DSH 未来改变清单、资源或插件 API，应先用新版本 DSH 重新验证再发布新版本。
- 开发与 CI 使用 Node.js 20+；插件本身是纯 ESM JavaScript，无第三方运行依赖，无构建步骤，也不要求用户全局安装 Node.js。

## 安全与隐私

- 入口 `index.js` 只导出空的 `apply() {}`，不读取、不写入、不联网、不收集遥测，也不向模型或会话注入任何内容。
- bundle 只包含 `cordis.patch.yml`、`index.js`、`locale/en.json`、`locale/zh.json`、`icon.svg`；归档另带 `package.json`、README、CHANGELOG、LICENSE。
- 仓库不保存令牌、个人配置、`.env` 或依赖缓存；凭据由系统钥匙串和 GitHub CLI 管理，不属于插件代码。

## 配置

无可配置项，不需要修改 DSH 配置。安装只在 DSH Profile 的插件管理中记录该 bundle；禁用或移除即可恢复，不留下插件自己的数据或后台状态。

## 更新日志

各版本的具体变更见 [CHANGELOG.md](CHANGELOG.md)，成品见 [GitHub Releases](https://github.com/caLye0414/dsh-hello-plugin/releases)。

## 开发

仓库没有第三方依赖，也不需要先安装 npm 包。使用 Node.js 20+ 可直接运行：

```bash
node scripts/validate.mjs
node scripts/build-release.mjs --out dist/local-check
```

- `validate.mjs`：校验包名、版本、bundle patch、`engines.dsh`、导出入口、中英文元数据、图标、README 必备章节、CHANGELOG 当前版本小节和 ESM 入口。
- `build-release.mjs`：按与 CI 相同的结构生成归档、版本化文档、发布清单和校验和。它依赖系统 `zip`、`git`，在 macOS 和 GitHub Actions 的 Ubuntu runner 上可用。

目录：

```text
.
├── .github/workflows/        # validate.yml（main 校验）+ release.yml（标签发布）
├── locale/                   # 英文与简体中文界面元数据
├── scripts/                  # 零第三方依赖的校验和构建脚本
├── CHANGELOG.md
├── LICENSE
├── README.md
├── cordis.patch.yml          # DSH bundle 插入的插件行
├── icon.svg                  # 36×36 原创发布主题图标
├── index.js                  # 空载 Host 入口
└── package.json
```

## 发布新版本

版本号遵循 SemVer，已公开的版本不可覆盖。仓库已接入 [DSH Plugin Workbench](https://github.com/caLye0414/dsh-plugin-workbench)：

1. 修改代码、README 与 CHANGELOG，并在 `package.json` 提升 `version`；README 同步当前版本、安装包名与兼容性。
2. 提交改动并保持工作区干净。
3. 运行 `dsh-plugin release <本仓库目录>`。发布器会校验带标签版本、拒绝覆盖已有标签、预构建、推送 `main` 与 `vX.Y.Z` 标签、等待 Actions 完成，并下载核验 Release 附件。
4. 如果 Release 工作流失败，修复后发布新的补丁版本，不移动已公开的标签。

每个 `vX.Y.Z` 标签生成的公开 Release 包含：

- `dsh-hello-plugin-vX.Y.Z.zip`：可安装 bundle 归档；
- `README.md`、`CHANGELOG.md`、`LICENSE`、`RELEASE_NOTES.md` 的版本快照；
- `release-manifest.json`：包名、版本、源码提交、兼容范围、归档大小与 SHA-256、文件清单；
- `SHA256SUMS.txt`：上述全部附件的 SHA-256。

## 许可证

本插件采用 [MIT License](LICENSE)，版权归 caLye0414 所有。
