# Hikabase 隐私政策 / Privacy Policy

更新日期：2027 年 1 月 2 日 · Last updated: January 2, 2027

网页版 / Web version: https://hikabase.hika.fyi/privacy.html

本政策适用于 Hikabase 桌面应用（macOS、Windows）、网页版（app.hika.fyi）和官网（hikabase.hika.fyi）。

This policy applies to the Hikabase desktop app (macOS, Windows), the web app (app.hika.fyi) and the website (hikabase.hika.fyi).

## 概要 / Overview

Hikabase 是本地优先的应用。笔记、白板、附件、设置、AI 密钥和授权码默认保存在你的设备或浏览器中。我们不出售个人数据，也不投放广告。应用会发送使用统计，详见下文。

Hikabase is a local-first app. Notes, whiteboards, attachments, settings, AI keys and licence codes stay on your device or in your browser by default. We do not sell personal data and we do not show ads. The app sends usage statistics, described below.

## 1. 设备上的数据 / Data stored on your device

工作区内容（卡片、白板、日记、待办、高亮、批注、附件和导入的文件）、偏好设置、授权状态和待发送的统计摘要保存在你的设备或浏览器中。卸载应用或清除站点数据即可删除这些内容。

Workspace content (cards, whiteboards, journals, to-dos, highlights, annotations, attachments and imported files), preferences, licence state and queued usage summaries stay on your device or in your browser. Uninstalling the app or clearing site data removes them.

## 2. 通过网络接收的数据 / Data received over the network

**使用统计 / Usage statistics.** 发布版默认开启，设置中无法关闭。发送内容包括：随机安装标识、首次使用时间、每日活跃时长与启动次数、平台、应用版本、界面语言、订阅或授权状态、每类功能的每日使用次数（例如打开 PDF、EPUB 或 RSS，发送 AI 消息，创建卡片、白板、连线和高亮，导入工作区），以及卡片、白板和高亮的总数。登录后，这些统计会与你的账户 ID 关联。服务端可能把部分事件转发给 Google Analytics（GA4），使用安装标识作为客户端 ID，不包含账户 ID、笔记正文、标题或链接。数据保存在 Cloudflare D1。我们用它来了解功能的使用情况并改进产品。

Enabled by default in release builds and cannot be turned off in Settings. The app sends a random installation ID, first-use time, daily active time and session counts, platform, app version, interface language, subscription or licence state, daily counts for each feature (for example opening a PDF, EPUB or RSS feed, sending AI messages, creating cards, whiteboards, connections and highlights, importing a workspace), and total counts of cards, whiteboards and highlights. When you are signed in, these statistics are linked to your account ID. The server may forward some events to Google Analytics (GA4) with the installation ID as the client ID, without your account ID, note text, titles or links. Data is stored in Cloudflare D1. We use it to understand feature usage and improve the product.

**账户与云备份 / Account and cloud backup.** 注册或登录时，我们接收你的邮箱、名称和密码（服务端只保存密码哈希），或在你使用 Google 登录时接收 Google 提供的邮箱和账户标识。启用云备份后，工作区内容和附件会上传到 Cloudflare R2。云备份没有端到端加密，服务端可以读取备份内容。

When you register or sign in, we receive your email address, name and password (the server stores only a password hash), or the email address and account identifier that Google provides when you sign in with Google. When cloud backup is enabled, workspace content and attachments are uploaded to Cloudflare R2. Cloud backup is not end-to-end encrypted, so the server can read backup content.

**订阅与付款 / Subscription and payment.** 付款由 Stripe 处理。我们不保存完整银行卡号，只接收订阅状态和账单标识。

Stripe processes payments. We do not store full card numbers. We receive only subscription status and billing identifiers.

**AI 功能 / AI features.** 使用在线 AI 时，你的问题以及选中的卡片、文字、附件内容或可提取的网页正文会发送给你配置的 AI 服务商，并按其隐私政策处理。使用本机的 Codex CLI、Claude Code 或 Pi 时，数据处理取决于你安装的工具。

When you use online AI, your prompt and the selected cards, text, attachment content or extractable web page text are sent to the AI provider you configured and are handled under its privacy policy. When you use local Codex CLI, Claude Code or Pi, processing depends on the tool you installed.

**阅读与抓取 / Reading and fetching.** 读取 RSS、网页或文件时，应用会向对应的订阅源、网站或你配置的服务发起请求。打开链接前，应用会拒绝私有网络地址。

When you read RSS feeds, web pages or files, the app sends requests to the feed, website or service you configured. The app rejects private network addresses before it opens a link.

**官网 / Website.** Google Analytics 只在你点击“允许”后加载，用于统计官网访问、下载和购买入口的使用情况。带推广码的链接会记录访问和下载点击次数，不含你的身份信息。提交开发者访谈报名时，表单内容会发送给我们，保存 90 天。

Google Analytics loads only after you click “Allow” and measures visits, downloads and purchase entry points on the website. Links with a promotion code record visit and download clicks without your identity. When you submit the developer interview form, the form content is sent to us and kept for 90 days.

## 3. 数据共享 / How we share data

我们不为广告出售或共享个人数据。为运行服务，我们使用以下服务商：Cloudflare（服务器、数据库和存储）、Vercel（网站托管）、Google Analytics（使用统计）、Stripe（付款）、Google（登录），以及你自行选择的 AI 服务商。法律要求时，我们会依法提供所需信息。

We do not sell or share personal data for advertising. We use these providers to run the service: Cloudflare (servers, database and storage), Vercel (website hosting), Google Analytics (usage statistics), Stripe (payments), Google (sign-in) and the AI provider you choose. We provide information when the law requires it.

## 4. 安全与保留 / Security and retention

网络传输使用 HTTPS。登录会话保存在安全的 Cookie 中，桌面端使用系统安全存储加密。账户与统计数据在提供服务所需的期间内保留。你可以随时覆盖或停止云备份，也可以联系我们请求删除账户及相关云端数据。

Network traffic uses HTTPS. Sign-in sessions use secure cookies, and the desktop app stores tokens with the operating system's secure storage. Account and statistics data is kept as long as needed to provide the service. You can overwrite or stop cloud backup at any time and contact us to delete your account and related cloud data.

## 5. 你的选择与权利 / Your choices and rights

- 在“备份与恢复”中导出 Markdown、附件或完整工作区 ZIP。/ Export Markdown, attachments or a full workspace ZIP in Backup and restore.
- 在设置中退出登录、暂停云备份或移除 AI 连接。/ Sign out, pause cloud backup or remove AI connections in Settings.
- 卸载应用或清除站点数据，删除本地数据。/ Uninstall the app or clear site data to remove local data.
- 通过下方联系方式请求访问、更正或删除你的云端数据。/ Contact us to request access to, correction of or deletion of your cloud data.

## 6. 儿童 / Children

Hikabase 不面向儿童，我们不会有意收集儿童的个人数据。

Hikabase is not directed to children, and we do not knowingly collect personal data from children.

## 7. 政策变更 / Changes to this policy

本政策更新时，我们会修改本页顶部的更新日期。

When we update this policy, we change the date at the top of this page.

## 8. 联系我们 / Contact

隐私问题请通过 GitHub Issues 联系我们：https://github.com/atlas-comstock/hikabase-public/issues 。涉及敏感内容时，请使用私有安全报告：https://github.com/atlas-comstock/hikabase-public/security/advisories/new 。

For privacy questions, contact us through GitHub Issues: https://github.com/atlas-comstock/hikabase-public/issues . For sensitive content, use a private security report: https://github.com/atlas-comstock/hikabase-public/security/advisories/new .
