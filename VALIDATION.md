# Validation Scope / 验证范围

This preview has been checked on the development Apple silicon Mac running macOS 27.2. A successful build is not a claim that every supported Mac or first-download security flow has been tested.

## 0.8.0

- 362 unit tests pass. New ones cover the ends of weeks and months, times after midnight, repeats, undoing one change without taking later ones with it, and tasks changed or deleted while the secretary is busy.
- Updating from the published 0.7.0 download, with invented data in a separate copy: it found 0.8.0 on a local server, verified the signature, replaced itself and reopened; every task, step, habit, goal, list, journal page and study stretch was still there.
- By hand in a separate copy: completing and opening tasks from the secretary's messages, the sidebar choices, archiving habits, the month calendar, and the Study page in wide and narrow windows.
- Not tried with a live AI answer for this version, or against a real calendar being removed; both are covered by reading the code and, where possible, unit tests.
- Known limit: traveling across time zones can move a date without a time by a day.

## 0.7.0

- 345 unit tests pass. New ones cover the chat context and its summary, links and sources, web requests, routines, the secretary's changes and Undo, Horizon's read-only tools, and the Day Summary.
- Updating from the published 0.6.1, with invented data in a separate copy: it found 0.7.0 on a local server, verified the signature, replaced itself and reopened; every task, habit, goal, list, journal page and study stretch was still there.
- With Codex and invented data: chat, several messages answered together, web answers with sources, a followed topic, and place links. Claude Code was not tried again for this version beyond its command lines in unit tests.
- **Correction:** the app files of 0.1.0 to 0.6.1 contain the developer's home folder path in their debug symbols, which the earlier scan missed. It exposes nothing about users or their data. 0.7.0 ships without those symbols, and the release script now stops if a path is found.
- Two-finger swipes in the journal were not tested with a real trackpad by the packager.

## Public-Packaging Checks (0.5.0)

- Optimized Universal build with native `arm64` and `x86_64` slices and a macOS 15.0 minimum target. The bundle contains the app, the small `horizon-mcp` helper, the icon, the asset catalog, and English/Chinese strings; it links only Apple system frameworks.
- Ad-hoc signature and hardened runtime verified. Entitlements are limited to calendars, Apple Events, and audio input; no App Sandbox (see [Security](SECURITY.md)) and no debugger entitlement. The signing requirement is the same identifier as 0.2.0–0.3.0, so calendar permission carries over. The ZIP was extracted again and its signature verified.
- Pattern scans of the app bundle (all strings in every file) and of the public files found no local home paths, account names, email addresses, or text from the developer's own tasks, goals, lists, or secretary memories. Public images were checked for metadata. These checks reduce accidental disclosure; they are not an independent security audit.
- Screenshots come from the actual 0.4.x release builds (and, for some views, 0.3.0) with invented, in-memory data and Apple Calendar turned off. The two secretary chat screenshots are real answers from Claude Code (Sonnet) to that invented data, in English and in Chinese, and confirm that it answers in the interface language.
- The release provides a SHA-256 checksum and a signed update feed.

## Automated Tests

217 unit tests pass. Beyond the areas from earlier versions (habits and streaks, goal progress, My Day, calendar layout and sync, “gone quiet” and suggestions, lists, repeats, reminders, date recognition, backups, search, undo, countdown, sidebar drops), they cover:

- the secretary's exact command lines for Claude Code and Codex (tools, MCP servers, and saved sessions off), JSON answers and their validation, what each request includes, memories and their limits, and the alert and proactive-message limits (how often, gaps, quiet hours);
- the journal: formatting shortcuts and toggles, sizes, saving and reloading every style, one entry per day, marks (including old ones still loading), backups with the journal, the month and week math, and the secretary's look back (only that stretch's pages, within a budget, kept until the pages change, repeated lines dropped);
- what the secretary reads from the journal: nothing in any request but chat; in chat, only pages picked by the question's dates and words, only when the question is about the user's days, within a budget, with one lookup at most; nothing at all with the setting off;
- chat messages archived to monthly files and deleted after 90 days, and kept when the archive can't be written;
- the secretary answering in the interface language;
- the secretary staying **off** for new installs, staying on for someone who already used it, and refusing to send anything while off;
- quick-capture filing, message retention, learning from ratings, working-rule limits;
- update signatures (a forged one is rejected) and version comparison;
- Review statistics, My Day's calendar section, chat cards, shortcut tap/hold sharing, voice permission requests not crashing, and keyboard navigation.

## Hands-On Checks

