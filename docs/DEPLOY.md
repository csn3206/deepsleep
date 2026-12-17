# 部署手册（Windows Server 版）

> **只部署独立服务形态**：机器人是独立 Node 进程，通过 OneBot v11 WebSocket 连接 QQ 网关（推荐 SnowLuma，兼容 NapCat 等 OneBot v11 实现）。
> 更新只需重启 bot 进程，不动 QQ/网关进程。旧的 NapCat 进程内插件形态已停止维护。
>
> **能力范围**：DeepSleep 已移除后台长任务、Docker/远程沙箱与产物下载能力；远程执行层 `deepsleep-runner` 已停止维护并归档。部署只需要 Node.js、OpenCode 和 OneBot 网关，无需 Docker。

## 0. 前置检查

```powershell
[System.Environment]::OSVersion.Version   # 10.0.x
(Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB   # 建议 >= 8G
Get-PSDrive C | Select-Object Free       # 建议 >= 30G
```

## 1. 基础环境

```powershell
# Node 22 LTS（winget；没有 winget 就去 https://nodejs.org 下 LTS 安装包）
winget install OpenJS.NodeJS.LTS --version 22.15.0 -e --accept-source-agreements --accept-package-agreements
# 装完重开 PowerShell
npm i -g pnpm

# Git
winget install Git.Git -e --accept-source-agreements --accept-package-agreements
```

【验证】
```powershell
node --version      # v22.x+
pnpm --version
```

## 2. host opencode（上层，常驻）

必须使用 **OpenCode 2.1.4**，安装包为 `@opencode/cli`：

```powershell
npm i -g @opencode/cli@2.1.4
opencode --version   # 必须为 2.1.4
```

**模型**：默认 host 模型为 OpenCode Zen 免费模型 `opencode/deepseek-v4.1-flash-free`，vision 模型为 `opencode/mimo-v2.6-flash-free`，**无需任何登录/密钥**
（opencode 对 zen 免费模型内置 `apiKey: "public"`，开箱即用）。服务会给每个工作区自动写入默认模型；配置加载会自动迁移已知旧模型 ID，旧 session 若仍存弃用模型则执行 `/reset` 重建。
想换更强的付费模型才需要 `opencode auth login`（选 OpenCode Zen 或其他 provider）。

先验证免费模型可用：

```powershell
opencode run --model opencode/deepseek-v4.1-flash-free "只回复两个字：你好"
# 期望输出"你好"。失败说明网络到不了 opencode.ai，先解决网络。
```

用计划任务常驻（密码换成强密码）。**必须显式设置密码并同步第 8 节的 `opencodePassword`**：2.1.4 前台 serve 未设密码会随机生成，导致机器人无法连接。优先使用 `OPENCODE_PASSWORD`；旧 `OPENCODE_SERVER_PASSWORD` 仍兼容，但新部署不要再用。

```powershell
$env:OPENCODE_PASSWORD = 'CHANGE_ME_STRONG_PASSWORD'
Start-Process -WindowStyle Hidden -FilePath "cmd.exe" -ArgumentList '/c "set OPENCODE_PASSWORD=CHANGE_ME_STRONG_PASSWORD&& opencode serve --hostname 127.0.0.1 --port 4096 > C:\qqbot\opencode-serve.log 2>&1"'

# 开机自启
schtasks /create /tn "opencode-serve" /sc onlogon /rl highest /f `
  /tr "cmd /c set OPENCODE_PASSWORD=CHANGE_ME_STRONG_PASSWORD&& opencode serve --hostname 127.0.0.1 --port 4096 > C:\qqbot\opencode-serve.log 2>&1"
