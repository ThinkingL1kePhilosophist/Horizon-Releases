# Changelog

## 0.8.0 — Your sidebar, and a lot of fixes

- **Secretary:** in its messages, click the circle to complete a task and the title to open it; click empty space to fold the task away. The scroll bar sits at the window's edge.
- **Choose your sidebar:** Settings → Sidebar. Secretary, My Day, Important, Planned and All Tasks always stay; Goals, Calendar, Habits, Review, Journal, Study and your lists are up to you. Hiding a page deletes nothing: it stays in the Go menu, and Study comes back while its timer is on.
- **Habits:** archived ones have their own section and can be restored.
- **Fixed, repeats:** the next task keeps its list, category and importance; one on the 31st returns to the 31st after a shorter month.
- **Fixed, calendar:** a calendar that goes missing for a while no longer clears your tasks' dates or stops habits from syncing.
- **Fixed, backups:** restoring stops if the copy of your current data can't be saved first; a few more task details are kept in backups.
- **Fixed, Undo:** it takes back only what that one change altered, not what you edited since.
- **Fixed, secretary:** one kind of answer could close the app; a task changed or deleted while it was thinking is handled; a background error no longer replaces your question's; a routine's set time or last day can be taken away by asking.
- **Fixed, elsewhere:** dates move on by themselves after midnight; the Study page fits a narrow window; the sidebar is no longer so narrow that names are cut short; updates are looked for daily even if Horizon stays open.

中文：**秘书**的消息里，点圆圈直接完成任务，点标题打开任务，点空白处收起；滚动条贴到窗口最右侧。**侧边栏自己选**（设置 → 边栏）：秘书、我的一天、重要、计划内、全部任务固定显示，其他页面和清单自己决定；隐藏不会删除内容，仍可从“前往”菜单打开，学习计时时“学习”会自动显示。**习惯**归档后可以恢复。修复：重复任务的下一次会保留清单、类别和重要标记，31 号的任务在短月之后会回到 31 号；日历暂时消失时不再清掉任务日期；恢复备份前如果存不下当前资料的副本就会停止；撤销只收回那一次的改动；秘书的一种回答可能让应用退出，等它回答时任务有变化也能正确处理；过了午夜日期会自动更新；窄窗口里学习页不再被切掉；侧边栏不再窄到截断名字；Horizon 一直开着也会每天检查更新。

## 0.7.0 — A secretary that looks things up

- **Secretary, its own page** at the top of the sidebar, with the count of new messages.
- **It looks things up:** in Horizon before answering (tasks, lists, goals, study time, earlier chat), and on the web when a question needs current information. Sources are listed under the message with each site's icon; links open in your browser. Asked where a place is, it adds a Maps link.
- **It makes the changes you ask for**, at once and with Undo: dates, reminders, repeats, notes, renames, deletes and more. Its own ideas come as a card with the exact change, to confirm.
- **Follows and routines:** ask it to keep an eye on a topic, or to do something at a set time (“every Sunday at 9 pm, help me look back on the week”).
- **A more natural chat:** send several messages and get one answer; when an answer takes a while, it may say so first. It remembers what it sent you, and folds older chat into a summary (Settings → Secretary → Chat Memory).
- **Reasoning: Automatic.** Quick replies think less, planning thinks more. You can still pick a level.
- **Journal:** Day Summary with what you studied and finished that day; 16 more faces; a star for important days; swipe sideways with two fingers to change days. A day's mark can change until 3 am the next day, then stays. The cursor keeps the height of the letters.
- **Study:** a focus mode that fills the page; the time in the menu bar; pick or change the task while timing; marks and a few words on how each stretch went. A stretch left running overnight stays on its own day.
- **Privacy:** the secretary's web searches and the icons of source sites are new network requests; see [Privacy](PRIVACY.md). The app files no longer contain the developer's folder path.

中文：**秘书**在左侧栏最上面有了自己的页面。回答前会先在 Horizon 里查，需要最新信息时上网查，来源列在消息下面，问地点会附地图链接；你要的改动它直接做好，可以撤销，它自己想到的改动做成卡片等你确认；可以让它关注某个主题，或按时做例行的事；可以连发几条消息一起回答，回答要等时可能先说一句；它记得自己发过什么，较早的聊天会压缩成摘要；推理新增“自动”。**日记**新增当天总结、16 个新表情、重要日子的星标和双指左右滑换天；当天的标记到第二天凌晨 3 点前可改；光标高度和文字一致。**学习**新增铺满整页的专注模式、菜单栏显示时间、计时中可选或换任务、每段学习的标记和感受；忘了结束的计时留在当天。**隐私**：秘书上网搜索和来源网站的图标是新增的网络请求，见[隐私说明](PRIVACY.md)；应用文件不再含有开发者本机的文件夹路径。

