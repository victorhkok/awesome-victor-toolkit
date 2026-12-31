# Victor 的 GitHub 工具收藏

> 按我实际在做的事情筛选：数据库 DBA、AI 短剧/视频、AI 工具与自动化、自托管、授权 SRC 资产梳理、内容创作、装机硬件、iOS/小程序。
> 不追求大而全，只收「我真能用得上」的仓库。Star 数为 2026-12-31 核对值，仅作活跃度参考。

## 筛选原则

1. **能落地**：有明确使用场景，能对应到我正在做的项目或工作。
2. **还活着**：优先近期有更新、未归档的仓库；已归档的会单独标注。
3. **看许可证**：商用前先看 License，非商用协议的会标注。
4. **工具免费 ≠ 全免费**：AI 类工具大多要自备模型 API，成本在模型不在工具。

---

## 一、数据库 DBA

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [t8y2/dbx](https://github.com/t8y2/dbx) ⭐35.5k | 轻量跨平台数据库客户端，支持 100+ 数据库，带 AI/MCP/CLI | 我做 DTS 迁移的底座项目，国产库（达梦等）支持好，银行/医院场景对口 |
| [dbeaver/dbeaver](https://github.com/dbeaver/dbeaver) ⭐52.9k | 通用 SQL 客户端 | 兜底工具，什么库都能连，现场排障不用装一堆客户端 |
| [percona/percona-toolkit](https://github.com/percona/percona-toolkit) ⭐1.6k | MySQL 高级运维命令行工具集 | pt-online-schema-change、pt-query-digest 是 MySQL SOP 里的常客 |
| [bytebase/bytebase](https://github.com/bytebase/bytebase) ⭐14.8k | 数据库变更治理与权限管控 | 金融客户讲变更审批、SQL 审核时有现成方案可参考 |
| [nocodb/nocodb](https://github.com/nocodb/nocodb) ⭐65.9k | 自托管 Airtable 替代，多维表格 | 飞书多维表格的自托管备选，数据在自己手里 |

## 二、AI 短剧 / 漫剧 / 视频

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) ⭐26.0k | 短剧/漫剧工作台：无限画布、剧本分集、3D 分镜预演、角色资产跨集复用 | MIT 可商用，功能最全，真做短剧选它；有桌面客户端和 Docker |
| [chatfire-AI/huobao-drama](https://github.com/chatfire-AI/huobao-drama) ⭐18.8k | 一句话全自动生成短剧 | 出片最快，适合快速验证选题；注意 CC BY-NC-SA 非商用协议 |
| [ATH-MaaS/Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) ⭐31.2k | 主题输入自动写稿+配图+配音合成 | 不是剧情短剧，是解说类短视频；Apache-2.0，可本地免费跑 |
| [Forget-C/Jellyfish](https://github.com/Forget-C/Jellyfish) ⭐7.8k | 短剧分镜画布+角色一致性管理 | 更新勤，适合单人逐镜头打磨 |
| [waooAI/waoowaoo](https://github.com/waooAI/waoowaoo) ⭐15.2k | 工业级 AI 影视全流程平台 | 宣传强但仍偏预览，先观望，不急着投入 |

> 提醒：以上工具本身免费，成片质量和成本取决于接入的视频模型 API（Seedance / MiniMax H3 / Wan 等）。

## 三、AI 工具与自动化

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [langgenius/dify](https://github.com/langgenius/dify) ⭐164.0k | Agent 工作流 + RAG 平台，可自托管 | 给陪跑营/客户做 AI 应用交付的标准底座 |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) ⭐216.1k | 工作流自动化，400+ 集成，带 AI 节点 | 飞书、表格、通知类自动化不用再手写脚本串 |
| `ollama/ollama` ⭐192.0k | 本地跑大模型 | RTX 3050 本地部署 LLM 的最省事入口 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) ⭐162.6k | Ollama/OpenAI API 的聊天界面 | 本地模型配个好用界面，还能接 RAG |
| [openai/codex](https://github.com/openai/codex) ⭐140.8k | 终端里的编程 Agent | 外部编码 Agent 路线之一，和 TRAE 等工具互为备份 |

## 四、自托管与个人站点

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [halo-dev/halo](https://github.com/halo-dev/halo) ⭐40.9k | 开源建站/博客系统 | 我博客的底座，插件生态成熟 |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) ⭐96.1k | 自托管服务监控 | 一堆子域名和服务，挂了第一时间知道 |
| [immich-app/immich](https://github.com/immich-app/immich) ⭐124.9k | 自托管照片/视频管理 | 家庭照片库的开源方案，不依赖云相册 |
| [usememos/memos](https://github.com/usememos/memos) ⭐65.4k | 自托管碎片笔记 | 随手记、时间线式，数据自有 |

## 五、授权 SRC 资产梳理

> ⚠️ 仅用于 SRC 授权厂商名单内、或自有资产的梳理与验证。未授权目标不要扫。

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [shmilylty/OneForAll](https://github.com/shmilylty/OneForAll) ⭐10.2k | 子域名收集 | 已在测试机部署，厂商资产摸底第一步 |
| [projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder) ⭐15.1k | 被动子域名枚举 | 快且安静，和 OneForAll 互补 |
| [projectdiscovery/httpx](https://github.com/projectdiscovery/httpx) ⭐10.8k | HTTP 存活探测与指纹 | 资产清单清洗、筛活站 |
| [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) ⭐34.2k | YAML 模板漏洞扫描 | 只对授权目标、只跑验证类模板；报告必须手工复现 |
| [mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy) ⭐48.2k | 抓包改包代理 | Burp 的开源补充，脚本化处理流量方便 |

## 六、内容创作与音视频

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) ⭐219.8k | 音视频下载 | 素材收集的事实标准 |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) ⭐82.7k | 用 React 程序化做视频 | 批量出模板化视频（金句、榜单类） |
| [openai/whisper](https://github.com/openai/whisper) ⭐117.1k | 语音转文字 | 视频字幕、会议录音转写 |
| [facebookresearch/demucs](https://github.com/facebookresearch/demucs) ⭐10.5k | 人声/伴奏分离 | 已实测分离伴奏；注意仓库已归档，能用但不再更新 |

## 七、装机与硬件

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [LibreHardwareMonitor/LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) ⭐9.8k | 硬件温度/风扇/电压监控 | 装机工作台的硬件检测数据源 |
| [ventoy/Ventoy](https://github.com/ventoy/Ventoy) ⭐82.8k | 多系统启动 U 盘 | 一个 U 盘装所有系统镜像 |
| [pbatard/rufus](https://github.com/pbatard/rufus) ⭐38.9k | 启动盘制作 | Ventoy 不兼容时的兜底 |
| [ChrisTitusTech/winutil](https://github.com/ChrisTitusTech/winutil) ⭐69.4k | Windows 装机优化工具箱 | 新装系统批量装软件+优化，省手工 |

## 八、iOS 与小程序

| 仓库 | 用途 | 为什么适合我 |
|---|---|---|
| [altstoreio/AltStore](https://github.com/altstoreio/AltStore) ⭐15.5k | 非越狱 iOS 侧载 | 免费 Apple ID 签名装自研 IPA 的路线 |
| [dcloudio/uni-app](https://github.com/dcloudio/uni-app) ⭐41.7k | Vue 跨端框架（小程序/App/H5） | 一套代码多端，小程序项目复用 |

---

## 我的公开仓库

| 仓库 | 说明 |
|---|---|
| [wangzhenye2019/mysql-scripts](https://github.com/wangzhenye2019/mysql-scripts) | MySQL 自动化运维脚本 |
| [wangzhenye2019/utools-dba-toolbox](https://github.com/wangzhenye2019/utools-dba-toolbox) | DBA 工具箱 uTools 插件：SQL 格式化/方言互转/脱敏 + 215 条数据库脚本 |
| [wangzhenye2019/my-toolbox](https://github.com/wangzhenye2019/my-toolbox) | 日常运维脚本与自动化工具箱 |
| [wangzhenye2019/x79-xeon-driver-fix](https://github.com/wangzhenye2019/x79-xeon-driver-fix) | X79 + Xeon E5 v2 驱动修复 |
| [victorhkok/soundtrack-player](https://github.com/victorhkok/soundtrack-player) | 声轨播放器（二开项目，遵循上游许可证） |

---

*维护方式：用到才加，不好用就删。每季度清理一次失效/归档仓库。*
