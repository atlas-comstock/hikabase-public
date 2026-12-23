# 安全说明 / Security

## 报告问题 / Reporting a problem

如果你发现安全问题，请不要在公开 Issue 里粘贴私密内容。

- 优先使用仓库的 [私有安全报告](https://github.com/atlas-comstock/hikabase-public/security/advisories/new)。
- 无法使用时，开一个 Issue，只说明影响范围，例如「本地文件读取」「MCP 授权」「备份导入」，不要附带笔记正文、附件或个人密钥。

If you find a security problem, do not paste private content in a public issue.

- Prefer a [private security advisory](https://github.com/atlas-comstock/hikabase-public/security/advisories/new).
- If that is not possible, open an issue that describes only the affected area, such as local file access, MCP authorisation or backup import. Leave out note text, attachments and personal keys.

## 适用范围 / Scope

Hikabase 是桌面与网页应用。工作区数据、API 密钥和授权码都保存在你自己的设备上，因此下列情况属于设计内行为，不是漏洞：

- 能读取设备本地文件的人可以读到工作区数据。
- 本地授权是离线校验，控制设备和本地文件的人可以绕过只读限制。
- 你自行配置的 AI 服务商按其条款处理你发送的上下文。

Hikabase is a desktop and web app. Workspace data, API keys and licence codes stay on your device, so these are by design and not vulnerabilities:

- Anyone who can read local files on the device can read the workspace data.
- Licensing is verified offline, so someone who controls the device and its files can bypass the read-only limit.
- The AI provider you configure handles the context you send under its own terms.
