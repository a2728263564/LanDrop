# LanDrop 快传 1.8

局域网内设备直连互传文件与消息，全程点对点，不经过任何中继服务器。仓库收录 Android 客户端 `LanDrop-快传-1.8.apk`、可直接在浏览器打开的网页版 `LanDrop-网页版-1.8.html`，以及从 APK 解出的前端资源与完整拆包分析。

原作者：**Aniyas xy**（应用内署名） · 包名 `com.hark.landrop` · versionCode `9` / versionName `1.8` · 签名 `CN=LanDrop, O=Hark, C=CN`

## 文件清单

| 文件 | 大小 | 说明 |
|---|---|---|
| `LanDrop-快传-1.8.apk` | 99,210 B | Android 客户端（minSdk 26 / targetSdk 34，明文 DEX，无 SO） |
| `LanDrop-网页版-1.8.html` | 171,277 B | 网页版单文件前端，作为客户端连接任意 LanDrop 主机 |
| `assets/app.html` | 101,985 B | APK 内 `assets/app.html`，WebView 加载的内嵌前端 |
| `assets/qrcode.js` | 56,694 B | APK 内 `assets/qrcode.js`，二维码生成库 |
| `docs/AndroidManifest.xml` | 2,361 B | AXML 反编译明文清单 |
| `docs/API.md` | — | HTTP API 与认证协议 |
| `docs/DECOMPILE.md` | — | 拆包与静态审计完整报告 |

Release `v1.8` 直接提供三个下载资产：

- `LanDrop-1.8.apk` — Android 客户端
- `LanDrop-Web-1.8.html` — 浏览器单文件网页版
- `LanDrop-1.8-decompiled.zip` — 整份反编译产物（54 个类的 Dalvik 指令反汇编、全量字符串索引、签名证书）

下载页：https://github.com/a2728263564/LanDrop/releases/tag/v1.8

## 功能拆解（基于 APK 反编译与前端逐项核对）

### 1. 文件共享
- 选定文件/文件夹发布到共享空间，其他设备按需下载；支持多选、批量删除、批量打包 ZIP 下载（`/api/zip`）
- 大文件（> 4 MB）自动切块并多线程上传（可设 1 / 2 / 4 / 8 / 16 / 32 线程），支持中断、中止（`/api/upload/abort`）、分块续传
- 下载支持 `Range: bytes=a-b` 断点续传（HTTP 206 Partial Content / `Content-Range`）
- 文件按扩展名分类着色（图片、视频、音频、文档、压缩/安装包、代码等），按文件名/大小/时间展示
- 共享文件按天自动清理（从不 / 1 / 3 / 7 / 30 天），可一键清空所有共享文件及已保存副本

### 2. 聊天消息
- 内置局域网消息板，可发送文本消息、查看历史、清空消息（`/api/messages`、`/api/message/{id}`）
- 收到文件或消息时可选播放提示音（Web Audio 合成）

### 3. 设备发现与连接
- **UDP 广播发现**：`Discovery` 周期发 beacon（UDP 端口 `landrop-disc-tx/rx`），维护在线 Peer 列表，显示设备类型（Android / iPhone / iPad / Windows 电脑 / NAS / 打印机 / 电视 / 路由器等）
- **固定探测端口 `45455`**：`/api/ping` 用于快速判断主机在任意端口上的 LanDrop 服务，并回传真实服务端口，实现「扫一次固定端口找到任意端口」
- **热点自动扫描**：内置网段表
  - `172.20.10.0–100`（iPhone 热点）
  - `192.168.43.*`（安卓热点）
  - `192.168.49.*`（安卓热点 / WLAN 直连）
  - `192.168.42.*`（安卓 USB 共享）
  - `192.168.44.*`（安卓蓝牙共享）
  - 以及最近成功连接过的网段
- **端口占用检测**：本机单端口检测 `/api/port/check` 与范围扫描 `/api/port/scan`
- 支持二维码展示与分享链接，网页版可直接输入主机地址或自动发现后连接

