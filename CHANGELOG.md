# 更新日志

本文件记录插件的所有公开版本。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

<!--
发布新版本时：
1. 在 package.json 中修改 version；
2. 在文件顶部添加一个新的 `## [x.y.z] - YYYY-MM-DD` 小节；
3. 同步更新 README.md 中的当前版本、安装包名称和兼容性；
4. 提交代码后由发布工具推送对应的 vx.y.z 标签。
不要重复使用已经发布过的版本号。
-->

## [0.1.0] - 2026-12-23

### 新增

- 首个公开版本，作为 DSH Plugin Workbench 的端到端发布验收插件。
- 提供最小无害的 DSH Host bundle：`package.json`、`cordis.patch.yml` 与空载 `index.js`。
- 添加英文、简体中文界面元数据与原创发布主题图标。
- 配置 GitHub Actions 自动校验与标签发布；`v0.1.0` 归档安装 ZIP、版本化 README、CHANGELOG、LICENSE、版本说明、发布清单与 SHA-256 校验。
