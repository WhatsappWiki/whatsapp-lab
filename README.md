# WhatsApp Lab

[在线 Demo](https://whatisaihelp.org)

WhatsApp Lab 是一个用于管理 WhatsApp 账号、会话和消息的工作区。除了浏览器界面，它还提供外部 WebSocket API，方便其他应用连接工作区、发送消息并接收实时事件。

本仓库提供外部 API 的接入文档和客户端示例。使用示例需要一个可访问的 WhatsApp Lab 服务和工作区登录账号。登录后可使用已有 WhatsApp 账号，也可通过支持注册的 Lab 服务创建账号。

## 功能

- **账号与工作区**：管理多个 WhatsApp 账号，查看账号状态并控制上线、下线；工作区用户只能访问其有权使用的资源。
- **WhatsApp 账号注册**：检查手机号码、请求验证码并提交注册。注册成功后可在工作区账号列表选用新账号。
- **账号导入**：支持 Android 五段号、六段号和 iOS JSONL，可先逐行校验，再确认导入。
- **资料与动态**：支持设置头像、修改显示名称，以及发布具有指定可见范围的文字、图片和视频动态。
- **聊天与消息**：查看联系人和群聊，向联系人、群聊或经过查询的号码发送消息，并接收来信、发送状态和已读事件。
- **多种内容**：API 支持文本、媒体、位置、联系人、投票、日程和链接等内容。实际可发送的类型以账号能力及操作结果为准。
- **媒体与事件**：通过 WebSocket 上传、下载媒体；连接中断后，可按账号游标补收保留期内的事件。
- **浏览器工作区**：通过网页使用账号、聊天和群组等功能；外部应用可通过 WebSocket 接入消息能力。

## 本地 HTML Demo

将 [HTML Demo](message-demo.html) 下载到本地，用浏览器直接打开。页面内嵌 OPAQUE 模块，无需单独安装前端依赖。使用前请准备可访问的 Lab 服务和工作区登录账号。

1. 输入 Lab 外部 WebSocket 地址、工作区用户名和密码，连接并登录。
2. 选择已有 WhatsApp 账号，也可[注册](#在-html-demo-中注册)或[导入账号](#whatsapp-账号导入)。需要收发消息时，选择该账号并点击「上线」。
3. 选择联系人、单聊会话或群聊，也可以直接输入手机号，填写内容后发送。首次发送到手机号时，服务端会先同步。
4. 展开「资料与动态」，可选填设备记录 UUID，再对在线账号修改显示名称、上传头像，或选择可见范围后发布动态。
5. 在页面查看本次连接收到的消息、操作结果以及 JSON 请求、响应和事件。

Demo 提供下文列出的 17 种消息内容类型。选择「单聊」可列出会话并查看本次连接收到的事件。可以从列表选择已有单聊，也可以点「新建聊天」填写手机号。页面不提供完整的单聊历史。直接打开文件时会预填测试地址，可改为自己的服务地址；远程服务使用 `wss://`。

## 控制面 WebSocket API v1

本 API 使用工作区账号登录。登录后可注册和查询 WhatsApp 账号、控制上下线、编辑资料、发布动态、向单聊和群聊发送消息、上传和下载媒体、接收消息及状态通知，并标记来信已读。

- [连接与报文](#连接与报文)
- [认证与会话](#认证与会话)
- [账号与操作](#账号与操作)
- [WhatsApp 账号注册](#whatsapp-账号注册)
- [WhatsApp 账号导入](#whatsapp-账号导入)
- [账号资料与动态](#账号资料与动态)
- [查询收件目标](#查询收件目标)
- [消息](#消息)
- [媒体](#媒体)
- [实时事件与断线补收](#实时事件与断线补收)
- [错误处理](#错误处理)

## 连接与报文

| 项目 | 约定 |
| --- | --- |
| 对外入口 | `wss://<host>/ws`，默认使用 `api` profile；也可明确指定 `/ws?profile=api`。本地 Lab 为 `ws://127.0.0.1:8780/ws?profile=api`。旧 `/external/v1/ws` 已移除；远端服务需已部署新版网关 |
| 建连 | 标准 WebSocket Upgrade。无需 WebSocket 子协议、Cookie 或 HTTP 鉴权头。浏览器可能自动携带适用于目标地址的 Cookie，API 不以 Cookie 识别会话 |
| 认证 | 连接建立后在同一 WebSocket 上完成 OPAQUE 登录，或用有效恢复凭据恢复会话 |
| 文本报文 | UTF-8 JSON。每条客户端文本消息最多 100,000 字节 |
| 二进制报文 | 用于媒体上传，每条消息的首 16 字节是上传标识 |
| 版本 | 请求可带 `"v":1`；省略时服务端按 v1 处理 |
| 时间 | 响应和事件的时间字段为 UTC RFC 3339 字符串。日程消息的 `start_time`、`end_time` 使用 Unix 秒整数 |
| 业务标识 | `account_id`、`contact_id`、`conversation_id`、`message_id`、`operation_id`、`media_id` 等均使用服务端返回的字符串 |

每次新的调用生成一个小写、带连字符的 UUIDv4 作为 `id`。服务端用同一个 `id` 回应请求。`data` 始终为对象，空参数发送 `{}`。各表列出了允许的请求字段，标注可选的字段可以省略。

客户端请求

```json
{"type":"request","id":"10000000-0000-4000-8000-000000000001","op":"accounts.list","data":{}}
```

成功响应

```json
{"type":"response","id":"10000000-0000-4000-8000-000000000001","ok":true,"data":{"items":[],"next_cursor":null}}
```

失败响应

```json
{"type":"response","id":"10000000-0000-4000-8000-000000000001","ok":false,"error":{"code":"UNAUTHENTICATED","message":"UNAUTHENTICATED","retryable":false}}
```

示例中的标识、时间和其他业务值均为占位数据。接入时使用服务端实际返回的值，每次新请求重新生成 UUID。客户端在同一个接收循环中分派不同帧。`response` 按 `id` 完成对应请求，`event` 和其他服务端推送按 `type` 处理，等待响应时也要继续接收推送。

### 请求去重

`account.online`、`account.offline`、`message.send`、`message.mark_read` 在同一登录用户内以请求 `id` 去重，记录保留 7 天。相同的 `op`、`id` 和参数返回首次保存的响应，同一 `id` 配上不同的操作或参数返回 `IDEMPOTENCY_CONFLICT`。消息的最新结果通过 `operation.get` 或相应事件取得。每次有意发送一条新消息时使用新 UUID。

Lab 网页使用同一入口的 `workspace` profile，要求同源 Origin。两个 profile 共用已登录的业务命令，包括 `lab.*`。工作区用户自助注册（`lab.session.signup*`）仍由网页入口提供。恢复凭据绑定 profile，不能跨 profile 使用。

## 认证与会话

### 登录流程

1. 建立 WebSocket，接收 `ready`。在 `login_timeout_ms` 内完成握手。
2. 使用工作区密码在本地生成 OPAQUE 客户端状态和 `KE1`。发送 `session.login`，获得 `KE2`。
3. 使用同一份客户端握手状态、`KE2`、本地密码和连接上下文校验服务端证明，计算 `KE3`。通过 `session.login.finish` 发送 `KE3`。
4. 登录成功后保存会话截止时间和恢复凭据。立即开始接收所属 WhatsApp 账号的事件。

```json
{"type":"ready","connection_id":"conn_0123456789abcdef0123456789abcdef","server_time":"2026-11-25T04:00:00.000Z","login_timeout_ms":10000}
```

| OPAQUE 参数 | 值 |
| --- | --- |
| 协议套件 | OPAQUE-3DH，P256-SHA256 |
| 密钥拉伸 | scrypt，16 字节全零盐，`N=32768`、`r=8`、`p=1`，输出 32 字节 |
| 客户端与服务端身份 | 使用 RFC 默认的客户端和服务端公钥编码 |
| 上下文 | UTF-8 编码的 `wa-lab/ws1/opaque-p256-scrypt/` 拼接 `ready.connection_id` |
| 证明字段 | RFC 二进制序列化后使用无填充 Base64URL，分别放入 `ke1`、`ke2`、`ke3` |
| 用户名与密码 | 服务端对用户名做 NFKC、去除首尾空白和 casefold。密码以原始 UTF-8 字节参与本地计算 |

工作区密码只用于客户端本地计算。线上登录请求只携带用户名和当前握手的 OPAQUE 消息。库实现参考 [RFC 9807](https://www.rfc-editor.org/rfc/rfc9807.html)。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000002","op":"session.login","data":{"username":"integration-user","ke1":"<KE1>"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000002","ok":true,"data":{"ke2":"<KE2>"}}
{"type":"request","id":"10000000-0000-4000-8000-000000000003","op":"session.login.finish","data":{"ke3":"<KE3>"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000003","ok":true,"data":{"principal_id":"650000000000000000000000","expires_at":"2026-11-25T12:00:00.000Z","resume_token":"<RESUME_TOKEN>","resume_expires_at":"2026-11-25T04:05:00.000Z"}}
```

每行是一条独立 WebSocket 文本消息。尖括号内容由 OPAQUE 库或服务端生成。

### 会话操作

| `op` | 请求 `data` | 成功响应 `data` |
| --- | --- | --- |
| `session.login` | `username: string`，`ke1: string` | `ke2: string` |
| `session.login.finish` | `ke3: string`，来自当前连接的握手 | 会话对象，带恢复字段 |
| `session.info` | `{}`，或 `{"renew_resume":true}` 轮换恢复凭据 | 会话对象。请求轮换时带恢复字段 |
| `session.resume` | `resume_token: string`，在新的未登录连接上发送 | 会话对象，带新的恢复字段 |
| `session.logout` | `{}` | `{"logged_out":true}`，随后以 `1000` 关闭当前连接 |

| 会话字段 | 类型 | 含义 |
| --- | --- | --- |
| `principal_id` | string | 登录的工作区用户标识 |
| `expires_at` | string | 会话截止时间。会话从登录起最多 8 小时 |
| `resume_token` | string，可选 | 单次使用的恢复凭据，43 个 Base64URL 字符 |
| `resume_expires_at` | string，可选 | 恢复凭据截止时间，最多 5 分钟且受会话截止时间约束 |

恢复凭据绑定当前会话和入口。轮换和成功恢复都会使旧凭据失效，成功恢复还会关闭该会话原来的连接。相同用户通过完整 OPAQUE 登录打开多个独立会话时，各连接均可接收推送。恢复凭据失效或已使用时，服务端返回 `INVALID_SESSION` 并关闭连接，新开连接完成 OPAQUE 登录即可。握手状态和恢复凭据应作为敏感数据保管。

## 账号与操作

`accounts.list`、`contacts.list`、`conversations.list` 使用相同的分页规则。`limit` 为 1–100 的整数，默认 20。首次省略 `cursor`，后续将响应中的 `next_cursor` 原样传入同一个查询。`next_cursor:null` 表示列表结束。

### `accounts.list`

- 请求 `data` 可传 `limit: integer`、`cursor: string`，均可选。
- 成功响应 `data` 包含 `items: Account[]` 和 `next_cursor: string | null`。列表中的每个账号只含账号标识、显示名称、号码和状态。无账号时 `items` 为空数组。

### `account.get`

- 请求 `data` 为 `{"account_id":"650000000000000000000001"}`。
- 成功响应 `data` 包含账号标识、显示名称、号码和状态。

```json
{
  "account_id": "650000000000000000000001",
  "display_name": "业务账号",
  "phone_e164": "+12025550100",
  "state": "online"
}
```

`account_id`、`display_name`、`phone_e164` 和 `state` 均为字符串；`phone_e164` 是完整的 E.164 格式账号号码。账号查询的 `state` 为 `offline`、`connecting` 或 `online`。

### `account.online`、`account.offline`

两个操作都需要 `account_id: string`，可选 `device_id: string` 指定设备。需要异步切换时返回 `state:"accepted"`。已经达到目标状态时，`account.online` 可直接返回 `state:"online"`，`account.offline` 可直接返回 `state:"offline"`。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000004","op":"account.online","data":{"account_id":"650000000000000000000001"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000004","ok":true,"data":{"operation_id":"650000000000000000000010","state":"accepted"}}
```

使用 `account.state` 事件或 `operation.get` 确认切换结果。账号正在切换时，新的冲突操作可能返回 `ACCOUNT_BUSY`。

### `operation.get`

- 请求 `data` 为 `{"account_id":"650000000000000000000001","operation_id":"650000000000000000000010"}`。字段均为必填字符串。
- 成功响应 `data` 为 `{"operation_id":"650000000000000000000010","op":"account.online","state":"succeeded"}`。`op` 为提交操作的名称，`state` 为 `accepted`、`running`、`succeeded` 或 `failed`。发送操作额外返回 `message_id: string`。失败时可返回 `error: object`。

## Web Lab 与外部客户端的共用命令

两个 profile 使用相同的扁平 `data`。成功响应直接在 `response.data` 返回业务对象。扩展能力通过命令的可选字段表达。

| `op` | 可选字段及响应 |
| --- | --- |
| `accounts.list` | `view` 可选 `chat` 或 `control`，在账号项中增加工作区字段。列表统一返回 `items` 和 `next_cursor` |
| `contacts.list` | 可传 `query` 搜索，或传 `include_unsaved:true` 包含与搜索词匹配的已验证陌生号码。扩展字段仍放在 `items` 的联系人项中 |
| `conversations.list` | `view:"workspace"` 增加会话详情与 `snapshot_cursor`，`include_chat` 可指定首屏选中的会话 ID，`address` 可按会话地址精确查找。支持 `kind`、`limit` 和 `cursor` 分页筛选 |
| `account.online`、`account.offline` | `device_id` 可指定设备。直接返回 `operation_id` 和 `state`，按需通过 `operation.get` 等待完成 |
| `recipient.lookup`、`message.mark_read` | `device_id` 可指定设备。号码查询可传 `for_call:true`，当前账号自己的号码会返回 `registered:false` |
| `message.send` | 可选 `device_id`、`client_message_id`、`confirm`。已知会话可用 `target` 地址，和 `phone_e164`、`group_id` 三选一。返回 `operation_id`、`message_id`、`state` |
| `profile.set_name`、`profile.set_picture` | `device_id` 可指定设备，响应返回实际使用的设备 ID |
| `status.publish` | 可选 `device_id`、`publication_id`。文字可传 `appearance`。媒体使用 `content.media_id` |
| `media.get`、`media.read` | 持久媒体使用账号 ID 和媒体 ID。读取短期连接内文件块时省略 `account_id`，两种读取均返回 `index`、`bytes_b64` 和末块标志 `done` |

例如，指定设备发送已知会话的文本时，`data` 是：

```json
{
  "account_id": "650000000000000000000001",
  "device_id": "10000000-0000-4000-8000-000000000010",
  "target": "12025550100@s.whatsapp.net",
  "content": {"kind": "text", "text": "你好"},
  "confirm": true
}
```

`confirm:true` 会短暂等待确认，可能返回 `confirmed`、`failed` 或 `accepted`。需要进一步确认时查询 `operation.get` 或处理消息事件。扩展发送通过可选的 `format` 选择解析方式，格式所需字段放在 `content`，例如 `format:"attachment"` 使用 `content.kind`、`content.media_id` 和可选 `caption`。引用回复可传 `reply_to` 或 `source_message_id`，图片组合仍返回组内图片标识。浏览器页面在本地将业务响应适配给已有控件。

## WhatsApp 账号注册

已有工作区用户登录后即可开始注册。Web Lab 的入口是「账号管理 → 账号注册」。HTML Demo 使用 `api` profile，Web Lab 使用 `workspace` profile，两者共用以下命令。部署未启用注册时，相应操作可能返回 `UNKNOWN_OP`。

### 在 HTML Demo 中注册

1. 在「连接设置」登录。使用本地注册模拟器时，WebSocket 地址填 `ws://127.0.0.1:8780/ws?profile=api`。本地模拟器接受任意符合国际号码格式的号码，无需使用指定号段。
2. 在账号选择区点击「账号注册」。分别填写国家码和一个尚未注册的手机号码。需要区分共用国家码的地区时，可填写两位地区代码，例如国家码 `1`、手机号码 `2065550123`、地区代码 `US`。点击「检查号码」。
3. 号码检查完成后，选择可用的验证码渠道，点击「请求验证码」。
4. 输入收到的六位验证码，点击「提交注册」。本地注册模拟器使用固定测试码 `666666`。
5. 页面显示「账号注册成功」后，点击「完成」。新账号会自动选中，需要收发消息时点击「上线」。

请求中断后，先在「连接设置」恢复连接，再回到「账号注册」查询进度。接入方可继续在「JSON 调试」查看 WebSocket 请求和响应。

### 注册命令

参数直接放在请求的 `data` 中，业务结果直接放在 `response.data` 中。`country_code` 和 `national_number` 分开传入，均为数字字符串。`confirmed` 使用 JSON 布尔值 `true`。

| `op` | 请求 `data` | 成功响应 `data` |
| --- | --- | --- |
| `lab.registrations.profiles` | `{}` | 注册材料及默认配置 |
| `lab.registrations.create` | 必填 `country_code`、`national_number`（数字字符串）。可选 `region`（两位大写地区代码）、`transport`（`wifi` 或 `cellular`）、`material_key`、`catalog` | 注册流程，`id` 为流程标识 |
| `lab.registrations.exist` | `flow_id`、`confirmed:true` | 注册流程及可用验证码渠道 |
| `lab.registrations.code` | `flow_id`、`confirmed:true`、可选 `method`（默认 `sms`） | 更新后的注册流程 |
| `lab.registrations.register` | `flow_id`、`code`（六位数字字符串）、`confirmed:true` | 更新后的注册流程 |
| `lab.registrations.view` | `flow_id` | 当前注册流程 |
| `lab.registrations.finish` | `flow_id` | 保存已有的有效回执并返回流程 |
| `lab.registrations.discard` | `flow_id` | `{"discarded":true}`，适用于 `draft` 和 `number_checked` |
| `lab.registrations.account` | `account_id` | 对应注册流程；没有记录时返回 `null` |
| `lab.registrations.receipt` | `flow_id`、`response_id` | 回执的 `headers`、`body`、`encoding` |
| `lab.registration_catalog.search` | `kind`（`devices`、`operators` 或 `ios_devices`），可选 `q`、`selectable`（布尔值） | 目录查询结果 |
| `lab.registration_catalog.operator_lookup` | `cc`、`national`（数字字符串）、`region`（两位大写地区代码） | 号码地区与运营商候选项 |

以下是本地模拟器的四条请求示例。使用默认注册配置时可省略 `material_key` 和 `catalog`。每一行的请求 `id` 由客户端单独生成。把示例中的 `flow_id` 替换成创建响应的 `data.id`。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000031","op":"lab.registrations.create","data":{"country_code":"1","national_number":"2065550123","region":"US"}}
{"type":"request","id":"10000000-0000-4000-8000-000000000032","op":"lab.registrations.exist","data":{"flow_id":"20000000-0000-4000-8000-000000000001","confirmed":true}}
{"type":"request","id":"10000000-0000-4000-8000-000000000033","op":"lab.registrations.code","data":{"flow_id":"20000000-0000-4000-8000-000000000001","method":"sms","confirmed":true}}
{"type":"request","id":"10000000-0000-4000-8000-000000000034","op":"lab.registrations.register","data":{"flow_id":"20000000-0000-4000-8000-000000000001","code":"666666","confirmed":true}}
```

逐条等待响应，根据 `data.status` 决定是否进入下一步。号码检查后，从 `verification_options` 选择可用且冷却结束的渠道。提交后收到 `completed` 时，可用 `account_id` 在 `accounts.list` 或 `account.get` 中查询该账号。

断线或超时后，先用原 `flow_id` 调用 `lab.registrations.view`。若状态为 `receipt_saved`，可调用 `lab.registrations.finish` 完成入库。若为 `outcome_unknown`，先核对流程状态和已有回执，再决定是否继续。

## WhatsApp 账号导入

1. 登录 HTML Demo，在账号选择区点击「导入账号」。选好导入格式和账号类型，然后粘贴导出数据，或从文件读取 UTF-8 文本。
2. 点击「检查导入数据」，查看逐行结果。同一号码有多份不同材料时，选择要使用的行。已存在的账号须逐项选择跳过或覆盖。覆盖主设备资料前先下线账号。
3. 点击「确认导入」。页面显示导入、跳过和失败数，并在有成功记录时刷新账号列表。新导入的账号初始为离线。

| 格式 | 每行内容 | 文件 |
| --- | --- | --- |
| 五段号 | 手机号、Noise 公钥、Noise 私钥、Signal 公钥、Signal 私钥，使用英文逗号分隔 | CSV、TXT |
| 六段号 | 前五列与五段号一致，第六列保留导出中的 Base64 扩展字段 | CSV、TXT |
| iOS JSONL | 一个完整的 iOS 导出 JSON 对象。保留 `phone`、`phoneUUID`、身份密钥、注册 ID 和签名预密钥等字段 | JSONL、NDJSON、TXT |

手机号须包含国家码，开头的 `+` 可省略。五段和六段均接收主设备材料。每批最多 500 个非空行，并受 WebSocket 文本帧 100,000 字节限制。导入数据包含私钥，Demo 会在 JSON 调试记录中隐藏原始数据。

### 导入命令

外部 API 和 Web Lab 共用以下命令。两个命令的业务结果均位于 `response.data.value`。

| `op` | 请求 `data.input` | 成功结果 |
| --- | --- | --- |
| `lab.imports.preview` | `content` 为原始多行文本。Android 使用 `platform:"android"` 和数字 `segments:5` 或 `6`。iOS 使用 `platform:"ios"`。可选 `kind`（默认 `个人号`，也可传 `商业号`）和 `groups`（分组名称数组） | `token`、逐行 `rows` 和 `login_material` 摘要 |
| `lab.imports.confirm` | `token` 来自预览结果。可选 `choices`，新账号批次可传 `{}` | 逐行 `rows`，`state:"done"` 表示导入成功 |

`choices` 使用预览中的行号作为键。已有账号用 `"3":"skip"` 或 `"3":"overwrite"`，同号材料选择用 `"select:3":"5"` 表示采用第 5 行。确认请求中断后，保持同一批次的 `token` 和选择，再次确认可取回已完成的结果。

## 账号资料与动态

以下操作都需要已认证的连接。请求中的 `account_id` 来自 `accounts.list`。可选 `device_id` 指定该账号的设备记录 UUID；省略时选择 WhatsApp 设备号最小的在线设备，与上线顺序无关。指定设备不可用或无在线设备时返回 `ACCOUNT_OFFLINE`，缺少能力时返回 `NOT_SUPPORTED`。成功响应包含实际使用的 `device_id`。

### `profile.set_picture`

先用 [媒体上传](#mediabegin) 为同一账号上传 JPEG 文件，再把 `media.commit` 返回的 `media_id` 用于设置头像。头像大小不得超过 63 KiB。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000021","op":"profile.set_picture","data":{"account_id":"650000000000000000000001","media_id":"650000000000000000000020"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000021","ok":true,"data":{"device_id":"10000000-0000-4000-8000-000000000010","picture_id":"1730000000","primary_confirmed":true}}
```

`picture_id` 为字符串或 `null`，取决于上游是否返回头像标识。`primary_confirmed` 表示主资料更新是否获得确认。

### `profile.set_name`

`name` 为非空显示名称，最多 255 个字符。成功后，`account.get` 和 `accounts.list` 中的 `display_name` 会反映已更新的名称。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000022","op":"profile.set_name","data":{"account_id":"650000000000000000000001","name":"示例名称"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000022","ok":true,"data":{"device_id":"10000000-0000-4000-8000-000000000010","name":"示例名称","primary_confirmed":true,"legacy_confirmed":false,"source":"server"}}
```

响应中的 `primary_confirmed` 和 `legacy_confirmed` 表示两条资料同步路径的确认情况，`source` 说明名称的确认来源。

### `status.publish`

请求必须提供 `account_id`、`content` 和 `audience`。正文或说明分别最多 8192 个 UTF-8 字节。图片或视频先上传到同一账号，再传入对应的 `media_id`。

| 类型 | `content` 示例 | 文件要求 |
| --- | --- | --- |
| 文字 | `{"kind":"text","text":"新的动态"}` | 正文必填 |
| 图片 | `{"kind":"image","media_id":"650000000000000000000020","caption":"现场照片"}` | JPEG 或 PNG，需能通过动态图片编码校验。说明可省略 |
| 视频 | `{"kind":"video","media_id":"650000000000000000000021","caption":"活动片段"}` | MP4，最长 10 分钟。说明可省略 |

`audience` 必须包含以下字段。指定号码时，使用 1–256 个互不重复的 E.164 手机号，且排除当前账号。

| `audience.mode` | `audience.phones` | 可见范围 |
| --- | --- | --- |
| `allowlist` | 指定号码 | 仅指定号码 |
| `contacts` | 空数组 `[]` | 所有已保存联系人 |
| `denylist` | 指定号码 | 已保存联系人中排除指定号码 |

按可见范围筛选后，发布需要 1–256 个候选收件人。仅指定号码时，每个号码都必须有可用的 WhatsApp 主设备。排除名单中的未注册号码会被跳过。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000023","op":"status.publish","data":{"account_id":"650000000000000000000001","content":{"kind":"text","text":"新的动态"},"audience":{"mode":"allowlist","phones":["+12025550100"]}}}
{"type":"response","id":"10000000-0000-4000-8000-000000000023","ok":true,"data":{"device_id":"10000000-0000-4000-8000-000000000010","status_id":"10000000-0000-4000-8000-000000000023","kind":"text","state":"confirmed","published_at":"2026-11-26T04:00:00.000Z","expires_at":"2026-11-27T04:00:00.000Z"}}
```

`state: "confirmed"` 表示发布已获得服务端确认。动态标识取自请求 `id`。在同一设备上用相同 `id` 和参数重试，服务端复用已保存的发布记录。连接中断或超时时结果可能未知，先核对发布结果再决定是否重试。切换设备后请先核对结果。

## 查询收件目标

### `contacts.list`

按 WhatsApp 账号列出已保存的联系人。请求 `data` 包含必填 `account_id: string`，以及可选 `limit`、`cursor`。向联系人发送消息时，取其 `phone_e164`。

```json
{"items":[{"contact_id":"650000000000000000000002","display_name":"示例联系人","phone_e164":"+12025550100"}],"next_cursor":null}
```

`contact_id` 和 `display_name` 为字符串，`phone_e164` 为 E.164 字符串或 `null`。

### `conversations.list`

按账号列出单聊和群聊会话。请求 `data` 包含必填 `account_id: string`，以及可选 `limit`、`cursor`、`kind`。省略 `kind` 返回两类会话；`"direct"` 只返回单聊，`"group"` 只返回群聊。分页游标应在相同账号和筛选条件下使用。

```json
{"items":[{"conversation_id":"650000000000000000000004","kind":"direct","display_name":"单聊对象","phone_e164":"+12025550102"},{"conversation_id":"650000000000000000000003","kind":"group","display_name":"集成测试群","group_id":"120363000000000001@g.us"}],"next_cursor":null}
```

每项包含 `conversation_id`、`kind` 和 `display_name`。单聊返回 `phone_e164`，未保存的联系人也可返回已知号码。仅知道对方的 LID 且没有已验证的号码映射时，`phone_e164` 为 `null`。群聊返回 `group_id`，格式为 WhatsApp 群地址（例如 `120363000000000001@g.us`）。会话列表和 `contacts.list` 返回的已保存通讯录是不同的数据。`conversation_id` 用于关联消息和事件。发送时使用单聊的 `phone_e164` 或群聊的 `group_id`。

### `recipient.lookup`

查询指定手机号是否开通了 WhatsApp 账号。发起查询的 WhatsApp 账号须在线。必填 `account_id: string` 和 `phone_e164: string`。号码格式为 `+` 后跟 7–15 位数字，第一位非零。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000005","op":"recipient.lookup","data":{"account_id":"650000000000000000000001","phone_e164":"+12025550100"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000005","ok":true,"data":{"phone_e164":"+12025550100","registered":true}}
```

`registered` 为布尔值。此操作可用于单独核验号码，`message.send` 会在需要时自行同步。

## 消息

### `message.send`

| 请求 `data` 字段 | 类型 | 说明 |
| --- | --- | --- |
| `account_id` | string | 必填，发送方 WhatsApp 账号 |
| `phone_e164` | string | 收件人手机号，E.164 格式。与 `group_id` 二选一。 |
| `group_id` | string | WhatsApp 群地址，例如 `120363000000000001@g.us`，可从 `conversations.list` 获取。与 `phone_e164` 二选一。 |
| `content` | object | 必填，见[发送内容类型](#发送内容类型) |
| `typing` | boolean | 可选。`text` 和 `voice` 默认为 `true`，可传 `false` 跳过提示。其他类型默认为 `false`，显式传 `true` 返回 `TYPING_UNSUPPORTED`。 |

服务端按发送账号和目标手机号查询已确认的发信记录。已有记录时直接入队。首次发送或没有确认记录时，服务端先使用当前在线设备同步号码，确认对方可接收消息后再入队。同步未找到可接收的账号时返回 `RECIPIENT_UNAVAILABLE`，超时返回 `UPSTREAM_TIMEOUT`。群聊按发送账号和 `group_id` 定位，发送时校验群成员资格与发言权限。

以下请求向群聊发送基础链接预览。先从 `accounts.list` 和 `conversations.list` 取得实际标识，并确认账号在线。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000006","op":"message.send","data":{"account_id":"650000000000000000000001","group_id":"120363000000000001@g.us","content":{"kind":"basic_link_preview","url":"https://example.com/guide","text":"请查看接入说明"}}}
{"type":"response","id":"10000000-0000-4000-8000-000000000006","ok":true,"data":{"operation_id":"650000000000000000000011","message_id":"650000000000000000000012","state":"accepted"}}
```

响应中三个字段均为字符串。`accepted` 表示服务端已受理并分配消息标识。通过 `message.status` 跟踪后续结果，或用 `operation.get` 查询执行进度。只有在消息记录建成后，才能用 `message.get` 读取它。

启用 `typing` 只需发送一次 `message.send`。服务端先准备消息，然后尝试发出输入或录音状态，等待随机间隔（通常 3–5 秒），再发送内容并结束该状态。外部 WebSocket 只收到消息本身的状态。网页仍可按自己的输入框交互单独处理输入状态。

自动输入状态的执行顺序如下。开启或关闭 `typing` 都使用同一组 `message.status` 事件，输入状态本身失败只记入服务端日志，消息结果仍按实际发送证据更新。

| 顺序 | 调用方 | 服务端与 WhatsApp |
| --- | --- | --- |
| 1 | 发送 `message.send`，收到 `accepted` | 持久化请求、操作、消息标识和稳定的上游消息 ID，按账号与会话排队 |
| 2 | 收到 `message.status`，状态 `queued` | 准备收件设备、加密材料与附件 |
| 3 | — | 取得本次输入状态占用，上游进入 `composing`（群聊为群输入状态），随机等待 3–5 秒，本地模拟器会缩短等待 |
| 4 | — | 复核权限与连接，写入上游消息 |
| 5 | — | 释放本次占用。它是该连接最后一项占用时发送 `paused`，失败、取消或超时也尽力释放 |
| 6 | 按回执收到后续 `message.status` | 按上游 ACK 与回执更新状态 |

网页标签页的输入状态（`lab.realtime.chatstate`）与自动发信任务分别持有可过期的占用，按账号、会话和设备连接协调，网页继续编辑不会阻塞同一会话的发信。等待期间不持有账号级锁。

下面的示例直接用手机号发送文字。省略 `typing` 时，服务端默认启用输入提示。

```json
{"type":"request","id":"10000000-0000-4000-8000-000000000012","op":"message.send","data":{"account_id":"650000000000000000000001","phone_e164":"+12025550102","content":{"kind":"text","text":"你好，请查收接入信息。"}}}
```

### 发送内容类型

每个示例是完整的 `content` 对象。下列类型可用于联系人、陌生号码和群聊，服务端在发送时校验消息类型、目标和当前在线设备。表中媒体标识来自同一个发送账号的 `media.commit`。

| `kind` | 字段及约束 | `content` 示例 |
| --- | --- | --- |
| `text` | `text: string`，1–16,384 UTF-8 字节 | `{"kind":"text","text":"你好"}` |
| `image` | `media_id: string`，JPEG（`image/jpeg`）。可选 `caption: string` | `{"kind":"image","media_id":"650000000000000000000020","caption":"示例图片"}` |
| `video` | `media_id: string`，MP4（`video/mp4`）。可选 `caption: string` | `{"kind":"video","media_id":"650000000000000000000020"}` |
| `audio` | `media_id: string`，Ogg（`audio/ogg`） | `{"kind":"audio","media_id":"650000000000000000000020"}` |
| `voice` | `media_id: string`，Ogg Opus（`audio/ogg`） | `{"kind":"voice","media_id":"650000000000000000000020"}` |
| `document` | `media_id: string`，文件名和 MIME 来自上传。可选 `caption: string` | `{"kind":"document","media_id":"650000000000000000000020","caption":"说明文件"}` |
| `sticker` | `media_id: string`，WebP（`image/webp`） | `{"kind":"sticker","media_id":"650000000000000000000020"}` |
| `gif` | `media_id: string`，以 GIF 形式呈现的 MP4（`video/mp4`）。可选 `caption: string` | `{"kind":"gif","media_id":"650000000000000000000020"}` |
| `video_note` | `media_id: string`，视频便笺 MP4（`video/mp4`）。可选 `caption: string` | `{"kind":"video_note","media_id":"650000000000000000000020"}` |
| `location` | `latitude: number`，-90 至 90。`longitude: number`，-180 至 180 | `{"kind":"location","latitude":22.5431,"longitude":114.0579}` |
| `contact` | `display_name: string`、`vcard: string`，单张 vCard 文本，示例使用 CRLF，Demo 中输入的 LF 换行也可提交 | `{"kind":"contact","display_name":"Alex","vcard":"BEGIN:VCARD\r\nVERSION:3.0\r\nFN:Alex\r\nTEL;TYPE=CELL:+12025550100\r\nEND:VCARD\r\n"}` |
| `poll` | `question: string`、`options: string[]`，2–12 个非空且不同的选项。可选 `allow_multiple: boolean`，默认 `false` | `{"kind":"poll","question":"选择时间","options":["周一","周二"],"allow_multiple":false}` |
| `event` | `title: string`、`start_time: integer`，正的 Unix 秒。可选 `description: string`、`end_time: integer`（不早于开始时间）、`location: string` | `{"kind":"event","title":"对接会议","start_time":1893488400,"end_time":1893492000,"location":"会议室"}` |
| `link` | `url: string`，HTTP(S) 链接。可选 `text: string`，正文与网址合并发送 | `{"kind":"link","url":"https://example.com/guide","text":"查看文档"}` |
| `basic_link_preview` | `url: string`，HTTP(S) 链接。可选 `text: string`，服务端生成基础预览 | `{"kind":"basic_link_preview","url":"https://example.com/guide","text":"查看文档"}` |
| `link_button` | `text: string`、`label: string`、`url: string`。可选 `title: string`、`image_media_id: string`，图片使用 JPEG | `{"kind":"link_button","title":"接入指南","text":"查看集成流程","label":"打开指南","url":"https://example.com/guide"}` |
| `link_preview` | `title: string`、`description: string`、`url: string`、`main_media_id: string`、`favicon_media_id: string`。可选 `caption: string`、`inline_media_id: string`，所有图片使用 JPEG | `{"kind":"link_preview","title":"接入指南","description":"API 文档","url":"https://example.com/guide","main_media_id":"650000000000000000000021","favicon_media_id":"650000000000000000000022","caption":"查看详情"}` |

普通附件的 `caption` 最多 8,192 UTF-8 字节。音频、语音和贴纸请省略 `caption`。链接按钮去除首尾空白后的 `text` 为 1–4,096 个字符，`title` 最多 256 个字符，`label` 为 1–80 个字符。图文链接的 `title`、`description` 分别最多 1,024 和 4,096 UTF-8 字节，正文与网址合计最多 8,192 字节。主图和网站图标分别上传，内联图最多 16 KiB，主图与图标的加密后大小加内联图合计最多 2 MiB。网址使用完整的 `http://` 或 `https://` 地址。

发送群聊链接按钮时，将上面的 `link_button` 对象放入群聊示例的 `data.content`，如果带头图，先上传头图再填写 `image_media_id`。发送群聊图文链接时，先上传主图和图标，将返回的两个 `media_id` 填入 `link_preview`，再发一次 `message.send`。单聊和群聊共用相同的卡片字段。

### 群聊发送限制

群聊发送校验成员资格与发言权限，实际可用类型还取决于发送设备与群地址模式（LID 群或手机号群）。

| 功能 | 当前限制 |
| --- | --- |
| 一次性媒体 | 只接受主设备发往单聊的一次性图片、视频或语音 |
| 两图相册、双版本高清图片 | 只接受单聊 |
| 渐进式图片、URL 语音、动态贴纸 | 只在单聊开放；群聊可用普通图片、录音和贴纸 |
| 转发到群 | 附件转发只接受普通照片和视频，且要求 LID 群；链接预览、位置和名片不能转发到群（新建链接预览可直接群发） |

### `message.get`

请求 `data` 包含必填 `account_id: string`、`message_id: string`。成功响应始终包含 `message_id`、`conversation_id`、`direction`（均为字符串）和 `content`（对象）。其余字段按消息方向返回。

| 方向 | 字段 | 类型与含义 |
| --- | --- | --- |
| `outbound` | `created_at`、`status` | 字符串。本地提交的消息使用创建时间，关联设备同步过来的消息使用同步消息记录中的时间。`status` 同 [发送状态](#事件类型) |
| `outbound` | `operation_id` | 字符串，可选。本地异步发送操作的标识，与 `message.send` 返回的标识一致。关联设备同步的消息省略此字段 |
| `inbound` | `received_at` | 字符串，来信时间 |
| `inbound` | `sender` | 对象，必含 `kind:"person"` 和字符串 `id`。可附整数 `device`（发送设备编号）和字符串 `display_name` |
| `inbound` | `unread`、`read_at` | `unread` 为布尔值。`read_at` 为已读时间字符串，仅已读时返回 |

出站响应示例

```json
{"message_id":"650000000000000000000012","conversation_id":"650000000000000000000003","direction":"outbound","content":{"kind":"text","text":"你好","editor_device":0},"created_at":"2026-11-25T04:00:01.100Z","status":"server_accepted","operation_id":"650000000000000000000011"}
```

入站响应示例

```json
{"message_id":"650000000000000000000013","conversation_id":"650000000000000000000003","direction":"inbound","content":{"kind":"text","text":"收到"},"received_at":"2026-11-25T04:00:07.000Z","sender":{"kind":"person","id":"12025550102@s.whatsapp.net","device":0},"unread":true}
```

### `message.mark_read`

请求 `data` 包含必填 `account_id: string`、`message_id: string`。只对收到的消息生效。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000007","op":"message.mark_read","data":{"account_id":"650000000000000000000001","message_id":"650000000000000000000013"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000007","ok":true,"data":{"message_id":"650000000000000000000013","unread":false,"already_read":false,"read_at":"2026-11-25T04:00:09.000Z","receipt":"queued"}}
```

| 响应字段 | 类型 | 说明 |
| --- | --- | --- |
| `message_id` | string | 被标记的来信标识 |
| `unread` | boolean | 固定为 `false` |
| `already_read` | boolean | 本次首次标记为 `false`。消息原先已读时为 `true` |
| `read_at` | string，可选 | 已读时间 |
| `receipt` | string，可选 | `queued` 表示 WhatsApp 已读回执已入队。`not_queued` 表示本地标记成功，回执本次未入队 |

Lab 网页查看消息和外部调用共用同一个已读状态。首次从未读变为已读时产生一条 `message.read` 事件，两端同时标记仅发生一次状态变更。接收事件、`message.get` 和 `events.ack` 均保持当前已读状态。

## 媒体

### `media.begin`

请求 `data` 的字段全部必填。`media_id` 由随后完成的 `media.commit` 返回。

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| `account_id` | string | 文件归属的 WhatsApp 账号 |
| `name` | string | 文件名，1–255 个字符 |
| `mime_type` | string | MIME 类型，1–127 个字符。发送时须与消息类型相符 |
| `size` | integer | 文件总字节数，1–16,777,190 |
| `sha256` | string | 文件原始字节的 SHA-256，64 个小写十六进制字符 |

成功响应 `data` 为 `{"upload_id":"upl01","chunk_size":262144}`。`upload_id` 是服务端发出的字符串，`chunk_size` 是每条二进制消息可携带的最大文件字节数。每条连接最多有 4 个尚未提交的上传，单次上传窗口为 15 分钟。

### 发送二进制分块

在同一条连接上，将文件从头到尾按 `chunk_size` 读出。每一块用一条 WebSocket 二进制消息发送。

| 字节位置 | 内容 |
| --- | --- |
| 0–15 | `upload_id` 的 ASCII 字节，右侧用空格 `0x20` 补到 16 字节 |
| 16 起 | 该块的原始文件字节，长度 1 至 `chunk_size` |

二进制消息省略块序号，服务端按收到的顺序拼接。同一文件的分块须按顺序发送，全部发完后提交校验。服务端没有逐块响应。上传期间连接中断时，在新连接重新申请上传并从第一个字节开始。

### `media.commit`

请求 `data` 为 `{"upload_id":"upl01"}`。成功响应 `data` 为 `{"media_id":"650000000000000000000020"}`。上传体积不足返回 `UPLOAD_INCOMPLETE`，哈希不符返回 `HASH_MISMATCH` 并清除暂存内容。上传得到的 `media_id` 归属发起上传的账号，可在提交后的 24 小时内用于发送。成功提交后，在同一上传窗口内再次提交完整的上传标识可取回同一个 `media_id`。

### `media.get`

请求 `data` 包含必填 `account_id: string`、`media_id: string`。成功返回文件元数据。可读取该账号已提交且仍在有效期内的上传文件，或在该账号可见消息中提供下载的附件。下载范围排除阅后即焚及不可见的附件。

```json
{"account_id":"650000000000000000000001","media_id":"650000000000000000000020","name":"example.txt","mime_type":"text/plain","size":3,"sha256":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","chunk_size":65536,"chunks":1}
```

`account_id`、`media_id`、`name`、`mime_type` 和 `sha256` 为字符串。`size`、`chunk_size` 和 `chunks` 为整数，分别是总字节数、每块最大字节数和块数。

### `media.read`

请求 `data` 包含必填 `account_id: string`、`media_id: string`、`index: integer`。`index` 取 `0` 到 `chunks - 1`。成功响应包含 `index: integer` 、`bytes_b64: string` 和末块标志 `done: boolean`，例如 `{"index":0,"bytes_b64":"YWJj","done":true}`。把 `bytes_b64` 按标准 Base64 解码，按索引拼接，并核对 `media.get` 返回的 `size` 和 `sha256`。

### 上传并发送文件示例

示例文件 `example.txt` 的全部内容是三个 ASCII 字节 `abc`，末尾无换行。先发 `media.begin`。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000008","op":"media.begin","data":{"account_id":"650000000000000000000001","name":"example.txt","mime_type":"text/plain","size":3,"sha256":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000008","ok":true,"data":{"upload_id":"upl01","chunk_size":262144}}
```

如果服务端返回示例中的 `upl01`，二进制 WebSocket 消息可用 `b"upl01".ljust(16, b" ") + b"abc"` 构造，线上字节的十六进制表示为 `75706c30312020202020202020202020616263`。上传结束后提交，再把结果用于发送命令。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000009","op":"media.commit","data":{"upload_id":"upl01"}}
{"type":"response","id":"10000000-0000-4000-8000-000000000009","ok":true,"data":{"media_id":"650000000000000000000020"}}
{"type":"request","id":"10000000-0000-4000-8000-000000000010","op":"message.send","data":{"account_id":"650000000000000000000001","phone_e164":"+12025550100","content":{"kind":"document","media_id":"650000000000000000000020"}}}
```

## 实时事件与断线补收

登录成功后，每个可访问的 WhatsApp 账号自动接收事件，无需订阅。Lab 网页和外部 WebSocket 使用相同的工作区用户时，两端都能收到来信、已读变化，以及任一端发出消息的状态。外部事件流没有订阅暂停状态。

```jsonl
{"type":"events_ready","account_id":"650000000000000000000001","start_cursor":"40"}
{"type":"event","event_id":"0123456789abcdef0123456789abcdef","account_id":"650000000000000000000001","cursor":"41","at":"2026-11-25T04:00:01.100Z","event":"message.status","data":{"message_id":"650000000000000000000012","conversation_id":"650000000000000000000003","request_id":"10000000-0000-4000-8000-000000000006","operation_id":"650000000000000000000011","status":"server_accepted"}}
```

`events_ready` 的 `start_cursor` 是当前账号的事件水位。实时推送从水位之后开始。`event` 中的 `event_id`、`account_id`、`cursor`、`at`、`event` 都是字符串，`data` 是对象。`event_id` 用于消除补收与实时推送之间的重复。`cursor` 在同一个账号内单调递增，使用无符号十进制字符串，最大值为 2⁶³ − 1。按整数大小比较，线上原样传字符串。

账号访问权被收回时，服务端发送 `{"type":"events_revoked","account_id":"650000000000000000000001","error":{"code":"FORBIDDEN","message":"Account access revoked","retryable":false}}`。此时停止处理该账号的数据，重新获取账号列表。

### 事件类型

| `event` | `data` 字段 | 含义 |
| --- | --- | --- |
| `account.state` | `state: string`，可选 `operation_id: string`、`error: object` | `connecting`、`online`、`disconnecting`、`offline`。异步切换失败时可在事件中携带当前状态和错误 |
| `message.status` | `message_id: string`、`status: string`，可选 `conversation_id: string`、`request_id: string`、`operation_id: string`、`error: object` | 发出消息的状态。外部发送可通过 `request_id` 与原请求关联。处理网页发出的消息时可用 `message_id` 关联 |
| `message.received` | `message_id: string`、`conversation_id: string`、`direction: string`、`sender: object`、`content: object`、`received_at: string`、`unread: boolean` | 收到的消息。关联设备同步过来的本人消息使用 `direction:"outbound"`，事件仍携带 `received_at`、`sender` 和 `unread:false`。`sender` 格式与 `message.get` 的入站响应一致 |
| `message.updated` | `message_id: string`、`conversation_id: string`，可选 `content: object` | 消息内容或状态更新。普通附件下载并通过完整性校验后，此事件补充 `content.media_id` |
| `message.read` | `message_id: string`、`conversation_id: string`、`unread:false`、`read_at: string` | 来信首次标记已读 |
| `group.updated` | `conversation_id: string` | 群权限通知后重新读取群资料；客户端应刷新群会话 |

| `message.status` 中的 `status` | 含义 |
| --- | --- |
| `queued` | 消息进入发送队列 |
| `server_accepted` | WhatsApp 服务端确认接收 |
| `delivered` | 收到送达回执 |
| `read` | 收到接收方的已读回执 |
| `played` | 收到播放回执，适用于支持回执的消息 |
| `failed` | 发送失败或确认超时，查看 `data.error.code` |

后续回执取决于消息类型、对方设备和 WhatsApp 的回执规则。群聊状态汇总为消息级别事件，以首个有效目标成员的回执推进状态，本人其他设备的回声不计入；数据中没有逐成员清单。外部调用遇到失败或确认超时时应上报结果，继续处理后续事件，避免自动补发。`SEND_UNCONFIRMED` 表示发送结果尚未确认，稍后仍可能出现有效回执。

### 查询与事件中的消息内容

`message.get` 和 `message.received` 的 `content` 是按 `kind` 区分的对象。下面列出常见格式。接收时的 `kind` 和字段可以与发送时不同，应用应兼容附加字段和未识别的 `kind`。`sender.id` 是来信和同步事件中的发送者标识。回复时按[查询收件目标](#查询收件目标)取得对应目标。

| 内容 | 常见格式 |
| --- | --- |
| 文本 | `{"kind":"text","text":"已收到，请查收回复。"}`。出站文本可附带整数 `editor_device` |
| 附件 | `{"kind":"image","caption":"现场照片","media_id":"650000000000000000000023"}`。`caption` 可省略或为 `null`。可下载的附件带 `media_id`，未取得附件时可先收到没有该字段的消息，再通过 `message.updated` 获取。用 `media.get` 查询文件名、MIME 和大小 |
| 位置、名片、投票与日程 | 可分别收到 `location`、`contact`、`poll`、`event`。投票和日程可附带布尔值 `can_vote`、`can_change` 等字段 |
| 链接及按钮 | 普通链接可作为 `text` 收到，预览卡片可作为 `link_preview` 收到，带按钮的消息可作为带 `actions` 的 `interactive_message` 收到 |
| 无法解析或投影的内容 | 例如 `{"kind":"unknown","text":""}` 或 `{"kind":"unsupported","reason":"unavailable"}` |

### `events.replay`

请求 `data` 包含必填 `account_id: string`、`after_cursor: string`。可选 `through_cursor: string`、`limit: integer`。查询范围为 `after_cursor < cursor <= through_cursor`。省略上界时以本次请求的当前水位为上界。`limit` 默认为 50，范围 1–50，单页还受 96,000 字节的事件数据预算约束。

```jsonl
{"type":"request","id":"10000000-0000-4000-8000-000000000011","op":"events.replay","data":{"account_id":"650000000000000000000001","after_cursor":"41","through_cursor":"42","limit":50}}
{"type":"response","id":"10000000-0000-4000-8000-000000000011","ok":true,"data":{"account_id":"650000000000000000000001","through_cursor":"42","next_after_cursor":null,"events":[{"type":"event","event_id":"1123456789abcdef0123456789abcdef","account_id":"650000000000000000000001","cursor":"42","at":"2026-11-25T04:00:08.000Z","event":"message.received","data":{"message_id":"650000000000000000000013","conversation_id":"650000000000000000000003","direction":"inbound","sender":{"kind":"person","id":"<sender_id>"},"content":{"kind":"text","text":"收到"},"received_at":"2026-11-25T04:00:07.000Z","unread":true}}]}}
```

`events` 是按游标升序排列的事件数组。`next_after_cursor` 为字符串时，将其作为下一页的 `after_cursor`，保持 `through_cursor` 不变。为 `null` 时本轮结束。事件保留 7 天。`after_cursor:"0"` 从可用的最早事件读取。已有的非零检查点超出保留范围时返回 `CURSOR_EXPIRED`，`error.details` 会提供 `earliest_after_cursor` 和 `head_cursor`。记录不可补收的区间，核对业务状态，再从服务端给出的最早可用边界继续。

### `events.ack`

请求 `data` 包含必填 `account_id: string`、`cursor: string`，例如 `{"account_id":"650000000000000000000001","cursor":"42"}`。成功响应为 `{"acked_cursor":"42"}`。该操作可选，确认当前连接已处理的账号事件位置。确认值不能超过当前连接已公布或发送的游标上限，重复确认取较大值。应用仍需持久化自己的断线恢复游标。

### 断线恢复顺序

1. 为每个账号持久化最后一个连续处理完成的 `cursor`，同时按 `event_id` 做幂等处理。业务写入和检查点应一同提交。
2. 连接中断后重新建立 WebSocket，并用 `session.resume` 或完整登录认证。收到 `events_ready` 后记录该账号的 `start_cursor`，先缓存随后收到的实时事件。
3. 以断开前持久化的游标作为 `after_cursor`、本次的 `start_cursor` 作为 `through_cursor` 逐页补收。第一次接入且只关心之后的新事件时，可直接从 `start_cursor` 建立检查点。需要可用历史事件时从 `"0"` 补收。
4. 按顺序处理补收结果，再处理缓存的实时事件。按 `event_id` 去重后继续推进检查点。也可在处理完成后发送 `events.ack`。

## 错误处理

失败响应的 `error.code` 用于程序分支，`error.message` 提供错误说明。`error.retryable` 为布尔值，部分限流响应会附加 `retry_after_ms: integer`。异步操作的错误也可出现在事件 `data.error` 或 `operation.get` 的 `data.error` 中。

| 错误码 | 含义与处理 |
| --- | --- |
| `UNAUTHENTICATED`、`ALREADY_AUTHENTICATED` | 先登录，再使用业务操作。已登录连接直接执行后续操作 |
| `INVALID_CREDENTIALS`、`INVALID_SESSION` | 校验登录过程、凭据和有效期。新开连接完成登录 |
| `INVALID_ARGUMENT`、`UNKNOWN_OP` | 校对操作名和报文字段，包含内容格式、数值范围、编码等 |
| `FORBIDDEN`、`NOT_FOUND` | 操作不开放，或账号、目标、消息、媒体等资源不可访问或已失效。重新获取相应标识 |
| `ACCOUNT_OFFLINE`、`ACCOUNT_BUSY`、`ACCOUNT_ACTION_FAILED` | 核对账号在线状态及当前切换操作 |
| `NOT_SUPPORTED` | 当前设备或服务端缺少所需功能 |
| `UPSTREAM_PROFILE_REJECTED`、`UPSTREAM_PROFILE_UNCONFIRMED` | 上游拒绝或尚未确认资料操作 |
| `UPSTREAM_MESSAGE_REJECTED`、`UPSTREAM_TIMEOUT`、`CONFLICT` | 动态被拒绝、确认超时，或同一设备上的 UUID 已用于其他动态内容 |
| `RECIPIENT_UNAVAILABLE` | 号码同步未找到可接收消息的账号 |
| `GROUP_NOT_JOINED`、`GROUP_ADMIN_REQUIRED` | 当前发送账号已不是群成员，或需要管理员权限才能发言 |
| `UNSUPPORTED_CONTENT`、`TYPING_UNSUPPORTED`、`INVALID_MEDIA_TYPE` | 核对消息的 `kind`、`typing` 和素材 MIME |
| `IDEMPOTENCY_CONFLICT` | 一个已有 UUID 被用于其他操作或参数，使用该调用自己的 UUID |
| `UPLOAD_INCOMPLETE`、`HASH_MISMATCH`、`CHUNK_ORDER` | 检查上传字节数、SHA-256 或下载块索引 |
| `INVALID_CURSOR`、`CURSOR_EXPIRED` | 检查列表分页标识或事件游标。事件过期按补收流程处理 |
| `RATE_LIMITED` | 达到限额。若提供 `retry_after_ms`，按该时长退避。上传并发限额见 `media.begin` |
| `UPSTREAM_TIMEOUT`、`SEND_REJECTED`、`SEND_UNCONFIRMED`、`REQUEST_FAILED` | 上游超时、发送被拒、发送未确认或请求处理失败。涉及发送时用现有标识查看事件或操作结果，避免自动补发 |

| WebSocket 关闭码 | 常见含义 |
| --- | --- |
| `1000` | 正常关闭，例如主动退出 |
| `1007` | 文本消息无法解析为 JSON |
| `1008` | 请求 `id` 缺失或不是规范 UUIDv4，或二进制分块格式、字节数不符 |
| `1009` | 文本报文超过字节上限 |
| `1013` | 当前事件流需要恢复，通过断线补收流程继续 |
| `4401` | 登录超时、凭据无效、会话到期或同一会话被恢复到另一个连接 |
