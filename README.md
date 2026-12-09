<div align="center">

# WeCom AI Gateway — 企业微信智能协同与本地 API 网关

**轻量级纯原生桌面工作台 · 开箱即用 HTTP / SSE 本地接口 · 外部群零代码 SOP · Dify / Coze 无缝接入**

![Version](https://img.shields.io/badge/WeCom-5.0.13.6018-blue?style=flat-square)
![Memory](https://img.shields.io/badge/Memory-~60MB-success?style=flat-square)
![API](https://img.shields.io/badge/API-HTTP%20%2F%20SSE%20%2F%20Webhook-blueviolet?style=flat-square)
![Plugins](https://img.shields.io/badge/SDK-Python%20%7C%20Go%20%7C%20Node%20%7C%20Java%20%7C%20Rule-orange?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Windows%20%7C%20Docker-informational?style=flat-square)

[核心亮点](#-核心亮点) · [能力与接口清单](#-全量能力与接口清单57-项能力--18-项实时事件) · [快速接入示例](#-快速接入示例) · [插件与-ai-生态](#-零代码-sop-与多语言插件生态) · [获取体验](#-获取体验与商务合作)

</div>

---

## ✨ 为什么选择 WeCom AI Gateway？

传统企业微信集成方案往往面临三大痛点：**官方机器人仅限内部群、客户端内存占用动辄数 GB、业务系统与 AI 知识库对接成本高**。

**WeCom AI Gateway** 将轻量化原生桌面端与本地 REST API / SSE 实时事件流融为一体，无需繁琐配置，启动即可让你的 **Dify / Coze / FastGPT / ERP / CRM** 安全高效地具备企业微信协同能力。

```mermaid
flowchart LR
    A["AI 知识库 / 业务系统<br/>(Dify · Coze · ERP · CRM)"] <-->|"标准 HTTP REST / SSE / Webhook"| B["WeCom AI Gateway<br/>(本地安全协同网关 :18080)"]
    B <-->|"标准化安全通道"| C["企业微信桌面端<br/>(外部群 · 内部群 · 客户单聊)"]
```

---

## 🚀 核心亮点

- **⚡ 极致轻量原生工作台**：常驻内存仅约 **60 MB**，支持冷炭深色 / 暖纸浅色双主题切换，全天高负载运行依然流畅不卡顿。
- **🔌 单端即服务端（HTTP + SSE）**：启动即开启局域网标准 REST API 与 SSE 实时消息流（`/api/events/stream`），内置离线中文交互式接口文档（`/docs`），支持 `Bearer Token` 鉴权与 `Idempotency-Key` 写操作幂等去重。
- **🗣️ 人类可读中文实体名录**：内置本地名录映射（`/api/entities`），接口自动返回客户姓名、备注、企业简称/全称、群名称等中文信息，告别对着一串数字 ID 写代码。
- **🤖 外部群「零代码群管 SOP」**：内置开箱即用的群管引擎，无需写代码即可配置**进群欢迎语、退群预警、定时 Cron 播报、关键词/正则辅助应答、敏感词合规预警**。
- **🧩 6 种语言插件 SDK**：提供零代码 JSON 规则、**Python、Node.js、Go、Java、易语言**官方模板（全标准库零额外依赖），改完打包 `.zip` 即可热加载启用。
- **🏢 支持多工作区与私有化部署**：支持多实例工作区路由（`X-WeCom-Instance`），并提供 **Docker** 一键容器化部署方案，数据 100% 留在企业自有服务器。

---

## 📦 全量能力与接口清单（57 项能力 + 18 项实时事件）

<details open>
<summary><b>1. 基础服务、工作区与中文名录（点击展开/收起）</b></summary>

| 接口路径 | 方法 | 功能说明 |
| :--- | :--- | :--- |
| `/health` | `GET` | 服务健康检查与就绪状态 |
| `/api/status` | `GET` | 服务运行总览、在线工作区数量、SSE 连接数 |
| `/api/entities` | `GET` | 人类可读中文实体名录（支持按账号/客户/同事/群/标签筛选，全量不截断） |
| `/api/workspaces` | `GET` | 获取当前所有活跃企微工作区列表 |
| `/api/workspaces/active` | `POST` | 切换当前默认活跃工作区 |
| `/api/commands/capabilities` | `GET` | 获取全量 57 项能力中文目录与参数示例 |
| `/api/messages` | `GET` | 查询历史消息记录（支持分页与全量查询） |
| `/api/operations` | `GET` | 查询异步任务执行状态与结果 |

</details>

<details open>
<summary><b>2. 通讯录与只读查询接口（11 项）</b></summary>

| 能力标识 | 功能说明 |
| :--- | :--- |
| `getSelfInfo` | 获取当前登录账号姓名、企业简称与企业全称 |
| `getFriends` | 获取外部客户列表（含备注、企业信息等） |
| `getInnerContacts` | 获取企业内部同事通讯录列表 |
| `getUserInfo` | 获取指定联系人的完整详情 |
| `getRooms` | 获取全部群聊列表（内部群 & 外部客户群） |
| `getRoomInfo` | 获取指定群聊的详细资料与群公告 |
| `getRoomMembers` | 获取指定群聊的成员列表 |
| `getRoomMemberInfo` | 获取群成员在群内的昵称与详情 |
| `getLabels` | 获取企业客户标签分组与标签列表 |
| `getLabelMembers` | 获取指定标签下的全部客户列表 |
| `getUserChatRoute` | 查询指定联系人的单聊发送路由 |

</details>

<details open>
<summary><b>3. 全类型消息发送与云端素材接口（16 项）</b></summary>

| 能力标识 | 功能说明 |
| :--- | :--- |
| `sendText` | 发送文本消息（支持单聊与外部/内部群聊） |
| `sendAtText` | 群聊中 `@指定成员` 发送消息 |
| `sendAtAll` | 群聊中 `@全体成员` 发送重要通知 |
| `sendImage` / `sendFile` / `sendVideo` / `sendGif` | 发送本机图片、文档附件、视频与表情动图 |
| `sendVoice` | 发送语音消息（支持 Silk 云端素材） |
| `sendLocation` | 发送标准地理位置卡片 |
| `sendMiniProgram` | 发送微信小程序卡片（支持封面图、AppID、路径） |
| `sendFinder` | 发送微信视频号动态 / 直播间分享卡片 |
| `sendCdnImage` / `sendCdnVideo` / `sendCdnFile` | 零重复上传，直接转发云端媒体素材 |
| `uploadCdnImage` / `uploadCdnSilk` | 上传本机图片或语音素材至云端 |

</details>

<details open>
<summary><b>4. 客户管理、社群控制与 Webhook 实时事件（9 项控制 + 18 项事件）</b></summary>

- **客户与群管控制（9 项）**：`setRemark`（修改/清空客户备注）、`setContactLabels`（客户打标签/覆盖标签）、`createRoom`（创建外部客户群）、`setRoomName`（修改群名称）、`addRoomMembers`（邀请成员进群）、`kickRoomMembers`（移出群成员）、`startUserChat`（发起单聊会话）等。
- **实时推送事件（18 项，支持 SSE & Webhook）**：覆盖私聊消息、群聊消息、图片/文件/语音/名片/卡片消息、新人进群、成员退群、消息撤回、新好友申请、工作台快捷动作、定时 Cron 触发等全场景通知。

</details>

---

## 💻 快速接入示例

### 发送文本 / 群 `@` 消息（HTTP POST）

```bash
curl -X POST http://127.0.0.1:18080/wecom/sendAtText \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000" \
  -d '{
    "room_id": "R:100000000000001",
    "at_list": ["7881300000000001"],
    "content": "您好，您咨询的产品报价单已整理完毕，请查收！"
  }'
```

### 订阅实时消息流（SSE）

```python
import requests

with requests.get("http://127.0.0.1:18080/api/events/stream", stream=True) as resp:
    for line in resp.iter_lines(decode_unicode=True):
        if line and line.startswith("data:"):
            print("收到实时事件:", line[5:].strip())
```

> 更多完整示例请查看 [`openapi.yaml`](./openapi.yaml) 与 [`examples/quickstart.py`](./examples/quickstart.py)。

---

## 🧩 零代码 SOP 与多语言插件生态

不想写代码？或者想让团队后端快速接进现有系统？工作台内置标准插件中心，支持 **`.zip` 一键导入热启用**：

| 插件模式 | 适用人群 | 典型场景 |
| :--- | :--- | :--- |
| **零代码 JSON 规则** | 私域运营 / 社群主理人 | 外部群进群欢迎语、退群预警、定时播报、关键词回复、敏感词预警 |
| **Python / Node.js** | AI 应用开发者 | 30 行代码接入 **Dify / Coze / OpenAI / DeepSeek** 知识库 |
| **Go / Java** | 企业研发团队 | 高并发对接内部 **ERP / CRM / 工单系统** |
| **易语言** | 桌面应用开发者 | 快速接入全部 19 类事件与本地 REST API |

---

## 🔗 关联项目

- 👉 **需要个人微信（WeChat 4.2.1.11）接口网关？** 请移步姐妹项目：**[tifycloud/wechat-api](https://github.com/tifycloud/wechat-api)**

---

## 📩 获取体验与商务合作

本项目仓库仅公开标准化接口契约与接入示例，如需获取：
- **开箱即用桌面端测试体验包**（Windows / Docker）
- **Dify / Coze / 群管 SOP 插件完整模板**
- **企业级 SCRM 转化看板 / 私有化部署 / OEM 贴牌合作**

欢迎通过以下方式联系我们（请注明来意：`GitHub + 企微网关`）：

- **GitHub Issues**：欢迎在仓库提交需求与场景反馈
- **Telegram 交流群 / 体验获取**：[点击加入 WeCom AI Gateway Telegram 交流群](https://t.me/+zucnTWFQ7fQ4YmM1)（`https://t.me/+zucnTWFQ7fQ4YmM1`）

---

## 🛡️ 合规与免责声明

1. 本项目定位为**企业内部办公协同提效、AI 客服辅助与合法授权场景下的标准化接口网关**。
2. 严禁将相关能力用于垃圾营销、恶意骚扰、违规采集或任何违反国家法律法规及平台服务协议的行为。
3. 使用者应确保业务场景符合企业微信平台规范与数据隐私合规要求，因不当使用产生的后果由使用者自行承担。