In a separate copy of the app with its own identifier and data folder (so the developer's real data was never touched), using invented data:

- **Updating from the published 0.4.1:** the actual 0.4.1 download, given some data, found 0.5.0 on a local test server, installed it and reopened as 0.5.0; the data was still there, the journal's table was created, and a journal page saved. An update whose signature didn't verify was refused and 0.4.1 kept running.
- **Journal:** writing in Chinese and English; ⌘B, ⌘I, ⌘U, ⌘+ and ⌘− (without marking a task or changing the app's text size) and ⌘Z; marks and their animations; the month view; the look back with a real summary from Claude Code; questions in the chat answered from the right pages, with one lookup when needed. Request sizes stayed around 1,200–1,300 characters for a chat question and 400–800 for a look back.
- **In-app update, end to end (0.4.0):** an “old” copy found a new version on a local test server, downloaded it, verified the signature, replaced itself, and reopened as the new version. A version with a forged signature was refused, the app kept running unchanged, and the sidebar said why.
- **Secretary off by default:** a fresh install shows the explanation and the Turn On button, and makes no requests.
- My Day with the calendar section, Review for a week and a month, and the English and Chinese interfaces.

On the development Mac with the developer's own data and Claude Code: chat, task briefs, proactive messages, quick-capture filing, bringing along a selection, chat pictures, the calendar context, the quick-capture shortcut opening and closing the panel, and the 0.3.0 → 0.4.0 data move out of the sandbox.

## Remaining Limits

- Intel hardware, older macOS versions, and first installation on a separate clean Mac have not been tested.
- Voice capture with real speech was not tried after the last fix; the permission path is unit-tested. Hover labels on the Review chart were not checked with a real mouse.
- Codex was checked less than Claude Code. AI answers depend on the model and can be wrong; the secretary was tested for behaviour (limits, opt-in, filing), not for the quality of every answer.
- Reading the selection works only in apps that expose it to Accessibility or respond to ⌘C; new Outlook does not expose mail to AppleScript, so selecting the text is the way there.
- Notification delivery depends on macOS permission and Focus settings. Sync against every calendar provider (iCloud, Exchange, Google, local) was not tested.
- No iCloud sync between Macs, iPhone app, or Apple Reminders integration. Data is not independently encrypted. Force quitting can lose the most recent change.

## 中文摘要

**0.8.0：**362 个单元测试通过。用虚构数据在独立副本里，从已发布的 0.7.0 实测应用内更新到 0.8.0，任务、步骤、习惯、目标、清单、日记和学习记录都在；手动检查了在秘书消息里勾选和打开任务、侧边栏选择、习惯归档、月历和宽窄窗口里的学习页。这一版没有用真实的 AI 回答测试，也没有实测真实日历被移除的情况。已知限制：跨时区旅行时，没有时间的日期可能偏一天。

**0.7.0：**345 个单元测试通过。用虚构数据在独立副本里，从已发布的 0.6.1 实测应用内更新到 0.7.0，任务、习惯、目标、清单、日记和学习记录都在。用 Codex 实测了聊天、连发消息、带来源的联网回答、关注和地点链接；Claude Code 这一版只用单元测试检查了命令行。**更正：**0.1.0 到 0.6.1 的应用文件在调试符号里带有开发者本机的文件夹路径，之前的扫描没有发现；它不涉及任何用户或用户数据。0.7.0 已去掉这些符号，发布脚本以后发现路径就会停止。打包时没有用真实触控板测试日记的双指滑动。

0.5.0 在开发用 Apple 芯片 Mac（macOS 27.2）上检查：通用构建（含 `horizon-mcp` 小助手），临时签名与加固运行时有效，权限只有日历、Apple 事件和麦克风，不使用沙盒、不含调试权限，签名要求与此前相同，日历权限会保留；解压后签名有效。对应用包所有文件的字符串和公开文档做了扫描，没有发现本机路径、账户名、邮箱，也没有开发者自己的任务、目标、清单或秘书记忆内容；截图来自发布版本和内存中的虚构数据，日历和秘书均关闭。217 个单元测试全部通过，新增覆盖日记（格式、保存、标记、备份、回顾）、秘书读日记的范围和开关、聊天记录 90 天归档后删除；从已发布的 0.4.1 实测应用内更新到 0.5.0，资料保留、日记正常，新增覆盖秘书按界面语言回答、秘书的命令行参数、请求内容、记忆、主动消息限制、**新安装默认关闭且关闭时不发送任何内容**、随手记归档、消息保留、更新签名（伪造签名会被拒绝）、回顾统计、快捷键短按/长按和键盘操作等。在独立测试副本中实测了完整的应用内更新（下载、验签、替换、重新打开），以及伪造签名被拒绝并在侧栏说明原因；还实测了新安装时秘书默认关闭。开发者本机用真实资料和 Claude Code 实测了聊天、读任务、主动消息、随手记归档、带上选中内容和从 0.3.0 沙盒迁移资料。尚未实测：Intel 真机、旧系统、全新 Mac 首次安装、真实语音输入、回顾图表的真实鼠标悬停；Codex 检查得比 Claude Code 少；AI 回答的质量取决于模型，可能出错。
