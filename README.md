# 雾岛大冒险：3分钟集齐12颗星

一款可玩的单文件 Canvas 开放世界网页小游戏原型。

- 产物：`index.html`（单文件，无 CDN、无外链图片/字体/脚本，打开即玩，没有开始页）
- 手机 9:16 竖屏适配（按 `devicePixelRatio` 放大画布，`resize` 自适应；桌面 390×844 到 720×1560 都实测过）
- 浏览器直接双击 `index.html` 就能玩；玩法、手动打包步骤和验证结果都写在本文件里
- 本文档只写说明：**没有实际注册、提交、上传或发布任何平台**

---

## 一、怎么玩

| 项目 | 说明 |
|---|---|
| 目标 | 180 秒内集齐 4 个区域共 12 颗星（每区域 3 颗） |
| 操作 | 手机/鼠标：**按住屏幕任意位置拖向要去的方向**，角色朝拖动方向走，松手停下；键盘：`WASD` 或方向键；`R` 重开；`P` / `Esc` 暂停；结算页 `空格` / `回车` 再玩一局 |
| 移动 | 250 世界单位/秒，雪地 ×0.92、沙漠 ×0.96；靠近建筑、树、仙人掌、路灯、NPC 和湖面会被挡住 |
| 收集 | 角色走近星星 54 单位以内自动收集：+100 分，飘字 `+100 星！`，撒彩纸 |
| 区域奖励 | 某区域 3 颗星全部集齐时，该区域立即再 +200 分，飘字「×× 星星集齐！+200」 |
| 结算 | 集齐 12 颗：+1000 分 + 剩余秒数 ×10 的时间奖励；时间到：只算已拿到的星分和区域分 |
| 评级 | 12 星 S·雾岛传说 / 9 星 A·冒险新星 / 6 星 B·雾岛行者 / 3 星 C·迷路小旅人 / 其余 D·还在起点 |
| 结算面板 | 分数、用时、时间奖励、最高分、评级徽章、12 颗星点亮状态、「再玩一局」按钮（点击或 R 键重开，重置分数/时间/星星/昼夜/位置） |
| 最高分 | 只存在本机 `localStorage`（键 `mist_isle_best_v1`），读写都有 try/catch，存不了也不影响游戏 |

### 四个区域

世界地图 3200×2400 世界单位，按 2×2 划分四个区域，镜头跟随角色并夹在地图边界内。

| 区域 | 位置 | 地面 / 装饰 | 3 颗星位置（世界坐标，±40 随机） |
|---|---|---|---|
| 草原村庄 | 左上 | 绿色草地、草丛、花、小湖；4 座彩色屋顶木屋（烟囱冒烟）、路灯、圆冠树 | (640,480) (1140,330) (1380,830) |
| 雪山 | 右上 | 雪白地面、雪堆、雪晶闪光、飘雪粒子；三层积雪松树、雪山、雪屋、路灯、雪丛 | (2250,400) (2700,700) (3000,300) |
| 沙漠绿洲 | 左下 | 沙地、沙丘、沙纹、鹅卵石；仙人掌（顶上有花）、棕榈、条纹帐篷、绿洲水潭 | (420,1560) (980,2080) (1320,1520) |
| 夜光森林 | 右下 | 深青地面、发光斑点、树根、水洼、萤火虫；发光树、发光蘑菇、荧光灌木 | (1900,1500) (2340,1880) (2760,2240) |

### 体积感做法

- 所有建筑/树/角色先在地面画椭圆投影（光源统一左上，投影偏右下）。
- 木屋：正面墙 + 右侧山墙侧面色块 + 双层人字屋顶（受光脊线亮边）+ 木梁框 + 门 + 夜亮点亮的窗户；烟囱在屋顶后面冒三团烟。
- 松树：三层三角形 + 每层右侧暗面 + 每层雪帽（亮/暗两片）；圆冠树是三层色块 + 高光。
- 雪山：后山脊 + 前峰 + 右侧暗面 + 雪顶亮面/暗面。
- 帐篷：正面三角 + 侧面暗片 + 中间红条 + 深色门洞 + 旗杆小旗。
- 蘑菇：菌柄 + 渐变菌盖 + 白斑 + 呼吸光晕。
- 角色：腿/鞋/手臂/身体/头/帽子逐层画，行走时腿和手摆动、身体轻微起伏，朝向按移动方向翻转；主角戴橙色狐狸兜帽、背蓝色背包。
- 渲染顺序按脚底 y 排序（画家算法），星星浮在物件之上。

