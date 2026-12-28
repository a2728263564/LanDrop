# LanDrop 1.8 拆包与静态审计

使用 `apk-brutal-decompile`（纯 Python 标准库，无 Java / apktool / jadx）对 `LanDrop-快传-1.8.apk` 做全量反编译，Release 附件 `LanDrop-1.8-decompiled.zip` 为完整产物。

## 样本概况

| 项 | 值 |
|---|---|
| APK SHA-256 | `75f343139f06b0bb7c42d799ca5fddaace738d88b5b79d1a58beafadcfb2ab69` |
| 压缩包条目 | 13，解压 255,494 B |
| 包名 / 版本 | `com.hark.landrop` / versionCode 9 / versionName 1.8 |
| minSdk / targetSdk | 26 / 34 |
| DEX | `classes.dex` 84,268 B，54 类 / 255 方法 / 1,129 去重字符串，SHA-256 `d8552e803df755b582ccefe250c4f1f75efdab636ee9af78a9adbcf008b05df8` |
| native SO | 0 |
| 加固 | 无第三方加固壳，DEX 明文（D8 `8.2.2-dev`，min-api 26，release） |
| 签名 | v2 (`0x7109871a`) + v3 (`0xf05368c0`) + v1 `META-INF/LANDROP.RSA`，证书 `CN=LanDrop, O=Hark, C=CN`，sha256 前缀 `3e251181784fabf122062cb4` |

## 权限清单

```
android.permission.INTERNET
android.permission.ACCESS_NETWORK_STATE
android.permission.ACCESS_WIFI_STATE
android.permission.FOREGROUND_SERVICE
android.permission.FOREGROUND_SERVICE_DATA_SYNC
android.permission.POST_NOTIFICATIONS
android.permission.WAKE_LOCK
android.permission.CHANGE_WIFI_MULTICAST_STATE
android.permission.WRITE_EXTERNAL_STORAGE (maxSdkVersion=28)
android.permission.READ_EXTERNAL_STORAGE  (maxSdkVersion=32)
```

应用属性：`allowBackup="false"`、`usesCleartextTraffic="true"`、`requestLegacyExternalStorage="true"`、`hardwareAccelerated="true"`。

组件：
- `.MainActivity`（exported=true，launchMode=2 singleTask）：`MAIN/LAUNCHER`、`SEND */*`、`SEND_MULTIPLE */*`
- `.ServerService`（exported=false，foregroundServiceType=1 dataSync）：常驻 HTTP 服务

## APK 文件表

| 条目 | 原始大小 | 压缩后 |
|---|---|---|
| `AndroidManifest.xml` | 5,228 | 1,496 |
| `assets/app.html` | 101,985 | 31,391 |
| `assets/qrcode.js` | 56,694 | 11,635 |
| `classes.dex` | 84,268 | 41,470 |
| `resources.arsc` | 1,368 | 1,368 |
| `META-INF/LANDROP.SF` / `.RSA` / `MANIFEST.MF` | 1,075 / 1,196 / 948 | — |
| drawable / mipmap XML | 3,136 | — |

## 类结构与职责（54 类）

| 类 | 方法数 | 职责 |
|---|---:|---|
| `LanServer`（含 7 个内部类 `Dev`/`Entry`/`Listener`/`Msg`/`Req`/`Up`） | 73 | 内嵌 HTTP/1.1 服务器、路由、分块上传、Range 下载、ZIP 打包、索引与消息持久化、设置、自动清理、Pin 认证、Mesh 中继入口 |
| `Discovery`（含 `Peer` + 8 个 lambda） | 33 | UDP beacon 广播与接收、TCP 探测 45455、热点网段扫描、端口检测、设备类型猜测、在线 Peer 维护 |
| `Mesh`（含 `PeerData`/`Resp`） | 24 | 多手机共享空间合并、HTTP 并发拉取 `parallelGet`、远端文件与消息同步、请求转发 `relay`/`forwardAll` |
| `MainActivity$Bridge`（含 7 个 lambda） | 19 | WebView `addJavascriptInterface("Bridge", ...)` 原生桥 |
| `MainActivity` | 15 | WebView 容器、系统分享接收 `handleShare`、文件选择器、下载监听、返回键 |
| `ServerService` | 5 | 前台服务与通知栏 |
| `Store` | 3 | 保存文件到 `DIRECTORY_DOWNLOADS`（MediaStore）与删除副本 |
| `R` 及资源内部类、其余 D8 合成 lambda | — | 资源表与编译器生成 |

### WebView 桥接接口（`MainActivity$Bridge`）

| 方法 | 说明 |
|---|---|
| `copy(String)` / `paste()` | 写/读系统剪贴板（`ClipData.newPlainText("LanDrop", ...)`） |
| `save(String)` | 保存共享文件到下载目录，返回路径/Uri |
| `open(String)` | 通过 `ACTION_VIEW` + `createChooser("打开方式")` 打开文件 |
| `openUrl(String)` | 用系统浏览器打开链接 |
| `share(String)` / `shareText(String)` | 调用系统分享面板发送文件或文本 |
| `setPort(boolean random, int port)` | 切换随机端口或自定义端口并重启服务 |
| `stopServer()` | 停止服务并退出 |
| `hostCid()` | 返回本机主机 CID |
| `toast(String)` | 原生 Toast 提示 |

前端通过 `window.Android`（`isHost = !!A`）判断自己运行在 APK 内还是独立浏览器网页中，主机侧启用上述原生能力。

## 前端对比

| 版本 | 大小 | 行数 | 说明 |
|---|---:|---:|---|
| `LanDrop-网页版-1.8.html` | 171,277 | 3,270 | 独立网页版单文件，含完整样式、图标 SVG、二维码、全部业务逻辑 |
| `assets/app.html` | 101,985 | 866 | APK 内嵌版，压缩后的前端，接口集合与网页版一致 |

两者调用同一套 `/api/*` 端点，共享 `PROBE_PORT=45455`、`HS_RANGES`、`X-Pin` / `ld_pin`、`window.ldRefresh` / `window.ldBack` 等约定。网页版额外包含 PWA meta 与面向独立浏览器连接主机的发现/连接弹层。

## 关键协议字符串

```
UDP: landrop-disc-rx / landrop-disc-tx / landrop-probe / landrop-probe-c / landrop-hotspot / landrop-mesh / landrop-accept / landrop-clean
HTTP 探测: GET /api/ping HTTP/1.1\r\nHost: \r\n\r\n  (45455)
认证: X-Pin: / Set-Cookie: ld_pin= / ?pin=
缓存目录: LanDrop/ / .cache / .index.json / .msgs.json / .part / .tmp / .zip
设备类型: Android / iPhone / iPad / Windows 电脑 / NAS / 打印机 / 电视 / 投屏设备 / 路由器 / 网关 / 摄像头 / 安卓 USB 共享 / 安卓热点 / 安卓蓝牙共享
端口常量: 20000–60000（随机端口）, 1024–65535（自定义端口）, 45455（探测端口）
```

## 审计结论

DEX 明文未加固，无 native 库，无第三方统计/推送 SDK 字符串；所有网络访问均为局域网明文 HTTP（`usesCleartextTraffic=true`），密码以 `X-Pin` / `ld_pin` Cookie 传输，文件只在局域网设备间直传，不出现外部域名或云上传端点。
