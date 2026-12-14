# Super 短剧助手 | Super Drama Assistant

> 基于 Python 的短剧内容检索与媒体任务自动化应用，将剧目搜索、详情查询、剧集预览、批量任务处理与状态反馈整合为一套 Web 工作流。

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-3.0%2B-333333?logo=flask) ![Type](https://img.shields.io/badge/Type-Portfolio-2563EB) ![Status](https://img.shields.io/badge/Status-Documentation%20Snapshot-orange)

**项目类型：** 个人产品开发实践 · Web 应用 · 工作流自动化  
**技术方向：** API 集成、数据适配、任务调度、可靠性设计  
**展示定位：** 技术型 AI 产品经理 / FDE 求职作品集

> 当前仓库发布包为文档快照。原项目 README 记录了 v0.3.0 的功能链路，但本次整理未获得 `src/` 与 `tests/` 核心目录，尚不能从本发布包独立运行或复现测试。以下已有功能均按原项目文档记录描述，未重新实测。Agent 能力属于后续规划。

## 1. 项目背景

针对短剧素材检索与媒体任务管理场景，传统的分散操作可能带来重复查询、逐集处理和任务状态不透明等问题。本项目以统一的 Web 界面将检索、筛选、预览和任务处理串联起来，并将媒体处理过程拆分为可管理的异步任务。

产品面向有合法素材使用权的内容研究、个人素材管理及技术学习场景。上述痛点属于项目设计假设，不代表已完成真实用户调研或商业验证。

## 2. 核心功能

| 功能模块 | 功能说明 | 原项目记录 |
| --- | --- | --- |
| 内容检索 | 根据剧名查询并展示匹配剧目 | 已记录 |
| 剧目详情 | 展示剧目信息及剧集列表 | 已记录 |
| 在线预览 | 选集播放，区分播放与选中状态 | 已记录 |
| 剧集选择 | 多选、全选、反选、清空；区分不可访问剧集 | 已记录 |
| 批量任务 | 提交任务、并发执行、查询进度与处理结果 | 已记录 |
| 媒体校验 | 文件有效性检查、临时文件管理及重复任务跳过 | 已记录 |
| 演示模式 | 使用内置演示数据验收交互 | 已记录，待复现 |
| 对话式 Agent | 自然语言理解、工具调用、任务编排 | 规划中 |

公开演示仅使用模拟数据、自有素材或获得明确授权的媒体，不展示第三方平台受限内容的获取方式。

## 3. 产品工作流

```mermaid
flowchart LR
    A[输入剧名] --> B[检索剧目]
    B --> C[查看详情]
    C --> D[预览与选择剧集]
    D --> E{是否具备处理授权}
    E -->|否| F[提示并终止]
    E -->|是| G[提交批量任务]
    G --> H[执行与进度反馈]
    H --> I[文件校验与结果展示]
```

上图为公开演示的目标流程；授权确认及服务端强制校验仍需在完整源码中核实或补充。

## 4. 系统架构

```mermaid
flowchart TB
    UI[Jinja2 / JavaScript / CSS] --> API[Flask API 路由]
    API --> P[Provider 数据适配层]
    P --> DEMO[Demo Provider]
    P --> EXT[经授权的数据源]
    API --> TASK[任务管理与并发执行]
    TASK --> MEDIA[媒体处理服务]
    MEDIA --> CHECK[FFmpeg / FFprobe]
    TASK --> STATE[任务状态表]
    STATE --> API
```

架构依据原项目 README 的模块划分整理，数据源部分采用公开展示抽象，不代表已新增授权数据源。

| 技术 | 用途 |
| --- | --- |
| Python 3.11+ | 后端业务逻辑及任务处理 |
| Flask 3.0+ | Web 服务、API 路由与应用工厂 |
| Jinja2 / JavaScript / CSS | 页面渲染与用户交互 |
| Requests / Playwright | 原项目数据交互相关依赖 |
| ThreadPoolExecutor | 并发任务执行 |
| FFmpeg / FFprobe | 媒体封装与完整性检查 |
| Pytest | 离线测试与回归验证 |

更多：[架构设计与技术复盘](docs/architecture.md)。

## 5. 工程化设计亮点

- **分层解耦：** API 路由负责接口与参数校验，Provider 负责数据适配，Service 负责业务执行，解析逻辑与网络访问分离。
- **异步任务交互：** 批量任务提交后返回任务标识，前端通过任务状态接口更新进度。
- **并发与可靠性：** 原文档记录默认 3 个工作线程、异常重试、断点续传和临时文件清理；公开使用时应尊重数据源访问限制。
- **幂等与文件校验：** 对已存在且校验通过的文件执行跳过，完成校验后再写入最终文件，降低无效重复操作。
- **可测试性：** 原设计采用依赖注入替换网络与媒体处理组件，并以快照测试验证解析逻辑。

## 6. 项目演示

建议在完成完整源码检查后，补充以下真实截图或录屏：

| 演示画面 | 展示重点 |
| --- | --- |
| 搜索与结果列表 | 输入、空结果及异常反馈 |
| 剧目详情与预览 | 剧集选择状态及访问限制提示 |
| 批量任务面板 | 任务创建、进度更新及结果展示 |
| 测试执行 | 测试数量、通过情况与实际运行时间 |

[截图补充说明](docs/screenshots/README.md)。当前尚未附真实界面截图，避免将设计示意误认为运行实录。

## 7. 项目结构

原项目文档记录的目录结构如下（并非当前文档快照的完整文件清单）：

```text
super-drama-assistant/
├── src/sangen/
│   ├── app.py                # 应用工厂与依赖注入
│   ├── api/routes.py         # HTTP 接口层
│   ├── providers/            # 数据适配与演示数据
│   ├── services/             # HTTP、媒体与任务服务
│   ├── templates/            # 页面模板
│   └── static/               # JS / CSS
├── tests/                    # 离线测试
├── docs/                     # 项目文档及作品集
├── run.py                    # 应用入口
├── requirements.txt         # 运行依赖
├── pyproject.toml            # 项目配置及测试依赖
└── README.md
```

本发布包只包含 README、补充项目文档和 `.gitignore`；合并原始源码前，请参考[发布检查清单](docs/publish-checklist.md)。

## 8. 本地运行（补齐并审查源码后）

环境：Python 3.11+；媒体处理如有需要，应从可信来源自行安装 FFmpeg / FFprobe 并根据实际代码配置路径。

在 Windows PowerShell 进入完整项目目录：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run.py --demo
```

浏览器打开 `http://127.0.0.1:5000`。原启动代码支持 `--demo` 参数；是否能完整执行仍需补齐源码后验证。演示模式应保持离线，仅使用测试或授权素材。

## 9. 测试与项目结果

| 指标 | 原项目文档记录 | 本次验证状态 |
| --- | --- | --- |
| 离线测试用例 | 66 个 | 未复跑 |
| 测试耗时 | 约 2 秒 | 未复跑 |
| 搜索耗时 | 约 5–7 秒 | 未复测 |
| 默认任务并发 | 3 | 未复核源码 |

补齐测试目录后，可以执行：

```powershell
.\.venv\Scripts\python.exe -m pip install pytest pytest-cov
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m pytest --cov=src
```

目前没有独立验证的覆盖率、成功率、用户规模或业务收益数据。详见[测试与验收](docs/testing.md)。

## 10. AI Agent 演进路线

当前应用是确定性工作流自动化系统，并未确认已集成 LLM 或 Function Calling。下一阶段可将现有服务抽象成 Agent 的工具执行层：

```mermaid
flowchart LR
    U[自然语言需求] --> L[LLM 意图识别与参数提取]
    L --> T[Function Calling]
    T --> C[授权与参数校验]
    C --> S[现有业务工具]
    S --> R[结果反馈]
    R --> L
```

优先实现自然语言查询、工具参数结构化、工具调用及授权校验，再扩展多轮对话、异常恢复和评测体系。详见[Agent 迭代路线](docs/roadmap.md)。

## 11. 项目复盘与边界

本项目展示的重点是将产品需求转化为可执行的技术模块，包括业务流程、API 边界、数据适配、任务调度、稳定性与测试设计。原项目任务状态存储在内存中，服务重启后会丢失；生产化部署、权限管理及持久化任务队列仍需进一步验证或建设。

本仓库不附带第三方影视媒体、平台私有凭证、逆向资料或受限内容处理实现。公开源码前需确认代码与依赖的发布权利、数据来源授权和服务条款。当前未声明开源许可证，未经权利人确认，不应据此推定可自由再分发。