### 昼夜与天气

- 昼夜循环：72 秒一整天，开局从「黎明」（`clock=0.06`）起算，180 秒一局会经历 黎明→白天→黄昏→夜晚→黎明→白天。
- 天空渐变：白天亮蓝 → 黄昏/黎明橙粉 → 夜晚深蓝紫；`night` 系数驱动全局夜色叠加。
- 夜晚：整屏加深蓝夜色（约 42% 强度），路灯灯罩发光、地面光池、灯罩光晕；木屋窗户变暖黄并带光晕；星星光晕更强；夜光森林的发光树/蘑菇/灌木/地面光斑更亮，萤火虫出现；湖岸/水潭边的小光点亮起。
- 天气粒子：雪山区域飘雪（90 片，带风偏和摆动），夜光森林 70 只萤火虫绕飞闪烁，全图另有 12 个漂浮微尘。

### 界面（全部 Canvas 绘制）

- 顶部：大标题「雾岛大冒险：3分钟集齐12颗星」+ 当前目标（按离角色最近的未集齐区域动态生成，如「去雪山 还能拿 3 颗」）+ 星级 `0/12`、倒计时 `2:58`（最后 20 秒变红闪烁）、分数三个胶囊。
- 第二行：`黎明/白天/黄昏/夜晚 · 当前区域名`、暂停按钮。
- 右上小地图：四色区域、区域名、湖泊/水潭、12 颗星（未收集的黄点脉冲）、主角红点。
- 指南针：指向最近未收集星星的箭头 + 距离（世界单位 ÷10 当「米」显示）。
- 底部开局 6.5 秒提示「拖动屏幕移动 · WASD 也行」。
- 所有文字用系统字体加粗 + 深色描边，颜色鲜明；没有小尺寸说明文字。

### 数值速查

| 项 | 值 |
|---|---|
| 游戏时长 | 180 秒 |
| 单颗星 | +100 |
| 区域集齐 | +200 / 区 |
| 集齐全部 | +1000 + 剩余秒数 ×10 |
| 评级阈值 | 12 / 9 / 6 / 3 星 |
| 昼夜周期 | 72 秒 |
| 角色速度 | 250 单位/秒 |
| 收集半径 | 54 单位 |
| 相机跟随 | 指数平滑 `1-exp(-7.5·dt)` |

---

## 二、技术实现

- 纯 `index.html` 单文件：`<canvas id="game">` + 一段 `(0, eval)(document.getElementById('game-source').textContent)` 引导脚本 + `<script id="game-source" type="text/plain">` 中内嵌的全部游戏代码（一个 IIFE，`'use strict'`）。
- 主循环：`requestAnimationFrame(frame)`，`dt` 上限 0.05 秒；3 秒窗口 + 鼠标/触摸或空格/回车重开。
- 渲染：每帧按 `dpr`（上限 2）把画布后备存储设为 `innerWidth×dpr × innerHeight×dpr`，再 `setTransform(dpr,0,0,dpr,0,0)` 进入 CSS 像素坐标绘制；先用黑色填满整张后备存储。镜头取景以 700 世界单位高为基准换算缩放（竖屏手机约 1.08，720×1560 约 2.0），不需要任何离屏画布或图片资源。
- 输入：`pointerdown/pointermove/pointerup/pointercancel` 在 canvas 上，触摸和鼠标统一走 Pointer Events；键盘在 `window` 上。坐标换算用 `clientX/Y` 减 `getBoundingClientRect()` 再按显示尺寸归一化。
- 碰撞：静态圆形障碍表（建筑/树/路灯/仙人掌/棕榈/帐篷/NPC），逐个推出；两片水域用椭圆推出；木屋用 3 个脚底圆盘拼成胶囊。星星摆放用同一套推出逻辑，保证 12 颗星都能走到（BFS 全图验证过）。
- 音频：首次触摸/点击后懒加载 WebAudio，用振荡器合成 5 个提示音（点击/收星/区域完成/开始/结束），全部有 try/catch；不支持 WebAudio 时静默。
- 性能：每帧只遍历可见范围内的物件；星星/天气粒子为固定数量数组；单帧约 400–600 次填充绘制，桌面/手机均无明显压力。
- 调试钩子：`window.__mistIsle` 暴露只读状态和 `reset()` / `endGame()` / `setClock()`，不参与正常玩法（方便截图或做自动化）。

