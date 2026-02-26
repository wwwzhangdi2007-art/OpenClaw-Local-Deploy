OpenClaw 本地化部署与防坑指南 (纯净版)



本项目记录了在 Windows 本地裸机环境下，部署 OpenClaw 并打通大模型本地执行权限的完整避坑流程。解决了 AI“只会打字不执行”、网络超时假死、乱用 PowerShell 下载等常见问题。



💡 快速说明： 本仓库为部署教程与配置模板。请按照以下步骤结合官方源码进行配置。



🛠️ 1. 环境准备



运行环境: Windows (必须安装 Node.js LTS 版本)



包管理器: 必须安装 pnpm (可在终端执行 npm install -g pnpm)



终端工具: 必须使用 Git Bash (不要使用 Windows 自带的 PowerShell，否则无法执行部分依赖脚本)



大模型: iFlow 云端 API (qwen3-coder-plus) 等兼容 OpenAI 格式的接口



🚀 2. 快速启动指南 (从零开始)



第零步：配置全局网络代理 (极易踩坑)



在国内网络环境下，无论是拉取 GitHub 代码，还是 pnpm 下载依赖，都极易因为网络被阻断而失败。请务必在 Git Bash 中挂载代理（假设你的本地代理端口为 7897，请自行替换）：



\# 1. 设置终端代理（用于终端工具如下载依赖）

export HTTP\_PROXY="\[http://127.0.0.1:7897](http://127.0.0.1:7897)"

export HTTPS\_PROXY="\[http://127.0.0.1:7897](http://127.0.0.1:7897)"



\# 2. 设置 Git 全局代理（防止 git clone 报 port 443 错误）

git config --global http.proxy \[http://127.0.0.1:7897](http://127.0.0.1:7897)

git config --global https.proxy \[http://127.0.0.1:7897](http://127.0.0.1:7897)





第一步：获取 OpenClaw 源码并编译



如果你还没有 OpenClaw 的程序，请先在 Git Bash 中执行以下命令获取源码并编译（必须在 Git Bash 中执行，否则无法识别 /bin/bash 报错）：



\# 1. 克隆官方源码 (替换为实际的官方仓库地址)

git clone \[https://github.com/相关官方地址/OpenClaw.git](https://github.com/相关官方地址/OpenClaw.git)

cd OpenClaw/openclaw



\# 2. 安装依赖并编译源码生成 dist 目录

pnpm install

pnpm run build





第二步：导入本项目的避坑配置文件 (极其重要)



由于 Docker 环境可能导致 AI 无法读取 Windows 本地文件，我们采用裸机部署。



下载本项目中的 openclaw.example.json 文件。



复制一份并重命名为 openclaw.json。



用记事本打开，填入你自己的 API Key 和网关密码。



将修改好的文件放置到宿主机的用户目录下：

👉 C:\\Users\\你的用户名\\.openclaw\\openclaw.json



⚠️ 核心避坑点（关于 API 协议）：

在配置第三方 API（如 iFlow）时，千万不要按照老旧文档使用 openai-completions。这会阉割大模型的 Function Calling（函数调用）能力，导致 AI 变成只会输出代码块的“打字机”。本配置文件已将其修正为严格遵循 openai 协议！



第三步：启动服务



在 OpenClaw 源码目录下（即 openclaw.mjs 所在目录），使用 Git Bash 执行启动命令：



node openclaw.mjs gateway --allow-unconfigured --bind lan





终端出现 listening on ws://0.0.0.0:18789 后，即可访问控制台 http://127.0.0.1:18789。



🔐 3. 解除 AI "手脚" 束缚 (权限配置)



如果你发现 AI 无法执行本地终端命令，或者一直在问你“是否允许执行”，请在控制台进行以下操作：



左侧菜单进入 节点 (Nodes)。



在 Exec approvals 的 Scope 标签页，点击选择 main。



找到 Security 选项，点击下拉菜单，从 Allowlist (白名单) 切换为 Full（完全允许）。



【极易遗漏】 将下方的 Auto-allow skill CLIs 开启（打勾）。



点击右上角 Save 保存。



📁 4. AI 工作区与个性化定制



默认工作目录: 当你让 AI 部署项目或新建文件时，如果未指定绝对路径，它默认会将文件保存在：

👉 C:\\Users\\你的用户名\\.openclaw\\workspace\\



个性化提示词: 如果 AI 回复英文，你可以在聊天框使用 /new 开启新会话，并直接发送系统指令设定其行为。例如：“增加一条提示词，你是一个中文编程大师，精通中文处理各种事务，后面所有回复都用中文来回答。” 这样它可以保持记忆并在后续操作中生效。



💡 5. 高频报错与解决



无限转圈假死 (web\_fetch failed) 或 乱用 PowerShell 退路



原因： 让 AI 部署项目时，如果发的是网页链接，底层的 web\_fetch 组件不会读取代理而卡死。此外，AI 在网络受阻时，会有“小聪明”地尝试改用 Windows 的 Invoke-WebRequest 或 docker search，导致部署偏离轨道。



解法： 直接给 AI 发送以 .git 结尾的克隆地址，并用强硬的指令限制它的行为，例如：



“不要只用 markdown 给我输出代码块！请直接且立即调用你的 exec 工具，在终端里真实执行 git clone https://github.com/xxx/xxx.git 命令。不要解释，禁止使用 PowerShell，直接执行！”



Token Mismatch (网页端满屏报红)



原因： 浏览器缓存的旧密码与本地新生成的网关密码不一致。



解法： 打开 .openclaw/openclaw.json，在 gateway.auth.token 处，将密码改为你浏览器缓存的旧密码，重启服务。



中文路径乱码卡死



解法： 绝对不要用中文命名要让 AI 处理的数据文件或其父级文件夹。一律改为英文。

