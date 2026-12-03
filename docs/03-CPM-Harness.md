# CPM Harness

板上运行的智能体，专为 MiniCPM-o 5 打造：前台 o5 实时看、听、说，遇到多步任务通过 Function Call 委派给后台模型，后台调用工具后交回前台口播。通过 OTA 安装，首页图标为 **CPM Harness**。

```text
              +-------------------------+
              |  Natural-language task  |
              +------------+------------+
                           |
                           v
+------------ CPM Harness (on PineaCam) -------------+
|                                                    |
|  Foreground: MiniCPM-o 5  (see / hear / speak)     |
|       |  multi-step task                           |
|       v                                            |
|  Background model --> tools --> result --> speak   |
|                                                    |
|  Memory (SQLite)        Echo cancellation          |
+--------------------------+-------------------------+
                           |
        +--------+---------+---------+----------+
        v        v         v         v          v
     Camera   Mic/Spk   Screen   Model API   Network
```

## 配置

板上 `/root/o5_config.json`，标准 JSON。改之前先在首页退出 Harness，否则退出时会写回旧设置。

最小配置：

```json
{
  "version": 1,
  "foreground": {
    "endpoint": "wss://api.modelbest.cn/v1/realtime?model=minicpm-o5-realtime",
    "apiKey": "<MAP 个人 API Key>",
    "protocolVersion": "5",
    "mode": "audio",
    "tlsInsecureSkipVerify": false
  },
  "asr": { "enabled": false }
}
```

- 前台只支持 MiniCPM-o 5；`protocolVersion` 必须是 `"5"`（默认 `"auto"` 会退回 v4）。
- `asr` 默认指向一个参赛者用不了的服务，需要关闭。
- `endpoint` 不用带 `mode`，程序会按当前模式补上；`mode` 为 `audio` 或 `omni`（带画面）。

| 字段 | 说明 |
|---|---|
| `foreground.voice` | 内置 `ref_minicpm_signature_fix`、`en-female`、`en-male`、`zh-female-bright`、`zh-female-calm`、`zh-male-deep`、`zh-male-young`，写作 `builtin:<名字>`；也可填板上 WAV 路径 |
| `foreground.taskPrompt` | 人设与任务说明 |
| `foreground.autoStartSession` | 进入应用后自动开始 |
| `background.enabled` / `endpoint` / `apiKey` / `model` | 后台委派。任意支持 Function Call 的 OpenAI 兼容服务，`endpoint` 填到 `/v1` |
| `background.systemPrompt` | 后台提示词 |
| `tools.tavilyApiKey` / `serperApiKey` / `braveApiKey` | 网页搜索（可选，没有时尝试免费通道） |
| `tools.amapApiKey` | 高德 Web 服务 Key，开启地图工具 |
| `foregroundMemory.enabled` / `database` / `prewarm` / `switchTokens` | 前台记忆：对话写入板上 SQLite，跨会话检索；上下文满时预热新会话无缝交接 |
| `audio.outputVolume` | 0–100，回声明显时调低（建议从 14 开始） |
| `log.level` | `debug` / `info` / `warn` / `error` |

后台可用工具：`get_current_time`、`web_search`、`read_web`、`calculate`、`map_search`（需高德 Key）。前台开启记忆后可用 `retrieve_memory`。

## 让 AI 导入 Key

先把 Key 放进电脑的环境变量（`export MODELBEST_API_KEY=...`），然后对 AI 说：

| 场景 | 对 AI 说 |
|---|---|
| 首次配置 | 把环境变量 `MODELBEST_API_KEY` 导入松果CAM 上的 CPM Harness，按 docs/03-CPM-Harness.md 的最小配置写好 |
| 开启后台 | 给 CPM Harness 开启后台委派，用 `<服务地址>` 的 `<模型 ID>`，Key 在环境变量 `BACKGROUND_API_KEY` |
| 改人设 / 音色 / 模式 | 把 CPM Harness 改成 `<人设>`，音色 `<名字>`，模式 `<audio / omni>` |
| 连不上 | 帮我排查 CPM Harness 为什么连不上模型 |

## 运行

- 桌面：首页点 CPM Harness →「开始」。说「请只回答松果两个字」验证。
- 无界面：在安装目录（`ls -d /maixapp/apps/*harness*`）执行 `./o5-harness-rs --headless --config /root/o5_config.json`。
- `--selftest` 硬件自检；日志在安装目录下的 `.log` 文件。
- 同一时间只能运行一个 Harness 实例。

## 扩展

改 `taskPrompt` / `systemPrompt`、换音色、把 `background.endpoint` 指向你自己的 OpenAI 兼容服务并在其中实现工具。Harness 以成品形式提供，不开放源码。控制板上外设的接口：待补充。