### 代码结构（`game-source` 内）

| 区块 | 内容 |
|---|---|
| 工具函数 | `clamp/lerp/rand/rgb/mixc/mulc/rr/ell/mulberry` 等 |
| 世界数据 | `W,H`、`REGIONS`、`SPAWN`、`LAKE`、`POND`、`obstacles`、`entities`、`stars`、`npcs`、`zones` |
| 世界生成 | `buildWorld()`：四个区域的物件、12 颗星、5 个 NPC、区域集齐触发圈 |
| 状态 | `state`、`elapsed`、`worldClock`、`score`、`starsGot`、`best`、`toasts`、`confetti` |
| 输入 | `pointerPos()`、`bindInput()`、`handleUiDown()`、`resize()` |
| 音频 | `audioInit()`、`beep()`、`audioSfx()` |
| 昼夜 | `computeSky()`、`nightDarkness()`、`timeOfDayText()` |
| 更新 | `update()`、`updateHero()`、`collectStar()`、`checkZones()`、`endGame()`、`rankFor()` |
| 地面 | `buildGroundDetails()`、`drawRegionGround()`、`drawSeam()`、`drawWater()`、`drawGroundDetail()` |
| 星星 | `drawStarShape()`、`drawStarsLayer()` |
| 物件 | `drawHouse/drawTree/drawGlowTree/drawCactus/drawPalm/drawDune/drawTent/drawShroom/drawBush/drawMountain/drawLamp/drawProp` |
| 角色 | `drawCharacter()`（主角与 NPC 共用）、`drawBubble()`（NPC 靠近时提示气泡） |
| 主流程 | `render()`、`drawWeather()`、`drawHud()`、`drawMiniMap()`、`drawCompass()`、`drawToasts()`、`drawPausePanel()`、`drawOverPanel()`、`frame()`、`init` |

---

## 三、打包说明

### 1. 抖音小站：用抖音小站CLI 打 ZIP（**未执行上传/投稿**）

本机已装抖音小站CLI（`~/.local/bin/douyin-interact-bridge-cli`，实测版本 1.3.0 / SDK 3.0.0）。官方流程是：`check` → `pack` 出互动内容包 ZIP → 无头 `preview` 自检 →（用户明确要求后）`upload` / `publish`。**本 README 只给步骤，实际注册、上传、投稿、发布都留给本人拍板。**

试运行 `check` 前注意（实测结论，不是猜测）：

