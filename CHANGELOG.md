# Hikabase 更新日志

点击版本号查看安装包和安装说明。

<!-- hikabase:updates -->

## [v1.1.12](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.12) · 2027-01-01

- 优化上万张卡片的白板浏览体验，减少后台同步带来的卡顿。
- 避免重复计算未发生变化的卡片高度。
- 50,000 张卡片场景下，单卡高度更新与云变更判断耗时从 27.63 ms 降至 3.13 ms，提升约 8.8 倍。
- 加快大型工作区的备份压缩。
- 支持大附件并行下载与恢复。
- 优化断点续传，减少重复传输。
- 优化 WebDAV、S3 兼容存储的增量备份。
- 减少重复分块的网络请求及内存开销。
- 修复云端恢复后可能再次保存旧工作区的问题。
- 加强本地缓存完整性检查，损坏文件自动重新下载。
- 改进上传失败处理，避免生成不完整的备份索引。

<details>
<summary>English</summary>

- Large whiteboards with tens of thousands of cards browse more smoothly, with less lag from background sync.
- Hikabase avoids recalculating card heights that did not change.
- On a 50,000-card board, updating one card's height and checking cloud changes dropped from 27.63 ms to 3.13 ms, about 8.8 times faster.
- Backups compress faster in large workspaces.
- Large attachments now download and restore in parallel.
- Interrupted uploads resume with less repeated transfer.
- Incremental backups to WebDAV and S3-compatible storage are faster.
- Hikabase sends fewer network requests for repeated chunks and uses less memory.
- Fixed an issue that could save the old workspace again after a cloud restore.
- Local cache integrity checks are stronger; damaged files are downloaded again automatically.
- Improved upload failure handling, so an incomplete backup index is not created.

</details>

## [v1.1.11](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.11) · 2027-01-01

- 修复若干稳定性问题。

<details>
<summary>English</summary>

- Fixed several stability issues.

</details>

## [v1.1.10](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.10) · 2027-01-01

- 大白板浏览、卡片查看和内存占用优化：5,000 卡片快速平移 P95 从 115.7 ms 降至 17.4 ms，10,000 卡片 16.8 ms，1,000 卡片白板热返回 93.7 ms，连续打开 500 次卡片 15.2 ms。
- 使用统计默认开启且不可关闭，设置中移除该开关。

<details>
<summary>English</summary>

- Optimized large whiteboard browsing, card viewing, and memory use: 5,000-card pan P95 from 115.7 ms to 17.4 ms; 10,000-card pan 16.8 ms; 1,000-card hot return 93.7 ms; 500 consecutive card opens 15.2 ms.
- Usage analytics is now always on and cannot be turned off; the toggle has been removed from settings.

</details>

## [v1.1.9](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.9) · 2026-12-31

- 大幅优化白板平移、全局浏览和卡片打开速度。
- 降低大型白板及撤销历史的内存占用。
- 永久授权支持 WebDAV 和 S3 自定义云备份。
- 图片自适应尺寸，修复粘贴拉伸问题。
- 简化文件附件显示。
- 优化 AI 设置与使用体验。

<details>
<summary>English</summary>

- Greatly improved whiteboard panning, global browsing, and card opening speed.
- Reduced memory use of large whiteboards and undo history.
- Perpetual licenses now support custom cloud backup via WebDAV and S3.
- Images now adapt to size, fixing paste stretching issues.
- Simplified file attachment display.
- Improved AI settings and usage experience.

</details>

## [v1.1.8](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.8) · 2026-12-30

- 白板卡片放置改为局部更新，避免整板扫描；新增可选使用统计、推广归因与私密反馈，以及双语开发者访谈入口；管理后台支持增长与分析查看。

<details>
<summary>English</summary>

- Whiteboard card placement now updates locally instead of scanning the whole board; added opt-in usage analytics, referral attribution, private feedback, and bilingual developer interviews, plus growth and analytics views in the admin console.

</details>

## [v1.1.7](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.7) · 2026-12-30

