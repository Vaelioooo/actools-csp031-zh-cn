# NOTICE — 来源与修改声明

本仓库是非官方、实验性的 Content Manager 简体中文本地化，与 Kunos Simulazioni、Assetto Corsa、Custom Shaders Patch 作者或 gro-ove 无关。

## 上游与基线

- **gro-ove/actools**：Content Manager 及 AcTools。许可证 Microsoft Public License (Ms-PL)，全文见 LICENSE.txt。基线提交 `e5e5c94b8dee7511def0b670bfd5dbb233831c11`。公开仓库中的若干版本 tags 指向同一提交，不能据此假定源码与更新版本官方闭源二进制等价。
- **Janlhin/actools-zh-CN**：由公开源码构建的中文本地化基线，见其 release `zh-cn-2026-12-19`。其补丁 `actools-zh-cn-on-e5e5c94b.patch` 包含上游资源表翻译、XAML/C# 文案资源化、Win11 圆角适配与更新交接保护。本仓库的 `patches/actools-csp031-zh-cn-on-janlhin.patch` 是相对该基线的增量，不替代、也不声称拥有 Janlhin 原修改。
- **本仓库作者/维护者**：以 GitHub 发布页为准。沿用 Ms-PL。无官方授权、无担保。

## 本仓库相对 Janlhin 基线的增量（如实列出）

1. 新增 `AcManager.Tools/Objects/CspChineseUi.cs`：对 CSP 配置页的动态短标签与部分设置说明提供显式中文映射；当前版本 v1.1.0：CSP 0.3.1 build 4302 动态短标签已全量覆盖，长说明已覆盖 176/536 条（27.98% 字符），仍部分覆盖；未匹配内容继续显示英文。
2. `PythonAppConfigValue` / `PythonAppConfigSection`：把来自 `extension/config/*.ini` 的展示标签与节名交给上述词典；不修改用户 INI，不包含或分发 CSP 文件。
3. `LocaleHelper`、`SettingsHolder.Locale`：优先加载 unpacked `Locales/zh-CN/*.resx`，避免旧 pak 覆盖新条目；修复自定义语言加载细节。
4. `AppStrings.resx` 及资源表增补：为 CM 自身少量 CSP/安装页文案补翻译。对应中文导出存于 `locales/zh-CN/`。
5. `PatchUpdater`、`PatchSettingsModel`、`SettingsShadersPatch.xaml`、`AppUpdater`、圆角资源等修正/离线测试保护。具体逐行差异见增量补丁，不在此逐项声称全部为功能改动。
6. 本仓库的构建、隔离试用、打包和回滚说明。

## 明确不做的事

- 不打包、不修改、不重新分发 CSP、Pure、Assetto Corsa 游戏本体、赛道/车辆/MOD、字体或 Content Manager 官方闭源更新。
- 本仓库本地验证使用机器上已有的 CSP 0.3.1 build 4302 和测试副本；没有把它作为发布资产上传。
- 未将非官方版本伪装成官方 0.8.2895.40668：自编译应用版本来自公开源码，为 0.8.2870.40271；对官方 0.8.2895 闭源差异只能披露而不能复现。

## 商标与免责声明

Assetto Corsa 及相关商标归 Kunos Simulazioni 所有；Content Manager/AcTools 归原作者，CSP 归其作者。本项目仅用于学习、备份与本地化研究，按 Ms-PL 照原样提供，不附带任何明示或默示担保；使用修改版造成的数据丢失、防作弊/在线兼容问题或更新失败由用户自行承担。请不要将本版本用于绕过授权、付费内容或在线作弊。