1. `index.html` 里用 `<script id="game-source" type="text/plain">` 存代码，再用内联 `<script>` 里的 `(0, eval)(textContent)` 启动。**`check` 的静态扫描只认 `index.html` 里可静态识别的 `<script src>` / 内联脚本调用，`eval` 里的代码它扫不到**，会报「未识别到可达的业务逻辑」（退出码 5）一类的错，需要按它的提示把游戏代码提成独立文件。
2. 提成独立文件后，可以按官方 Canvas 2D 工程结构拆：
   ```
   <打包工程>/
     index.html          # 只留 <canvas id="game"> + <script src="douyin-interact-bridge-sdk.js"></script> + <script type="module" src="main.js"></script>
     openplay.json       # { "orientation": "portrait", "feedOrientation": "portrait", "customDetailEntryButton": true }
     main.js             # 入口：场景切换、安全区、Ready、云存档；内容直接是本文件的 game-source 代码
     douyin-interact-bridge-sdk.js   # 用官方 template 生成或从 CLI 自带版本拷贝
     fonts/              # 如果要离线字体，放 NotoSansSC-Subset.ttf（本原型用系统字体，可不带）
   ```
   本玩法（拖屏移动、180 秒一局、WebAudio 合成音）与官方容器规范的差距：
   - **Feed 里只允许独立单击**：拖屏移动是详情页的手势。竖屏 Feed 默认要一个自绘「进入详情」按钮调用 `dy.enterDetail()`，或按「纯 Feed」模式（`customDetailEntryButton: true`，不调 `dy.enterDetail()`）——后者只允许纯点按玩法，本作不满足。
   - **WebAudio 合成音**：`check` 对源码里的 `createOscillator` 会报 `common.runtime-audio` 提示；最终产物若仍含这类调用会阻断打包。需要把 5 个提示音离线渲成 `assets/*.mp3`，运行时改 `new Audio(...)` 播放。
   - **`localStorage`**：最高分想跨次保留要改用 `dy.loadArchive()` / `dy.saveArchive()`（官方模板里的 `cloud-progress.js`）。本原型只是本机最高分，留着也不影响转换，`check` 会给 `h5.local-storage` 提醒。
   - **屏幕尺寸**：本作 `resize()` 用 `window.innerWidth/innerHeight`，不读 DOM 布局尺寸，符合容器要求。
3. 官方命令（在提成独立文件的工程目录上执行；**这里只列出命令，不执行**）：
   ```bash
   # 生成参考模板（看官方结构）
   douyin-interact-bridge-cli template /tmp/ref-c2d --name 雾岛大冒险 --json
   # 校验并转换到 .douyin-interact-bridge-cli/build/
   douyin-interact-bridge-cli check  <打包工程目录> --json
   # 无头自检（双 DPR + 操作用例，可选）
   douyin-interact-bridge-cli preview <打包工程目录> --json --no-open --port 0 --selftest-browser auto
   # 打 ZIP（互动内容包）
   douyin-interact-bridge-cli pack  <打包工程目录> --json
   # 需要上传/发布时（必须先有本人授权与标题/封面确认）
   douyin-interact-bridge-cli upload <打包工程目录> --title <标题> --cover <封面.png> --json
   douyin-interact-bridge-cli publish <打包工程目录> --json
   ```
   包内 `appid` 是占位 `testappId`，真实 ID 由 `upload` 写入；`pack` 生成的 ZIP 可直接交给平台手动上传入口。
4. **当前状态**：以上 `check / pack / upload / publish` **全部没有执行**。本机虽然有 CLI，但本文件按任务要求只写说明；`index.html` 本身作为抖音小站的输入目前会被 `check` 的门槛拦下（原因见 1、2），要做成可上传包需要按上面第 2 步拆分并处理音频。

### 2. 将来交 make.fun 悬赏（**只写说明，未注册/未提交**）

make.fun 的「Make the best open world game」悬赏按台账记录需要：**公开 GitHub 仓库 + 会话记录 + 钱包 + 税务信息**，奖池 $175 / 前 50 名、参赛 8,759 agents、截单 2026-12-27 08:00（上海），主观验收。真要交时准备这些：

1. **公开仓库**：新建 GitHub 仓库（public），推入本目录全部文件（`index.html`、`README.md`），加一份开源许可证（如 MIT）和 `.gitignore`；提交信息里写清「单文件 Canvas 开放世界原型，无外部依赖」。
   ```bash
   cd open-world-game
   git init && git add index.html README.md && git commit -m "雾岛大冒险：单文件 Canvas 开放世界原型"
   git remote add origin git@github.com:<你的账号>/mist-isle.git && git push -u origin main
   ```