```

【验证】
```powershell
curl.exe -s -u opencode:CHANGE_ME_STRONG_PASSWORD http://127.0.0.1:4096/api/info
# 也可检查 /api/session/active；期望返回 JSON。401=密码不对；连不上=服务没起，看 C:\qqbot\opencode-serve.log
```

## 3. 构建服务

```powershell
mkdir C:\qqbot; cd C:\qqbot
git clone https://github.com/csn3206/deepsleep.git
cd deepsleep
# 旧仓库名 napcat-plugin-qqbot 已改为 deepsleep（GitHub 旧链接自动跳转）；
# 已有部署把代码目录换成 deepsleep 即可，dist-service 与数据目录契约不变
npm ci
npm run typecheck
npm run build
```

【验证】`ls dist-service` 有 `index.mjs`、`app.mjs`、`sql-wasm.wasm`。

## 4. QQ 网关：SnowLuma（替代 NapCat）

SnowLuma 是第三方 OneBot v11 协议端：把桌面 QQ 的原生会话桥接成 OneBot v11（动作 + 事件），多个 QQ 号可并行。本服务只通过 OneBot 协议对接，**不包含也不分发其代码**。

> **许可注意**：SnowLuma 是**源码可见、非 OSI 开源**项目（学习/非商业自托管可用；商业使用、公开发布修改版或衍生版需其书面授权）。使用前请阅读其 `LICENSE` / `EULA.md`。

- 项目与 Releases：https://github.com/SnowLuma/SnowLuma （下载 `win-x64` 包；完整版自带 Node，Lite 版需 Node.js ≥22）
- 默认端口：**WebUI 5099** / OneBot HTTP 3000 / **OneBot WebSocket 3001**
- 官方部署文档：https://snowluma.github.io/zh/docs/guide/deploy
- 与 NapCat 的关系：两者都输出 OneBot v11，本服务的 `onebotUrl`/`onebotToken` 配置方式不变；迁移见 7b 节

## 5. 安装 QQ 桌面版

- 安装官方 Windows 桌面版 QQ（NT 架构），能正常打开 `QQ.exe`
- 机器人建议用**小号**；`QQ 版本 - SnowLuma hook` 需要版本匹配，QQ 自动升级后若 hook 失效，等 SnowLuma 更新或回退 QQ 版本（见其 README/WebUI 版本说明）
- **SnowLuma 必须与 QQ 用同一个 Windows 用户运行、权限保持一致**，否则 hook 注入失败

## 6. 部署并登录 SnowLuma

```powershell
# 1) 下载 win-x64 发行包（完整版或 Lite 版）并解压到固定目录
mkdir C:\SnowLuma
# 把 SnowLuma-<TAG>-win-x64.zip 解压到 C:\SnowLuma（或 tar -xzf *.tar.gz -C C:\SnowLuma）

# 2) 启动 QQ（先开 QQ 或先开 SnowLuma 都行，它会自动探测并注入 QQ.exe）
# 3) 启动 SnowLuma
cd C:\SnowLuma
.\launcher.bat
```

- 首次启动（全新数据目录）控制台会输出**一次性管理员密码**，用它登录 http://127.0.0.1:5099/
- 登录**只支持扫码**：在 QQ 窗口用手机 QQ 扫码登录机器人小号
- 数据目录下的配置：`config/onebot.json`（全局默认）、`config/onebot_<uin>.json`（每账号）、`config/runtime.json`（WebUI 端口/hookAutoLoad 等）
- 常驻：用计划任务/服务把 `launcher.bat`（或 `node index.mjs`）设为开机自启，与 QQ 同用户运行

【验证】WebUI 显示账号在线；控制台无 hook 注入错误；`127.0.0.1:3001` 有 WS 监听。

## 7. 配置 OneBot 并部署机器人服务

**SnowLuma 侧**（WebUI → OneBot 配置，或直接改 `config/onebot_<uin>.json`）：
- 正向 **WebSocket 服务器**：`127.0.0.1:3001`，`accessToken` 设一个强随机串
- 鉴权：`Authorization: Bearer <token>`（也支持 `?access_token=`）；HTTP 与 WS 可能是不同 token
- 只在本机访问时保持回环；不要把 5099/3000/3001 裸暴露公网

```powershell
mkdir C:\qqbot-svc
xcopy /E /I C:\qqbot\deepsleep\dist-service C:\qqbot-svc
```

**服务侧**（`C:\qqbot-svc\data\config.json`，首次运行自动生成）：
- `onebotUrl`：`ws://127.0.0.1:3001`
- `onebotToken`：上一步 SnowLuma 里设的 WS token

