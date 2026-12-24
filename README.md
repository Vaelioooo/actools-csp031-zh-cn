# Content Manager · CSP 0.3.1 简体中文版 v1.1.0（非官方）

> **v1.1.0 正式发布版**。这是社区本地化作品，不是 Kunos Simulazioni、Assetto Corsa、CSP 作者或 gro-ove 的官方发布。
> **v1.1.0 延续正式稳定版本线：CSP 动态短标签已全量覆盖，本版继续扩充长说明；仍不代表整款软件全面汉化，也不是官方 Content Manager 的程序集版本。安装前请备份原目录。**

## 这个版本是什么

在 [Janlhin/actools-zh-CN](https://github.com/Janlhin/actools-zh-CN) 的 Ms-PL 汉化补丁基础上继续修改，使用 .NET SDK 8 自行编译 Content Manager，并在 CM 读取 CSP 设置时提供一个中文术语映射。

- 本地验证对象：Windows 上的 Assetto Corsa，**CSP 0.3.1 / Shaders Patch Version ID 4302（public stable）**。没有测试其他 CSP 版本；请勿把本包当作其他 CSP 版本的汉化。
- 本机官方 Content Manager 是 **0.8.2895.40668**；但 gro-ove/actools 公开源码仍停在 `e5e5c94b`，编译出的应用版本号是 **0.8.2870.40271**。所以本包是“用于 0.8.2895 本机环境的独立自编译版本”，**不是把官方 0.8.2895.40668 反编译或改壳**。官方 0.8.2895 的闭源新增界面无法逐一核对。
- 本仓库**不包含** Content Manager 官方二进制、CSP、Pure 或其他无权分发的文件。发布压缩包仅包含从 Ms-PL 源码编译出的程序文件、四张中文资源表、许可和说明。

## 当前完成度（请先看）

已完成并实际启动验证：

- 上游 Ms-PL 源码可重复编译；应用能在 Windows 上启动。
- 首启向导、设置窗口标题、CSP 设置左边导航等界面中文已显示。
- 修复/强化自定义 RESX 加载：存在 unpacked zh-CN 资源时优先使用，避免旧 `zh-CN.pak` 覆盖。
- Weather FX 页面的主要固定标签与说明已中文化，例如“画面：天气特效”“增强云层细节”“强制开启 AI 车灯”等。
- 动态 CSP INI 文本翻译层 `CspChineseUi` 已接入 `PythonAppConfigValue`、`PythonAppConfigSection`。

版本号与里程碑边界：

- **为什么可以叫 v1.1.0：CSP 动态短标签已全量覆盖**。按本机 CSP 0.3.1 build 4302 的 56 个主配置统计，当前 v1.1.0 覆盖 1330/1330 次标签出现（100.00%）；按用户要求，先前暂缓的 VR（97 条不同标签/110 次出现）和三联屏自定义（11 条/16 次）已经全部补回。General 常规设置页 210/210、Graphics: Adjustments 120/120、UI: General 75/75 均达到 100%。长说明/提示仍多数是英文：在 alpha12 阶段又按页面做了“快速收尾”，将 13 个小页面的剩余提示补齐；长说明专项在 v1.1.0 又补入 77 条设置说明；按本机 536 条不同候选统计已覆盖 176 条、字符 11564/41335＝27.98%，仍多数是英文。因此是“动态短标签全量覆盖”，不是整款软件全面汉化。
- **CSP 0.3.x 兼容**：正式版 0.3.0 与 0.3.1 共用同一套词表。已对官方 0.3.0 配置包做逐文件审计：56 个主配置的 1,075 个不同标签、1,330 次出现与 0.3.1 完全一致，现有 v1.1.0 词典可直接复用这套词表；0.3.0 的 15 个顶层配置文件字节有差异但标签未变。0.3.2 预览线尚未取得官方公开包，未验证。详见 `COMPATIBILITY.md`（其中列出审计方法与不包含 CSP 文件的边界）。
- 个别 CSP/Pure 注入的运行时专用文案不在控制范围内。
- 尚未修改官方 0.8.2895.40668 本体，也没有做过官方完整配置的真人长期回归。
- 发布包是可复制使用的便携目录，没有独立的安装/卸载程序；仍请先备份并保留旧目录以便回滚。

## 发布包

当前发布资产 `actools-csp031-zh-cn-v1.1.0.zip` 使用重新编译的 v1.1.0 二进制（短标签覆盖不变，新增 77 条可见设置长说明）。压缩包结构：

```
app/                         自编译 Release|x86 的 66 个非 PDB 文件
Locales/zh-CN/*.resx         四张简体中文资源
manifest.json                每文件大小和 SHA-256
README.md, CHANGELOG.md      中文说明与版本记录
COMPATIBILITY.md, VALIDATION.json  兼容审计与验证证据
LICENSE.txt, NOTICE.md, BUILDING.md  许可、来源与构建说明
patches/                     可复现源码增量补丁
```

`app/` 来自上游 Ms-PL 代码编译，不包含 CSP/Pure/游戏本体。CSP 的 INI、Pure、`dwrite.dll` 全部留在用户自己的游戏目录。

## 安装、隔离试用与回滚（已验证的思路）

1. 把官方 Content Manager 文件夹自行复制备份；本项目的验证没有覆盖或移动原版文件。
2. 解压发布包，把 `app/` 作为独立目录启动。若想不碰现有配置，可用：
   `Content Manager.exe --storage-location=<你的隔离存储目录>`
3. 把 `Locales/zh-CN/*.resx` 放到所用存储目录的 `Locales/zh-CN/`；或在 `Arguments.txt` 中写 `--force-locale=zh-CN`。
4. 回滚：关闭测试进程，恢复到原官方便携/安装目录或原存储目录。不要在官方更新时混用松散 DLL；上游更新交接不足以支持所有混合版本。
5. 开发者构建前也保留原 `app/` 和存储目录副本。发布前在隔离副本完成启动/中文渲染验证，并已在维护者的 H 盘自用 CM 目录实机运行；不对其他环境的官方数据作无损升级承诺。

本次实际做过的隔离回滚演练和机器可读结果见 `VALIDATION.json`：把 66 个发布文件复制到临时 app、模拟损坏一个 DLL，再从备份还原并核对全部 SHA-256 相同。它不是对官方安装目录的原地卸载承诺。测试副本启动后出现过 `_l10n_assemblies` 更新交接备份与 PDB；发布 zip 只收 66 个非 PDB 文件，不含该目录，公开资产以 zip 内 manifest 为准。

## 从源码构建

依赖（不计入本仓库）：Windows、.NET SDK 8.0.428 x64、`Microsoft.NETFramework.ReferenceAssemblies.net452` 1.0.3、`System.Resources.Extensions` 8.0.0、NuGet 包还原，以及 Python 3（只用于整理/校验，不是运行时依赖）。

```powershell
git clone https://github.com/gro-ove/actools.git actools
git -C actools checkout e5e5c94b8dee7511def0b670bfd5dbb233831c11
# 应用 Janlhin 原汉化补丁，再应用本仓库增量补丁
git -C actools apply --ignore-space-change <Janlhin>\patches\actools-zh-cn-on-e5e5c94b.patch
git -C actools apply --ignore-space-change patches\actools-csp031-zh-cn-on-janlhin.patch
# 可选：把本仓库 locales\zh-CN\*.resx 放到实际测试存储的 Locales\zh-CN
# 按上游/Janlhin 的说明还原 packages，然后用 SDK8 自带 MSBuild Release|x86 构建 AcManager.csproj
```

本机实测的工具和 target 注入方法见 [BUILDING.md](BUILDING.md)，真实编译日志与哈希见发布说明。补丁忽略仅换行差异；`ControllerDefinitionsDialog.xaml.cs` 末尾的一个换行差异被有意排除，不影响功能。

## 版本与来源

- 上游：`gro-ove/actools`，许可证 Ms-PL，提交 `e5e5c94b8dee7511def0b670bfd5dbb233831c11`；仓库 owner 给若干 tags 指向同提交，但程序集版本实际为 0.8.2870.40271。
- 汉化基线：`Janlhin/actools-zh-CN`（release zh-cn-2026-12-19）；其 README 声称的 100% 指它自己的资源表/源码，不代表本 CSP 动态文本在本版本中的覆盖度。
- 本项目增量：CSP 动态短标签与部分长说明词典、资源在线加载修正、中文资源新增条目、构建/兼容性说明和打包脚本。详见 `NOTICE.md`、`patches/`。

## 免责声明

Assetto Corsa 及相关商标归 Kunos Simulazioni 所有；Content Manager 及 AcTools 版权归其原作者所有，CSP 归其作者所有。本仓库仅是遵循 Ms-PL 的非官方实验，与任何官方实体无关，不附带担保。若你是权利人并认为某些内容不应分发，请提出 issue/下架请求。