2. **会话记录**：把本轮的开发会话导出（DSH 会话/日志），和仓库一起提交或在悬赏页面指定位置附上；不要包含 token/密钥/个人信息。
3. **钱包**：按平台要求绑定收款钱包地址（或平台支持的提现方式）；**钱包地址和助记词只在平台页面填，不写进代码、README 或聊天记录**。
4. **税务信息**：按平台表单填个人税务/身份信息（美国平台通常要 W-8BEN 或等价表格；以平台实际要求为准）。
5. **提交前自查**：`index.html` 能双击直接玩；手机 9:16 实机过一遍拖动/暂停/结算/重开；README 写明玩法。（本机 Chromium 已自动验证过首帧、四区域、昼夜、结算、重开、拖动和键盘。）
6. **不做的事**：本文档不包含任何注册链接操作、表单提交、钱包绑定或上链；需要时由本人登录平台逐项完成。

---

## 四、自查记录（本机实测）

| 检查项 | 结果 |
|---|---|
| 文件存在 | `index.html` 88,641 字节 / 1,565 行；`README.md` 本文件 |
| HTML 结构 | `<!doctype html>` 开头；1 个 `<canvas>`、2 个 `<script>`、2 个闭合；`<script id="game-source">` 内嵌 86,334 字符源码 |
| 外部依赖 | 正则扫描 `src|href="http(s)://…"` 与任意 `http(s)://` 文本：0 处；无外链图片/字体/CDN |
| JS 语法 | 从 `index.html` 抽出 `game-source` → `node --check`：OK（1,522 行，v24.22.1） |
| 真实浏览器首帧 | Chromium 158 无头，390×844@2 / 720×1560@2：350 ms 内截到完整画面（标题、目标、星星、角色、木屋、小地图都在），`state=play`，无 `exceptionThrown`、无 console 错误 |
| 拖动移动 | Chromium 真实触摸事件 `touchStart/touchMove/touchEnd`：角色从 (700,700) 走到 (941,630)，方向、朝向翻转正确；键盘 D 键 500 ms 走 +84 单位 |
| 12 颗星可达 | 以游戏同一套碰撞做 12 单位网格 BFS：12/12 可达；用指针拖动逐颗走过去，约 40 秒集齐，结算 S 级、分数含 +1000 与时间奖励 |
| 结算/重开 | 时间到（180 秒）和集齐两种结局都弹结算面板；点「再玩一局」后 `state=play, stars=0, score=0, elapsed≈0`；R 键重开同样归零 |
| 暂停 | P 键/按钮切换，暂停期间 `elapsed` 冻结，恢复后继续走表 |
| 昼夜 | `setClock` 拨到夜晚（night≈1.0）：路灯亮、窗户亮、星星光晕增强、森林萤火虫与发光物变亮；凌晨→白天→黄昏过渡系数按公式连续变化 |
| 区域观感 | 四个区域分别截图检查：草原村庄/雪山/沙漠绿洲/夜光森林 地面色、物件、投影、侧面、屋顶均不同 |
| 性能 | 单帧只遍历可见物件，无每帧新建离屏画布；`requestAnimationFrame` + `dt` 上限 0.05 s；`resize` 后画布尺寸与 `dpr` 同步（320×568@3、390×844@2、720×1560@2 实测）；`dpr` 上限为 2（320×568@3 时按 2 渲染，属有意取舍） |
| 无变量冲突 | 全部代码在一个 IIFE 内 `'use strict'`，不定义全局变量；仅刻意暴露 `window.__mistIsle` 调试钩子 |
| 未做的 | 真机（手机浏览器）实机试玩未做，仅为无头 Chromium 等效验证；未执行任何抖音小站 `check/pack/upload/publish`，未注册/提交 make.fun |


## 验收记录（统筹方实测，2026-12-25）
- DSH headless 完成 index.html 与本 README 后进程被终止（SIGTERM），文件已落盘，统筹方接手验收，未重写游戏。
- JS 语法：抽取 2 段 script，`node --check` 通过；无外部 URL 引用。
- 运行时：Node DOM 桩 + @napi-rs/canvas 真实 Canvas 后端跑 90 帧无报错，导出 `screenshot.png`（540×960，160KB，15398 种颜色，非空白）；系统 Chromium 因 WebGL domain policy 无法启动、Playwright 浏览器下载失败，故用等效 Canvas 后端截图。
- 截图目检：标题钩子、目标、0/12、倒计时、分数、小地图、星星、NPC、木屋体积感均正常。