```powershell
# 前台测试一次（Ctrl+C 退出）
cd C:\qqbot-svc; node index.mjs

# 常驻（计划任务，开机自启）
schtasks /create /tn "qqbot-svc" /sc onlogon /rl highest /f `
  /tr "cmd /c cd /d C:\qqbot-svc && node index.mjs > C:\qqbot-svc\svc.log 2>&1"
```

【验证】`Get-Content C:\qqbot-svc\svc.log -Tail 5` 看到 `启动完成 ... (在线)` 与 `OneBot WS 已连接`；群里 @机器人 有回复。

## 7c. 上下文大版本升级前：Compact 所有 Session

涉及对话上下文组装方式的版本升级（例如批量窗口、梦境复用上下文等），建议在**停掉机器人服务后、启动新版本前**把所有托管 Session Compact 一次，让摘要接管旧上下文，避免新旧两套上下文语义混在一起。

```powershell
# Windows（data 目录按实际路径；opencode serve 保持运行）
$env:QQBOT_DATA='C:\qqbot-svc\data'
node scripts\compact-all.mjs

# Linux
QQBOT_DATA=/opt/deepsleep/data node scripts/compact-all.mjs
```

- 脚本读取 `data/sessions.json`，逐个调 `POST /api/session/:id/compact`，并等到 compaction 完成；不会修改 MEMORY.md、不会删除对话数据
- 需要 `data/config.json` 里的 `opencodeUrl`/`opencodePassword` 正确，且 `opencode serve` 在线；超时可用 `--timeout 300` 调大
- 有失败项会返回非 0，检查 OpenCode 后重跑即可；全部成功后启动新版本服务

## 7b. 从旧部署迁移

- **从 NapCat 网关迁移**：SnowLuma 和 NapCat 都是 OneBot v11，默认 WS 端口都是 3001。装好 SnowLuma、配好同端口和 token 后，服务配置 `onebotUrl`/`onebotToken` 可以不变；消息库、会话数据都在服务自己的数据目录里，无需迁移。
- **从旧的 NapCat 进程内插件模式迁移**：插件形态已停止维护（`src/index.ts` 已删除）。把旧插件数据目录（`C:\napcat-data\config\plugins\deepsleep\`）下的 `messages`、`sessions.json`、`users.json`、`workspaces` 拷到 `C:\qqbot-svc\data\`，配置按第 8 节合并即可（旧的 `tasks.json` 与 Docker/任务相关配置已不再使用，可忽略或删除）。

## 8. 配置服务

编辑 `C:\qqbot-svc\data\config.json`（首次运行自动生成）：

```json
{
  "botName": "DeepSleep",
  "botNameEn": "",
  "ownerQqs": "",
  "hostModel": "opencode/deepseek-v4.1-flash-free",
  "visionModel": "opencode/mimo-v2.6-flash-free",
  "opencodeUrl": "http://127.0.0.1:4096",
  "opencodePassword": "CHANGE_ME_STRONG_PASSWORD",
  "mcpPort": 5100,
  "mcpHost": "127.0.0.1",
  "mcpToken": "CHANGE_ME_MCP_TOKEN",
  "mcpUrl": "http://127.0.0.1:5100/mcp",
  "contextMessageCount": 15,
  "replyDelayMinMs": 1200,
  "replyDelayMaxMs": 3000,
  "maxLinesPerReply": 4,
  "panelEnabled": true,
  "panelHost": "127.0.0.1",
  "panelPort": 5101,
  "panelToken": "CHANGE_ME_PANEL_TOKEN",
  "dreamMemoryEnabled": true,
  "dreamMemoryWindowStartHour": 2,
  "dreamMemoryWindowStartMinute": 0,
  "dreamMemoryWindowEndHour": 5,
  "dreamMemoryWindowEndMinute": 0,
  "dreamMemoryIdleMinutes": 30,
  "dreamMaxTranscriptChars": 120000,
  "dreamMemoryMaxChars": 8000
}
```

- `hostModel`：host 层每个工作区的默认模型，默认 `opencode/deepseek-v4.1-flash-free`；已知旧模型 ID 会在配置加载时自动迁移，旧 session 存了弃用模型则 `/reset`
- `visionModel`：视觉桥接 subagent（vision-bridge）用的识图模型，默认 `opencode/mimo-v2.6-flash-free`。图片消息会下载到工作目录 `inbox/`，由纯文本主模型通过 **subagent** 工具调桥接代理读图，**不是**直接切换主模型
- 工作区 opencode.json 使用 `agents` + `system`、`mcp.servers` 和 `codemode: false`。MCP 共 18 个工具，模型可见名带 `qqbot_` 前缀（如 `qqbot_send_message`（支持 `reply_to_qq` + `reply_to_text` 引用解析）、`qqbot_list_stickers`/`qqbot_send_sticker`（收藏表情包）、`qqbot_query_chat_log`、`qqbot_list_my_groups`/`qqbot_query_group_chat`/`qqbot_get_group_memory`），MCP 服务注册名不变
- `mcpHost`：MCP 服务绑定地址，默认 `127.0.0.1`（回环）。**服务器有公网 IP 直绑网卡时切勿改成 0.0.0.0**；仅本机 OpenCode 访问时保持回环即可
- `opencodePassword` 必须等于第 2 步显式设置的 `OPENCODE_PASSWORD`，不能为空或写成可选项
- `replyDelayMinMs` / `replyDelayMaxMs` 默认 `1200` / `3000` 毫秒（发送间隔，模拟真人打字），`maxLinesPerReply` 默认 `4`
- `panelEnabled` / `panelHost` / `panelPort` / `panelToken`：控制面板（见 8.1 节）。默认开启、只绑 `127.0.0.1:5101`；**远程访问必须设 `panelToken`**
- `dreamMemoryEnabled` / `dreamMemoryWindowStartHour` / `dreamMemoryWindowStartMinute` / `dreamMemoryWindowEndHour` / `dreamMemoryWindowEndMinute` / `dreamMemoryIdleMinutes`：梦境记忆（见 8.2 节）。默认窗口 02:00–05:00（服务器本地时区），窗口内按群随机挑时间，群内 30 分钟无新消息才整理；到 05:00 强制整理。`dreamMaxTranscriptChars` 限单次喂入的聊天记录字符数，`dreamMemoryMaxChars` 限 MEMORY.md 目标字数
- 改完重启机器人服务生效

## 8.1 控制面板（推荐开启）

机器人进程内置 WebUI 控制面板，部署完即可用：

- 本机直接打开 <http://127.0.0.1:5101/>（服务器上则用 SSH 隧道：`ssh -N -L 5101:127.0.0.1:5101 <用户>@<服务器IP>`，再在本机浏览器打开同一地址）
- `panelToken` 非空时，页面会提示输入 token（也能用 `http://127.0.0.1:5101/?token=xxx` 直接进）
- 功能：表单改全部配置（写回 config.json，部分字段提示需重启）、看所有群/私聊会话与 Session 状态、打开某个会话看 OpenCode 对话/QQ 消息记录/工作区文件、执行 `/reset`、`/abort`、以机器人身份发 QQ 消息、把文字作为 prompt 直接发给 Agent
- **表情看图**：群友发的收藏/商城表情也会处理——主模型是多模态时图片作为对话附件直接给它看；纯文本主模型则落工作区 inbox 走 vision-bridge；想确认收藏表情长什么样，可用 `qqbot_get_sticker_image` 保存到 inbox 后查看。
- **表情两套**：内置小黄脸（CQ face）和收藏表情（MCP）是两套东西。提示词会自动注入内置表情表和所有已启用收藏表情；收藏表情需要在面板里同步、打标、启用后才会出现，未启用的不会注入。
- **联网搜索**：OpenCode 内置 `websearch` 需要搜索 provider（Exa/Firecrawl/Parallel/Tavily/TinyFish 的 API Key，或 OpenCode Console 托管搜索）；服务进程没配 provider 时会报 ProviderRequired/Disabled，这不是权限问题。未配置时模型可改用 MCP `qqbot_web_search` 做零配置搜索（DuckDuckGo，Bing 兜底），再 webfetch 读正文。
- **权限确认**：OpenCode V2 在模型首次使用搜索/联网等工具时会发权限请求（TUI 里是弹窗）。服务形态默认自动批准：workspace 配置的 `permission: 'allow'` 提前放行 + `permission.asked` 事件自动回复；面板「权限与安全」组可关（`autoApprovePermissions`）或改成只批一次（`permissionAutoReply=once`）。关闭后服务端不会回应，会话可能一直等待，谨慎操作。
- **回复长度/条数**：`normalCharsPerMessage`（默认 20 字）写进人格提示词，普通对话单条尽量不超过；`maxCharsPerMessage`（默认 200 字）与 `maxLinesPerReply`（默认 4 条）是提醒阈值——超出不会拦截发送，消息照发，但 MCP 会在工具结果里返回警告，让模型自己收尾/精简；如果这一轮同时在回复多个人（pending >= 2），条数警告会自动跳过，方便逐人回复。人格提示词保留拟人化分条，但不再强制每条都拆，模型按内容自由选择 1 到 4 条。
- **定时提醒**：Agent 可以自己设倒计时（`qqbot_set_reminder`）。默认 `reminderMode=agent`：到点系统只把提醒内容交给模型、由它结合上下文处理；模型没调用发送工具就不发（不再兜底）；改成 `static` 则直接发固定文案。数据存 `data/reminders.json`，服务重启后仍会补发过期提醒。面板「定时提醒」组可开关、调检查间隔/单会话上限/最大天数。注意：它不是 cron 定时任务，只支持“从现在起 N 分钟后”的相对倒计时。
- **戳一戳**：别人拍机器人时，桥接把 `[戳一戳]` 当作一条消息交给模型，模型自行决定回话/回拍/不理；可在面板「消息与回复」组调 `pokeReplyCooldownSec` 防止连环唤醒。
- **主动等待**：模型可用 `qqbot_wait_for_messages` 在回合内等待群友说完或等后续，避免把一条没说完的话拆成两个回合判断。
- **旧版语境自动回复**：`groupContextBatchEnabled=false` 时才启用；被戳后 `pokeFollowUpSec` 秒内戳你的人发消息、或机器人发消息后 `botReplyWindowSec` 秒内有人接话，会直接交给主模型判断要不要回；冷却 `contextReplyCooldownSec`，每小时总次数受 `proactiveMaxPerHour` 限制。这些旧参数已不在控制面板显示，需要时手工编辑 config.json。
- **旧版主动参与**：当前默认由群聊批量窗口接管（见上）；把 `groupContextBatchEnabled=false` 才回退到旧版判官链路；旧判官参数已从控制面板移除，需要时手工编辑 config.json。推荐给配置好的机器接本地小模型：Ollama 拉一个 0.6B 级模型（如 `ollama pull qwen3:0.6b`），`proactiveJudgeBaseUrl=http://127.0.0.1:11434/v1`、`proactiveJudgeModel=qwen3:0.6b`、`proactiveJudgeMode=auto`；llama.cpp server 的 `/v1` 同样可用。跑不动 0.6B 的机器把 `proactiveJudgeModel` 留空即可，自动使用零依赖启发式规则（问句/求助/提到机器人等加权），不会报错。节流参数：最少新消息数、冷却秒数、每小时上限、候选概率，默认 3 条/180s/6 次每小时。
- **语音发送方式**：如果 OneBot 走 WS 连的是**远端** SnowLuma/网关，本地文件路径在远端读不到，语音会发不出去。默认 `voiceSendBase64=true`，TTS 音频以 `base64://` 内联进 `record` 段发送，远端/本机都可用；只有网关和机器人同机且网关不支持 base64 时，才把它关掉走本地文件路径。
- **语音（TTS / 语音转文字）**：面板「语音」组填入 MiMo API Key（`ttsApiKey`，来自 MiMo 开放平台）并打开 `ttsEnabled`；默认地址 `https://api.xiaomimimo.com/v1`、模型 `mimo-v2.5-tts-voicedesign`（任意音色描述，不支持唱歌）；想唱歌把模型换成/让 `send_voice` 带 `sing=true` 使用 `mimo-v2.5-tts` 预置音色（`ttsPresetVoice`），歌词必须完整。配置好后 Agent 可用 `qqbot_send_voice` 发语音、`qqbot_send_voice(sing=true)` 唱歌、用 `qqbot_set_voice` 给每个群设定普通说话音色（存在 `data/voices.json`）。入站语音默认尝试让网关做 QQ 语音转文字（SnowLuma `fetch_ptt_text`），失败则上下文里显示 `[语音]`；可用 `voiceAsrEnabled` 关闭。语音发送依赖网关（SnowLuma）把本地音频转成 QQ 所需的 silk 格式，网关需与机器人服务在同一台机器（`record` 传的是本地路径）。
- **模型（「模型」页）**：直接读 OpenCode 的 `/api/model` 动态目录，免费模型（provider `opencode`、cost 全 0）标「免费」并排在前面；模型列表会随 OpenCode 更新/下架，**免费模型失效时刷新页面选一个新免费模型即可**。
  - 「切换到所有 Session」= 更新默认配置 + 逐会话调用 `POST /api/session/:id/model`，**保留已有对话上下文**，不会清空会话；之后新建会话也用新默认模型
  - 识图模型（vision-bridge 子代理）只在**主模型没有声明图片输入能力**时启用；主模型本身是多模态（`/api/model` 的 capabilities 含 image）时会直接读图，vision-bridge 不注册、识图模型设置会被拒绝。识图模型切换只更新配置和工作区，不改已有会话
  - 如果 OpenCode 不在线/插件未就绪，模型页会提示读取目录失败，先恢复 OpenCode 再操作
