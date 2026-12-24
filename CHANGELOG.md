## v1.1.0 — 2026-12-24

- 长说明/悬浮提示第二批：一次性补齐 9 个页面共 77 条工具提示，涵盖启动画面、车辆仪表、音乐、颈部视角、灯光、轮胎特效、智能阴影、手柄与 Extra FX。
- 解析词典 1206 → 1283 条；动态短标签仍为 1330/1330＝100%（本版只增长说明，不改变短标签口径）。
- 长说明候选覆盖 99 → 176 / 536；按字符 6878/41335 → 11564/41335＝27.98%。其中 splashscreen 7/7、car_instruments 6/6、music 9/9、neck 12/12、lighting_fx 10/10、tyres_fx 10/10、smart_shadows 9/9、gamepad_fx 8/8、extra_fx 13/13 的现有长说明已全部覆盖。
- x86 运行时反射确认 Hold right mouse button and move mouse、Light bouncing off track surfaces back up, only for configured tracks、Adds a bit of extra time to loading first time car is loaded, after that new more accurate shadow will be cached 生效，未匹配长文本继续回退英文。
- 新 exe SHA-256 `ef0addd43ce2556a03805ab260f533399c114398326ab52ad7f1336487626488`；完整补丁对干净上游基线 git apply --check 通过。仍不是整款软件全面汉化，剩余长说明会继续按页面推进。

## v1.0.0 — 2026-12-24

- 首个正式版本号：从 `csp031-zh-alpha12-20261224` 升级为 `v1.0.0`，发布与文档不再带 alpha 标记。
- 本版程序与 alpha12 二进制相同，exe SHA-256 `693f83985372a329ae5317b2c7c76b585ce826fe9a40d83dd8d5b14a2a47560d`；变更仅为版本命名、文档与发布清单。1.0.0 是汉化项目的里程碑版本，不是官方 CM 程序集版本。
- 稳定范围：本机 CSP 0.3.1 build 4302 的 56 个主配置动态短标签 1330/1330＝100%，含 VR 与三联屏；CSP 0.3.0 标签集合与次数一致，配置层审计通过。0.3.2 预览线未验证。
- 明确边界：长说明候选覆盖 99/536、字符覆盖率 16.64%，仍有大量英文说明/提示；这不是整款软件全面汉化。长说明后续仍可按版本增量更新，但不阻塞动态短标签里程碑。

## csp031-zh-alpha12-20261224

- 长说明/悬浮提示专项第二批：按页面做低风险快速收尾，新增 48 条映射（44 条实际译文，加 F3/F5/F6/F7 四个本就不需翻译的键名）。覆盖 weather_fx、reflections_fx、grass_fx、taskbar、surfaces_fx、skidmarks_fx、windscreen_fx、freer_camera、triple_custom、g27_lights、chat_shortcuts、chaser_camera、custom_rendering_modes 共 13 个小页面的剩余提示。
- 解析词典 1158 → 1206 条；动态短标签仍为 1330/1330＝100%（本批不改变短标签口径）。长说明候选覆盖 51 → 99 / 536；按字符 4483/41335 → 6878/41335＝16.64%。不把 4 个保留原样的键名冒充译文。
- x86 运行时反射验证 Only approximate→仅为近似值、Set to 0 to disable Grass FX→设为 0 可禁用 Grass FX、Might crash when activating free camera…→在仅回放的场次中启用自由相机可能导致崩溃，原因尚不明确 等译文生效；未匹配文本继续回退英文。
- 新 exe SHA-256 `693f83985372a329ae5317b2c7c76b585ce826fe9a40d83dd8d5b14a2a47560d`；完整补丁重新生成并对干净上游基线 git apply --check 通过。

## csp031-zh-alpha11-20261224

- 按用户要求，把先前暂缓的 VR 与三联屏自定义短标签全部补回：vr_tweaks 97 条不同标签（110 次出现，含同键多上下文）、triple_custom 11 条（16 次出现）。
- 涵盖 VR 的 VRS 注视点/眼动追踪、YEBIS 单通道、ASW 2.0、OpenComposite、手柄交互/触觉、透视模式、HUD 图层与形状/偏移、镜头畸变、立体分色、发车与环境镜头、Revive 注入，以及三联屏左右宽度、适配分屏、各视角模式和三联屏显示车手姓名。
- 解析词典 1050 → 1158 条；动态短标签出现覆盖率 1222/1330 → 1330/1330＝100.00%。这是 CSP 配置页短标签全量覆盖，不等于长说明或整个 CM 全部汉化；长说明仍为已覆盖 51/536 条、4483/41335 字符（10.84%）。
- x86 运行时反射确认 Sync pace with display→同步显示节奏、Passthrough→透视模式、Show driver names in all camera modes→在所有视角模式下显示车手姓名，未匹配项继续回退英文。
- 新 exe SHA-256 `a9ece733dd1f28999fc52f75a33e7c06b2145641344224a380d8eace1ffa9c2e`；完整补丁重新生成并对干净上游基线 git apply --check 通过。

