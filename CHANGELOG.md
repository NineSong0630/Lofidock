# Changelog

All versions are on the [Releases](https://github.com/NineSong0630/Lofidock/releases) page. LofiDock updates itself, so you don't need to download them by hand.

## 1.3.2 — 2026-12-29

### Improved · 优化

- Settings open faster
  打开设置更快

### Fixed · 修复

- The Recycle Bin did not open or close
  回收站无法打开或收起
- Folder and document icons took another program's window for their own
  文件夹和文档图标误认其他程序的窗口
- A video added twice in a row was compressed twice
  短时间内重复添加同一视频时重复压缩

## 1.3.1 — 2026-12-29

### Improved · 优化

- Settings give their memory back while they are put away
  设置窗口收起后自动释放内存
- Smoother the first time settings open
  首次打开设置更流畅
- The mouse pointer page uses less power
  鼠标指针页占用更低
- One switch for each kind of lyrics
  精简重复的歌词开关

### Fixed · 修复

- Opening a right-click menu turned off settings such as the lock and lyrics
  打开右键菜单时，锁定、歌词等设置被关闭
- Stalls caused by high processor use
  处理器占用过高引起的卡顿
- Taking a screenshot was mistaken for full screen
  截图时误判为全屏
- The folder panel paused when clicked quickly
  连续点击文件夹时面板停顿
- Some widget previews were empty
  部分组件的预览为空白

## 1.3.0 — 2026-12-27

### New · 新增

- Folders and boxes open out of their Dock icon
  文件夹和收纳格从 Dock 图标中展开
- Click the LofiDock icon to put the settings away or bring them back
  点击 LofiDock 图标可收起或展开设置窗口

### Improved · 优化

- Springy motion for buttons, switches and pages
  按钮、开关和翻页采用弹性动画
- A softer start, and settings reopen faster
  启动画面更柔和，再次打开设置更快
- Interface transparency is now on the General page
  界面透明度移至常规页
- Clearer settings icons, easier with keyboard and wheel
  设置图标更清晰，键盘和滚轮操作更方便

### Fixed · 修复

- A short stall when the song changes
  切换歌曲时短暂卡顿
- Chrome in full screen was not recognised
  Chrome 全屏时未被识别
- The Dock showed up in the minimise animation
  收起窗口的动画中出现 Dock

## 1.2.9 — 2026-12-26

### New · 新增

- Change lyrics: see every version and pick one with a click
  更换歌词：列出全部版本，点击即可更换
- Finished downloads on the island, wherever they are saved
  灵动岛下载完成提醒，不论保存位置
- Paste clipboard items with one click
  剪贴板记录可点击后直接粘贴
- Drop files on a program in the Dock to open them
  文件拖到 Dock 的程序图标上即可打开
- Middle-click a Dock icon for a new window
  鼠标中键点击 Dock 图标打开新窗口
- Rename mouse pointer sets
  鼠标指针可重命名

### Improved · 优化

- Launchpad search lists your most used programs first
  启动台搜索优先显示常用程序
- Word-by-word lyrics for more songs
  更多歌曲可匹配到逐字歌词
- Smoother when the song changes and when settings open
  切换歌曲和打开设置时更流畅

### Fixed · 修复

- The island took some screen-filling windows for full screen
  窗口铺满屏幕时灵动岛误判为全屏
- Korean songs shown with their Japanese version's lyrics
  韩文歌曲误用日文版歌词
- Touching the second-screen lyrics moved the mouse there
  触摸副屏歌词时鼠标跳到副屏

## 1.2.8 — 2026-12-25

### New · 新增

- Place the island and floating lyrics anywhere
  灵动岛和随身歌词可自定义位置
- Search screenshots by the text in them, read on your PC
  按图中文字搜索截图，识别在本机完成
- Clipboard history keeps pictures, pins and search, now up to 100 items
  剪贴板支持图片、固定和搜索，记录增至 100 条
- Start work remembers window positions; Finish work closes them all
  一键开工可记住窗口位置，并支持一键收工

### Improved · 优化

- The island avoids a taskbar at the top
  灵动岛自动避开屏幕顶部的任务栏
- More deletions and changes can be undone
  更多删除和更换操作支持撤销
- Shared themes adapt to other screen sizes and shapes
  桌面主题自动适配不同屏幕尺寸和比例
- Clearer setting names and shorter release notes
  统一设置名称，精简更新日志
- Reminders wait while the PC is locked or in full screen
  锁屏或全屏时的日程提醒会延后显示
- A row of screenshots appears only when you take several
  连续截图才显示列表，单张只显示一张

### Fixed · 修复

- Lyric traces, and Rain window glass that did not follow the background
  歌词残影，以及雨窗玻璃不跟随背景更新
- Dock icons taking other apps' windows for their own
  Dock 图标误认其他程序的窗口

## 1.2.7 — 2026-12-23

- Lyrics closer still: with Listen along on it now listens with the lyrics in hand for when each word is sung, where it wrote down what it heard and matched that. Measured on eight songs, clearly late or early words are nearly halved. Songs heard before are gone over once more when they play
  歌词又准了一截：打开「自动听歌」后，会拿着歌词去听每个字是什么时候唱的，不再是自己听写再去配；在 8 首歌上量过，差得明显的字少了将近一半。以前听过的歌，下次放会重新对一遍
- After a screenshot the island always shows the same row: the last five, the newest first. It used to come only for several taken within two minutes, was sometimes missed, or another message took its place
  截图后灵动岛每次都跳出同一排：最近 5 张，最新的在最前面。以前要两分钟内连截几张才有，有时还会漏掉，或被别的通知顶走
- Dragging files onto the island is easier: bring them near the top middle of the screen and it opens fully and waits. No need to touch the very edge, and it no longer closes just after opening. Over it, the file's card already floats where it will lie
  拖文件进灵动岛顺手了：从文件夹或桌面拖到屏幕上方中间附近，灵动岛就先整个打开等着，不用再碰到最顶边，也不会刚打开又缩回去；拖到上面，它的卡片就先浮出来，旁边的让位，放手就在那里
- Every speaker has its own volume: click the speaker icon in the volume ball, or open the music card's sound panel. One line per speaker, each with its own slider; click a name to change to it. To put the music on another speaker, open the last line
  每个音响都能单独调音量：点音量球里的音响图标，或打开音乐卡片的声音面板，每个音响一行、各有一条音量；点名字就换到那个音响。想让音乐单独从别的音响出，点开最下面那一行
- All the files on the island at once: hold Take all and drag them out together, or click it to copy them all and paste. Make a zip packs them into one file; the originals stay as they are. A folder dragged into a chat such as WhatsApp or a web page arrives there as a zip; in a folder window or on the desktop it stays a folder
  灵动岛里的文件可以一次处理：按住「全部拖走」拖出去就是全部，点一下就全部复制，直接粘贴；点「压成 zip」就包成一个，原来的文件不动。文件夹拖到 WhatsApp 这类聊天或网页里，会自动变成 zip；拖到文件夹或桌面还是文件夹
- Smoother: no more hitch every ten minutes, the desktop no longer waits while the frosted glass looks behind itself, Widgets in settings opens faster the first time, and memory that is done with goes back to Windows
  更顺了：不再每 10 分钟顿一下，毛玻璃看背后的画面时整个桌面不会跟着停；设置里的「组件」第一次打开更快；用完的内存会还给 Windows

## 1.2.6 — 2026-12-22

- Your switches change only when you change them: updates, older layouts, themes and backups leave them as they are. A switch that is new comes switched off after an update
  你的开关只有你能改：更新、套用旧布局、导入主题、还原备份，都不会再把开关打开或关掉；以后新加的开关，更新后先关着，等你自己开
- Lyrics fall into place sooner and closer: with listening on they are matched while it still listens; a chorus follows the way it was sung before; a song without word times is heard through once and follows the singing more closely the next time
  歌词对得更快更准：开着「自动听歌」时，边听边对，不用等；副歌这类重复的句子，会照前面真的唱过的快慢走；没有逐字时间的歌，第一遍就听完整首，下次放会更贴着唱
- Start work: put the programs, folders, files and web pages a task needs into one set; one click on its Dock icon opens them all, never twice. Everything open now can go in at once (right-click the Dock → Add → Start work)
  一键开工：把做工要开的程序、文件夹、文件和网页放成一组，点一下 Dock 上的图标就全部打开，开着的不会再开一次；能把现在开着的一次放进去（右键 Dock →「添加」→「一键开工」）
- Read text off the screen: press Alt+Q, drag over any words on the screen as if they were text and they are copied, from pictures, videos and pages that won't let you copy (leave it if you don't want it: until you switch it on it is nowhere to be seen; then pick a key of your own, or keep it in the right-click menus only)
  框选认字：不用先截图，按 Alt+Q，在屏幕的字上像平时选文字那样拖过去，松手就复制好了；图片、视频、不让复制的网页都行（不要就不用理它：没打开时哪里都不会出现；打开后也能换成自己顺手的键，或只放在右键菜单里）
- Text in screenshots: one click on Read text and the words in the picture are copied; open them to edit or take a part. It is Windows' own reader, so nothing leaves this PC
  截图能认文字了：截完点一下「认文字」，图里的中英文就复制好了，点开还能改、能只挑一段；用 Windows 自带的，图片不会传上网
- The island reminds you a few minutes before an event, and one click joins a Zoom, Google Meet or Teams meeting. Link Google or Outlook in the calendar's settings first
  日程快开始时，灵动岛提前几分钟说一声；有 Zoom、Google Meet、Teams、腾讯会议链接的，点一下就进会议。先在日历里接上 Google 或 Outlook 日程
- Saved phrases: keep an address, a phone number or replies you send often on the island and copy them with a click
  常用文字：地址、电话、常回客人的话先存好，在灵动岛里点一下就复制
- Glass keeps up: an auto-hiding Dock slides out already showing what is behind it now, never a flash of the earlier colour; it also follows at once when you switch windows or tabs
  玻璃跟得更快：自动隐藏的 Dock 滑出来，第一眼就是后面现在的颜色，不会先露一下之前的；切换窗口、换标签页也马上跟着变
- Bilingual lyrics everywhere: Lyrics anywhere and the second-screen lyrics now show the translation under the line being sung too (not on the taskbar, where there is no room)
  双语歌词补齐了：随身歌词和副屏歌词也会在正在唱的那句下面显示中文翻译（放在任务栏里的随身歌词太矮，没有）
- The second-screen lyrics have new controls: two bars in line, the times at their ends, plain signs; in Halo the light round the cover is the progress: drag along it, tap the cover to pause
  副屏歌词的进度、按键和音量重新排过：两条线上下对齐，时间放在两端，图标没有底；光晕那款封面外的光就是进度，可以在圈上拖，点封面暂停
- Lyrics out of time are easier to set right: double-tap the line being sung on the second screen too; if it isn't in sight, turn the wheel or swipe to it first. Left alone they go back to the song; the desktop lyrics do the same
  歌词对不准更好修：副屏歌词也能双击正在唱的那句对准；那句不在眼前，先用滚轮或手指上下翻到它，不动几秒会自己回来，桌面歌词也一样
- Every speaker and headphone keeps its own lyrics timing; a part the lyrics left out is heard and filled in with Listen along on
  「歌词早晚」每个耳机、音箱各记各的，从蓝牙耳机换回音箱不用再调；歌词漏了一段没写的，打开「自动听歌」会听到并补上
- The volume ball steps aside while a game or film is full screen, so a click at the edge no longer opens the sound panel; to keep it there, switch on Also in full screen
  玩全屏游戏、看全屏视频时，音量球会自己收起来，不会再点到它弹出音量面板；想一直留着，设置里打开「全屏时也显示」
- Hours of music no longer push memory use up as much: what lyrics and text leave behind is cleared every 10 minutes, and the window with all screenshots and Settings give their pictures back as soon as they close
  放着音乐开几个小时，占用不会再涨那么多：歌词和文字留下的缓存每 10 分钟自动清一次；截图「看全部」和设置关掉后，图片马上放掉
- What's new has buttons now: one click switches a new feature on or takes you to its setting; and under Windows notifications too there is a shortcut to turn off the banners in the corner
  「更新了什么」里，新功能旁边有按钮：点一下就打开，或直接跳到它的设置；「Windows 通知也算」下面也能直接去关右下角的横幅

## 1.2.5 — 2026-12-21

- The island tells you about system changes: brightness, Caps Lock, muting the mic, switching headphones or speakers, plugging the charger in or out each show as one slim line for a moment (Settings → Island → System changes; each can be turned off)
  灵动岛会说系统变化了：调亮度、按大写锁定、麦克风静音、换耳机音箱、插拔充电时，伸出一条细细的小胶囊，一秒多就收回（设置 → 灵动岛 →「系统变化」，每样都能关）