- 把同一个标签多次拖到白板上，分别设置筛选、排序和布局。卡片、内容块和白板可以一起查看，编辑会同步到原文。
- 附件可转为行内链接。桌面端可用默认应用编辑 64 MB 以内的常用文档，保存时如原件已变更会保留编辑副本。粘贴的 PDF 支持预览和翻页。
- 白板工具栏可自定义快捷操作，改进卡片框选和聚焦连线，修复白板标签属性无法填写及 PDF 悬浮操作遮挡阅读的问题。
- 修复日记引用标题更新、粘贴 Markdown 标题和弹窗跳动问题，补充中文界面翻译，优化标签筛选与排序。
- MCP 支持在当前白板按矩形范围、指定对象或全部对象建立选区。

<details>
<summary>English</summary>

- Drag the same tag onto a whiteboard multiple times and filter, sort, or lay out each view independently. Cards, blocks, and boards share one view, with edits synced to the source.
- Turn attachments into inline links. On desktop, edit supported documents up to 64 MB in the default app. If the original changes, your working copy is preserved. Preview and page through pasted PDFs.
- Customize whiteboard shortcuts, select cards more efficiently, and follow links in focus mode. Fixed whiteboard tag fields and PDF hover controls that obscured reading.
- Fixed stale journal reference titles, pasted Markdown headings, and shifting dialogs. Expanded Chinese translations and improved tag filtering and sorting.
- MCP can select objects on the active whiteboard by rectangle, explicit IDs, or select all.

</details>

## [v1.1.6](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.6) · 2026-12-29

- 优化云备份后台同步：降低账户状态轮询频率，减少不必要的网络请求与服务器负担，备份与恢复体验不变。

<details>
<summary>English</summary>

- Optimized background cloud backup sync: account status now refreshes less frequently, cutting unnecessary network requests and server load without changing backup or restore behavior.

</details>

## [v1.1.5](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.5) · 2026-12-29

- 打开标签默认进入自定义数据库。卡片、白板、卡片或日记中的内容块和阅读批注可在同一张表格或看板里筛选、排序、编辑属性。点击内容块或批注名称可回到原文。
- 白板中的标签视图新增卡片布局。表格高度可以拖动调整，修改字段会同步到原记录。
- 调整卡片、日记和阅读器排版。PDF 和 EPUB 的滚动条靠近阅读区边缘，悬停时正文宽度保持不变。
- 修复切换标签页后撤销操作被导航占用的问题。
- 性能优化：密集白板改为分级渲染，全板总览、小地图平移和超长卡片打开更流畅；长卡按段分组按需排版，数千段笔记打开更快；阅读高亮定位、首页待办和标签视图在大量内容下更轻快。

<details>
<summary>English</summary>

- Tags now open in the custom database. Filter, sort and edit cards, whiteboards, blocks from cards or journals, and reading highlights in one table or Kanban board. Open a block or highlight by its title to return to the source.
- Embedded tag views now offer a card layout and resizable tables. Field edits sync to the original record.
- Updated typography for cards, journals and readers. Scrollbars stay near the edge of PDF and EPUB reading areas without shifting text on hover.
- Fixed tab navigation consuming an undo step.
- Performance improvements: dense whiteboards now render in tiers, making the full-board overview, minimap panning and very long cards smoother. Long cards lay out paragraphs in groups on demand, so notes with thousands of paragraphs open faster, and highlight locating, home tasks and tag views stay responsive with large amounts of content.

</details>

## [v1.1.4](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.4) · 2026-12-27

- 正文段落可聚焦为独立页面，并用行内标签填写属性、复用字段和套用内容模板。标签页新增全部记录、内容块看板、继承类型与默认值、完成规则、动态查询，以及在白板上订阅和复习的标签视图。日记段落可按需转为卡片。
- 新增工作台，集中显示待办、日历、最近访问和动态查询；支持添加待办、自定义组件并固定标签筛选。阅读器可切换滚动、单页和双页布局及主题、字号，EPUB 支持全文章节搜索；阅读高亮和批注可直接添加标签。
- 新增 Hikabase Clipper Chrome / Edge 扩展：可剪藏网页正文、选中内容或当前可见画面并附带图片，生成 .hikaclip 文件后拖入 Hikabase 保存到收件箱；支持小红书图文笔记，并在同一网址已有正文时提示替换。扩展需在扩展管理页以开发者模式加载，源码与说明位于 extension/ 目录。
- 编辑器新增 /card、/board、/query 和 /标签视图 快捷命令，并改进书签和链接预览。网页被网站的嵌入限制拦截时会显示说明。

