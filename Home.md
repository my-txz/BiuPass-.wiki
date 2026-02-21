Welcome to the BiuPass- wiki!

# BiuPass Wiki / 使用指南

> **Last Updated:** 2026-2-21  
> **Version:** v2.0  
> **Status:** Stable / 稳定

这里是 BiuPass 的详细使用文档。为了方便维护，本项目**不开放源代码**，仅提供编译版及配置说明。请仔细阅读以下内容，尤其是安全警告部分。

---

## 1. 快速开始 / Quick Start

### 1.1 环境要求 / Requirements
-   **OS:** Windows 8/8.1/10/11

### 1.2 安装依赖 / Install Dependencies

文件已打包好，不需要安装格外依赖如果遇到文件打不开的情况，请下载 Visual Studio 2022 ，下载链接：https://visualstudio.microsoft.com/zh-hans/downloads/

```bash
pip install flask
```

### 1.3 启动服务 / Run Server
直接在终端运行主程序。首次运行会自动生成 `config.json` 配置文件。

```bash
python main.py
```

启动成功后，终端会显示类似以下信息：

![alt](https://youke.xn--y7xa690gmna.cn/s1/2026/02/21/699937830e56e.webp)

```text
============================================================
  BiuPass v2.0 Initializing...
  Server: http://192.168.1.105:5000
  Password: 1234
============================================================
```
**注意：** 请记住显示的 IP 地址和初始密码。

### 1.4 访问界面 / Access
在同一局域网内的设备浏览器中输入上述地址（例如 `http://192.168.1.105:5000`）。

---

## 2. 核心概念 / Core Concepts

BiuPass 采用 **Host-Guest (主客)** 模式。理解这一点对于使用管理功能至关重要。

| 角色 | 定义 | 权限 |
| :--- | :--- | :--- |
| **Host (管理员)** | **运行脚本的那台电脑**。必须通过**本机局域网 IP** 访问。 | 审批密码修改、封禁 IP、删除所有文件、查看管理面板。 |
| **Guest (访客)** | 局域网内其他通过浏览器访问的设备。 | 上传文件、下载文件、申请修改密码、删除自己上传的文件。 |

> **⚠️ 重要提示 / Important:**  
> 即使你在运行脚本的电脑上，如果用 `127.0.0.1` 或 `localhost` 访问，可能无法触发 Admin 权限。**请务必使用终端显示的局域网 IP (如 192.168.x.x) 访问以获得完整管理权限。**

---

## 3. 功能使用说明 / Usage Guide

### 3.1 登录与认证 / Login & Auth
-   首次访问需要输入 PIN 码（默认 `1234`）。
-   登录状态基于 Session，关闭浏览器后可能需要重新登录。
-   **安全建议：** 首次登录后，请立即通过“密码修改申请”功能更改默认密码。

### 3.2 文件上传 / Upload
-   支持**多文件选择**和**拖拽上传**。
-   上传区域显示 `Fast Mode` 选项，默认勾选。这会禁用部分加密处理以换取速度（适用于可信内网）。
-   文件大小限制由 `config.json` 中的 `max_file_size_gb` 控制，默认 1TB。
-   上传成功后，文件列表会实时刷新，显示文件名、大小、上传时间和操作按钮。

### 3.3 文件下载 / Download
-   点击下载按钮会生成一个**一次性 Token 链接**。
-   链接有效期为 **300 秒 (5 分钟)**，过期后自动失效。
-   下载链接绑定当前客户端 IP，无法转发给其他 IP 使用。
-   支持断点续传（取决于浏览器实现）。

### 3.4 文件管理 / File Management
-   **删除文件：**
    -   **Guest:** 只能删除自己上传的文件（通过 IP 匹配）。
    -   **Host:** 可以删除列表中的任何文件。
-   **文件 busy 状态：** 如果文件正在被下载，删除操作会被拦截，提示 "File busy"。

### 3.5 密码修改流程 / Password Change Workflow
为了安全，访客不能直接修改密码，必须经过 Host 审批。

1.  **Guest 申请：** 在首页下方找到 "Password Change Request"，输入新密码并提交。
2.  **Host 审批：** Host 登录管理面板，会看到待审批列表。
3.  **操作：** 点击 `Approve` 立即生效，或 `Reject` 拒绝申请。
4.  **生效：** 审批通过后，所有用户下次登录需使用新密码。

### 3.6 黑名单管理 / Blacklist
-   仅 **Host** 可见。
-   输入想要封禁的 IP 地址，点击 `Ban`。
-   被封禁的 IP 访问任何页面都会直接返回 `403 Forbidden`。
-   解封需要手动编辑 `config.json` 删除对应 IP。

---

## 4. 配置文件详解 / Configuration

`config.json` 位于程序运行目录下。修改后需重启服务生效。

```json
{
    "server": {
        "port": 5000,          // 监听端口，默认 5000
        "host": "0.0.0.0",     // 监听地址，0.0.0.0 表示允许局域网访问
        "threaded": true       // 是否开启多线程处理请求
    },
    "security": {
        "default_pin": "1234", // 初始访问密码，建议修改
        "enable_csrf": true,   // 是否启用 CSRF 保护，建议保持 true
        "download_link_ttl": 300 // 下载链接过期时间 (秒)
    },
    "storage": {
        "upload_folder": "./uploads", // 文件存储路径
        "max_file_size_gb": 1024      // 单个文件最大大小 (GB)
    },
    "transfer": {
        "chunk_size_kb": 512     // 传输分块大小，网络差可适当调小
    },
    "ui": {
        "default_language": "zh" // 默认语言 zh 或 en
    }
}
```

---

## 5. 技术细节与安全 / Tech & Security

### 5.1 数据安全 / Data Security
-   **传输层：** 基于 Flask Session 管理认证状态，Cookie 启用 `HttpOnly` 和 `SameSite=Lax` 防止 XSS 窃取。
-   **下载保护：** 下载链接包含临时 Token，绑定 IP 且有时效性，防止链接泄露后被恶意下载。
-   **CSRF 防护：** 所有 POST 请求（上传、登录、修改配置）均包含 CSRF Token 验证。
-   **加密模块：** 内置 `StreamCipher` 类，基于 SHA256 生成密钥流。目前主要用于内部敏感数据混淆，文件存储默认明文以换取性能（内网可信环境下）。

### 5.2 兼容性 / Compatibility
-   **前端：** 原生 JavaScript 实现，无重型框架依赖，兼容老旧浏览器（IE10+ 基本可用，推荐 Chrome/Edge/Firefox）。
-   **后端：** 纯 Python 实现，无 C 扩展依赖，易于跨平台移植。
-   **设备检测：** 首页会自动检测客户端 OS、浏览器内核并弹窗提示兼容性状态。

### 5.3 性能优化 / Performance
-   **大文件处理：** 使用生成器 (Generator) 流式传输文件，避免大文件占用过多内存。
-   **并发锁：** 文件元数据 (`.metadata.json`) 读写使用 threading Lock，防止多用户上传时元数据损坏。
-   **自动清理：** 后台守护线程每分钟清理过期的下载 Token，防止内存泄漏。

---

## 6. 常见问题 / FAQ

**Q: 为什么我明明是运行者，却看不到管理面板？**  
A: 请检查浏览器地址栏。如果你使用的是 `localhost` 或 `127.0.0.1`，请改为使用终端显示的局域网 IP（如 `192.168.x.x`）。系统通过比对请求 IP 与本机 IP 来判定管理员身份。

**Q: 上传大文件时浏览器崩溃怎么办？**  
A: 检查 `config.json` 中的 `max_file_size_gb` 设置。同时，Flask 默认配置可能限制请求大小，确保 `app.config['MAX_CONTENT_LENGTH']` 足够大（代码中已预设为 1TB）。如果是网络不稳定，尝试调小 `chunk_size_kb`。

**Q: 可以部署到公网吗？**  
A: **不建议。** BiuPass 设计用于可信局域网。虽然有多重验证，但它不是为对抗公网恶意扫描设计的。如需公网使用，请配合 Nginx 反向代理并开启 HTTPS。

**Q: 忘记密码怎么办？**  
A: 直接删除运行目录下的 `config.json`，重启程序，密码将重置为默认 `1234`。

---

## 7. 免责声明 / Disclaimer

-   本软件仅供学习交流及个人内部使用。
-   严禁用于传输非法文件或进行未授权的网络活动。
-   因使用本软件导致的任何数据丢失或安全风险，开发者不承担责任。
-   **闭源声明：** 本项目目前代码不公开，请勿尝试反编译或索要源码。

---

*Last Build: 2026-2-21 | Author: my-txz*  
*如有问题请提交至 GitHub Issues，提问前请确保已阅读本 Wiki。*