- **收藏表情（「表情」页）**：点「同步收藏表情」从当前 QQ 拉取收藏夹里的自定义表情（带预览图）；点任一表情即可编辑描述/合集/分类并启用；顶部「多选」可一次框选多个表情「新建合集/归入合集」或批量启停（表情商店下载的包建议归成同一合集，用合集总开关管理整组）。合集也可以删除：删除只是解散合集，里面的表情回到未分组、描述/启用状态保留。启用后 Agent 才能用。QQ 原始描述可能为空/不准（`[动画表情]` 之类的占位不会自动当标签），**未打标的表情绝不会暴露给 Agent**；Agent 工具里显示「合集:描述」，不同合集的同名表情可区分。数据存在 `data/stickers.json`，重复同步保留标签/合集/启用状态
- **安全**：默认只绑回环；不要把 `panelHost` 改成 `0.0.0.0` 直接暴露公网。SSH 隧道/反代场景请务必设置 `panelToken`（面板能看到配置里的密钥，也能改配置）

【验证】`curl.exe -s -o NUL -w "%{http_code}" http://127.0.0.1:5101/api/status`：设了 token 返回 401 属正常；页面 `http://127.0.0.1:5101/` 返回 200。

## 8.2 梦境记忆（默认已开启）

每个工作区有一个 `MEMORY.md` 作为长期记忆，通过 workspace `opencode.json` 的 `instructions` 注入，不再让 session 上下文无限增长。每天在 02:00–05:00 窗口（本地时间）：