<details>
<summary>English</summary>

- Focus any paragraph from the body into its own page, add inline tags, fill properties, share fields and apply content templates. Tags now offer All records, a block table and Kanban, tag inheritance with defaults and completion rules, dynamic queries, and tag views you can subscribe to and review on whiteboards. Turn journal paragraphs into cards when needed.
- A new Dashboard brings together tasks, calendar, recent items and dynamic queries. Add tasks, customize widgets and pin saved tag filters. Readers can switch between scroll, single-page and two-page layouts, themes and text sizes. EPUB supports full-book search, and highlights or notes can be tagged directly.
- New Hikabase Clipper extension for Chrome and Edge: capture an article, a selection or the visible screen with images, then drag the .hikaclip file into Hikabase to save it to Inbox. Supports Xiaohongshu image posts and warns before replacing an existing capture of the same URL. Load the unpacked extension in developer mode; source and instructions are in extension/.
- The editor adds /card, /board, /query and /tag view commands, with improved bookmark and link previews. Embedded pages now show a notice when a site blocks them.

</details>

## [v1.1.3](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.3) · 2026-12-25

- 双向链接功能试用中：统一卡片 Info 显示被引用、引用了、所属白板和引用原文；支持悬停预览、跳转原文、前进后退和恢复阅读位置，并可发现未链接提及、查看局部关系图一键生成白板，以及从回收站恢复失效引用的目标卡片。白板引用连线可选择始终显示、仅选中时显示或隐藏，引用关系改为增量索引。
- 本地 MCP 扩充至 102 个工具，新增工作区管理与切换、标签库与标签视图、白板文字与分区、连接查询与编辑、卡片模板、高亮、版本恢复及白板搜索等能力。

<details>
<summary>English</summary>

- Bidirectional links are in trial: the unified card Info panel shows backlinks, outgoing links, parent whiteboards and quoted text. Preview links on hover, jump to the source, move back and forward, and restore reading position. Find unlinked mentions, open a local graph to create a whiteboard in one click, and restore a missing target card from Trash. Whiteboard reference lines can always show, show only for selected cards, or hide. Reference relationships now use an incremental index.
- Local MCP now exposes 102 tools, adding workspace management and switching, tags and tag views, whiteboard text and sections, connection queries and edits, card templates, highlights, version restore and whiteboard search.

</details>

## [v1.1.2](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.2) · 2026-12-25

- 重新打包 macOS 桌面版，修复构建时第三方声明收集在依赖树异常时中断的问题。

<details>
<summary>English</summary>

- Repackage the macOS desktop build; fix third-party notice collection aborting when the dependency tree reports problems.

</details>

## [v1.1.1](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.1) · 2026-12-25

- 白板、卡片与搜索的交互与撤销性能大幅提升：拖动吸附、实例与连线、全板总览、侧栏切换等路径优化，修正多处正确性与边界问题。

<details>
<summary>English</summary>

- Major performance and correctness improvements across whiteboards, cards and search: faster drag snapping, instance and link operations, full-board overview and sidebar switching.

</details>

## [v1.1.0](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.1.0) · 2026-12-23

- 官网上线双语健身 / 运动营养学习工作区示例，含 40+ 节课程，可在本机独立编辑并关注原始文献。
- 改进微信文章识别：验证码通过后自动进入阅读模式，网页抓取失败时可离线恢复。
- 读 / 写之间保留选区和草稿，侧边栏切卡时活动标签保持稳定，悬停摘录不再误触编辑。
- 修复：首行 toggle 格式残留、折叠导航下的高亮搜索框，以及白板节段背景遮挡连接线。

<details>
<summary>English</summary>

- The website now hosts a bilingual fitness and sports-nutrition workspace with 40+ sessions, editable locally with live source feeds.
- Detect readable WeChat articles after verification and recover incomplete web captures offline.
- Preserve selections and drafts across reading and writing. Keep active sidebar tabs stable and avoid editing excerpts on hover.
- Fix: first-row toggle formatting leaks, highlight search covered by collapsed navigation, and whiteboard connections hidden under section backgrounds.

