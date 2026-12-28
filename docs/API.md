# LanDrop 1.8 HTTP API

`LanServer` 内嵌 HTTP/1.1 服务。所有响应带统一 CORS 头：

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Pin, Range
Access-Control-Allow-Private-Network: true
Access-Control-Expose-Headers: Content-Disposition, Content-Length, Content-Range
Access-Control-Max-Age: 86400
```

## 认证

主机设置访问密码（`pin`，4–8 位数字）后，除探测/发现相关端点外均需认证，失败返回 `401 Unauthorized`。三种携带方式：

- 请求头 `X-Pin: <pin>`
- 查询参数 `?pin=<pin>`（用于下载链接、二维码、定时器轮询）
- Cookie `Set-Cookie: ld_pin=<pin>; Path=/; Max-Age=31536000; SameSite=Lax`

## 端点总表

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/api/ping` | 存活探测，返回 `{"app":"landrop","port":<真实端口>,...}`；探测端口固定 45455 |
| GET | `/api/info` | 主机信息：名称、 CID、端口、访问密码是否设置、autoSave、mesh、cleanDays、customPort、randomPort、portFallback、statFiles/statBytes、meshCount 等 |
| POST | `/api/auth` | 提交 `X-Pin` 校验密码，成功下发 `ld_pin` Cookie |
| GET | `/api/scan` | UDP 广播 + 网段扫描附近设备，返回在线 Peer 列表与设备类型 |
| GET | `/api/hotspot` | 热点网段自动扫描结果（`172.20.10.*`、`192.168.43/49/42/44.*`） |
| GET | `/api/nearby` | Mesh 邻居节点列表 |
| GET | `/api/devs` | 所有已知设备（可加 `?local=1` 只看本机） |
| GET | `/api/rev` | 共享文件/消息修订版本号，用于增量同步 |
| GET | `/api/wait?v=<rev>` | 长轮询，修订号变化时返回，驱动多端实时刷新 |
| GET | `/api/port/check?port=<n>` | 检测指定端口是否被本机其他程序占用 |
| GET | `/api/port/scan?from=<n>&to=<n>` | 扫描本机端口占用区间 |
| GET | `/api/files` | 共享文件列表（可加 `?local=1`） |
| DELETE | `/api/files/clear` | 清空共享文件（可加 `?local=1`；全量时同步清除 Mesh 互联设备副本与已保存副本） |
| GET | `/api/file/{id}` | 下载文件，支持 `Range: bytes=a-b`，返回 `206 Partial Content` + `Content-Range: bytes a-b/total`；`?dl=1` 强制附件下载，Mesh 远端文件走 `R-` 前缀中继 |
| GET | `/api/zip?ids=<id,id,...>` | 把选中文件实时打包成 ZIP（`Content-Type: application/zip`），`Content-Disposition: attachment; filename="..."` |
| GET | `/api/messages` | 消息列表（可加 `?local=1`） |
| POST | `/api/message/{id}` | 发布/同步消息 |
| DELETE | `/api/messages/clear` | 清空全部消息（可加 `?local=1`） |
| POST | `/api/upload?name=...` | 单请求直接上传小文件（`Content-Length` 必填） |
| POST | `/api/upload/init?name=&from=&cid=&size=` | 初始化分块上传会话，返回 `uid` |
| POST | `/api/upload/chunk?uid=&offset=` | 上传单个分块，二进制 body |
| POST | `/api/upload/done?uid=` | 完成分块上传并落盘、广播修订号 |
| POST | `/api/upload/abort?uid=` | 中止分块上传并清理临时 `.part` |
| GET/POST | `/api/settings` | 读取/修改主机设置：`name`、`pin`、`autoSave`、`mesh`、`cleanDays`、`threads`、`customPort`、`randomPort` |
| GET | `/api/hotspot` | 热点发现开关与状态 |
| GET | `/index.html`, `/`, `/qrcode.js`, `/favicon.ico` | 静态前端资源（`app.html` 由 `LanServer.asset()` 直接提供） |

## 状态与错误码

| 状态 | 文案 |
|---|---|
| 200 OK | 正常（JSON 为 `{"ok":true,...}` 或数据） |
| 204 No Content | 空响应 |
| 206 Partial Content | Range 下载 |
| 400 Bad Request | `缺少文件长度` / `缺少长度` / `大小不正确` / `分块越界` / `数据不完整（...）` |
| 401 Unauthorized | `需要访问密码` / `密码不正确` |
| 403 Forbidden | `只有主机可以修改这项设置` / `密码不同，未互联` |
| 404 Not Found | `文件不存在或已被删除` / `未知设备` |
| 411 Length Required | `缺少文件长度` |
| 416 Range Not Satisfiable | 越界 Range |

## 前端传输流程

1. `POST /api/upload/init?name=&from=&cid=&size=` 取 `uid`
2. 大文件按 `chunkSize = clamp(ceil(size/(threads*3)), 1MB, 16MB)` 切块，多线程并发 `POST /api/upload/chunk?uid=&offset=`，每块带 `X-Pin`
3. 全部成功 `POST /api/upload/done?uid=`；任一块失败可 `POST /api/upload/abort?uid=`
4. 下载端 `GET /api/file/{id}` 带 `Range: bytes=a-b` 分段并发，校验 `206` 后拼装