1. `fork` 原 session（继承上下文，不动原 session）
2. 把最近 24 小时群聊记录喂给梦境会话，让它读取旧 MEMORY.md 并写出 `MEMORY.new.md`
3. 校验后备份旧记忆（`MEMORY.md.bak`）→ 原子替换 MEMORY.md
4. 删除临时梦境会话
5. `compact` 原 session（摘要接管旧上下文，并让新 instructions 生效）

- 服务进程需要跑着；窗口结束（05:00）后 3 小时内重启也会补跑，错过则等第二天
- 失败不会破坏旧记忆（不动 MEMORY.md、不 compact），原因记录在数据目录 `dream.json` 与面板会话详情「梦境记忆」卡片
- 面板「会话详情 → 梦境记忆」有「立即整理」按钮可手动触发；工作区文件标签可直接查看 MEMORY.md
- **instructions 是 session 级快照**：手动改 MEMORY.md 对已存在 session 不会立即生效，需 compact（或 /reset 重建、或等下一次梦境整理）

【验证】面板打开任一有 session 的群会话 → 「梦境记忆」卡片应显示上次整理时间/记忆字数/是否已压缩；点击「立即整理」后 1-3 分钟出现结果，工作区文件中 MEMORY.md 内容被更新。

## 9. 部署完成检查单