### 4. 多设备 Mesh 互联
- 同一 Wi-Fi 下开启「多设备互联」且访问密码相同的 LanDrop 手机自动合并成一个共享空间：文件与消息全量同步
- `Mesh` 通过 `/api/nearby`、`/api/devs`、`/api/rev`、`/api/wait` 做peer 发现与变更通知，通过 `parallelGet` 并发拉取，通过 `/api/file/{id}` 的 relay 中继转发远端文件，保证跨设备下载与 ZIP 打包可用
- 主机切换与冲突处理由 `hostCid` / `landrop-accept` 协调；仅主机可修改部分设置

### 5. 服务与安全
- `ServerService` 前台服务 + WakeLock + MulticastLock，后台常驻，通知栏可停止服务
- 访问密码（4–8 位数字，`ld_pin`）：API 请求带 `X-Pin` 头或 `?pin=` 查询参数，Cookie `ld_pin` 有效期 31536000 秒；无密码时同一 Wi-Fi 可直接访问
- 自定义服务端口（1024–65535，占用自动顺延）或随机端口（20000–60000），默认探测端口 45455
- 自动保存收到的文件到 `下载/LanDrop`（`Store.saveToDownloads` / MediaStore）
- 系统分享接收：`ACTION_SEND`、`ACTION_SEND_MULTIPLE` 接收其他应用分享的文件与文本并直接发布
- 完整 CORS 头（`Access-Control-Allow-Private-Network: true`），允许网页版跨域访问局域网主机
- 网页桥接 `MainActivity$Bridge` 暴露复制/粘贴、打开方式、系统分享、保存到下载、打开链接、设置端口、停止服务等原生能力

### 6. 界面
- 四个标签页：文件 / 消息 / 设备 / 设置
- 自动 / 深色 / 浅色主题，响应式移动端布局，PWA meta 支持

## 快速使用

**Android 手机**：安装 `LanDrop-快传-1.8.apk`，打开后自动启动服务并显示服务地址与二维码；点系统分享即可把文件或文本发进共享空间。

**浏览器 / 另一台设备**：用浏览器打开 `LanDrop-网页版-1.8.html`（或手机内 `assets/app.html`），它会自动扫描同一个 Wi-Fi / 热点下的 LanDrop 主机；也可手动输入 `http://<手机IP>:<端口>`。若主机设了访问密码，输入密码后前端保存 `localStorage.ld_pin` 并自动附带 `X-Pin` 头。

## 技术架构

| 层 | 实现 |
|---|---|
| 原生外壳 | Java / Kotlin（D8 编译，classes.dex 84,268 B，54 类 / 255 方法 / 1,129 字符串，无 native SO、无加固） |
| 前端 | WebView 加载 `assets/app.html` + `assets/qrcode.js`；网页版为同源单文件构建 |
| 服务端 | `LanServer` 内嵌 `ServerSocket` HTTP/1.1 服务，固定 CORS 与 Range/ZIP 支持 |
| 发现层 | `Discovery` UDP beacon + TCP 45455 探测；`Mesh` HTTP 并行拉取与中继 |
| 持久化 | SharedPreferences + `.index.json` / `.msgs.json`，文件存于 `LanDrop/` 目录 |

完整 API 见 [docs/API.md](docs/API.md)，拆包证据见 [docs/DECOMPILE.md](docs/DECOMPILE.md)。

## 校验

| 文件 | SHA-256 |
|---|---|
| `LanDrop-快传-1.8.apk` | `75f343139f06b0bb7c42d799ca5fddaace738d88b5b79d1a58beafadcfb2ab69` |
| `LanDrop-网页版-1.8.html` | `2b1b28693ac17bcba4813d549edb9eddcb264a2c399c1b40a898fb2ea4e46410` |
| APK `classes.dex` | `d8552e803df755b582ccefe250c4f1f75efdab636ee9af78a9adbcf008b05df8` |