</details>

## [v1.0.1](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.0.1) · 2026-12-21

- 白板侧栏可固定推荐依据，切换卡片时保留相关列表。按住 Shift 连选多张卡片，批量添加到白板。
- 桌面版支持本地语义推荐。在「相关 → … → 推荐设置」下载模型。索引和反馈只保存在本机，换机后重新建立索引。
- 引用支持连续换行、折叠和多级嵌套。改进折叠标题、代码块和浮窗编辑，修复全选后无法清空卡片的问题。
- PDF 摘录可直接编辑，避免重复创建高亮卡片。支持把摘录整理到脑图，或将卡片导出为图片。
- 可按工作区精简侧栏，使用笔记卡片作为 AI 技能。桌面安装包也更小了。

<details>
<summary>English</summary>

- Pin the recommendation source while switching cards. Shift-select a range to add multiple cards to a board.
- Enable on-device semantic recommendations in Related → … → Recommendation settings. Indexes and feedback stay local. Each device builds its own index.
- Continue, collapse and nest quotes. Improved folding headings, code blocks and popup editing. Select All followed by Delete now clears the card.
- Edit PDF excerpts directly without duplicating highlight cards. Organize excerpts in mind maps and export cards as images.
- Customize the sidebar per workspace and use notes as AI skills. Desktop downloads are smaller.

</details>

## [v1.0.0](https://github.com/atlas-comstock/hikabase-public/releases/tag/v1.0.0) · 2026-12-21

- Hikabase 首个正式版。把阅读摘录变成卡片，在白板上连接想法，再用 AI 追问。笔记保存在本机。
- 桌面版新增创始用户激活码。打开「设置 → 授权」输入 HIKA 开头的激活码，试用到期后也可以选择「已有授权码」。
- 每个创始激活码可登记 3 台电脑。每台首次激活需联网，无需注册，之后本地功能可永久离线使用。云服务另计。
- 保留原有永久授权和订阅。升级前建议导出完整工作区备份，换机时请保留激活码。

<details>
<summary>English</summary>

- The first stable release of Hikabase. Turn highlights into cards, connect ideas on a whiteboard and explore them with AI. Notes stay on your device.
- Activate a founder code starting with HIKA in Settings → License, or choose “I have a license code” after the trial ends.
- Register up to three computers per founder code. Activate each once online without an account, then use local features offline permanently. Cloud services are separate.
- Existing perpetual licenses and subscriptions remain valid. Export a full workspace backup before upgrading and keep your code for new computers.

</details>

## [v0.1.0-beta.33](https://github.com/atlas-comstock/hikabase-public/releases/tag/v0.1.0-beta.33) · 2026-12-18

- 阅读台书架可导入 Markdown、TXT、微信读书和 Kindle 摘录。同一本书的不同版本可以关联，保留各自的阅读位置。
- 桌面版支持在应用内打开微信读书等阅读网站，可将网页停靠在侧栏，边读边记。修复部分已收藏书籍重新打开时显示 404 的问题。
- 在线书籍加入书架后会出现在「继续阅读」。支持自动获取封面，右键可更换封面，缩略图仅保存在本机。
- 改善大型工作区从书架和卡片浮窗移到废纸篓时的响应，并显示处理进度。

<details>
<summary>English</summary>

- Import Markdown, TXT, WeRead notes and Kindle highlights into Bookshelf. Group editions while keeping each reading position.
- Open reading sites such as WeRead in the desktop app and dock a live page beside your notes. Fixed a 404 when reopening some saved books.
- Saved online books appear in Continue Reading. Fetch covers automatically or change them from the context menu. Thumbnails stay on this device.
- Keep Bookshelf and card popups responsive while moving items to Trash in large desktop workspaces.

</details>

## [v0.1.0-beta.32](https://github.com/atlas-comstock/hikabase-public/releases/tag/v0.1.0-beta.32) · 2026-12-18