- [ ] `opencode --version` 为 2.1.4
- [ ] `curl.exe -u opencode:PASS http://127.0.0.1:4096/api/info` 返回 200（也可用 `/api/session/active`）
- [ ] 控制面板 `http://127.0.0.1:5101/` 可打开，能列出会话、保存一次配置（设置了 panelToken 时记得带上）
- [ ] 群会话工作区已有 `MEMORY.md`，面板会话详情「梦境记忆」卡片存在（可点一次「立即整理」验证端到端）
- [ ] 面板「表情」页能同步出收藏表情，至少打标并启用 1 个（之后可让 Agent 发一次验证）
- [ ] `curl.exe -s -X POST -H "authorization: Bearer MCP_TOKEN" -H "content-type: application/json" -d '{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-03-26\",\"capabilities\":{},\"clientInfo\":{\"name\":\"c\",\"version\":\"1\"}}}' http://127.0.0.1:5100/mcp` 返回 JSON（不是 401/404）
- [ ] QQ 在线，机器人在测试群里
- [ ] 日志有 `[qqbot] 初始化完成`

全部打勾后即可开始实际群聊验证。

## 常见问题

### 风控与下线（必读）

SnowLuma 采用 hook 注入桌面 QQ 的方式，客户端行为与正常 QQ 一致，风险面通常比 headless shell 小，但仍受腾讯风控约束：