- The sound panel has two new buttons: Microphone mutes it in one click (a small orange dot on the Dock while muted), and Stay awake keeps the PC from sleeping for 1 hour, 2 hours or until turned off
  音量面板多了「麦克风」和「别睡着」两个按钮：一下静音麦克风（静音时 Dock 角上有个橙色小点）；别睡着可选 1 小时、2 小时或一直开着
- While a window fills the screen the Dock eases into a solid colour and turns back to glass on the desktop (can be turned off in the Dock's colours); the glass now follows the windows behind it right away
  有窗口铺满屏幕时，Dock 慢慢变成不透明的实色，回到桌面再变回玻璃（Dock 颜色里可以关）；玻璃后面的窗口一换，马上跟着变
- Wallpapers can follow a schedule: one each for morning, midday, evening and night, or one per weekday (Wallpaper → Pictures → Schedule)
  壁纸可以按时间安排：早上、中午、傍晚、夜里各一张，或一星期每天一张（壁纸 → 图片 →「按时间安排」）
- Message alerts can now include Windows notifications: programs like Claude or Mail that pop a notification in the corner instead of flashing get the island's word and the Dock's red dot too; only which program is looked at, never what it says. Message alerts on the island now show the program's own icon
  新消息提醒多了「Windows 通知也算」：Claude、邮件这类只在右下角弹通知、不在任务栏闪的程序，灵动岛也会说一声，在 Dock 上的也出红点；只看是哪个程序，不读内容。灵动岛的消息提醒现在显示那个程序自己的图标
- Bilingual lyrics: songs in other languages get a Chinese translation under each line, on the music card, the island and the desktop lyrics (Settings → Music card → Bilingual lyrics; off by default)
  双语歌词：外文歌的每一句下面多一行中文翻译，音乐卡片、灵动岛和桌面歌词都有（设置 → 音乐卡片 →「双语歌词」，默认关着）
- When a web page and a music app both play, right-click the music card → Which one to control
  网页和音乐软件都在放时，音乐卡片右键「控制哪一个」可以选定其中一个
- Fixed: after closing Wallpaper Engine, video wallpapers on two screens kept dropping in turn and flickered on and on
  修好：关掉 Wallpaper Engine 后，两块屏幕的视频壁纸会轮流掉下来、一直闪
- One background for everything: Settings → Widgets → Shared by all → Background sets what the Dock, desktop widgets, the island and the volume ball stand on: colour, frosted glass, clear, or the new liquid glass (what is behind shows through, bent in at the edge like crystal, with a fine light round it). Each can still pick its own; the default is the colour it always had, so nothing changes until you choose
  背景统一了：设置 → 组件 → 所有组件共用 →「背景」，一处设好，Dock、桌面组件、灵动岛、音量球都垫同一种：颜色、磨砂玻璃、透明，或新的液态玻璃（后面透过来，边上像水晶一样弯进去，带一圈细光）。每样东西也能单独选；默认还是原来的颜色，样子不变
- With the PC locked or the screens off every animation and beat bar stops (as under a full-screen game) and carries on the moment you are back; with the music paused and the desktop still it looks round less often too, so it uses less power
  锁屏或关掉显示器时，所有动画和律动条都停下（跟全屏游戏时一样），回来马上接着动；歌暂停、桌面没人动时也查得更少，平时更省电
- Settings' Look page, switching light and dark, What's new and the app picker no longer stand still for a moment; left on for long, the memory the lyrics took is handed back on its own
  打开设置的「外观」、深浅色切换、「更新了什么」、选程序窗口都不会再卡一下；长时间开着，歌词占的内存也会自己放掉
- Safer settings: restoring a backup keeps today's stickies, calendar notes, countdowns and playlists; backups you made yourself are no longer pushed out by automatic ones; a settings file another program holds is never written over; a change made just before quitting is saved; lyrics you fixed by hand are never cleared
  设置备份更稳：还原旧备份时，便利贴、日历记事、倒数日和歌单保留现在的；手动备份不会被自动备份挤掉；设置文件被别的程序占着时不会被盖掉；退出前刚改的设置也会存好；手动改过的歌词不会被清掉
- Fix: the hand-drawn ring round a calendar note never closed
  修复：日历记事的手绘圆圈画不满
- Songs change more smoothly on the second-screen lyrics and the Dock's record looks: the record, its light and the glass are drawn once, where after a few songs they were drawn again and it stood still a moment; settings closed and opened again at once no longer gives an error
  副屏歌词和 Dock 上的唱片样子换歌更顺：唱片、光、玻璃这些跟歌无关的图只画一次，以前换几首歌后要重画，会卡一下；关掉设置马上再打开偶尔报错，也修好了
- Fix: pulling the volume with a finger on a second screen (such as the one in a PC case) made it jump between the finger and 0, its number flashing; the By the window look is gone too, and if you had it you now have Clear record
  修复：在副屏（比如机箱长条屏）上用手指拖音量时，音量会在手指的位置和 0 之间来回跳，数字一直闪；另外拿掉了「窗边」样式，选过的换成「透明唱片」
- New message alerts can now come "Also while full screen": over a full-screen video or game a message still pops up at the top for a few seconds; songs and screenshots stay quiet
  新消息提醒多了「全屏时也提醒」：看视频、玩游戏全屏时，有人发消息也在屏幕顶上弹一下，几秒后自己收回；歌名和截图照样不弹
- Fix: "What's new → Show" in the settings no longer flashes a small white window first
  修复：设置里点「更新了什么 → 看看」，不会再先闪一个白色小窗口
- Fix: after LofiDock closed Wallpaper Engine, a video wallpaper could flicker on and on until the Dock was restarted (two screens, a video on one)
  修复：让 LofiDock 关掉 Wallpaper Engine 后，视频壁纸可能一直闪，要重开 Dock 才好（两个屏幕只给一个放视频时）
- "All screenshots" now has your screen recordings too: the Snipping Tool's videos sit with the screenshots by day, each with how long it runs; click to play, copy or drag it into a chat to send the video itself; at the top you can show only screenshots or only recordings
  「看全部截图」里也有录屏了：截图工具录的视频跟截图一起按天排，小图左下角标着时长；点开就放，复制或拖进聊天发的是视频本身；顶上可以只看截图或只看录屏
- Fix: a game launcher run as administrator (Silver Palace, for one) now comes up when its Dock icon is clicked and goes down on the next click, like any other app; before, nothing happened
  修复：以管理员身份运行的游戏启动器（比如白银之城），点 Dock 上的图标能叫出来、再点一下能收回去，跟别的程序一样；以前点了没反应

## 1.2.4 — 2026-12-20

- A video dragged onto the island that is too big for a chat gets a smaller copy beside it, sound kept, ready to drag over; the video itself is left alone. Pick the limit (20, 100 or 200 MB) or switch it off
  拖进灵动岛的视频太大、聊天软件不给发时，旁边会多放一份压小的，直接拖进聊天窗口就行；原来的视频不动，声音保留。多大以内可以自己选（20、100、200 MB），也可以不压
- The volume ball's settings now have the volume of each program below them; the silent ones are folded into one line
  音量球的设置页下面，可以直接调每个程序的音量；没出声的收成一行
- A smoother start: widgets come up one after another instead of all in one go
  打开更顺：启动时组件一个一个出来，不再一口气卡住一下
- Smoother settings: changing between light and dark and turning to a page for the first time are much quicker
  设置页更顺：切换深浅色、第一次翻页都快了很多
- Lyrics of the wrong song are noticed and replaced sooner; songs that never match are no longer listened to on and on
  歌词放错歌时更早发现、更早换；一直对不上的歌不再听个没完，少占电脑
- Fix: in a narrow settings window the ring around the picked volume ball is no longer cut off
  修复：设置窗口缩窄时，音量球的选中圈不再被切掉一点

## 1.2.3 — 2026-12-20

- Several screenshots in a row now lie side by side on the island: click the ones you want; those with a tick are copied, ready to paste (instead of Copy all)
  连着截几张时，灵动岛把小图排成一排：点哪张就复制哪张，打了勾的就是已经复制好的，直接去粘贴（代替原来的「一起复制」）
- See all your screenshots: the strip itself opens into the large window, its pictures flying to their places; years and months redesigned; pick the page, a day or a month at once to copy or delete, and Shift picks a run
  看全部截图：那一条会自己展开成大窗口，小图飞到各自的位置；左边的年月重新设计；可以全选本页、一天或一个月，一次复制或删除，按住 Shift 能连着选
- Lyrics get better the more you play a song: one that came with times for whole lines only is listened to a little further each time, until every word is in place; songs with exact times cost nothing more
  歌词越听越准：只有整句时间的歌，每播一次就多听一段没听过的，慢慢把每个字的时间都对准；本来就有逐字时间的歌不多占电脑
- Larger, sharper covers: 1200×1200 where there is one, with a second store asked when the first one's is smaller; room for kept covers up from 50 to 300 MB
  封面更大更清楚：先拿 1200×1200 的，第一家不够大就再问一家；存封面的空间从 50 MB 加到 300 MB
- Click the cover on the island and Chrome or Edge turns to the very tab that plays the song, not just to its window
  点灵动岛上的封面：Chrome、Edge 会直接跳到正在放这首歌的标签页，不再只是打开浏览器
- The volume ball redesigned: eight looks of clear glass and fine lines, with Dial, Cover and Slim bar new; its settings show the ball large and live (turn the wheel over it) and what it opens
  音量球重新设计：八款透明玻璃和细线的样子，新增「刻度」「封面」「细条」；设置页中间是放大的真球，滚轮在上面就能调音量，点开后的样子也直接看得到
- Fix: the Widgets page in the settings sometimes filled only its left half; the name shown on a widget no longer lies on a dark band
  修复：设置里的「组件」页有时只铺满左半边；鼠标移到组件上时，名字下面不再垫一条黑的
- Fix: with the Dock hiding by itself, selecting text down to the screen's edge no longer calls it out, so the page scrolls on; the island hidden at the top likewise. Dragging a file there still brings the Dock
  修复：Dock 自动隐藏时，按住鼠标往下选文字、让页面继续滚动，Dock 不再跳出来挡住；藏在顶上的灵动岛也一样。把文件拖到底边，Dock 照样会出来
- Fix: the large screenshots window and the countdown window no longer stay over everything; other windows can cover them
  修复：看全部截图的大窗口、倒数日的窗口不再一直挡在最上面，点别的窗口就能盖住它
- Fix: with WeChat closed to the taskbar's corner, its Dock icon brings that window back instead of opening a new sign-in; Launchpad and boxes too
  修复：微信按 × 收到右下角后，再点 Dock 上的微信会打开原来的窗口，不再跳出新的登录窗口；启动台和收纳盒也一样

## 1.2.2 — 2026-12-19

- The calendar can show your Google or Outlook events: paste a calendar link and days with something on get a small dot. Read only, no sign-in
  日历能显示 Google、Outlook 的日程：贴一条日历链接就行，有事的日期亮一个小点，只看不改，不用登录
- New widget, Countdown: days to a birthday, anniversary or trip, repeating yearly or by the lunar calendar, in three looks
  新组件「倒数日」：生日、纪念日、旅行还有几天，可以每年重复，也可以按农历，三种样式
- The island can keep text you copied, one click to copy it again; never saved to the PC, passwords left out unless you allow them, off by default
  灵动岛可以留着复制过的文字，点一下再复制一次；不存到电脑，像密码的不记（刷初始号时可以打开），默认关着
- Screenshots on the island: take several, or pick some, and copy them all at once; pin one on the screen to look at while you work; the Snipping Tool's own notification goes away. Off by default
  截图放进灵动岛：连着截几张，或者自己挑几张，一次复制再贴出去；一张图能钉在屏幕上，随时对着看；右下角那个通知会收起来，默认关
- See all your screenshots in a large window by year, month and day, pick several to copy or drag; they can also be sorted into date folders, and put back in one click
  截图能看全部：大窗口按年、月、日排好，挑几张一次复制或拖走；还能把截图自动放进年月日文件夹，随时一键放回原样
- Three new looks of clear glass for the island: one line, lock screen and panes (which takes the place of all at once)
  灵动岛多了三款透明玻璃的样子：一条、锁屏样式、几片玻璃，后面的画面会柔柔地透出来；「一眼看完」换成了「几片玻璃」
- The volume keys can show a thin frosted strip instead of Windows' own pop-up; turn it on on the Volume ball page
  按音量键时可以改用细细的毛玻璃提示，代替 Windows 自己的，在音量球页打开
- With a scene wallpaper, LofiDock opens Wallpaper Engine again after a restart (once closed for a video, it never came back by itself)
  用场景壁纸时，重启电脑后 LofiDock 会帮你打开 Wallpaper Engine（之前换成视频壁纸关掉它，就不会再自己回来）
- Every outline and round corner redrawn: crisp thin lines, no ragged edges
  所有边框和圆角重新画过：细线清楚，没有毛边
- Stopping or changing a video wallpaper no longer freezes the desktop, also on a busy PC
  停掉或更换视频壁纸时不再卡住桌面，电脑很忙时也一样
- Making the 4K copy of a very large video is much gentler: slower while you use the PC, paused during full-screen games, and about half the memory
  太大的视频转成 4K 时安静得多：你在用电脑时放慢，全屏游戏时暂停，内存也只要以前的一半左右
- Fewer small hitches: the system monitor, floating lyrics, volume ball and battery strip no longer hold up the picture while they ask Windows
  桌面小卡顿更少：系统监控、随身歌词、音量球、电量条看 Windows 时，都不再让画面等
- Settings feel smoother: the other pages are prepared in small steps while you aren't using the window
  设置页打开后更顺，其他页在你没碰窗口时分小步备好
- Fix: with the music card closed, Music only was missing from the volume ball, the taskbar icon and the island
  修复：没开音乐卡片时，音量球、任务栏图标和灵动岛里找不到「只有音乐」，现在都有
- Fix: opening the timer in the island left old pictures lying on top of each other
  修复：灵动岛点开计时后，旧画面一层层叠在一起擦不掉
- Downloaded pointer packs come in by themselves: onto the list, the archive moved from Downloads to LofiDock's folder, one click to open it; rar and 7z too
  下载好的鼠标指针包自动收进来：加到列表里，安装包从「下载」移到 LofiDock 的文件夹，一按就能打开；rar 和 7z 也行
- Fixed the black frame round the small tips under the pointer; they are round frosted glass now, and long ones wrap
  修好：鼠标停住时的小提示外面有一圈黑边；现在是圆角毛玻璃，长的会换行，不再拉成一长条
- Widgets in Settings always starts at all the widgets, not inside the last one; clicking Widgets again also brings you back
  设置里的「组件」每次都从全部组件开始，不再停在上次打开的那一个；在里面再点一次左边的「组件」也会回来
- Fixed Tidy up changing the text of the sticky notes' Recently deleted button
  修好点「排整齐」时，便利贴「最近删除…」按钮的字跟着变

## 1.2.1 — 2026-12-18

- Dock auto-hide: a theme's edge effects hide with it, and the Dock no longer bobs up and down while the pointer rests on the bottom edge
  Dock 自动隐藏：主题的边框特效跟着一起藏好；鼠标停在屏幕底边时 Dock 不会一直弹上弹下
- Pulling one edge of a widget: looks that can show more do (more days on a wider weather card, more hours on Hourly, up to 10 days on a taller 7-day, more to come on Coming up, more hours on a taller Dial); the others grow or shrink in shape, never a gap or stretched words
  拉组件的一条边：能多显示的就多显示（天气拉宽多几天、逐时拉宽多几个小时、七日拉高最多 10 天、「接下来」拉高多几件事、转盘拉高多几个小时），其他的整个等比变大变小，不会留空也不会把字拉变形
- The sound panel is clearer: "All sound" and "Music only" tabs instead of a switch, with a line saying where sound plays now; the volume ball's menu too
  声音面板更好懂：「全部声音」「只有音乐」两个标签代替开关，最上面直接写现在声音从哪里出；音量球菜单也一样
- Fix: "Music only" didn't recognise music apps from the Microsoft Store (such as Spotify from the Store), so the music didn't move
  修复：「只有音乐」认不出微软商店装的音乐软件（如商店版 Spotify），音乐没被换过去
- A volume for each program: in the sound panel and by the volume ball, everything making sound has its own slider (three games, three sliders), silent ones folded into one line; click its icon to mute. Sorted by speaker when more than one is in use
  每个程序都能单独调音量：声音面板和音量球里，正在出声的程序各有一条滑杆（开几个游戏就有几条），没出声的收成一行，点图标静音；声音从不同音响出来时按音响分开
- Click the LofiDock icon in the taskbar's corner for the sound panel, no volume ball needed, now on the same frosted glass as the menus; settings now open with a double-click, or right-click, Open settings
  点一下任务栏右下角的 LofiDock 图标，就打开音量面板（不用开音量球），面板换成和右键菜单一样的毛玻璃；打开设置改成双击图标，或者右键 →「打开设置」
- Every window that pops up is frosted glass now, dark or light as the settings are: questions, renaming, what's new, folders, playlists, calendar notes, reminders, adding programs, Launchpad, power, batteries, window previews, colours
  所有弹出来的窗口都换成毛玻璃，深浅跟着设置走：确认框、改名、更新说明、文件夹、歌单、日历记事、日程提醒、添加程序、启动台、电源、电量、窗口预览、选颜色
- Lyrics on the second screen: the volume lies under the buttons, pull it with a finger or tap the speaker to mute; tapping that screen no longer drags the mouse over to it
  副屏歌词：按钮下面多了音量，手指一拖就能调，点喇叭静音；用手指点副屏，鼠标留在原来的地方，不再飞过去
- Eight more looks for lyrics on the second screen: Clear record, Full photo, By the window, Pocket player, Ticket, Disc, Refraction and Halo, each with a picture in the settings; Full photo follows your wallpaper or shows a photo of yours
  副屏歌词多了八款：透明唱片、整屏照片、窗边、小机器、票根、光碟、折光、光晕；设置里每款都有预览图，「整屏照片」可以跟着壁纸，也可以用自己的照片
- New playback controls on the second screen: the time travels with the progress, buttons give way and spring back, pause melts into play, and the progress line can be dragged
  副屏歌词的播放控制重新设计：时间跟着进度走，按下去会轻轻回弹，暂停会慢慢变成播放；进度条可以按住拖
- Fix: the icon in the taskbar's corner sometimes went blank, and Layout templates was missing from its menu
  修复：任务栏右下角的图标有时变成空白；右键菜单里「布局模板」不见了
- Video wallpapers bigger than 4K get a 4K copy made in the background, so the processor is no longer kept busy; your own file isn't touched, and the wallpaper settings can turn it off
  比 4K 还大的视频壁纸会在后台自动转一份 4K 的来播，处理器不用再一直忙着；原来的文件不动，壁纸设置里可以关掉
- The Column skin redrawn: the dial, rings and bar in fine lines, everything on the same two edges, past days fainter; no stray dash when there is no weather
  「侧栏」皮肤重画：表盘、圆环和进度条都换成细线，左右对齐，过去的日子淡下去；没有天气数据时不再多出一条小横线
- Arrange the built-in skins yourself: right-click, Move the pieces, and drag the calendar, rings or clock one by one; they line up with each other, and one click puts them back
  内置皮肤的每一块都能自己摆：右键 →「移动各部分」，日历、圆环、时钟一块一块拖到喜欢的位置，靠近别的块会自动对齐，也能一下恢复原样
- The speaker list is sorted: speakers and headphones first, monitors and the optical socket you've never used folded into one line; pick one once and it stays in the list
  音响列表分好类：音响和耳机列在外面，没用过的显示器、光纤口收成一行，点开才看到；选过一次就一直留在外面
- Lyrics no longer come in pinyin or romaji when the original is there, even when the title isn't in Chinese
  歌词不再出拼音或罗马字版本（歌名不是中文时也认得出），有中文原版就用原版
- The lyrics line lets you pick the font (YaHei, DengXian, Kai) and weight; it starts with the bolder letters again
  随身歌词可以选字体（雅黑、等线、楷体）和粗细，默认换回原来较粗的字
- Built-in skins: no frame any more; bring the mouse near an edge or corner and a small grip shows there
  内置皮肤：不再有边框；鼠标靠近边或角时，才在那里出现一小段拖动条
- Lock a single widget (right-click, or in its settings): it stays put and lies under the others, so the ones over it can still be dragged
  每个组件都能单独锁定（右键 →「锁定这个组件」，设置里也有）：锁定后拖不动，也沉到最下面，叠在它上面的组件照样能拖
- The beat bars above the Dock are finer: as many as its width has room for, or as many as you pick
  Dock 上方的律动条更细更密：条数按 Dock 的宽度自动来，也能自己调
- Fix: on a see-through taskbar the battery reading drifted to the middle; it now sits by the weather, and the lyrics line finds its place better too
  修复：任务栏透明时，任务栏上的电量会跑到中间；现在紧挨着天气，随身歌词找位置也更准
- Fix: Widget settings… on a built-in skin opened the Rainmeter page; on any widget it now opens that widget's own settings
  修复：右键内置皮肤点「组件设置…」会跳到 Rainmeter 页；现在右键任何组件，都直接打开它自己的设置
- Right-clicking a downloaded Rainmeter skin opens LofiDock's own menu: look, colours, refresh, always on top, close (Ctrl + right-click for Rainmeter's own)
  右键下载来的 Rainmeter 皮肤，出现的是 LofiDock 自己的中文菜单，原来的英文菜单不会再先闪一下：换样式、换颜色、刷新、总在最前面、关掉（按住 Ctrl 右键还是原来的菜单；皮肤自己有右键功能的照旧）

