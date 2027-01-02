# HappyChat

免服务器的跨网络群聊：安卓 App + iPhone 网页版，输入昵称即可进入同一个聊天房间。  
Serverless cross-network group chat for Android and iPhone (web). Just pick a nickname and join the same room.

---

## 中文

### 为什么可用

不租服务器、不需要在同一个 WiFi：消息经公共 MQTT 服务器（broker.emqx.io）中转，所以用手机流量、不同小区、不同运营商都能互通。

### 功能

- 只需昵称，不需要注册、手机号、真实姓名
- 文字消息，带昵称与头像（昵称首字），自己的消息显示"我"
- 图片：发送前自动压缩，直接显示，点开看大图
- GIF / 小视频 / 文件：只发送文件信息，**对方点"下载"后才向发送者取数据**；发送者删除了文件或已离线，则无法下载
- 聊天记录与成员名单存在本机，关掉再打开自动回到聊天，离线成员也会保留
- 成员列表可删除残留记录，可一键清空本机记录
- 断线自动重连

### 快速开始

- **安卓**：下载 [APK](https://github.com/20121022/happy-chat/releases/latest/download/HappyChat-debug.apk) 安装，填昵称进入
- **iPhone / 电脑**：打开 https://20121022.github.io/happy-chat/ ，建议"添加到主屏幕"

### 备用入口（GitHub 打不开时）

GitHub 在国内访问不稳定，以下镜像实测可用，内容与正式版一致：

- 网页（jsDelivr 加速）：https://cdn.jsdelivr.net/gh/20121022/happy-chat@main/index.html
- 网页（gh-proxy 加速）：https://gh-proxy.com/https://raw.githubusercontent.com/20121022/happy-chat/main/index.html
- APK（gh-proxy 加速）：https://gh-proxy.com/https://github.com/20121022/happy-chat/releases/download/v1.1/HappyChat-debug.apk

也可以直接把 `index.html` 文件通过微信发给对方，用浏览器打开本地文件使用。

### 限制

| 项目 | 限制 |
|---|---|
| 单文件大小 | 1 MB（公共服务器实测约 20 KB/s，300 KB 约 20 秒）|
| 历史消息 | 本地保留最近 300 条（安卓 100 条）|
| 图片历史 | 只保留最近 10 张，更早显示"图片已过期"|
| 加密 | 无，消息以明文经公共服务器中转，请勿发送隐私内容 |

### 技术说明

- 传输：MQTT 3.1.1，QoS 0，非 retained；安卓用 Eclipse Paho，网页用内置的极简 MQTT-over-WebSocket 客户端（不依赖 CDN）
- 房间：固定房间标识经 FNV-1a 64 位哈希生成话题 `cfp2p/v1/<key>/msg` 与 `/presence`
- 在线状态：每 8 秒心跳，30 秒未更新视为离线
- 文件传输：64 KB 分片 + Base64，片间 60 ms，按需点对点回传，不经过服务器存储

### 版本规则

十进制递增：1.9 之后为 2.0。每次功能或修复发布都会升版本号，并在 Releases 中附上 APK。

---

## English

### Why it works

No server to rent and no shared Wi-Fi required: messages are relayed through a public MQTT broker (broker.emqx.io), so mobile data, different neighborhoods and different carriers all work.

### Features

- Nickname only — no sign-up, no phone number, no real name
- Text messages with nickname and avatar (first character); your own messages are shown as "我" (me)
- Images: compressed before sending, displayed inline, tap to view full size
- GIF / short video / files: only the file info is sent; the actual data is transferred **only when the receiver taps Download**, and it comes from the sender's device. If the sender deleted the file or went offline, the download fails
- Chat history and member list are stored locally; reopening returns to the chat automatically, offline members are kept
- Remove stale members, or clear all local data
- Automatic reconnect

### Quick start

- **Android**: install the [APK](https://github.com/20121022/happy-chat/releases/latest/download/HappyChat-debug.apk) and enter a nickname
- **iPhone / desktop**: open https://20121022.github.io/happy-chat/ (add to Home Screen on iOS)

### Mirrors (when GitHub is unreachable)

GitHub can be unreliable in mainland China. These mirrors were tested and serve the same content:

- Web (jsDelivr): https://cdn.jsdelivr.net/gh/20121022/happy-chat@main/index.html
- Web (gh-proxy): https://gh-proxy.com/https://raw.githubusercontent.com/20121022/happy-chat/main/index.html
- APK (gh-proxy): https://gh-proxy.com/https://github.com/20121022/happy-chat/releases/download/v1.1/HappyChat-debug.apk

You can also send `index.html` directly and open it locally in a browser.

### Limits

| Item | Limit |
|---|---|
| File size | 1 MB (public broker measured at ~20 KB/s; 300 KB takes ~20 s) |
| History | last 300 messages (100 on Android) |
| Image history | last 10 images; older ones show "image expired" |
| Encryption | none — messages travel in plain text through a public broker. Do not send private data |

### Internals

- Transport: MQTT 3.1.1, QoS 0, not retained. Eclipse Paho on Android; a minimal built-in MQTT-over-WebSocket client on the web (no CDN)
- Room: a fixed room id is hashed with FNV-1a 64-bit into topics `cfp2p/v1/<key>/msg` and `/presence`
- Presence: heartbeat every 8 s; considered offline after 30 s
- File transfer: 64 KB chunks, Base64, 60 ms apart, peer-to-peer on demand, never stored on a server

### Versioning

Decimal increments: 1.9 is followed by 2.0. Every functional release bumps the version and ships an APK in Releases.

---

## 免责声明 / Disclaimer

仅供小范围朋友之间使用。公共 MQTT 服务器为第三方服务，可用性、消息可达性与隐私均不作保证。  
For small groups of friends only. The public MQTT broker is a third-party service; availability, delivery and privacy are not guaranteed.