## csp031-zh-alpha10-20261224

- 开始长说明/悬浮提示专项：首批新增 General 常规设置 43 条不同长说明（45 处显示，其中 2 处重复文案），包括网络、音频、物理、手柄与 UI 等设置的完整解释。
- 短标签口径不变：精确词典 1007 → 1050 条，动态标签仍覆盖 1222/1330＝91.88%；本版不把长说明计入短标签覆盖率。
- 按本机 CSP 0.3.1 主配置实际可显示 tooltip 候选统计：536 条不同长说明，已覆盖 51 条（含此前 8 条），4483/41335 字符＝10.84%；General 本批覆盖 45/139 处。长说明仍是早期阶段。
- x86 运行时反射验证新增长说明生效（如“Experimental, ensures AC would shut down…”→“用独立进程显示崩溃消息…”、“Prevents cars from falling through the ground…”→“防止车辆快速下落时穿地”），未匹配长文本继续回退英文。
- 新 exe SHA-256 `00dfec441e5cc55cffbc661b3dabb44d0db7eb7f104526002253217f36af1585`；完整补丁重新生成并对干净上游基线 git apply --check 通过。

## csp031-zh-alpha9-20261224

- 收尾剩余非 VR 配置页：新增 164 条动态标签，精确词典 843 → 1007 条；覆盖率 1058/1330 → 1222/1330 = 91.88%。
- 补齐 15 个配置页：track_adjustments（23）、neck（23）、smart_shadows（20）、lighting_fx（18）、tyres_fx（16）、smart_mirror（16）、music（12）、skidmarks_fx（9）、windscreen_fx（8）、surfaces_fx（8）、reflections_fx（4）、grass_fx（4）、weather_fx（1）、freer_camera（1）、ffb_tweaks（1）。这些页面按本机 CSP 0.3.1 build 4302 动态标签口径均已 100%。
- 按用户先前明确约定，剩余仅 vr_tweaks（97 条）与 triple_custom（11 条）暂不翻译；不是遗漏，也不以英文占位冒充完成。长说明、提示与报错正文仍多数为英文，本次完成度指动态短标签。
- x86 运行时反射确认 Hide all spectators、Use seasons、Shadows opacity、Virtual mirror、Verbose logging 生效，未翻译的 Progressive / zz-untranslated-control 原样回退。
- 新 exe SHA-256 `a52ea123e21f3f704ead13a2d9255fe58f66913231565892625a3cab0a4b315f`；完整补丁重新生成并对干净上游基线 git apply --check 通过。

## csp031-zh-alpha8-20261224

- 新增粒子特效（particles_fx）44 条：柔和粒子、阴影、热浪扭曲、半分辨率渲染、烟雾/碰撞碎片、刹车灯与轨迹等设置。
- 新增任务栏（taskbar）26 条、精美截图（nice_screenshots）34 条、加载画面（splashscreen）31 条。
- 精确词典 708 → 843 条；本机 CSP 0.3.1 build 4302 标签出现覆盖率 923/1330 → 1058/1330 = 79.55%。
- 四个页面补齐：particles_fx 70/70、taskbar 29/29、nice_screenshots 42/42、splashscreen 39/39（均 100%）。x86 运行时反射确认 Soft particles、Mouse wheel scrolling speed、Shutter speed、Show loading progress on taskbar 生效，未匹配项继续回退英文。
- 新 exe SHA-256 `2b7703871edd49b58e9c8297433e1062c19d76da3b8c68906ae94b1a59ca4bcd`；完整补丁重新生成并对干净上游基线 git apply --check 通过。

## csp031-zh-alpha7-20261224