## 1.2.0 — 2026-12-16

- A new look for the lyrics line, Title: thin clear glass with a fine bright edge, the cover, song and progress in one small line, the words across the whole width below
  随身歌词多了「标题」样式：薄而透的玻璃、一圈细亮边，上面一行小封面、歌名和进度，下面整条是歌词
- Every look of the clock, weather, system, battery and focus widgets is laid out anew, with equal margins and fine, clear numbers; new looks: Ring and Minimal for the focus timer, List for batteries; cleaner buttons on the music cards
  时钟、天气、系统、电量、专注的每款样式都重新排过：边距一致、数字用细而清楚的字体；专注计时新增「圆环」「极简」，电量新增「列表」；音乐卡片的按钮也更干净
- New looks: Stacked and Day ruler for the clock, Hourly for the weather, Full cover and Waveform for the music card, Coming up for the calendar (days left until your notes and the festivals); the 7-day weather is drawn anew. A few near-twins made way: the clock's Rings for Stacked, the system's Dots for Capsules (processor, graphics card and memory), the calendar's Arc and the old Week are one new Week (soft grey, thin figures, a white tile on the day picked, or the whole month); the music card's CD is now one of the Sleeve kinds
  新样式：时钟「叠字」「日轨」，天气「逐时」（接下来每两小时的温度），音乐卡片「满封面」「声波」，日历「接下来」（这一周，加上你的记事和节日还有几天）；天气「七日」重新画过。几款相近的换掉了：时钟「圆环」→「叠字」，系统「点阵」→「胶囊」（处理器、显卡、内存各一个小胶囊），日历「弧光」和旧「一周」合成新的「一周」（灰色玻璃感、细字、白色方块是选中的那天，可切到按月）；音乐的「CD」并进「唱片封套」
- The built-in skins are redesigned: fine words straight on the wallpaper. Spaced (Mond) and Gradient (Inside Dream) are drawn finer; the two handwritten ones made way for Tall glass (big clear figures the wallpaper shows through) and Hour dial (the hours on a turning arc); new: Side column, with a dial, the month, temperature, memory and the sun's way in one narrow column
  内置皮肤重新设计：直接写在壁纸上的细字，没有底板。「宽字」（Mond）和「流光字」（Inside Dream）重新画细；两款手写体换成「高窄」（透出壁纸的玻璃大数字）和「转盘」（沿弧线转动的钟点）；新增「侧栏」：表盘、小月历、温度、内存、日出日落排成一列
- Lyrics: a complete version comes before one with half the song; when only one site answered, all are asked again a little later; after the last line the lyrics line goes away instead of standing there as if stuck
  歌词：优先用完整的版本，不再拿到只有半首的；只有一个网站回应时稍后会再查一次；唱完最后一句，随身歌词会自己收起来，不再像卡住一样留在那里
- Saving a template asks for its name first; on a tall music card the title, progress and buttons grow with it, and the artist stays readable on a small one
  存模板时会先让你取名字；音乐卡片拉高时，歌名、进度条和按钮跟着变大，缩小的卡片上歌手名也看得清
- Built-in skins: size, opacity, font, weight, shadow, colours and background can all be set; hover to see the frame and drag a corner to resize
  内置皮肤：大小、透明度、字体、粗细、阴影、颜色、背景都能调，鼠标移上去会出现边框，拖边角直接改大小
- Templates keep their wallpaper file too: delete the picture or video and the template still brings it back
  存模板会连壁纸文件一起留一份：原来的图片或视频删掉了，切回那个模板照样回得来
- Lyrics: songs with a show's name and OP in the title and extended remixes are found too, and repeated parts are followed
  歌词：标题里夹着作品名和 OP 的歌、加长的混音版也找得到了，重复唱的段落会跟着接上
- Wallpaper page: wallpapers you just subscribed to in Wallpaper Engine show up at once, first in the list
  壁纸页：新订阅的 Wallpaper Engine 壁纸马上就会出现，而且排在最前面，不用重开软件
- Easier on the processor: Settings no longer keeps laying itself out while it just stands open
  更省处理器：设置窗口开着不动时，不再一直重新排版
- Less memory, and a batch of small fixes: colours not following a new wallpaper saved under the same name, two identical mice on one receiver shown as one, song pop-ups switching themselves on when the island was turned off and on again, and more
  更省内存，也修好了一批小问题：换同名壁纸后颜色没更新、同一个接收器上两个同款鼠标只显示一个、关掉再打开灵动岛时切歌提示自己打开等