- 首次设置和 AI 设置新增 DeepSeek 快速连接。粘贴密钥即可验证并保存，验证失败会保留原连接。
- 白板首页新增最近访问栏和列表视图。悬停预览白板，一键在地图中定位，也可以按名称、打开时间或修改时间排序。
- 左侧栏的「已固定」和「最近打开」可分别折叠，拖动标签即可固定或取消固定。修复从地图和快捷导航打开白板后漏记或顺序不对的问题。
- 从卡片边缘拖出连线，单击调整线型和两端箭头，双击直接输入文字。白板快捷导航中的新建与重命名也有了明确的确认步骤。
- 白板侧栏可在全部、相关和最近的卡片间切换。根据当前白板或选中内容在本地查找关联卡片，预览后可直接拖入白板。
- 阅读台新增 RSS 订阅发现、相似文章分组和本地推荐。可以撤销推荐反馈，译文支持 Markdown，AI 提炼后可直接查看卡片草稿。
- 修复部分设备因无法访问安全存储而不能继续使用已验证登录的问题。设置中可以查看当前版本。

<details>
<summary>English</summary>

- Connect DeepSeek in first-run setup or AI settings. Paste your key to verify and save it. Failed checks leave your existing connection intact.
- Preview recent whiteboards on hover, locate them on the map, or switch to a list sorted by name, last opened or last modified.
- Collapse Pinned and Recently opened independently. Drag tabs between groups to pin or unpin them. Board visits from the map and quick navigation now appear in the correct order.
- Drag from a card edge to connect cards. Click a line to style it or change arrowheads, and double-click to add text. Quick navigation now asks for a name when creating or renaming a whiteboard.
- Browse all, related or recent cards in the side panel. Find related notes locally using the current board or selection, preview them and drag them onto the board.
- Discover feeds, group similar articles and get local recommendations in the reading desk. Undo feedback, read formatted Markdown translations and review AI-generated card drafts.
- Fixed a desktop sign-in issue when secure storage is unavailable. Settings now shows the installed version.

</details>

## [v0.1.0-beta.31](https://github.com/atlas-comstock/hikabase-public/releases/tag/v0.1.0-beta.31) · 2026-12-16

- 在白板右侧阅读 PDF 或卡片时，新高亮会直接放到当前白板。撤销一次即可同时移除高亮和对应的白板卡片。
- 可以在卡片库和卡片编辑器中修改 PDF 摘录，保留原文定位。已高亮的段落不再显示重复的「创建卡片」按钮。
- 跨页高亮保存为一条摘录，可调整选区范围。修复同一条高亮重叠处颜色变深的问题。
- 白板右上角的 AI 和参考卡片可以直接切换。右侧卡片随内容调整高度，修复折叠时边框断开的问题。
- 工作区切换入口更醒目，和云备份状态分开显示。调整了 AI 助手的留白，并更新预测示例。

<details>
<summary>English</summary>

- Highlight a PDF or card in the whiteboard side panel to place the passage on the current board. Undo once to remove both the highlight and its board entry.
- Edit PDF excerpts in the card library or inside a card without losing the original location. Existing highlights no longer offer a redundant Create card action.
- Cross-page highlights stay together as one excerpt. Adjust the range without darkening overlapping parts of the same highlight.
- Switch directly between AI and reference cards. Side panel cards fit their content and keep a continuous border when collapsed.
- The workspace switcher is easier to find and separate from backup status. Updated the AI assistant spacing and the prediction example.

</details>

## [v0.1.0-beta.30](https://github.com/atlas-comstock/hikabase-public/releases/tag/v0.1.0-beta.30) · 2026-12-16

- 在左上角的工作区菜单中，新建、切换、重命名或排列工作区。误删后可从「已删除」恢复。
- 每个工作区都有独立的卡片、白板、标签、日记、待办、搜索和 AI 对话。新增工作区只保存在本机，云备份目前仅适用于原工作区。
- 桌面端切换工作区时保留当前窗口，切回时可继续上次浏览的页面。大工作区打开更快，重复附件只占一份磁盘空间。
- 白板总览会根据预览框大小调整文字和细节。框选时可以实时看到选中的卡片，白板标题也支持换行。
- 修复了粘贴后光标停在文字前、插入图片多出空行，以及用快捷键打开浮动卡片后需要再次双击才能编辑的问题。
- 原「收件箱」更名为「阅读台」。AI 助手会显示当前使用的资料范围，可以从首页继续最近的对话。
- 改进了 Obsidian 文件夹导入、本地 Codex 启动检测和桌面更新提示。

