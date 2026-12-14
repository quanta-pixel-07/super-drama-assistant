# GitHub 发布检查清单

此压缩包是文档型作品集发布模板，不是完整的可运行源代码仓库。建议先发布文档快照，完成源码审查及离线验证后再补充代码。

## 1. 合并与审查

- [ ] 在本地备份原项目，保留原 README 作为私人开发记录，不要覆盖后丢失。
- [ ] 将本包中的 README、docs 补充文件及 `.gitignore` 合并到新建的公开仓库目录；现有同名 docs 文件先比对再覆盖。
- [ ] 确认 `src/`、`tests/`、`run.py`、`requirements.txt`、`pyproject.toml` 的完整性及本人发布权利。
- [ ] 仅纳入适合公开的实现：模拟或授权数据源、通用任务处理、界面与测试；排除或移除涉及第三方访问限制规避的模块及其引用。不要直接把未审查的完整原项目提交。
- [ ] 移除密钥、账号 Cookie、设备标识、原始网络抓包、逆向资料、第三方视频、二进制程序及私有缓存；检查源码与 Git 历史中是否包含这些内容。
- [ ] 确认第三方依赖许可及媒体素材授权；未确认前不添加 MIT 等开源许可证。
- [ ] 对齐原 README 的 v0.3.0 与 pyproject.toml 的 0.1.0 版本差异，确认后再打版本标签。
- [ ] 将公开运行模式限制为离线 Demo 或明确授权的数据源，验证无第三方受限访问。
- [ ] 运行真实测试、保存结果、补充真实截图；更新 README 的文档快照说明和验证状态。

## 2. 新建仓库

建议仓库名：`super-drama-assistant`。

Description：`A Python web app for drama discovery and authorized media workflow automation.`

Topics：`python`, `flask`, `workflow-automation`, `portfolio`, `pytest`, `media-processing`, `api-integration`。

在 GitHub 新建空仓库，先设为 Private 检查内容，再按需公开。不要初始化额外 README 或许可证，以免与本地文件冲突。

在**新建的、仅包含已审查发布文件**的目录打开 PowerShell：

```powershell
git init
git branch -M main
git add README.md docs .gitignore
git status
git diff --cached --stat
git commit -m "docs: publish Super Drama Assistant portfolio"
git remote add origin https://github.com/YOUR_USERNAME/super-drama-assistant.git
git push -u origin main
```

替换 `YOUR_USERNAME` 为自己的 GitHub 用户名。以上命令只提交文档快照，尚未包含可运行代码。审核通过的代码可在后续提交中按具体文件路径添加。避免在未检查的原始目录执行 `git add .`。

## 3. 求职展示

- [ ] 在 GitHub Profile 固定该仓库（Pin）。
- [ ] 简历附仓库链接；已有功能与未来 Agent 规划分开描述。
- [ ] 准备 2–3 分钟的离线 Demo 录屏与技术复盘。

简历描述建议：

> Super 短剧助手｜个人开发实践：基于 Python、Flask 设计短剧内容检索与媒体任务自动化应用，采用数据适配、API 服务和任务执行分层架构，探索并发调度、文件校验与幂等处理；规划基于 LLM 与 Function Calling 的 Agent 升级路径。