- 新增 AI 新行为（new_behaviour）46 条动态标签：AI 抓地力/换挡/发车轨迹、雨天避让、稀疏发车网格、AI 样条缓存、冷却/退赛/助推与弹性平衡设置等。
- 新增小型优化（small_tweaks）45 条：在线车牌姓名、VR 车手/方向盘、TTS 聊天与引擎、后台暂停、设置排序、车型材质、OBS 音频、TrackIR 替代实现、音量按钮、驾驶员模型等。
- 精确词典 617 → 708 条；本机 CSP 0.3.1 build 4302 标签出现覆盖率 832/1330 → 923/1330 = 69.40%。
- 两个页面补齐：new_behaviour 53/53（100%），small_tweaks 51/51（100%）。x86 运行时反射确认 Avoid puddles、Go through pits if taken a lot of damage、Disable restarting session、Eyes position (relative to neck node 生效，未匹配项继续回退英文。
- 新 exe SHA-256 `cf92bd38ec60d7f14288ae191d2e733c9e1d31d13e009ef7d440ba87641c7006`；完整补丁重新生成并对干净上游基线 git apply --check 通过。

## csp031-zh-alpha6-20261224

- 新增 Graphics: Adjustments 77 条动态标签（Density、DLSS preset、Foveated、LOD 倍率、MSAA 解析、Extra FX 集成等）和 UI: General 67 条（手柄集成、隐藏 HUD/图标、界面缩放、新菜单/任务栏、AC/调试应用等）。
- 精确词典 473 → 617 条；本机 CSP 0.3.1 build 4302 实际标签出现覆盖率 688/1330 → 832/1330 = 62.56%。
- 本次补齐两个页面：Graphics: Adjustments 120/120（100%），UI: General 75/75（100%）。已用 x86 运行时反射确认 Foveated、Custom DLSS DLL、Extra sharp、New taskbar、Python profiler 生效，未匹配项继续回退英文。
- 重新生成完整源码补丁（包含 CspChineseUi.cs 与全部新增译文），已对干净上游基线 git apply --check 通过。新 exe SHA-256 `107b3294584ff761449c30169dd53aa4dc10b86a1d9fe46c5d021ac38bf6e910`。

## csp031-zh-alpha5-20261224

- CSP 0.3.x 正式线兼容性审计：官方 CSP 0.3.0 配置包的 56 个主 INI 与已支持的 0.3.1 具有完全相同的 1,075 个动态标签（1,330 次出现），因此现有 473 条词典及模式可直接复用，标签覆盖率同为 688/1330（51.73%）。
- 0.3.0 与 0.3.1 的 56 个主配置中 41 个逐字节一致、15 个字节不同但标签未变；公共 cars/tracks 子目录 44 个 INI 逐字节一致。长说明仍须按版本分别审计，不承诺完全一致。0.3.0 的完整 SHA-256 和审计口径见 `COMPATIBILITY.md`。
- 程序与 alpha4 二进制相同（未改译文），本版只更新兼容性文档、README、测试证据与发布包清单；0.3.2 预览因官方未提供公开包暂不宣称支持。新增 `COMPATIBILITY.md`。

## csp031-zh-alpha4-20261224

- 补完 General settings 剩余 78 条动态标签；精确词典 473 条，另有按键消息等模式。
- 按本机 CSP 0.3.1 build 4302 INI 统计：总标签出现覆盖率 688/1330（51.73%）；General settings 210/210（100%）。
- x86 运行时反射验证新增词条生效，未匹配文本仍原样回退。
- 最新 exe SHA-256 `548092e00574867d96b5912690eb80064f0d98510f14c17f6c9379e37c465e26`。用户已确认 VR／三联屏暂不汉化，拍照／任务栏／赛道杂项／媒体只做高频选译，其余页面继续补。

## csp031-zh-alpha3-20261224

- 新增 120 条 CSP「常规设置」高频动态标签（输入、视角、音频、物理与玩法），精确词典共 395 条，另有按键消息等模式。
- 按本机 CSP 0.3.1 build 4302 INI 统计：总标签出现覆盖率约 45.9%（610/1330）；常规设置页约 62.9%（132/210）。原版英文回退仍保留，长说明仍多数英文，属于日用向持续汉化中的 alpha。
- 最新 exe SHA-256 `517152bb9bc4638fe301a1d69f9d9ed803a8fbd3a07f81f75a08b5c87f903def`；x86 程序集反射调用验证新词条和未匹配回退通过。

## csp031-zh-alpha2-20261224

- 动态汉化词条从 165 条扩到 275 条（另有按键消息等正则模式），优先补常见插件/输入/相机/灯光/性能/手柄/缓存选项。
- 按本机 CSP 0.3.1 build 4302 配置 INI 统计：动态标签出现覆盖率从约 26.2% 提升到 36.8%（490/1330；未翻仍原样显示，不等于完整汉化）。
- 通过编译后的 x86 程序集反射调用验证中文输出；更新可回滚验证记录。

# CHANGELOG

## csp031-zh-alpha-20261224

- 首个对外可验证的本地预览：基于 Janlhin/actools-zh-CN 基线的增量，CSP 动态文本词典、RESX 优先加载与 CM 少量 CSP 界面文案。
- 目标环境：CSP **0.3.1 / build 4302**（public stable）。Weather FX 页主要标签和提示中文已验证。
- 自编译应用版本 **0.8.2870.40271**，不是官方闭源 **0.8.2895.40668** 的字节级对齐/重打包。
- 明确标记 **ALPHA / 部分汉化**：粗略抽样动态 name 覆盖约 10.8%，未承诺其他 CSP 页面完整。
- 发布资产仅含自编译 Ms-PL app 文件、zh-CN 资源、许可与说明；不含 CSP/Pure/AC 本体/官方闭源包。
- 构建、增量补丁、SHA-256 清单可审计。