<details>
<summary>English</summary>

- Open the top-left space menu to create, switch, rename or reorder workspaces. Restore a workspace from Deleted.
- Cards, whiteboards, tags, journals, tasks, search and AI chats stay separate. New workspaces are local to this device. Only the original workspace supports cloud backup.
- Switch workspaces in the same desktop window and resume where you left off. Large libraries open faster and identical attachments share one copy on disk.
- Whiteboard previews adapt to the available space. See cards selected as you drag and use multiple lines in board titles.
- Pasting now leaves the cursor after the text. Inserting images no longer adds a blank line. Edit a card directly after opening it in a popup with the keyboard.
- The AI assistant shows which sources it will use and lets you resume recent conversations from its home screen. The Chinese name for Inbox is now 阅读台.
- Improved Obsidian folder imports, local Codex detection and desktop update notifications.

</details>

## [v0.1.0-beta.29](https://github.com/atlas-comstock/hikabase-public/releases/tag/v0.1.0-beta.29) · 2026-12-15

- 网页版按账户分开保存笔记。早期本地笔记可在原浏览器中导出，再恢复到个人账户。修复了输入后立即刷新可能丢失卡片的问题。
- 首次设置可以读一篇示例文章。白板首页可继续最近的阅读、查看摘录和待回顾的预测。
- 注册时可验证邮箱，忘记密码可用邮箱验证码登录或重设密码。支持 Google 登录。云备份单独邀请，已有账户可以在「设置 → 云备份」兑换邀请码。
- 在卡片里跨段选中文字，就能高亮、写批注。点高亮可以重新编辑，或从「高亮」列表回到原文。
- RSS 文章可以在浮窗或新标签页打开。微信文章切到「阅读模式」后也能高亮和批注。
- 长卡片里输入、批量设置格式和撤销操作更流畅。
- 修复了保存时打开「高亮」可能导致窗口空白，以及白板卡片圆角有时拖不动的问题。
- 连续调整预测概率后，恢复备份也能保留正确的修订顺序。
- 升级后可从左下角查看新功能。以后也能在「设置 → 关于 Hikabase」离线查看更新日志。

<details>
<summary>English</summary>

- Web accounts now keep separate local libraries. Export earlier notes in the original browser and restore them to your account. Fixed missing edits on quick reloads.
- Try a sample article during setup. Resume recent reading, highlights and predictions from the whiteboard overview.
- Verify your email at signup. Sign in with Google or an email code, or use a code to reset your password. Cloud backup is by invitation. Redeem a code in Settings → Cloud backup.
- Select text across paragraphs in a card to highlight it and add a note. Click a highlight to edit it, or jump back from Highlights.
- Open RSS articles in a popup or a new tab. Switch supported WeChat articles to Reading mode to highlight and annotate them.
- Typing, formatting multiple paragraphs and undoing changes are smoother in long cards.
- Fixed a blank window when opening Highlights during a save and made the rounded corners of whiteboard cards easier to resize.
- Restoring a backup keeps prediction revisions in order, even when you make several changes in quick succession.
- After an update, see what’s new in the lower left. Revisit the changelog offline in Settings → About Hikabase.

</details>

## [v0.1.0-beta.28](https://github.com/atlas-comstock/hikabase-public/releases/tag/v0.1.0-beta.28) · 2026-12-10

- 用卡片记录想法，在白板上连接相关内容，也可以直接编辑本地 Markdown 文件。
- 在收件箱阅读 RSS、PDF 和 EPUB，高亮重要段落或将选段存为卡片。
- 围绕资料向 AI 追问，把值得保留的回答和图表存为卡片。
- 记录二元预测和每次概率调整，用校准图与 Brier 分数复盘判断。

<details>
<summary>English</summary>

- Capture ideas in cards, connect them on a whiteboard or edit local Markdown files directly.
- Read RSS articles, PDFs and EPUBs in the Inbox, highlight passages or save them as cards.
- Ask follow-up questions about your material and keep AI answers and diagrams as cards.
- Track yes-or-no predictions and probability changes, then review your forecasts with a calibration chart and Brier score.

</details>

<!-- /hikabase:updates -->