- 机器人用**小号**；分句限速（本服务的随机间隔/合并逻辑）仍是第一道防线
- 群内少发链接（链接是重点审查对象），不要用机器人号加来源不明的群
- 被踢下线后重新扫码登录即可；本服务的会话状态都在自己数据目录，不受影响
- SnowLuma hook 与 QQ 版本强相关：QQ 自动升级后 hook 可能失效，等 SnowLuma 更新或回退 QQ 版本
- 更细的风控/部署说明以 SnowLuma 官方文档与其用户群为准

### 其他

| 现象 | 排查 |
|---|---|
| 服务连不上网关 | 检查 SnowLuma WebUI 的 OneBot WebSocket 配置（127.0.0.1:3001 + token 与 config.json 一致）；服务日志看 WS 连接错误 |
| SnowLuma hook 注入失败 | 确认 SnowLuma 与 QQ 同一 Windows 用户/权限；QQ 版本是否在 SnowLuma 支持范围；看 WebUI/控制台日志 |
| 服务启动报 MCP 端口占用 | 5100 被占：配置里的 `mcpPort` 与 `mcpUrl` 一起改 |
| @机器人没反应 | 看日志 opencode 请求报错：401=密码不对；ECONNREFUSED=serve 没起；没报错但没回复=模型问题，手动跑 `opencode run --model opencode/deepseek-v4.1-flash-free "hi"` 排查 |
| zen 免费模型报 "usage limit reached" | 免费模型有额度限制（几小时重置），密集测试时悠着点；或 `opencode auth login` 登录 zen 账号提额/换付费模型 |
| 服务器重启后全挂了 | 计划任务（opencode-serve / SnowLuma / qqbot-svc）是否都建成 onlogon；服务器需自动登录或改任务为不管登录与否都运行 |
