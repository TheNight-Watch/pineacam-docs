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
| 加工具 | 在板上写一个控制 `<外设>` 的本地 HTTP 服务，注册成 CPM Harness 的自定义工具 |
| 连不上 | 帮我排查 CPM Harness 为什么连不上模型 |

## 运行

- 桌面：首页点 CPM Harness →「开始」。说「请只回答松果两个字」验证。
- 无界面：在安装目录（`ls -d /maixapp/apps/*harness*`）执行 `./o5-harness-rs --headless --config /root/o5_config.json`。
- `--selftest` 硬件自检；日志在安装目录下的 `.log` 文件。
- 同一时间只能运行一个 Harness 实例。

## 在 Harness 上开发：自定义工具

Harness 本身是成品（不开放源码，无头模式也只是不带界面的同一个程序）。你的代码通过**工具**接入：在配置的 `tools.custom` 里声明，o5 前台和后台模型都能直接调用。

- **HTTP 工具**：Harness 把模型生成的参数以 JSON POST 到你的 URL，响应正文回填给模型。控制舵机、读传感器、触发灯光，就在板上起一个本地服务（如 `http://127.0.0.1:8000/servo`），在里面用 MaixPy 操作外设。
- **MCP 工具**：接入 Streamable HTTP 的 MCP 服务（如 Home Assistant），启动时自动发现工具，模型里的名字是 `mcp_<服务名>_<工具名>`。

```json
{
  "tools": {
    "custom": {
      "http": [{
        "name": "set_servo",
        "description": "把舵机转到指定角度",
        "url": "http://127.0.0.1:8000/servo",
        "parameters": {
          "type": "object",
          "properties": {"angle": {"type": "integer", "minimum": 0, "maximum": 180}},
          "required": ["angle"]
        },
        "foreground": true,
        "background": false
      }],
      "mcp": [{
        "name": "homeassistant",
        "endpoint": "http://<地址>:8123/mcp",
        "headers": {"Authorization": "Bearer <token>"},
        "tools": ["get_state"]
      }]
    }
  }
}
```

| 字段 | 说明 |
|---|---|
| `name` | 1–64 位字母、数字、`_`、`-`；与内置工具重名时内置优先 |
| `parameters` | 对象类型的 JSON Schema |
| `foreground` / `background` | 是否给前台 o5 / 后台模型使用，默认都为 true；需要即时响应的动作放前台 |
| `headers` | 认证头，按字面值发送 |
| `timeoutSeconds` / `maxResultChars` | HTTP 超时（默认 15 秒）/ 返回正文上限（默认 4000 字符） |
| `mcp[].tools` | 导入的原始工具名；省略为全部，空数组为全部关闭 |

最多 64 个自定义工具。改完配置重启 Harness 生效，启动日志会列出被跳过的工具；MCP 只支持 Streamable HTTP。其他定制：`taskPrompt` / `systemPrompt` 改人设与任务，`foreground.voice` 换音色。