- Smoother glass: no more grain, and the wallpaper is far more out of focus, no longer blotchy; Glass clarity lets the desktop behind show from 80% on
  毛玻璃更光滑：去掉了一颗一颗的颗粒，壁纸磨得更开，不再一块一块；「玻璃透明度」从 80% 开始才慢慢透出后面的桌面
- Lists in Settings stop between whole rows and every box keeps its round corners: nothing is cut in half
  设置里的列表只停在整行之间，每个框都有完整的圆角，不再切掉半行
- Fixed: an update switched Start with Windows back on; a Dock icon was swapped for another program while its drive was unplugged; the last words of a note were lost when quitting right away; a switched-off network drive froze the app; pointer packs with Chinese names went in wrong; the turntable's arm was misplaced on scaled second screens
  修好：更新后「开机自动启动」自己打开；移动硬盘没接上时 Dock 图标被换成别的程序；刚打完便利贴就退出会丢字；网络硬盘关着时卡住；中文名的鼠标指针包装错；屏幕有缩放时副屏唱机的唱臂位置不对
- Fixed: the calendar was drawn bigger or smaller than its card (in the settings' previews, and on screens not at 100% scaling)
  修好：日历的内容和卡片大小对不上（设置页的预览里，以及屏幕缩放不是 100% 的电脑桌面上）
- Sharp covers for fan covers and unreleased videos: turn on Covers with your YouTube key in the music card's settings, and when no music store has the song your own YouTube key finds the video's large picture (its title and channel are sent to Google; off by default)
  翻唱、没上架的影片也能有清楚的封面：音乐卡片设置里打开「用 YouTube 密钥找封面」，音乐网站都没有时，用你自己的 YouTube 密钥找到那支影片的大图（影片名和频道名会发给 Google，默认关闭）

## 1.1.10 — 2026-12-15

- The glass of Settings: General → Glass clarity goes smoothly from frosted to fully clear, at the right end you see the desktop behind as it is; the frost is made from the wallpaper really on your desktop (a moving one too); the rail and the big pane are still two pieces with the desktop between. Dragging the window is much smoother too
  设置窗口的玻璃：常规 →「玻璃透明度」从磨砂一路渐变到完全透明，拉到最右直接看到后面的桌面；磨的是你桌面上真正那张壁纸（动态壁纸也认得）；竖胶囊和大面板还是分开的两块，中间直接是桌面。拖动窗口也顺多了
- The island is cleaner: no grey shadow around it; frosted is a plain quiet grey, clear lets the desktop show through, with one hairline edge
  灵动岛重新设计得更简洁：去掉了四周的灰影子，磨砂是一块干净的灰，透明则直接透出桌面，只留一根细边
- The taskbar battery strip no longer covers an app button that comes up under it later: it moves to an empty spot
  任务栏电量条不再盖住后来打开的软件按钮：它下面冒出按钮时会自己挪到空的地方
- Auto-sync now uses a more accurate, much lighter listening model (SenseVoice): word times are closer, half a minute of a song is worked out in seconds instead of over a minute, with a third of the memory; the model download is 238 MB instead of 574 MB and the old one is removed. Intros and solos without singing don't count towards a song's listening time
  自动对齐换成更准更轻的听歌模型（SenseVoice）：每个字的时间更准，半分钟的歌几秒就算完（以前要一分多钟），内存只用三分之一；要下载的模型从 574 MB 变成 238 MB，旧模型会自动删掉。前奏、间奏这种没唱的片段不算进每首歌的听歌时间
- Lyrics versions are more accurate: the sites' words are compared and the version they agree on is used, so a dialect cover or a by-ear transcription under the same name and length is passed over. Lyrics saved before are checked once more, in the background, the next time the song plays
  歌词版本更准：几个歌词网站互相比对内容，大家一致的那份才用；名字和长度都对、但其实是方言翻唱或听写错字的版本不再被选上。以前存下的歌词，下次播放时会在后台再核对一次
- The music features use less: nothing is told when what's playing hasn't changed; the lyrics line stops redrawing while paused and draws its plate once; unusable lyric files aren't read over and over; the spectrum is worked out in one step and not at all in silence; while paused the side-screen lyrics and the island stop redrawing; a hidden music widget doesn't wake up at all; auto-sync listens to a song for 70 s at most
  音乐部分更省资源：播放信息没变就不再到处通知；暂停时歌词条不再一直重画；歌词底板只画一次；没用的歌词文件不再反复读；律动条的声音分析一步算完，没声音时干脆不算；暂停时副屏歌词和灵动岛不再一直重画；音乐部件隐藏时完全不醒来；自动对齐每首歌最多听 70 秒
- Fixed: when a page had few settings, the buttons at the bottom of the right panel (such as Delete this set) were cut off
  修好：设置右边面板设置项少时，底下的按钮（如「删掉这套」）会被切掉一截
- Lyrics line with two lines is tighter, with a larger cover; both lines are centred by default, or left-aligned in Settings; finer letters and a lighter plate and shadow
  随身歌词显示两句时更紧凑：两行靠近、封面变大；两句默认居中，也可以在设置里改成靠左；字改细、底板和阴影更轻，不再显得粗重
- Sharper covers: blown-up small pictures are passed over for a sharper one elsewhere; for a video no store lists, the song is recognised from its lyrics and its real album cover is used (never a compilation's, a TV show's or a live album's)
  封面更清楚：糊的（小图放大来的）不再用，会继续去别的地方找；没上架的视频会靠歌词认出是哪首歌，换上那首歌的正式专辑封面（合辑、综艺、现场版的不用）
- Applying a layout no longer changes your own lyrics line, auto-sync and calendar settings
  套用布局不再改掉你的随身歌词、自动对齐和日历的个人设置
- Auto-sync uses less: songs whose lyrics are known to fit are not listened to again and again, with a rest between listens
  自动对齐少占资源：歌词已经确定对上的不再反复去听，两次之间至少歇一会
- Fixed: Save current layout did nothing (an invisible empty panel lay over the right column of the Layouts page)
  修好：存档页的「保存当前布局」按了没反应（右栏被一块看不见的空板盖住）
- Applying a layout brings back its Wallpaper Engine wallpaper even when Wallpaper Engine was closed; after a wallpaper change, Settings' glass no longer shows mismatched blocks
  应用布局时，布局里存的 Wallpaper Engine 壁纸没开着也会换上；换壁纸后设置的毛玻璃不再出现一块块颜色对不上的方块
- Fixed: after dragging an edge of Settings, the window could keep following the mouse and take no clicks, so buttons such as Save current layout did nothing
  修好：拖设置窗口的边框后，窗口有时会一直跟着鼠标变大变小，整个设置界面都点不动（「保存当前布局」等按钮没反应）
- Settings no longer blinks while you drag an edge to resize it
  拖边框调整设置窗口大小时不再闪
- The resize arrows no longer stay on all over Settings after the mouse touched its edge
  鼠标碰过窗口边后，整个设置里不再一直显示改大小的箭头
- Settings feels smoother: style thumbnails update one at a time instead of all at once every second
  设置更顺：组件样式小图轮流更新，不再每秒卡一下；页面排版不再空转
- Opening the Rainmeter page no longer flashes small windows
  打开 Rainmeter 页时不再闪出几个小窗口
- The lyrics cards stack one per row in a narrow window, so their words are never cut
  随身歌词等三张卡片在窄窗口里改成一行一张，字不再被截断
- Covers with white bands at the sides now fill their frame; a TV show or live album's sleeve is no longer taken for the record's
  封面左右有白边的歌，封面会去掉白边填满；不再拿综艺节目、现场版的封面当原版
- Fixed: switching theme or light/dark only half recoloured Settings; a lyrics lookup error left a song without lyrics
  修好：换主题或明暗时颜色只换一半；找歌词出错后这首歌一直没有歌词
- Calendar styles drawn on their own sheet (Polaroid, Beads, Week, Arc) take the background colour you pick, as one sheet instead of a card under a sheet
  日历「拍立得」「圆珠」「一周」「弧光」可以自选背景颜色（纯色或渐变），纸卡就换成这个颜色，不再多套一层卡片；字的深浅自动跟着变
- The calendar's Journal style is folded into Polaroid
  日历「手账」并进「拍立得」
- Smoother: the desktop calendar keeps what it drew, the system widget reads its numbers in the background, settings lay out once
  更顺：桌面日历画好的图会记住，不再每次从头画；系统组件在后台读网速和硬盘；设置排版不再重复计算
- Saving settings is faster; double-clicking a page no longer maximizes the window; search results close when you click elsewhere
  保存设置更快；双击页面空白不再把窗口放大；搜索结果点别处会收起

## 1.1.9 — 2026-12-14

- Each screen can have its own wallpaper, picture or video, the long screen in a PC case too: in Settings, Wallpaper, click a screen, then pick one
  每块屏幕可以放不同的壁纸，图片和视频都行，机箱上的长条屏也能有自己的：在设置 → 壁纸里点一下那块屏幕，再挑壁纸
- The Wallpaper page links to a free site for more wallpapers, wide and upright (in Chinese)
  壁纸页多了推荐的壁纸网站「哲风壁纸」，免费，横屏竖屏都有
- Lyrics on a second screen are easier to read: the next lines and the times are larger and clearer, and Glass stays readable with very bright covers
  副屏歌词更容易看清：后面几句和时间更大更清楚，封面很亮时「玻璃」的字也不会糊进底色
- The Night sky theme is redrawn: the volume ball is a moon, fuller as it gets louder, the calendar shows tonight's real moon, and weather icons, gauges, progress lines and the island follow fine star orbits; the sky is a deep night blue instead of violet and clearer on light wallpapers too
  「星空」整套重画：音量球是一轮月亮，越大声越圆；日历的数字后面是当晚真实的月相；时钟换成大数字，太阳和月亮绕着它走，数字会翻动；天气图标、仪表、进度条、灵动岛和其他样式都换成细细的星轨，底色改成深夜蓝，不再那么紫，亮色壁纸上也更清楚
- The music card's Record now lies on a clear deck tinted by your theme, with an arm that lifts, lands and follows the song; CD is a laser disc in a clear case that takes the cover's colour, or yours: right-click, Disc colour
  音乐卡片「黑胶」换成真的唱机：透明机身跟着主题染色、会抬起落下的唱臂、跟着歌走到最后一圈；「CD」换成透明盒里的镭射光碟，颜色跟着封面变，也能右键 →「光碟颜色」自己选
- Settings are designed anew: clear frosted glass over your own wallpaper, dark or light at a click, the pages in a slim capsule on the left, colours picked on a ring, every page laid out again
  设置整个重新设计：透明毛玻璃，透出你自己的壁纸，深色浅色一按就换；页面按钮收成左边一条小胶囊，颜色都在圆环上调；每一页都重新排过
- Three frosted-glass looks for the lyric line: Glass bar, Glass letters and Glass card
  随身歌词多了三款毛玻璃样式：玻璃条、玻璃字、玻璃卡
- The lyric line's backing can be dark or light for good, and Auto follows what is behind it more closely
  随身歌词的底板可以自己选深色或浅色，「自动」也换得更准：后面变暗，底板就跟着变深
- Listen along is right sooner: most songs line up after about half a minute the first time
  「自动听歌」更快对准：第一次听的歌，多半半分钟左右就对上
- A new app icon
  换了新图标
- Less memory: opening Settings again and again, or playing song after song, no longer adds up
  更省内存：反复开关设置、一直换歌，占用不再越来越多
- The island has a card of its own in Settings, Widgets, and the four built-in skins share one; the island no longer flashes when opened
  灵动岛有了自己的设置卡片（设置 → 组件），四款内置皮肤合成一张；灵动岛打开时不再闪一下
- Settings moves more smoothly: changing pages, scrolling and dragging the window
  设置界面更顺：切页、滚动、拖动窗口都轻快了
- Every right-click menu is redrawn: frosted glass, fine icons and real switches, dark or light like Settings; set how clear the glass is in Settings, General, and Card opacity now works on themes too
  所有右键菜单重新设计：毛玻璃、细线图标、看得清的开关，深浅跟着设置；毛玻璃多透明可以自己调（设置 → 常规 →「玻璃透明度」），组件的「卡片不透明度」现在对主题也有用
- The island has a new look, Thin glass: one clear sheet with music, calendar and to-dos; Settings, Widgets, Music card, Island look
  灵动岛多了「薄玻璃」：一整片透明玻璃，音乐、日历和待办都在上面；在设置 → 组件 → 音乐卡片 →「灵动岛的样子」里换
- Two newly drawn pointer sets, Soft and Ink, rounded with a fine edge; point at any set and click the bin to remove it. If you use an old set, it stays
  鼠标指针换成两套新画的：柔白和墨黑，圆润、细边；不喜欢的指针，鼠标移到卡片上点垃圾桶就能删掉。正在用旧指针的不受影响
- Six new calendar looks: Glow, Journal, Polaroid, Beads, Week and Arc, and the Almanac is redrawn. In Glow the day you click lights up; it snows on Christmas and there are fireworks at New Year
  日历有六款新样式：流光、手账、拍立得、圆珠、一周、弧光，「黄历」也重新画过。「流光」点哪天哪天就亮，圣诞节会下雪，跨年和春节有烟花
- A day can hold a photo: click it and choose one, or drop a picture on it. Journal and Polaroid stick it onto the calendar; days with a photo are kept
  日历可以放照片：点一天选一张，或者把图片直接拖到那一天；「手账」和「拍立得」会把照片贴在日历上。有照片的日子会一直留着
- The calendar's Week strip, Split, Tear-off and Big date are gone; if you used one, you now have Month
  日历的周历、双栏、撕历、大字去掉了，原来用这些的会换成月历
- The Paper theme and the Moon style of the volume ball are gone for now; new ones will come
  「书页」主题和音量球的「月亮」样式先拿掉了，以后会有新的
- Records are redrawn: misty, quiet colours that follow the cover, a soft shine and a pearl arm; for black, pick Classic black under Record colour
  唱片全部重画：颜色是淡淡的雾色，默认跟着封面，光泽柔和，唱臂换成珍珠白；想要黑色，在「唱片颜色」里选「经典黑」
- Sleeve also comes clear now, with the record half out of it: change it under Sleeve type. Cassette is redrawn: a clear tape with hand-written labels lying across the cover
  「唱片封套」多了一种透明的：唱片从透明封套里露出一半，在「封套」里换。「卡带」也重画了：透明卡带斜压在封面上，标签上手写着歌名
- The music card's Card, Bar and Big cover are now one look, Card: change its Shape; what you had stays
  音乐卡片的「卡片」「横条」「大封面」合成一款「卡片」，在「形状」里换，原来选的不变
- The Night sky Dock, island and volume bar are softer: see-through, at one with the wallpaper, without a hard bright edge; the line of light above the Dock dims when nothing plays
  「星空」的 Dock、灵动岛和音量条更柔和：底色半透明，和壁纸融在一起，没有生硬的亮边；没放歌时 Dock 上面的光线会变淡
- In the Starry theme the Cassette, Sleeve and Polaroid looks now show as themselves instead of always becoming a planet
  星空主题下，音乐卡片选卡带、封套、拍立得也会照样显示，不再一律变成星球
- A new look for lyrics on a second screen, Film: the whole screen is a strip of film in the cover's colour that winds on with every line, wide or upright
  副屏歌词新增一款「胶卷」：整块屏是一条胶片，颜色跟着封面，唱一句就往前走一段，横屏竖屏都有
- Sharper covers: with that switch on, not only tiny covers but any that are not sharp enough are replaced by the large version of the same picture
  封面更清楚：打开「高清封面」后，不只是很小的封面，不够清楚的也会换成同一张的大图
- Covers fill their square or circle everywhere: a wide video cover shows the part with the subject, without grey bands
  音乐封面统一填满正方形或圆形：视频的横封面会自动挑出有人物、有主体的那一块，上下不再补灰边
- Fixed: with a wallpaper per screen, switching one off after a restart brings your own wallpaper back
  修好：每块屏幕各放各的壁纸时，重新打开 LofiDock 后再选「不用」，会换回你自己原来的壁纸
- An empty Dock no longer cuts off its hint
  Dock 里还没有程序时，提示的字不会再被切掉

## 1.1.8 — 2026-12-13

- Seven new looks for Desktop lyrics: Flowing, Poster, Vertical, Bouncy, Handwritten, Reflection and Stardust; right-click it or go to Settings, Widgets
  桌面歌词换成七种新样式：流动、拼字、竖排、弹跳、手写、倒影、星尘，右键它或在设置 → 组件里换
- New: lyrics while you work, in the empty part of the taskbar or in a slim pill above every app. Clicks go through it, it fades when the pointer comes near, Ctrl + drag moves it, its plate can go or come only over busy things, and it can stay over fullscreen apps; turn it on in Settings, Widgets, Desktop lyrics
  新功能「随身歌词」：工作时也能看着歌词哼歌。可以放进任务栏的空位，也可以是浮在软件上面的小胶囊：点得穿，鼠标靠近会变淡，按住 Ctrl 能拖走，背景可以关，也可以选「自动」：后面很花时才出现，全屏时要不要显示也能选；在设置 → 组件 → 桌面歌词打开
- New: lyrics on a second screen, such as the long one in a PC case: Record player, Glass folder, Dial or Glass, with buttons you can touch; turn it on in Settings, Widgets, Desktop lyrics
  新功能「副屏歌词」：歌词铺满机箱上的长条屏或第二块屏幕，有唱机、玻璃夹、转盘、玻璃四款，用手指就能切歌、拖进度；在设置 → 组件 → 桌面歌词打开
- Desktop lyrics stay readable on busy or very bright wallpapers
  桌面歌词在花哨或很亮的壁纸上也看得清了
- Better timed lyrics: the right version for music videos and lyric videos, pauses, skips and new songs are followed at once, other playing speeds too; for Bluetooth headphones all lyrics can be set earlier or later
  歌词对得更准：官方 MV、歌词影片会挑对版本，暂停、拖进度、换歌马上跟上，倍速播放也对得上；蓝牙耳机声音晚到，可以在设置里整体调早晚
- Covers and live versions out of time: double-click a line the moment it is sung and the whole song follows; it is remembered
  翻唱、现场版歌词对不准时：听到哪句开始唱，就双击哪句，整首马上跟着对上，还会记住
- Much smoother lyrics: twice the frames, letters move by parts of a pixel, and timing corrections glide instead of jump
  歌词动画顺多了：每秒画的次数翻倍，字可以移动不到一格，校正进度时滑过去不再跳
- New, Listen along, Timing: it listens and moves every line and word to where it is really sung, covers and live versions too, and remembers; lyrics that turn out to be another song's are replaced; only on this PC, off until you turn it on
  新功能「自动听歌」的对准时间：自己听歌，把每一句、每个字移到真正唱的时候，翻唱、现场版也能对上，听过一遍就记住；听出歌词是别的歌的，会自己换掉；只在这台电脑上听，默认关着
- New, Listen along, Write down: a song nobody has lyrics for is written down the first time it plays, and has lyrics from then on; off until you turn it on
  新功能「自动听歌」的写歌词：哪里都找不到歌词的歌，第一次播放时自己听着写下来，下次播放就有歌词；默认关着
- Desktop lyrics can stand on the left, in the middle or on the right
  桌面歌词可以靠左、居中、靠右
- Lyrics show up much faster and for more songs: several libraries are asked at once, Kugou among them
  歌词出来得快多了，也找得到更多歌：几个歌词库同时问，多了酷狗
- More accurate lyrics: the version as long as the one playing is picked, more songs are timed word by word, and small drifts in the playback position are corrected at once
  歌词更准：挑和正在放的那个版本一样长的，更多歌有逐字时间；播放进度差一点点也会马上校正
- Music without words no longer says no lyrics were found: you get its title and a line of melody moving with the sound
  没有歌词的音乐不再写「没找到歌词」，换成歌名和一条跟着音乐起伏的旋律线
- Fix: the island came out after a song's pop-up closed; pressing play just as a song vanished from the card opened the playlist
  修复：切歌提示收起时，灵动岛会跟着冒出来；音乐卡上的歌刚消失时按播放键，会误开歌单
- More lyrics found, and the right ones: names are picked out of long video titles (TV stages, covers, Korean and Japanese songs), and another song's words no longer turn up
  歌词找得更多、更准：会拆开影片标题里的歌名和歌手，综艺现场、翻唱、韩文日文歌都更容易找到，也不再配成别的歌
- Fix: Chinese words in the Handwritten lyrics were some thick, some thin
  修复：「手写」歌词里的中文有粗有细，现在整句都是同一种手写字
- Fix: lyrics and sharper covers from QQ Music were never found
  修复：QQ 音乐那边的歌词和高清封面一直找不到
- Sharp covers for songs from film soundtracks too
  原声带里的歌也找得到清楚的封面

## 1.1.7 — 2026-12-09

- New widget, Desktop lyrics: the line being sung floats on the wallpaper with as many lines around it as you like; four text effects, three colours
  新组件「桌面歌词」：正在唱的那句直接浮在壁纸上，上下几句小字，显示几句自己选；四种字的效果、三种颜色
- Lyrics found for more songs: YouTube titles with other artists tacked on, or with song and artist swapped, are read right now
  找得到更多歌的歌词：YouTube 标题后面带一串别的歌手、歌名和歌手写反的，现在也能认出来
- More accurate lyrics: the last line no longer stays lit through instrumentals, and a long held note no longer slows the whole line
  歌词更准：伴奏时不再一直亮着上一句；拖长音的字不会让整句填色变慢
- The island can stay at the top of the screen: a small pill that opens to music, to-dos, the timer and files, in two layouts (Settings, Widgets, Music card)
  灵动岛可以一直待在屏幕顶上：平时是一颗小胶囊，点开有音乐、待办、计时和文件，两种排法自己挑（设置 → 组件 → 音乐卡片）
- New message alert: the island pops up when WeChat, QQ, WhatsApp, Discord or another app on the Dock gets a message
  灵动岛新消息提醒：Dock 里的微信、QQ、WhatsApp、Discord 等有新消息时弹出来，点一下打开
- Fix: a stutter when opening the volume ball, and every so often with Change the speaker for music only
  修复：点音量球打开时卡一下；开着「只换音乐的音响」时每隔一会儿卡一下
- Fix: saving a 31st layout deleted the oldest one
  修复：布局存到第 31 个时，最旧的会被删掉
- Change the volume and the speaker from the island
  灵动岛上可以调音量、换音响
- Pointers: tap +12 on a card to see every pointer in the set; LofiDock's own three can be removed and brought back any time
  鼠标指针：卡片点「+12」能看到一套里的全部指针；LofiDock 原创的三套不想要可以拿掉，随时找回
- Rainy Window: over other programs the Dock is dark wet glass instead of the wallpaper; its beat bars show over the desktop only, and hide with the Dock
  雨窗：Dock 在别的程序上面时是深色的湿玻璃，不再透出壁纸；Dock 律动条只在桌面上显示，藏起 Dock 时也一起藏
- New system monitor styles: Gauge (in place of Rings), Big and Dots (Settings, Widgets, System)
  系统监控新样式：仪表（换掉圆环）、大字、点阵（设置 → 组件 → 系统监控）
- Drop files on the Dock's Recycle Bin to throw them away
  把文件拖到 Dock 的回收站图标上，就能丢进回收站
- Deleting a box or playlist, and going back to the default look or places, can be undone
  删除收纳格、歌单，恢复默认外观、默认位置，都可以撤销了
- Sticky notes resize from every edge; boxes snap into line when dragged
  便利贴每条边都能拉大拉小；收纳格拖动时会自动对齐
- Fix: after switching layouts or themes, some settings were lost or wouldn't change
  修复：换布局、换主题后，有些设置会改不动或被改掉
- Fix: mouse pointers added in an older version couldn't be put on
  修复：以前导入的鼠标指针换不上
- Fix: scrolling a settings page changed the sliders under the pointer
  修复：在设置里滚动页面时，会不小心改到滑条
- Fix: cut-off words, mismatched corners and a few stutters
  修复：几处字被切掉、圆角对不上、打开时卡顿
- Rainy Window uses less processor and looks the same
  雨窗更省处理器，样子不变

## 1.1.6 — 2026-12-08

- All-new settings, in two looks: Desktop, where you click a thing to change it, and Panel, with everything at a glance. Switch any time
  全新的设置页，两种样子自己挑：「桌面」点哪里调哪里，「面板」全部设置一目了然；功能都一样，随时能换。
- New volume ball: Moon, fuller as it gets louder (Settings, Volume ball)
  新增音量球样式「月亮」：音量越大月亮越圆（设置 → 音量球）。
- Four new calendar styles: Two-tone, Day ring, Tear-off and Big date (Settings, Widgets, Calendar)
  日历新增四个样式：双栏、日环、撕历、大字（设置 → 组件 → 日历）。
- Fix: after an update, widgets and skins floated over your game or film until you clicked it
  修复：更新重启后，组件和皮肤浮在正在玩的游戏、看的影片上面，要点一下才回桌面。
- Rainy Window: choose clear or foggy glass
  雨窗的玻璃可以选两种：透、起雾。
- New: line everything up, one click aligns your widgets (Settings, Widgets); tidier speaker list
  新增「一键排整齐」：桌面组件一键对齐、间距一样（设置 → 组件）；音响菜单排得更整齐。
- Rainy Window uses less processor and looks the same; over white windows the volume ball, bar and island turn to dark wet glass
  雨窗更省处理器，样子不变；浮在白色窗口上的音量球、音量条和灵动岛改成带水滴的黑玻璃。
- Fix: Change the speaker for music only: music no longer plays in your headphones for a moment between songs, games stay put, and the switch stays on after a restart
  修复：「只换音乐的音响」切歌时音乐会在耳机响一下、游戏的声音有时也跑到音响、重启后要重新打开。
- Fix: the taskbar battery now and then made all of LofiDock stutter
  修复：任务栏电量偶尔让整个 LofiDock 顿一下。
- Fix: the taskbar battery floating over fullscreen games
  修复：玩全屏游戏时，任务栏的电量还浮在游戏上面。
- Steadier Razer battery: a missed reading keeps the last number instead of vanishing, and unknown models are tried every way
  雷蛇设备的电量更稳：有一次没读到时保留上次的数字，不再忽然消失；型号没见过的会把每种方式都试完。
- Fix: previews and automatic colours followed a Wallpaper Engine video that couldn't play; previews of its videos are sharper too
  修复：Wallpaper Engine 放不出视频时，设置预览和自动配色还用那个视频；视频壁纸的预览也更清楚了。
- Settings, Widgets is now a colourful mosaic: point to switch one on or off, click to fine-tune it
  设置里的组件页换成大小错落、有颜色的拼格：指上去开关，点进去细调。
- Changing the theme in settings is animated, and the Desktop look has a frame that sets it apart from your real desktop
  设置里换主题有了入场动画；「桌面」样子的设置加了边框，不再和桌面混在一起。
- Fix: cards of older saved layouts showed the wrong wallpaper
  修复：存档里旧布局的小图显示成别的壁纸。
- Fix: with screens of different shapes, the video wallpaper was stretched into a smear on the big one
  修复：接了几块形状不一样的屏幕时，视频壁纸在大屏幕上被拉宽、看起来花成一片。
- The battery on the taskbar goes with the taskbar: there when it is, gone when it's gone
  任务栏上的外设电量跟着任务栏：任务栏在就在，任务栏不在就不在。
- Fix: the play button did nothing for a song that had been paused in Chrome for a while
  修复：Chrome 里的歌停了一段时间后，按播放键没反应。
- Fix: the music bars stood still once the music had a speaker of its own
  修复：「只换音乐的音响」后，律动条不跟着音乐跳。
- Fix: with a speaker of its own for the music, the volume still changed the headphones
  修复：「只换音乐的音响」后，音量条调的还是耳机，不是选中的音响。
- Rainy Window: the old time, written on the fog, is back as a choice (Settings, Look, Theme)
  雨窗的时间可以选回旧的「雾上写字」（设置 → 外观 → 主题）。
- Fix: pulling a widget's edge now makes what's inside bigger too
  修复：拉大组件的边框，里面的字不跟着变大。
- Fix: in settings, the music bars' style, reflection and ring now always show in the preview
  修复：设置里调律动条，没开「Dock 上方」看不到样式，选了镜像、圆环也看不到。
- Two new weather styles: Sky and Sun path (Settings, Widgets, Weather)
  天气新增两个样式：天空、日弧（设置 → 组件 → 天气）。

## 1.1.5 — 2026-12-07

- Typing in the Launchpad now also finds desktop and box files, sticky notes and settings
  启动台里打字，除了程序，还能找到桌面和收纳格的文件、便利贴和设置；拼音首字母也行，比如 wx 找微信。
- New: a saved layout can come on by itself while an app is open or at certain hours, then go back (Settings, Saves)
  新增自动切换布局：打开某个程序、或到了某个时间，自动换成存好的布局，之后换回来（设置 → 存档）。
- New focus timer widget: a countdown with an alert when time is up; in the themes a rocket, paper boat or water drop makes the trip (Settings, Widgets)
  新增专注计时组件：番茄钟倒计时，到点灵动岛提醒；星空、海洋、雨窗主题下是火箭、纸船、水滴在走（设置 → 组件）。
- New: one alert at the top of the screen when a mouse or headset drops below 20% (Settings, Widgets, Device battery)
  新增低电量提醒：鼠标、耳机低于 20% 时灵动岛提醒一次（设置 → 组件 → 外设电量）。
- Over an auto-hide taskbar, the battery strip now rises and sinks with it smoothly instead of in steps
  任务栏自动隐藏时，电量条跟着任务栏升起、降下更顺，不再一顿一顿的。
- Fix: a wireless mouse asleep when the taskbar battery was turned on took ten minutes to show; now it shows within a minute of waking
  修复：打开任务栏电量时无线鼠标正好在睡，要等十分钟才显示；现在醒来后一分钟内就会出来。
- New installs keep Rainmeter skins in the LofiDock folder in Documents instead of a separate Rainmeter folder in Documents; if you already had Rainmeter, your skins stay where they are
  新装的 LofiDock 把 Rainmeter 皮肤放在「文档」的「LofiDock」文件夹里，不再在文档里另建一个 Rainmeter 文件夹；本来装过 Rainmeter 的照旧用原来的位置。
- Settings redesigned: calmer colours, a grouped sidebar, every row lined up; no more cut-off text or crowded tiles
  设置页换新：颜色更素净，左边导航分组，每一行都对齐；字不再被切，格子不再挤在一起。
- Fix: after LofiDock closed unexpectedly, hidden desktop icons could stay hidden for good
  修复：LofiDock 意外关掉后，桌面图标可能一直藏着回不来。
- Fix: a calendar note was lost by clicking elsewhere (it now saves itself; Esc discards); boxes forgot files on an unplugged drive; applying a saved layout dropped wallpapers added later
  修复：日历备忘写到一半点了别处就没了（现在自动保存，按 Esc 才不保存）；拔掉 U 盘后收纳格忘记里面的文件；换存档会丢掉后来加的壁纸。
- After plugging in a screen or changing the resolution, the Dock, widgets, notes and video wallpaper go back to their places
  插拔屏幕、改分辨率后，Dock、组件、便利贴和视频壁纸会自己回到该在的位置。
- Animations hidden behind a maximised window now stop to save power; moving big files to another drive no longer freezes; the update prompt waits until a fullscreen game is over
  窗口最大化挡住桌面时，后面的动画停下来省电；把大文件移到别的盘不再卡住；更新提示不会在全屏游戏时跳出来。

## 1.1.4 — 2026-12-05

- Fix: on some graphics cards (an RTX 5080 with a 4K high-refresh screen, for one) the video wallpaper showed a smeared mess and a ghost above the Dock. If you see it, turn on "Use the other video player" in the wallpaper settings
  修复：有的显卡（比如 RTX 5080 配 4K 高刷屏）上视频壁纸花成一片、Dock 上方有残影。遇到时在壁纸设置里打开「换一种播放方式」。
- Razer, SteelSeries and HyperX as whole brands: their devices show their battery without LofiDock knowing the model first (the Viper V3 Pro, for one)
  雷蛇、赛睿、HyperX 整个牌子通吃：不用先认得型号也能读到电量（比如 Viper V3 Pro）。
- Battery for more brands: Lamzu, ZOWIE, Ninjutso, Cooler Master, DAREU, Cherry, Endgame Gear, Attack Shark, keyboard receivers on Rongyuan / SONiX chips (Ajazz, Akko, MonsGeek, Epomaker, RK and others), FIFINE, ROCCAT and Moondrop headsets, GameSir, Flydigi and Betop controllers
  外设电量多认得一批牌子：Lamzu、ZOWIE、Ninjutso、酷冷至尊、达尔优、Cherry、Endgame Gear、Attack Shark，Rongyuan、松翰（SONiX）方案的键盘接收器（Ajazz、Akko、MonsGeek、Epomaker、RK 等），FIFINE、ROCCAT、水月雨耳机，盖世小鸡、飞智、北通手柄。
- Fix: an empty white window popping up along with Settings
  修复：打开设置时会多冒出一个空白的白色窗口。
- The Rainy window TV, for a song with no cover (some web players give none), now shows dark glass and a pair of hand-drawn notes nodding to the beat instead of a flat pink screen
  雨窗的小电视遇到没有封面的歌（比如有的网页播放器），屏幕变成暗玻璃加一对手绘音符，跟着节拍轻轻点头，不再是一片粉色。
- ASUS ROG as a whole brand: newer ROG wireless mice, keyboards and headsets show their battery without LofiDock knowing the model first
  华硕 ROG 整个牌子通吃：新出的 ROG 无线鼠标、键盘、耳机不用先认得型号也能读到电量。
- Lighter: the taskbar battery strip no longer refreshes at full speed over an auto-hide taskbar, and desktop touch fully rests during fullscreen games
  更省电：任务栏自动隐藏时电量条不再一直高速刷新，玩全屏游戏时桌面互动完全停下。
- New installs start with Sharp covers off (it sends song names to music sites); turn it on in the music card settings. Existing setups keep their choice
  新装的 LofiDock 默认不开「高清封面」（它会把歌名发给音乐网站），想用在音乐卡片设置里打开；已经在用的不受影响。
- Fixes: the song's cover never showing over a video wallpaper (and the video freezing); one of two connected controllers missing; the volume ball still changing the old speakers after switching to headphones in the taskbar; play / pause sometimes lagging for songs in a browser
  修复：视频壁纸打开「跟着音乐」后封面不出来、视频卡住；同时连两个手柄时少一个；在任务栏换了耳机后音量球还在调原来的音响；网页放歌时播放按钮有时慢半拍。
- Fixes: a song's cover left as the wallpaper after a crash or power cut mid-song; an imported theme file turning on two themes at once; the background player starting its next batch while another app was playing; the charging bolt showing as a box in the battery card; the English weather line running under the icon; blurry style pictures in Settings
  修复：放歌时电脑突然关机，歌曲封面会一直留在桌面上；导入的主题文件里开着两个主题；后台播放器在别的程序放歌时自己放下一批；充电闪电在电量卡片里显示成方框；英文天气那行字太长会压到图标；设置页里的样式小图发虚。

## 1.1.3 — 2026-12-04

- **New: device battery.** Wireless mice, keyboards, headsets, controllers, speakers and pens, as a desktop widget, a Dock cell or on the taskbar (icon, battery icon or thin ring; hold to drag it along).
  新增外设电量：无线鼠标、键盘、耳机、手柄、音箱和触控笔的电量，可以放成桌面组件、Dock 一格，或贴在任务栏上（图标、细框电池、细环三种样子任选，按住能左右拖）。
- Reads Bluetooth devices, Xbox / PlayStation / Switch controllers and receivers from ASUS ROG, Razer, Corsair, Logitech, SteelSeries, HyperX and more; red below 20%, green while charging, and the last level while a device sleeps.
  能读蓝牙设备、Xbox / PlayStation / Switch 手柄，以及华硕 ROG、雷蛇、海盗船、罗技、赛睿、HyperX 等牌子的接收器；低于 20% 变红，充电时是绿色，设备睡着时显示上次的电量。
- **A redesigned Settings window:** every page fits on one screen, preview on the left and settings on the right; each saved layout shows a small picture of its desktop.
  设置页改版：每一页一屏放下，左边看预览、右边改设置；存档里每个布局都带一张桌面小图。
- **Sharp covers found more often:** when a cover is tiny (YouTube in a browser), LofiDock looks in QQ Music, NetEase Cloud Music, iTunes and Deezer in turn, matching the song's length too.
  高清封面更容易找到：封面太小时（比如网页版 YouTube），会依次去 QQ 音乐、网易云音乐、iTunes、Deezer 找清楚的大图，还会对照歌曲时长，不容易找错。
- The Rainy window island, volume bar and volume ball now use clean frosted glass.
  雨窗主题的灵动岛、音量条和音量球换成干净的雾玻璃。
- **Smoother:** no more small hitches when switching windows, changing songs or wallpapers, and less CPU when idle (the Ocean theme too).
  更顺：切窗口、换歌、换壁纸时不再卡一下，闲着时更省 CPU（海洋主题也是）。
- **Safer:** turning the wallpaper off puts back exactly what you had (a solid colour, tiled or spanned pictures too); shared themes are size-checked and warn that Rainmeter skins can run programs; installing a pointer set never overwrites another one; uninstalling always removes the start-with-Windows entry.
  更稳妥：关掉壁纸会原样放回你原来的（纯色、平铺、跨屏都算）；分享来的主题会检查大小，并提醒 Rainmeter 皮肤能运行程序；装鼠标指针不会覆盖别的指针；卸载一定会去掉开机启动。
- **Fixes:** Shift-dragging a file onto the Dock deleted the original; the Rainy window TV flickering with nothing playing; widgets switched on by a saved layout staying frozen; the background player's "Translate this page?" bar coming back; no more update notices after closing one; a folder dragged to another drive with a file in use was reported as not moved.
  修复：按住 Shift 把文件拖到 Dock 上，原文件会被删掉；雨窗的小电视没放歌时一直闪；套用存档后打开的组件不会动；后台播放器的「翻译此页」提示又冒出来；关过一次更新提示后不再提示；跨盘拖文件夹时有文件被占用，界面却说没移成。

## 1.1.2 — 2026-12-03

- **New themes: Starry sky, Ocean and Rainy window.** One tap in Settings > Look > Theme; the widgets, Dock, island, volume ball and volume bar change together. One theme at a time, and each remembers your choices.
  新增主题：星空、海洋、雨窗。在设置 →「外观」→「主题」一键换上，组件、Dock、灵动岛、音量球和音量条一起换；一次开一个，各自记住你的选择。
- **Starry sky:** the cards' night sky takes your wallpaper's colour, the Dock has a slowly flowing Milky Way and showers of shooting stars, and the music card wears a breathing ring of star dust.
  星空：卡片的夜空跟着壁纸变色，Dock 上有缓缓流动的银河和一阵阵流星，音乐卡片绕着会呼吸的星尘环。
- **Ocean:** drawn like a hand-painted sea, with white rippling frames, beat lines with a paper boat riding them, and the island and volume ball as a little pool of moving water.
  海洋：照着手绘海面画，组件套上白色波纹框，律动条是漂着纸船的波纹线，灵动岛和音量球是一汪会动的水。
- **Rainy window:** wet glass showing your own wallpaper, drops sliding down, the music dancing in the fog; the volume knob is a wobbly drop of water and the cover plays on a little hand-drawn TV. A sunshine doll hangs from the weather card: grab it and swing it, tug it down and the rain stops for a while everywhere.
  雨窗：淋湿的玻璃透出你自己的壁纸，水滴慢慢滑落，音乐在雾里跳；音量条是会晃的果冻水滴，封面放进手绘小电视。天气卡片角上挂着晴天娃娃，可以抓着甩；往下拽一下，所有雨窗组件都会停雨一会儿。
- **Living desktop:** ripples or star dust follow the pointer, and a song change brings a wave, a shooting star or car lights passing the window.
  桌面互动：鼠标划过桌面有涟漪或星尘，切歌时有水波、流星，或窗外车灯晃过。
- **Widgets:** a music card pulled taller switches to a stacked layout; wide video covers show whole, with plain borders trimmed off; dragging a widget's left or top edge shows alignment guides too.
  组件：音乐卡片拉高会换成竖排；视频的宽封面也完整显示，纯色边框会自动裁掉；拖组件的左边框或上边框也有对齐辅助线。
- **Fixes:** clicking a Dock icon while a game runs brings the game up again; widgets no longer overlap after importing someone else's backup; switching a theme off and back no longer loses its widgets.
  修复：开着游戏时点 Dock 图标叫不出游戏；导入别人的存档后组件叠在一起；关掉主题再切回来，原来选的组件不见了。

## 1.1.1 — 2026-12-01

- **New Launchpad:** a grid button at the start of the Dock lays out all your apps in the middle of the screen, page by page, with search. Press Ctrl+Alt+Space anywhere to open it; right-click an app there to put it on the Dock or into a box. Windows tools like Character Map stay out of the way (search still finds them).
  新增启动台：Dock 最前面的九宫格按钮，点一下就在屏幕中间铺开全部程序，可以翻页、打字搜索。在哪里按 Ctrl+Alt+空格 都能打开；右键程序可以直接放进 Dock 或收纳格。字符映射表这类系统工具默认不显示（搜索还能找到）。
- **Boxes and folders:** drag icons around inside a box to rearrange them; Undo puts a file dropped into the wrong folder straight back; round, cute folder icons; a new icons-only box look; add boxes from right-click the Dock > Add > Boxes; drop a file on a box or folder in the Dock to put it there; a Back strip while dragging inside a Dock popup.
  收纳格和文件夹：收纳格里的图标可以拖动换位置；拖错文件夹可以「撤销」放回原处；文件夹换成圆润的 Q 版图标；收纳格新外观「只显示图标」；右键 Dock →「添加」→「收纳格」就能放进 Dock；文件拖到 Dock 上的收纳格或文件夹上就放进去；在 Dock 弹出的文件夹里拖东西时左边会出现「返回」。
- **Music:** album covers are found for many more songs (Chinese, Japanese, Korean and other songs are looked up in their own region's store); compilations and hour-long mixes use the video's own picture instead of one song's cover and lyrics; a Wide card pulled taller shows lyrics; the Line style is redrawn and the beat bar eases down at both ends; the island is turned on.
  音乐：能找到专辑封面的歌多了很多（华语、日韩和其他地区的歌会去当地的音乐商店找）；合集和一小时的混音直接用视频自己的画面，不再配某一首歌的封面和歌词；「横条」拉高后会显示歌词；「细线」重新画过，律动条两头会慢慢降下来；灵动岛帮你打开了。
- **Background music** carries on after LofiDock updates or reopens, from the very second it was at, and no longer starts by itself when the PC starts. Full shuffle keeps its place more reliably.
  后台播放在 LofiDock 更新或重新打开后接着放，从刚才那一秒继续，开机不会再自己响。完整随机记得更牢。
- **Settings:** More settings scrolls into view when it opens; a tidier Apps page; the Restore backup list is grouped by day instead of one long list. Style suites and the Minimal layout are gone: each widget just picks its own style.
  设置：「更多设置」展开时会自动滑下去给你看；「程序」页更整齐；「恢复备份」按天分组，不再一长串。去掉了「风格套装」和「极简排版」，每个组件直接选自己的样式。
- **Fixes:** right-clicking an app on the Dock no longer makes the wallpaper hitch; the island no longer stays on screen when a cover arrives late; emptying the Recycle Bin no longer freezes the desktop, and its Dock icon shows when it's full; a few crashes.
  修复：右键 Dock 上的程序时壁纸不会再卡一下；封面晚到时灵动岛不会再一直停在屏幕上；清空回收站不会再让桌面卡住，Dock 上的回收站满了会显示出来；几处可能闪退的问题。

## 1.1.0 — 2026-11-30

- **MyDock is now LofiDock.** A new name and a new icon: dusk, a moon and a beat that moves with your music. Versions before 1.1.0 were called MyDock.
  MyDock 现在叫 LofiDock 了。新名字，新图标：黄昏、月亮，加一点跟着音乐跳动的律动条。1.1.0 之前的版本叫 MyDock。
- **Everything comes along:** settings, playlists, wallpapers, pointers and Rainmeter skins move over by themselves on the first start; nothing to set up again. If you had it pinned to the taskbar, pin it again from the Start menu.
  你的一切都原样搬过来：设置、歌单、壁纸、鼠标指针和 Rainmeter 皮肤，第一次打开就自己搬好，什么都不用重新设置。之前固定在任务栏上的话，从开始菜单重新固定一次就好。
- **Shared themes are .lofidock files now;** old .mydock ones still import.
  分享主题的文件现在叫 .lofidock，朋友发来的旧 .mydock 照样能导入。
- **A friend's theme without its wallpaper yet:** skin text turns a colour you can read on your own wallpaper, and the friend's colours come back once their wallpaper downloads. Skins are named by the part really on the desktop, like "Welfare (Clock)". A pointer that only came by name gets a *Find this pointer* button.
  导入朋友的主题时，壁纸还没跟过来，皮肤上的字会自动换成在你壁纸上看得清的颜色；壁纸下载好了再换回朋友配的颜色。皮肤的名字写的是桌面上真正用到的那一个，比如「Welfare（Clock）」。只带了名字的鼠标指针多了「去找这套指针」按钮。
- **Skin "Recolour" is easier:** each colour is a small card drawn the way the skin uses it, grouped by the parts on your desktop, and a click changes only that one.
  皮肤「换颜色」更好懂：每个颜色是一张小卡片，画出它在皮肤上的样子，按桌面上打开的部分分好，点哪个就只换哪个。
- **LofiDock's own icon is on the Dock:** click it to open Settings, or right-click to remove it.
  LofiDock 自己的图标也在 Dock 上了，点它就打开设置；不想要的话右键移除就行。
- **Fix:** the playlist list now closes when you click anywhere on the music card.
  修复：歌单列表点音乐卡片上任何地方都能收起来了。
- **Fix:** the music card shows what's playing again on PCs with Windows Smart App Control on (it said nothing was playing, and the background player popped up after half a minute).
  修复：开着 Windows「智能应用控制」的电脑上，音乐卡片又能显示正在放的歌了（之前一直显示「没有在播放」，后台播放器半分钟后还会自己跳出来）。
- **Fix:** a crash when opening a folder full of shortcuts from the Dock.
  修复：从 Dock 打开装满快捷方式的文件夹时，有时会闪退。
- **Fix:** double-clicking into a folder with only a few files no longer closes the folder popup; big folders open more smoothly too.
  修复：文件夹弹窗里双击进入文件很少的文件夹，弹窗不会再自己关掉；打开大文件夹也更顺了。

## 1.0.7 — 2026-11-30

- **Sharing themes, redone as cards:** a live picture of what your friend gets, click a card to leave a part out. The picture shows your Rainmeter skins too. Importing uses the same cards, each saying what happens to it, and a theme a chat app renamed to .zip imports as is. The unused Mouse X row is gone from *Pointer*.
  分享主题改成卡片：上面是朋友会看到的样子，点卡片拿掉哪部分。预览图也有 Rainmeter 皮肤了。导入主题也是同样的卡片，每张写着导入后会怎样；聊天软件把文件改成 .zip 也能直接导入。「鼠标指针」页拿掉了用不上的 Mouse X 一栏。
- **Falls back by itself:** if a YouTube or Windows update breaks background music, *Only move the music* or the video wallpaper, LofiDock switches to the plain way and says so in one line in Settings.
  自己会退回：YouTube 或 Windows 更新后，后台放歌、只换音乐的音响、视频壁纸万一失灵，会自己退回普通做法，设置里也会写一行说明。
- **Lighter:** background music no longer decodes HD video nobody sees; the video wallpaper lets go of its still picture once playing. LofiDock also notes any hitch over 0.1 s in its log, so lag can be traced.
  更省：后台放歌不再解码用不到的高清画面；视频壁纸开播后放掉垫底的截图。LofiDock 也会把超过 0.1 秒的卡顿记进日志，以后说卡能查到原因。
- **Cleaner uninstall:** desktop icons, the pointer and speaker settings are put back first, so nothing is left hidden or odd.
  卸载更干净：卸载前先把桌面图标、鼠标指针、音响设置还原，不会留下藏起来的图标或怪指针。
- **Fixes:** the music card sometimes showed the next song's cover after skipping back; dialogs opened from Settings no longer float over other programs.
  修复：切到下一首再切回来，音乐卡片有时显示的是别首歌的封面；从设置打开的小窗口不会再压在别的程序上面。

## 1.0.6 — 2026-11-29

- **New: Mouse pointer.** Switch pointer skins in one click, animated (.ani) ones too, with three LofiDock originals included. *Find pointer packs* opens a site and LofiDock offers to put a pack on as soon as it's downloaded. Packs that come both animated and static start animated and can be switched on their card. Themes can carry the pointer too.
  新功能「鼠标指针」：一键换指针皮肤，动态的（.ani）也行，自带三套 LofiDock 原创指针。点「去找指针包」打开网站，下载好了 LofiDock 马上问你要不要换上。同时有动态和静态的指针包先用动态的，卡片上随时能切换。分享主题时也能带上指针。
- **Boxes:** search by name. Right-click a file for *Open file location*, *Move to folder*, *Copy*, *Rename*, *Properties* and *Delete*. Drop a file on a folder to move it in. Double-clicking out of habit no longer opens and closes. Boxes in the Dock pick up new desktop files even with desktop boxes turned off.
  收纳格：可以搜索文件。右键文件有「打开所在的文件夹、移动到文件夹、复制、重命名、属性、删除」。把文件拖到文件夹上就移进去。习惯双击也不会一开一关。放进 Dock 的收纳格，就算关了桌面收纳格，桌面新加的文件也会马上出现。
- **Sharing themes:** pick which parts to take (Dock, widgets, wallpaper, skins, pointer). On a different screen size the layout scales to fit and widgets no longer land on each other. The preview hides your song cover and Dock programs. Before importing, your current look is saved as *Before importing a theme*, Wallpaper Engine's wallpaper included. A PC without Wallpaper Engine is offered *Get Wallpaper Engine*.
  分享主题：可以勾选要哪些部分（Dock、组件、壁纸、皮肤、指针）。屏幕大小不同时整个布局按比例缩放，组件不会叠在一起。预览图不会露出你在听的歌和 Dock 里的程序。导入前会自动存一个「导入主题前」，连 Wallpaper Engine 的壁纸也记下。对方没装 Wallpaper Engine 时会有「去装 Wallpaper Engine」。
- **Smoother:** opening Settings no longer freezes the Dock, widgets and wallpaper for a moment. Dock icons bounce the moment you click. About a third less CPU while music plays. No see-through flash when minimising from the Dock, and no double flash when opening a program. Picking a wallpaper in Wallpaper Engine now makes LofiDock's video wallpaper step aside.
  更顺：打开设置时 Dock、组件和壁纸不会再卡一下。点 Dock 图标马上就跳。放歌时 CPU 少约三分之一。从 Dock 收起程序不会闪一下透明，打开程序也不会闪两次。在 Wallpaper Engine 里换壁纸，LofiDock 的视频壁纸会自己让开。
- **Tidier settings:** a two-step welcome on first start; layout templates, backups and theme sharing together on one *Saves* page; built-in skins moved into *Widgets*.
  设置更整齐：第一次打开有两步引导；布局模板、自动备份和分享主题合进「存档」一页；内置皮肤搬进「内置组件」。
- **Fixes:** a brief hitch every few minutes while music played; video wallpapers can switch to the other player if the picture stops or jumps back.
  修复：放歌时电脑每隔几分钟会卡一下；视频壁纸画面偶尔顿一下或往回跳时，可以换一种播放方式。

## 1.0.5 — 2026-11-29

- **Fix:** on some PCs LofiDock could close by itself soon after starting or a couple of seconds after closing Settings.
  修复：部分电脑上 LofiDock 打开不久或关掉设置后一两秒会闪退。

## 1.0.4 — 2026-11-28

- **Share your desktop theme.** Pack your look, layout and wallpaper into one file for a friend. Positions fit any screen size; Wallpaper Engine workshop wallpapers go as a link and are put on by themselves once Steam has them; Rainmeter skins are packed when their licence allows. Your apps, playlists, keys, city and notes stay out, and the preview hides them too.
  「分享桌面主题」：外观、排版和壁纸打包成一个文件发给朋友。位置按对方屏幕大小摆好；创意工坊壁纸附链接，Steam 下载好后自动换上；授权允许的 Rainmeter 皮肤会打包进去。你的程序、歌单、密钥、城市和便利贴不会带上，预览图里也看不到。
- **Match wallpaper colours sets a whole look:** cards, accent, Dock and beat bars together. Every wallpaper offers *Another set*, colours follow a new wallpaper within a second or two, and switching it off brings your own colours back. It stays off unless you turn it on.
  「跟壁纸自动配色」配好一整套：卡片、点缀色、Dock 和律动条一起换。每张壁纸都能「换一组」，换壁纸后一两秒就跟上，关掉就还原你原来的颜色。默认关闭。
- **Music:** picking a playlist while other music plays switches to it; pause then play on your own Chrome tab carries on instead of opening your playlist; background play carries on after a restart, update or shutdown, but not once you've moved on to other music. Beat bars get a new *Gradient* colour mode next to Rainbow, Neon and Solid.
  音乐：听别的音乐时点歌单会换过去；在自己的 Chrome 里暂停再播放会接着放，不再跳去开歌单；后台播歌在重启、更新、关机后会接着播，但你改听别的以后就不会。律动条新增「渐变」配色，和彩虹、霓虹、单色并列。
- **Simpler settings:** common options up front, the rest under *More settings*; help text can be full, short or off. Widgets and boxes resize from all four edges and corners.
  设置更简单：常用的放前面，其余收进「更多设置」；说明文字可以选详细、精简或关闭。组件和收纳格四条边、四个角都能拖着调大小。
- **Fixes:** applying a layout template no longer clears your YouTube key, playlists or weather city; the music card's volume menu works again; a drawing error in a widget can no longer close LofiDock; small white windows no longer flash up at start-up on some PCs; a config damaged by a power cut comes back from the latest backup.
  修复：套用布局模板不再清掉 YouTube 密钥、歌单和天气城市；音乐卡片的音量菜单恢复正常；组件画图出错不会再让 LofiDock 闪退；部分电脑开机时不再闪出小白窗；断电损坏的配置会自动用最近的备份恢复。

## 1.0.3 — 2026-11-27

- **New Wallpaper page.** Pictures or video wallpapers, auto-change on a timer, built-in original wallpapers, and the song's cover as wallpaper while music plays. Wallpapers come in pages and groups, you can hide the ones you don't want, and a small note tells you what you picked.
  新增「壁纸」页：图片 / 视频壁纸、定时自动轮换、内置原创壁纸，放歌时还能把歌曲封面当壁纸。壁纸分页、分组，不想看的可以隐藏，点了会有小提示告诉你换成了哪张。
- **Wallpaper Engine's videos without Wallpaper Engine.** Videos you downloaded in Wallpaper Engine play straight from LofiDock, drawn by the GPU just like Wallpaper Engine does — as smooth (even 4K 120 fps), on every screen, with less CPU and memory. LofiDock can close Wallpaper Engine for you (it asks first) so only one app runs.
  不开 Wallpaper Engine 也能播它下载的视频：LofiDock 直接用显卡播放，跟 Wallpaper Engine 一样顺（4K 120 帧也行），每块屏幕都有，CPU 和内存更省。LofiDock 可以帮你关掉 Wallpaper Engine（会先问你），只留一个程序在跑。
- **Wallpaper Engine scenes** are listed too: click one and Wallpaper Engine plays it.
  Wallpaper Engine 的场景壁纸也会列出来，点一下就交给它播放。
- **Sharp song covers:** when the cover from the player is small and blurry, LofiDock looks up a high-resolution one (title and artist are sent to Apple's iTunes search, once per song, cached locally, at most 50 MB; can be turned off in settings).
  高清封面：播放器给的封面太小太糊时，LofiDock 会找一张高清的（歌名和歌手会发给 Apple 的 iTunes 搜索，每首只查一次，存在本机，最多 50 MB；设置里可以关）。
- **New music card looks:** clear cassette, record sleeve, CD and polaroid, in any colour; records can be clear or fade to clear. One-click full shuffle starts faster with no white flash.
  音乐卡片新样式：透明卡带、唱片封套、CD、拍立得，颜色随你换，唱片可以透明或渐变透明。一键完整随机开始得更快，切歌不再闪白。
- **Widget styles under the Minimal set:** pick a style for one widget and it keeps it while the rest stay minimal; click *Minimal* again to bring them all back.
  「极简」套装下也能单独给组件换样式：其他组件照样极简；再点一次「极简」全部回来。
- Play in YouTube Music, and search singers or browse picks from the playlist panel.
  可以用 YouTube Music 播放，在歌单面板搜歌手、逛推荐。
- Lyrics are found for songs listed under a translated title, and you can search by hand.
  日韩歌用中文歌名也能找到原版歌词，也可以手动搜。
- Minimise the player window to send it back to the background. Calendar marks fade once they've passed and are removed a month later.
  播放器窗口按最小化就藏回后台。日历上过了的标记会变淡，一个月后自动删除。

## 1.0.2 — 2026-11-27

- **Fixed a crash when adding a program** (or picking a file / colour in a Windows dialog). LofiDock's crash logger treated harmless errors inside Windows' own dialogs as crashes and, by recording every thread hundreds of times, crashed LofiDock itself.
  修复添加程序（或在 Windows 对话框里选文件 / 选颜色）时 LofiDock 闪退：崩溃记录器把 Windows 对话框内部无害的错误当成崩溃，反复记录所有线程，结果自己把 LofiDock 弄崩了。
- **YouTube background play works:** the player now runs as its own browser process, so it can start playing on its own while hidden, and it shows no window and no taskbar icon. Right-click the music card → *Show player window* to sign in once if you like.
  YouTube 后台播放能用了：播放器改用独立的浏览器进程，藏起来也能自己开始播放，完全看不到窗口，也没有任务栏图标。想登录的话，在音乐卡片上右键 →「显示播放器窗口」登录一次即可。
- **What's new notice:** after every update, LofiDock shows what changed — including any versions you skipped.
  更新公告：以后每次更新后，LofiDock 会弹出这次改了什么；跳过的版本也会一起列出来。
- **Starts faster:** the Dock shows first and everything else loads right after; the app is about 45 MB smaller (unused parts of Qt left out). Installer 47 → 33 MB.
  启动更快：先显示 Dock，其他部分随后加载；去掉用不到的 Qt 组件，程序小了约 45 MB。安装包从 47 MB 降到 33 MB。
- crash.log no longer grows forever.
  crash.log 不再无限变大。

## 1.0.1 — 2026-11-27

- **Dock no longer vanishes when you switch apps.** On some PCs (older Windows, Wallpaper Engine) the Dock, widgets, notes and boxes could slip behind the wallpaper; they now stay right above the desktop and are put back after every switch. Alt+Tab, Task View and Start are no longer mistaken for a fullscreen game.
  切换应用时 Dock 不会再消失一下：在一些电脑上（较旧的 Windows、Wallpaper Engine）Dock、组件、便利贴、收纳格会被压到壁纸后面，现在始终贴在桌面上方，切换后自动归位；Alt+Tab、任务视图、开始菜单不再被当成全屏游戏。
- **No more flashing windows at start-up** on PCs where Windows was still loading.
  开机启动时不再闪出一堆小黑窗。
- **Folders and desktop boxes:** search (including subfolders), at most 4 rows with scrolling, open folders inside the pop-up, drag files out, arrow keys and Enter.
  文件夹 / 收纳格弹窗：可以搜索（包括子文件夹）、最多 4 行可滚动、文件夹直接在里面打开、文件可以拖出来、方向键和回车。
- **Dock background gradient**, and one click to give every widget the same background (*Use on all widgets* / *Match the Dock*).
  Dock 背景可以双色渐变；所有组件一键同一个背景颜色（「套用到全部组件」/「用 Dock 的颜色」）。
- **Song island:** optionally click it to jump to the app or web page that's playing (off by default).
  歌曲灵动岛：可以开启「点提示打开播放器」，跳到正在放歌的 App 或网页（默认关闭）。
- Wallpaper Engine layout templates now also switch video and web wallpapers.
  布局模板现在也能切换 Wallpaper Engine 的视频和网页壁纸。
- **Less memory:** window snapshots for the minimise animation used to pile up all day; now only a few are kept.
  更省内存：最小化动画用的窗口截图以前会越存越多，现在最多只留几张。
- All dialogs now use LofiDock's dark style (no more white Windows boxes), and a double click can't open the same dialog twice.
  所有弹窗统一成 LofiDock 的深色样式，连点两下也不会叠出两个。
- Settings pages line up after resizing or maximising the window; icons on Windows 10; fewer old backups kept; small fixes.
  设置窗口放大或最大化后每页都对齐；Windows 10 图标显示修正；旧备份自动精简；其他小修正。

## 1.0.0 — 2026-11-25

First official release. 第一个正式版本。

- **Auto-update:** a note slides in when there's a new version; one click installs it.
  自动更新：有新版本时屏幕上方弹出提示，点「更新」就自动下载安装。
- **Music card:** playlist switcher (name, colour and icon for each playlist), YouTube full shuffle, and *Change the speaker for music only*.
  音乐卡片：歌单切换器（可改名字、颜色、图标）、YouTube 完整随机播放、「只换音乐的音响」。
- **Shorter, animated right-click menus** and new pop-ups and dialogs.
  全部右键菜单精简，并加上动画；新的弹窗和对话框。
- Dock, beat bar, widgets (clock, calendar, weather, system monitor, sticky notes), desktop boxes, volume ball, desktop skins and layout templates.
  Dock、律动条、小组件（时钟、日历、天气、系统监控、便利贴）、收纳格、音量球、桌面皮肤、布局模板。
- Previous / next now also work for a single YouTube video in a browser (previous = back to the start, next = YouTube's *Up next*).
  上一首 / 下一首在浏览器里看单个 YouTube 视频时也能用（上一首 = 回到开头，下一首 = YouTube 自动播放的下一个）。
- Clearer, step-by-step guide for the YouTube key.
  YouTube 密钥的设置向导改成一步一步、写清楚每个按钮。
- Changing the language asks first, then LofiDock restarts by itself and shows "back in a moment".
  换语言会先问你，然后自动重启，屏幕上方显示「马上回来」。
- **Beat bar shape:** number of bars (up to 160), length and thickness; turn it across, upright on the left / right edge, upside down or to any angle (Shift + scroll on it).
  律动条形状：可以调条数（最多 160）、长度、粗细；横放、竖着贴左边 / 右边、倒过来，或者斜着放任何角度（在频谱上 Shift + 滚轮）。
- **Livelier beat bar:** it follows each song's own loudness, so quiet songs and low volume jump just as high; low, mid and high bars all move, and every beat drops back crisply.
  律动条更灵敏：自动跟着每首歌的音量调整，小声的歌和低音量也一样跳得高；低音、中音、高音都会动，每个节拍落下得更干脆。
- Music cards change their layout when you make them bigger (big vinyl or cover on top, song below).
  音乐卡片拉大后排版会跟着变（大唱片或大封面在上面，歌名在下面）。
- Volume ball and music card: switch speakers from a button; play and pause now have different icons.
  音量球和音乐卡片：有按钮可以切换音响；播放和暂停的图标不再一样。
- The language picked in the installer is used by LofiDock; the installer is fully translated.
  安装时选的语言就是 LofiDock 的语言；安装程序也全部翻译好了。
