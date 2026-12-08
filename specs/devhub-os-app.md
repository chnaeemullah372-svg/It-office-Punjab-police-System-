# DevHub OS — Infinix Hot 60 Pro+ Developer Workspace App (Spec)

> Source: Google Drive doc "infinitx Hot 60 pro plus app Detils", folder Gmni2.
> Preserved **verbatim** below (full text, nothing cut). Raw copy also in `../source-text/devhub-os-app.source.txt`.

## Completeness check

- Status: **complete document** — 18 sections, ends at checklist step 8 "Testing on Infinix Hot 60 Pro+ XOS" followed by the footer title "DevHub OS Workflow Plan - Locked Requirements v2". No text truncated.
- Known gaps to fill before build: Room/Datastore data model (entities), the real mechanism for showing a third-party app inside a floating window (Android limitation), Play Store Accessibility-Service policy / distribution, per-OEM keep-alive testing matrix, UI mockups, per-phase time estimates.

---

```text
DevHub OS
Infinix Hot 60 Pro+ کے لیے Developer Workspace Overlay
ChatGPT + Replit + VPS + Chrome + Files + GitHub کے لیے One-Tap فاسٹ ورک فلو
یہ ڈاکومنٹ آپ کے لاک کیے گئے پوائنٹس کے مطابق مکمل پلان، ڈیزائن، ورک فلو، فیچرز، اینڈرائڈ سیکیورٹی، پرمیشنز، حدود اور MVP روڈ میپ کے لیے بنایا گیا ہے۔
فائنل مقصد
فون کو ایک الگ Developer Workspace Layer دینا: سائیڈ Dock، Floating Windows، One Tap/Double Tap actions، resize، hide/restore، keep-alive mode، اور fast switching۔
	

________________


1) Locked Requirements - آپ کے پوائنٹس لاک
نمبر
	Requirement
	لاک فیصلہ
	1
	Side Dock
	سائیڈ پر shortcuts + Ka Nishan App Add Hon Jhan Say : 🤖 ChatGPT، 💻 Replit، ⚡ VPS، 🌐 Chrome، 📂 Files، 🐙 GitHub ۔
	2
	Dock move
	Dock کو left/right side پر drag کر کے رکھ سکیں۔
	3
	Current app کے اوپر open
	WhatsApp کھلا ہو تو GitHub/Replit اسی کے اوپر overlay/floating mode میں آئے، Home screen پر نہ پھینکے۔
	4
	One Tap
	App کو full overlay/full screen mode میں سامنے لائے۔
	5
	Double Tap
	App کو half/small floating window میں کھولے۔
	6
	Resizable window
	صرف half/small floating window resize ہوگی؛ full screen resize نہیں ہوگی۔
	7
	Same icon tap = hide
	Floating window کھلی ہو تو اسی app icon پر دوبارہ tap کرنے سے window side پر hide ہو جائے۔
	8
	+ Add App
	Dock میں app add کرنے کے لیے + بٹن ہو؛ 5، 6، 7 یا زیادہ apps add ہو سکیں۔
	9
	Keep Alive
	Managed apps کو Android rules کے اندر رہتے ہوئے زیادہ سے زیادہ background میں alive رکھا جائے۔
	10
	Close/Kill
	ہر managed app/window کے لیے close option ہو تاکہ normal phone mode واپس آ جائے۔
	

2) تین موجودہ Android/XOS چیزوں کے کنفرم نام
آپ کا اشارہ
	اصل نام
	استعمال
	Bottom/Recent key
	Recent Apps / Overview Screen
	تمام کھلی apps/cards دکھاتا ہے۔
	اوپر والا چھوٹی screen icon
	Floating Window / Mini Window / Freeform Window
	App کو چھوٹی movable window میں بدلتا ہے۔
	Side پر چھپ جانے والی چھوٹی app
	Sidebar Dock / Edge Dock / Floating Bubble
	Window کو side پر hide کر کے دوبارہ restore کرتا ہے۔
	

3) DevHub OS کا Core Concept
DevHub OS ایک normal launcher نہیں ہوگا۔ یہ Android کے اوپر ایک workspace layer ہوگا جو screen پر side dock، floating windows، quick restore، clipboard tools اور developer shortcuts دے گا۔
Main Screen Behavior
آپ WhatsApp، Chrome یا کسی بھی app میں ہوں؛ side dock سے ChatGPT/Replit/GitHub پر tap کریں تو وہ اسی current screen کے اوپر open/overlay ہوگا۔ مقصد یہ ہے کہ Home screen پر واپس جانے، app دوبارہ کھولنے، یا recent screen میں بار بار جانے کی ضرورت کم ہو جائے۔
دوسری جس کے بعد صرف اور صرف سپیسیفک ایپلیکیشن نہیں ہوگی اس میں کوئی بھی ورکنگ ہماری ایپلیکیشن ہو سکتی ہے مطلب کہ صرف یہی ایپلیکیشن نہیں ہوگی جو بھی ایپلیکیشن ہم اس میں سلیکٹ کریں گے
	

4) One Tap / Double Tap Action Rules
Action
	Result
	Important Rule
	One Tap
	Full overlay / full screen mode میں app سامنے آئے گی۔
	یہ quick switch کے لیے ہے۔
	Double Tap
	Half/small floating window بنے گی۔
	یہی window resize ہوگی۔
	Same icon پر دوبارہ tap
	Floating window hide/minimize to side ہو گی۔
	Underlying app وہیں رہے گی؛ current work disturb نہیں ہوگا۔
	Long Press
	Options menu: Resize, Pin, Keep Alive, Close, App Info۔
	Advanced controls کے لیے۔
	Drag Dock
	Dock left/right side پر move ہو گا۔
	User کی one-hand comfort کے مطابق۔
	

5) Proposed UI Design
Side Dock کا VIP layout صاف، compact اور developer-focused ہوگا۔ Icons بڑے نہیں ہوں گے تاکہ screen space ضائع نہ ہو۔
UI Element
	Design
	Side Handle
	ایک پتلا handle left/right edge پر؛ tap/drag سے dock open/close۔
	Dock Icons
	ChatGPT, Replit, VPS, Chrome, Files, GitHub + Add Button۔
	Active Indicator
	جس app کی floating window active ہو اس icon کے ساتھ سبز dot۔
	Hidden State
	App side پر bubble/card کی شکل میں چھپ جائے؛ tap سے restore۔
	Window Toolbar
	Top bar: Full, Half, Resize, Hide, Close۔
	Quick Menu
	Long press پر: keep alive, pin, close, app settings۔
	

6) Window Modes
Mode
	کیا کرے گا
	Resize؟
	Full Overlay
	App کو current app کے اوپر تقریباً full screen دکھائے گا۔
	نہیں
	Half Window
	Screen کا تقریباً آدھا حصہ لے گی۔
	ہاں
	Small Floating
	چھوٹی draggable window بنے گی۔
	ہاں
	Side Hidden
	Window side پر bubble/dock item بن کر hide ہوگی۔
	نہیں، restore پر واپس
	Pinned Mode
	Window screen پر pinned رہے گی تاکہ accidental close نہ ہو۔
	ہاں اگر half/small ہے
	

7) Workflow Examples
Example A - WhatsApp کے اوپر GitHub:
WhatsApp کھلا ہے → side dock سے GitHub پر one tap → GitHub overlay میں آ جائے → کام دیکھیں → GitHub icon پر دوبارہ tap → GitHub side پر hide، WhatsApp وہیں موجود۔
Example B - Replit + ChatGPT coding:
Replit full screen → ChatGPT double tap → ChatGPT half window → code prompt لکھیں → answer copy → ChatGPT hide → Replit وہیں سے continue۔
Example C - VPS SSH:
VPS icon پر tap → Termux/SSH shortcut open → command چل رہی ہو تو keep-alive mode on → side hide → ضرورت پر tap سے واپس۔
8) Add App System
+ Add App بٹن سے user کوئی بھی installed app DevHub میں شامل کر سکے گا۔ Default list developer workflow کے مطابق ہوگی، مگر user اپنی مرضی سے WhatsApp، Telegram، Notes، Calculator، Gallery، Termux وغیرہ بھی add کر سکے گا۔
Feature
	Detail
	Add App
	Installed apps کی list کھلے گی، user app select کرے گا۔
	Remove App
	Dock icon long press → remove from dock۔
	Reorder
	Icons drag کر کے ترتیب بدل سکیں۔
	Per-App Mode
	ہر app کے لیے default open action set ہو: full, half, small۔
	Per-App Keep Alive
	Important apps کے لیے keep-alive guidance/setting۔
	

9) Keep Alive / Background Strategy
Android مکمل طور پر کسی third-party app کو ہر وقت alive رکھنے کی guarantee نہیں دیتا، خاص طور پر RAM pressure، battery saver، اور manufacturer restrictions کی وجہ سے۔ DevHub کا پلان legal/normal Android permissions کے اندر maximum reliability دے گا۔
Layer
	کیا کیا جائے گا
	Foreground Service
	DevHub کی ایک persistent notification ہوگی تاکہ Android اسے کم kill کرے۔
	Battery Optimization
	ChatGPT/Replit/Termux/Chrome/GitHub کے لیے Don’t Optimize/Unrestricted guide۔
	Auto Start
	Important apps کے لیے auto-start/on-start permission۔
	Recent Lock
	XOS recent screen میں app lock/keep open کی user guidance۔
	Session Restore
	اگر app reload ہو بھی جائے تو shortcut same app/session quickly reopen کرے۔
	

Important Limitation
Android Security کو غیر قانونی یا unsafe طریقے سے bypass نہیں کیا جائے گا۔ DevHub صرف allowed permissions، accessibility (user consent)، overlay permission، foreground service، اور user settings guidance استعمال کرے گا۔
	

10) Close / Kill Option
ہر floating window کے toolbar یا long press menu میں Close ہوگا۔ Close کا مطلب: window DevHub سے ہٹ جائے، app normal recent/background rule پر واپس جائے، اور phone normal mode میں ہو جائے۔
Option
	Result
	Hide
	Window side پر چلی جائے، app session active رکھنے کی کوشش۔
	Close Window
	DevHub overlay window بند؛ app ممکن ہے background میں رہے۔
	Force Close Guide
	System App Info screen کھول کر force stop کا official راستہ؛ direct force stop third-party app کے لیے محدود ہے۔
	Clear Dock
	DevHub dock temporarily off؛ phone normal Android mode۔
	

11) Android Permissions Required
Permission
	کیوں چاہیے
	Risk/Control
	Display over other apps
	Floating bubble/dock/window دکھانے کے لیے۔
	User manually allow کرے گا؛ sensitive apps پر care۔
	Accessibility Service
	Advanced shortcuts, current app detection، quick actions کے لیے۔
	صرف user consent؛ data collection off by default۔
	Notification permission
	Persistent keep-alive notification اور quick controls۔
	Notification dismiss/disable option موجود۔
	Usage Access
	Current foreground app/activity کا اندازہ لگانے کے لیے۔
	صرف local use؛ server پر data نہیں۔
	Battery Optimization exemption
	DevHub کو background میں stable رکھنے کے لیے۔
	User manually approve کرے گا۔
	Storage/Files access
	Files shortcut اور selected file tools کے لیے۔
	Scoped Storage follow کیا جائے۔
	

12) Security Design
Security Rule
	Decision
	No password storage by default
	VPS/GitHub passwords app میں plain text save نہیں ہوں گے۔
	Biometric Lock
	DevHub open کرنے کے لیے optional fingerprint/PIN۔
	Private Mode
	Screen recording/screenshot کرتے وقت sensitive dock items hide کرنے کا option۔
	No unsafe bypass
	Android restrictions کو unsafe exploit سے bypass نہیں کیا جائے گا۔
	Permissions Dashboard
	App کے اندر واضح screen: کون سی permission کیوں استعمال ہو رہی ہے۔
	Local First
	Configuration local رہے؛ cloud sync optional future phase۔
	

13) Technical Build Plan
Part
	Recommended Tech
	Android App
	Kotlin + Jetpack Compose
	Floating Bubble
	WindowManager overlay service
	Dock UI
	Compose overlay + draggable state
	Shortcuts
	PackageManager + Intent launcher
	Keep Alive
	Foreground Service + notification + battery optimization flow
	Quick Actions
	Accessibility Service where required and user-approved
	Local Settings
	Room/Datastore
	VPS Shortcut
	Termux intent/SSH launcher or internal quick link
	

14) MVP Phases
Phase
	Scope
	Result
	Phase 1 - Basic Dock
	Side dock, add/remove apps, open app shortcuts۔
	Fast launcher ready۔
	Phase 2 - Floating Control
	Overlay bubble، hide/restore، one tap/double tap rules۔
	Core workflow ready۔
	Phase 3 - Window Toolbar
	Resize half window، close، pin، move left/right۔
	VIP window system۔
	Phase 4 - Keep Alive Guide
	Foreground notification، battery/auto-start guide، recent lock checklist۔
	Stability improved۔
	Phase 5 - Developer Tools
	Clipboard history، OCR، VPS SSH، GitHub/Replit shortcuts۔
	Developer workstation feel۔
	Phase 6 - Security Polish
	Biometric lock، privacy mode، permissions dashboard۔
	Safe daily use۔
	

15) Infinix/XOS Specific Setup
آپ کے فون میں پہلے سے Smart Panel، Floating Window، Mini Window، MemFusion، Auto Refresh Rate، Dark Mode، Bypass Charging، AI Charging Protection وغیرہ available ہیں۔ DevHub ان built-in features کو replace نہیں کرے گا بلکہ ان کے اوپر fast workflow layer دے گا۔
XOS Feature
	DevHub استعمال
	Smart Panel
	Initial manual quick access؛ DevHub اس سے زیادہ custom ہوگا۔
	Floating Window
	جہاں system allow کرے، DevHub same mini-window behavior trigger/guide کرے گا۔
	Recent Lock
	Important apps کو lock رکھنے کے لیے user checklist۔
	Bypass Charging
	Heavy coding/SSH/ChatGPT while charging کے لیے heat control۔
	MemFusion
	5GB current stable setting؛ keep as is۔
	

16) What Is Possible vs Not Fully Possible
Requirement
	Status
	Side dock + add apps
	Possible
	Tap to open app over current app
	Possible as overlay/launcher, but exact app embedding Android limits کے مطابق۔
	Resize any third-party app freely
	Limited؛ Android freeform/floating support پر depend کرتا ہے۔
	Keep every app alive forever
	Not 100% possible؛ Android final control رکھتا ہے۔
	Hide/restore DevHub controlled window
	Possible for overlay/windows؛ external app state Android rules کے تحت۔
	Unsafe bypass of Android security
	Not recommended / not part of plan۔
	

17) Final Workflow Summary
Daily Developer Flow
Side Dock visible → One tap Replit/GitHub/Chrome full overlay → Double tap ChatGPT half window → resize as needed → same icon tap hide → VPS shortcut for SSH → close only when work done۔
	

یہ setup normal mobile usage کو خراب نہیں کرے گا۔ جب DevHub off/closed ہو گا تو phone normal Android/XOS کی طرح work کرے گا۔ جب DevHub on ہو گا تو یہ ایک separate developer workspace layer کی طرح behave کرے گا۔
18) Next Action Checklist
Step
	Action
	1
	MVP design approve کریں: dock icons، one/double tap rules، resize rule۔
	2
	App name final کریں: DevHub OS / AI Dev Dock / Mobile DevHub۔
	3
	Kotlin project بنائیں۔
	4
	Overlay permission + floating dock prototype۔
	5
	Add App + launch shortcuts۔
	6
	Hide/restore + close controls۔
	7
	Keep-alive settings guide screen۔
	8
	Testing on Infinix Hot 60 Pro+ XOS۔
	

DevHub OS Workflow Plan - Locked Requirements v2```