## 0.6.1 — New address

- The project moved to [github.com/ThinkingL1kePhilosophist/Horizon-Releases](https://github.com/ThinkingL1kePhilosophist/Horizon-Releases). Horizon now checks for updates there; nothing else changes. Old links still lead here for now.

中文：项目地址改为 github.com/ThinkingL1kePhilosophist/Horizon-Releases，Horizon 改从新地址检查更新，其他没有变化。旧链接暂时仍会自动跳转到这里。

## 0.6.0 — Study

- **Study:** a new page in the sidebar with a timer that counts down or up, on a task or on its own. Start from the page or from any task (“Start Studying”). Switch either way mid-stretch: counting up keeps the time so far; counting down asks how long (hours, and minutes in tens) and keeps the total. A comet lap and a ripple when a stretch starts.
- **The ring:** each hour counting up is a lap in its own color, far apart in hue from the lap before, laid over it 10% darker. The digits change one at a time, quietly. A floating timer matches it and, locked, stays above other windows.
- **Breaks and away:** one break length of your own; when a break ends, the Dock icon bounces once or until you're back. The timer pauses on its own when the screen locks, the Mac sleeps, or you've been away a while (15 minutes unless you change it).
- **Goal, streak and calendar:** a daily goal in hours and minutes, a streak that lights up when today's study starts, and a month calendar shaded by time studied, with the day's time when you point at it. Each stretch can take a mark for how it felt.
- **Tasks keep their place:** a task with no date isn't added to My Day just because you studied it; after a stretch, “Decide Later” leaves it as it was. Starting the task you're already studying just opens the page.
- **Review:** page back through weeks and months. Point at a day to see what you finished; study time as a bar a day (each task's time on a week, the total on a month), with the change on the period before. A goal finished shows at 100% only in the week or month it was finished. Parts with nothing in them are left out.
- **Journal:** the size you pick becomes the size new pages start in; line spacing from 1.0 to 2.0, kept for every page; a settings button by the page for text size, whether the secretary may read the journal, and exporting all days, this year or this month as PDF or Markdown. The ✨ button on journal pages is gone.
- **Secretary:** each request carries one line on your study time (today, this week, and the three things studied most). See [Privacy](PRIVACY.md).
- The sidebar keeps room for its labels at larger text sizes. Backups include study stretches.

中文：新增**学习**页：可对任务倒计时或正计时，也可以单独计时；从学习页或任何任务（“开始学习”）开始。中途可互相切换：转正计时带上已学时间，转倒计时先问要多久（小时和以 10 分钟为一档的分钟），总时长照常累计。开始时有彗星绕圈和波纹。正计时**每满一小时一圈**，每圈换一种与上一圈色相相差很远的颜色，叠在调暗 10% 的上一圈上；数字逐位安静地变化；悬浮小窗同步，锁上后停在最上面。**休息**时长自定，结束时 Dock 图标跳一下或一直跳到你回来；锁屏、睡眠或离开一段时间（默认 15 分钟）会**自动暂停**。有以小时和分钟设定的**每日目标**、开始学习时点亮的**连续天数**、按学习时长深浅显示并可悬停看时长的**月历**，每段学习可打心情标记。没有截止日期的任务不会因为学了而被加进“我的一天”，学完可选“**之后再说**”；正在学的任务再点开始只会打开学习页。**回顾**可往前翻周和月：指向某天看完成了什么；学习时长按天显示为柱状图（按周时列出各任务时长，按月只显示总时长），并显示与上期相比的变化；已完成的目标只在完成的那一期显示 100%；没有内容的部分自动隐藏。**日记**：选过的字号成为新页面的默认字号；行距 1.0–2.0，设一次每页都用；页面旁新增设置按钮，可设字号、是否允许秘书读日记，并把全部、今年或本月的日记导出为 PDF 或 Markdown；去掉了日记页的 ✨ 按钮。**秘书**的每次请求会带一行学习摘要（今天、本周，以及学得最多的三件事），详见隐私说明。文字放大时侧边栏会留够宽度。备份包含学习记录。

## 0.5.0 — Journal

- **Journal:** a page for each day in the sidebar, apart from your tasks. Bold, italic, underline, strikethrough and text sizes with the Mac's shortcuts (⌘B, ⌘I, ⌘U, ⇧⌘X, ⌘+ / ⌘−), its own undo, saved as you type. Pasted text takes the journal's look and follows light and dark mode.
- **Marks:** a circle beside the date takes a mark for the day: how it went (done, halfway, missed, five arrows from way up to way down), 24 feelings, what the day held, and moments. Arrows grow from a dot; the rest spring in.
- **Month view and look back:** a dot under each day written (or its mark); a week or month at a glance with each day's mark, days written and the most common marks, plus, on request, a short look back from the secretary, kept on your Mac.
- **The secretary and the journal:** ask about your days in the chat and it reads only the pages that question needs, picked on your Mac by the dates and words in it, and may ask once to look further back. Nothing from the journal goes with any other request. Settings → Secretary → “Let the secretary read the journal” turns it off.
- **Chat history:** messages stay 90 days; older ones are archived to a readable file per month in Horizon's folder before they're removed.
- Backups include the journal. Tests and code tidied for what comes next.

中文：新增**日记**：左侧栏的独立页面，每天一页，和任务分开。支持加粗、斜体、下划线、删除线和字号，快捷键与 Mac 一致（⌘B、⌘I、⌘U、⇧⌘X、⌘+ / ⌘−），有独立的撤销，边写边保存。日期旁可以**打标记**：进展（完成、做了一半、没做到和五个方向的箭头）、24 个心情表情、做了什么、时刻，放上时带动画。**月视图**在写过的日子下显示一个点或标记；**回顾**面板按周或月显示每天的标记、写了几天、最常用的标记，还可以让秘书写一段简短回顾并保存在本机。**秘书读日记**只在你问起自己的日子时，而且只读需要的几篇（由 Horizon 在本机按问题里的日期和词挑选，必要时秘书可再要一次），其他请求不带任何日记；可在“设置 → 秘书”关闭。**聊天记录**保留 90 天，更早的会先按月存成本机可读文件再删除。备份包含日记。

## 0.4.1 — The secretary speaks your language

- The secretary now answers in the language Horizon is set to. Before, its instructions defaulted to Chinese, so it could reply in Chinese in the English interface. If you write to it in another language, it follows you.
- Usage terms now state plainly that Horizon is free for personal, non-commercial use only: no selling, charging, redistributing (including modified or renamed copies), or use in paid products or services without written permission. See [Usage Terms](USAGE.md).
- 0.4.0 users get this through the in-app update (“Update to 0.4.1” at the bottom of the sidebar).

中文：秘书现在按 Horizon 的界面语言回答（之前它的指令默认中文，英文界面下也可能用中文回答；你用别的语言写时它会跟着你）。使用条款明确写明仅限个人、非商业使用：未经书面许可，不得出售、收费、再分发（包括修改或改名后的版本）或用于付费产品和服务。0.4.0 用户可通过应用内更新（左侧栏底部“更新到 0.4.1”）获得。

## 0.4.0 — An optional AI secretary, voice capture, Review, and in-app updates

- **AI secretary (optional, off until you turn it on):** works through your own Claude Code or Codex, signed in with your own Claude or ChatGPT plan; Horizon has no AI service or API keys. It chats in a panel on the right with answers as cards and buttons, reads a task's notes and attachments, writes a morning brief, looks weekly at what keeps slipping, and may write on its own within the limits you set (how often, quiet hours, tone). It knows your calendar, habits, lists, goals, and an “About me” text, keeps memories, and learns from thumbs up and down. It suggests; nothing changes without a click. See the README and [Privacy](PRIVACY.md) for what is sent where.
- **Quick capture:** the secretary can file what you jot down as a task, list item, goal, or memory (it's saved as a task first, so nothing is lost). Optionally bring along the selected text from the app you're in, the selected mail in Mail or Outlook, or the browser page; **Services → Send to Horizon** too.
- **Voice capture:** a shortcut (⌃⌥V) turns speech into a task, recognized on the Mac when your language allows. Every shortcut can be a tap or a hold, so one key combination can do both.
- **Review:** a new page with tasks done this week or month, a bar per day with its count, categories, goal progress, and habits.
- **My Day:** today's calendar events in their own foldable section at the top, in time order. Tasks due or scheduled today count as being on My Day.
- **Tasks and All Tasks:** paste screenshots and files into notes; group All Tasks by due date or category, drag categories and tasks into order with a line showing where they'll land; keyboard navigation in task lists (↑ ↓, Space, Return…).
- **Settings:** language (English or Chinese) in Settings → General, dates as words (“in 2 days”) or as dates, automatic update checks.
- **In-app updates:** Horizon checks once a day and installs a signed update when you click. Updating by hand still works.
- **Backups:** besides the automatic backup, the first copy of each of the last 7 days is kept; backups also hold the secretary's memories, the category order, and attachments' pasted text.
- **Outside the App Sandbox:** needed for the secretary to start your AI tool. Data moves to `~/Library/Application Support/Horizon/` on first launch; the old sandbox folder is left as it was.

中文：新增可选的 AI 秘书（默认关闭，需自行打开；通过你自己的 Claude Code 或 Codex、用你自己的 Claude 或 ChatGPT 订阅工作，Horizon 不带 AI 服务也不用 API 密钥）：右侧聊天面板以卡片和按钮回答、读懂任务备注和附件、早间简报、每周回看拖延事项，并在你设定的频率、免打扰时段和语气范围内主动发消息；它了解你的日历、习惯、清单、目标和“关于我”，会记忆，也会根据点赞点踩改进，只提建议、不点不改。随手记可由秘书归档为任务、清单项、目标或记忆，并可带上当前 app 选中的文字、Mail/Outlook 选中的邮件或浏览器页面。新增语音随手记（⌃⌥V），每个快捷键可设短按或长按。新增“回顾”页。“我的一天”的日程移到顶部独立可折叠区域，今天到期或排程的任务算作在“我的一天”。备注可粘贴截图和文件；“全部任务”可按截止日期或类别分组并拖动排序（显示插入线）；任务列表支持键盘操作。设置里可切换中英文、日期显示方式和自动检查更新。新增应用内更新。备份额外保留最近 7 天每天一份，并包含秘书记忆、类别顺序和附件文字。应用不再使用沙盒，首次启动会把资料移到 `~/Library/Application Support/Horizon/`，旧目录保持不变。

## 0.3.0 — Lists, search, undo, and a deadline countdown

- Lists: your own lists (for example “Groceries” or “Homework”) under the smart lists, with a name, color, and icon, drag to reorder, and “@list” when adding a task. A task can be in a list and linked to a goal. Lists are part of backups; older backups still restore.
- Search (⌘F): task titles, notes, and steps (completed tasks included), goal, habit, and list names, and Apple Calendar events, grouped, with the matching words marked. An event opens in the month calendar and is pointed out for two seconds.
- Undo (⌘Z): deleting tasks, goals, lists, and habits, completing, My Day, importance, due date, time, repeat, reminder, goal and list changes, calendar moves, and habit check-ins. Deleting shows an “Undo” bar for a few seconds.
- Quick add recognizes repeats: “每天”, “每周一三五”, “每两周”, “隔周”, “工作日”, “每月15号”, “每晚9点”, “every mon and thu”, “every other week”, “monthly”, and more. “周末” and “this weekend” mean the coming Saturday.
- My Day countdown: the next few important due dates, goal deadlines, and exam- or deadline-like calendar events within 30 days, with the days left. Right-click to hide one.
- Drag any task onto My Day, Important, Planned, a list, or a goal in the sidebar.
- Due-date menus have “This weekend” (Saturday).
- Calendar: scroll over the month to turn the page; a month cell that is short of room shows the event's name, shortened, rather than only its time.
- Back and Forward between lists (⌘[ / ⌘]), a sidebar that slides over narrow windows, a larger toolbar and search field, smoother resizing, and a bigger, bolder “Today” due label. Overdue stays red.

中文：新增自定义清单（名称、颜色、图标、拖动排序，添加任务时用“@清单名”放入；清单会一起备份，旧备份仍可恢复）、⌘F 搜索（任务标题、备注、步骤、目标、习惯、清单和苹果日历日程，结果分组并标出匹配文字，点日程会在月视图中高亮两秒）、⌘Z 撤销（删除、完成、日期、重复、提醒、目标、清单、日历拖动和习惯打卡等，删除后显示几秒“撤销”条）、快速添加识别重复说法（“每周一三五”“隔周”“工作日”“every mon and thu”等）和“周末”、“我的一天”顶部的截止倒计时、把任务拖到左侧栏的列表或目标、截止日期菜单的“这周末”、月视图滚动翻页且格子里优先显示事件名称，以及栏目间返回/前进、窄窗口覆盖式侧栏、更大的工具栏和搜索框、更顺滑的窗口缩放、加大加粗的“今天”截止标签。

## 0.2.0 — Reminders, repeats, quick capture, and backups

- Repeating tasks: daily, weekdays, weekly, monthly, yearly, or custom (every N days/weeks/months/years, weekly on chosen days). Completing one creates the next with its time and reminder; unchecking takes it back.
- Reminders: “Remind me” 10 or 30 minutes before a task starts or at a custom time, plus optional automatic reminders before scheduled tasks, on the morning a task is due, and at habit times. Complete, check in, or snooze from the notification.
- Quick capture: a changeable global shortcut (⌃⌥N by default) opens a slim “Add a task” bar over any app, including full-screen ones; a menu bar window lists today's tasks and habits.
- Smart add in every add field: dates, times, lengths, “!” for important, and “#goal” in English or Chinese, shown as chips before adding.
- Calendar: a month view, a list of calendars grouped by account with Select All / Deselect All, and drag a task onto a day to make it due.
- Apple Calendar: tasks with only a due date are written as all-day events (switchable), and “Import from Calendar” in Planned adds upcoming events as tasks that follow their event. Holiday, birthday, and declined events are not imported.
- My Day: holidays and other all-day events sit above “Add a task”; right-click an event to remove it from today or hide its calendar.
- Backup: one automatic backup file replaced as you work, a copy kept before any restore, a choosable folder, and JSON export and import.
- Comfort: text size from 85% to 150% (⌘+ / ⌘− / ⌘0), drag sidebar lists into your own order, click empty space to close the task panel, completed tasks leave Planned after a moment, and goal deadlines use the month calendar.
- macOS now keeps Horizon's calendar permission across updates. The public build no longer includes the debugger entitlement.

中文：新增重复任务（每天、工作日、每周、每月、每年和自定义）、提醒（开始前 10/30 分钟、自定时间，以及排程任务、到期当天和习惯的自动提醒，可在通知上完成或稍后提醒）、全局快捷键快速记录（默认 ⌃⌥N，可改）和菜单栏窗口、所有添加框的中英文日期时间识别、日历月视图与按账户分组的日历显示开关、截止日期写入苹果日历的全天日程、“从日历导入”到“计划内”、“我的一天”顶部的节假日条（右键可移除或隐藏该日历）、单文件自动备份与 JSON 导出导入、文字大小调整、左侧栏目拖动排序等。更新后系统会保留日历权限；公开版本移除了调试权限。

## 0.1.0 — First public Mac preview

- A standalone Universal app for Apple silicon and Intel, sandboxed, with no third-party libraries.
- My Day: today's tasks, tasks due or scheduled today, Apple Calendar events, and timed habits in one list; it starts fresh every day.
- Long-term and optional short-term goals with optional deadlines, progress roll-up, and a goals overview with achieved and archived goals.
- Tasks with steps, notes, importance, goal links, and a due-date menu (Today, Tomorrow, Next week, or pick a date).
- Habits every day, on certain weekdays, or N times per week, with streaks, a 7-day check-in strip, and an optional set time.
- Day and week calendar with drag to schedule, and two-way sync of scheduled tasks and timed habits with a “Horizon” calendar in Apple Calendar.
- “Gone quiet” hints for undated tasks and quiet goals, plus daily suggestions for tasks untouched for at least 3 days.
- Keyboard shortcuts, completion sound, confetti, drag to reorder, layouts for narrow windows, and English/Chinese interfaces.
- Blue black-hole icon with a glowing checkmark.

This is the first public download of this app. It is not Developer ID signed or notarized. Intel hardware, older macOS versions, and a separate clean-Mac first install remain untested.

中文：首个公开 Mac 预览版，提供独立通用应用下载。包含“我的一天”（任务、日历日程与定时习惯合并显示）、长期/短期目标与进度、目标总览、任务步骤与截止日期菜单、三种频率的习惯与连续天数、日/周日历与拖动排程、苹果日历双向同步、“久未推进”提示与每日推荐、快捷键、小窗口布局和中英文界面。图标为蓝色黑洞与发光对勾。
