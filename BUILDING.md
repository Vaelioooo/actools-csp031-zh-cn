# 复现构建（Windows）

这是本地已验证路径的精简记录。无官方签名、无担保；对象是公开 Ms-PL 源码，而非闭源的官方新版本二进制。

## 工具链

- Windows 10/11 x64、PowerShell 5.1。
- .NET SDK **8.0.428**（portable 已解压到 `_toolchain\dotnet`）。必须用 SDK 自带 MSBuild；VS2022 旧版不一定带合适 Roslyn/WPF targets。
- `Microsoft.NETFramework.ReferenceAssemblies.net452` **1.0.3**，用它的 `build\` 作为 `TargetFrameworkRootPath`。
- `System.Resources.Extensions` **8.0.0**，引用其 `lib\net462\System.Resources.Extensions.dll`。
- NuGet（或手工包缓存）还原项目 packages；公共 NuGet 端点通常比原始 GitHub 大文件更快。
- MinGit/Git、可选 Python 3（整理、SHA-256、打包；不是 CM 运行时依赖）。

## 获取源码和补丁

1. 上游 `gro-ove/actools` 提交 `e5e5c94b8dee7511def0b670bfd5dbb233831c11`（本次通过 ghfast 镜像取得的完整归档 SHA-256：`ea293686fc04496efcc448d4a2a6d87b8cec0234430f42eb05fe9dd69565de20`）。
2. 应用 Janlhin 基线补丁 `actools-zh-cn-on-e5e5c94b.patch`。建议用真正 Git 工作树并在 Windows 设 `core.autocrlf=false`；本机用 `--ignore-space-change` 处理过 CRLF 差异。
3. 应用本仓库 `patches/actools-csp031-zh-cn-on-janlhin.patch`（相对 Janlhin 基线；已用 `git apply --check --ignore-space-change --ignore-whitespace` 验证）。
4. 把本仓库 `locales/zh-CN/*.resx` 保留好：它们是运行期由 `LocaleHelper` 加载的导出资源，不是把所有源 resx 都打进 exe。

## 本机实测注入 targets

新建本地 `inject.targets`（**路径全部改成本机实际目录**），核心属性如下；由 MSBuild `/p:CustomBeforeMicrosoftCommonTargets=...` 导入：

```xml
<Project>
  <PropertyGroup>
    <IncludePackageReferencesDuringMarkupCompilation>false</IncludePackageReferencesDuringMarkupCompilation>
    <GenerateResourceUsePreserializedResources>true</GenerateResourceUsePreserializedResources>
    <ResolveAssemblyReferenceIgnoreTargetFrameworkAttributeVersionMismatch>true</ResolveAssemblyReferenceIgnoreTargetFrameworkAttributeVersionMismatch>
    <TargetFrameworkRootPath>...\microsoft.netframework.referenceassemblies.net452-1.0.3\build\</TargetFrameworkRootPath>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="System.Resources.Extensions"><HintPath>...\lib\net462\System.Resources.Extensions.dll</HintPath></Reference>
  </ItemGroup>
  <Import Project="...\dotnet\sdk\8.0.428\Sdks\Microsoft.NET.Sdk.WindowsDesktop\targets\Microsoft.WinFX.targets" Condition="Exists('...相同路径...')" />
</Project>
```

## 编译命令（实际成功路径）

```powershell
& .\_toolchain\dotnet\dotnet.exe .\_toolchain\dotnet\sdk\8.0.428\MSBuild.dll `
  .\_toolchain\actools-fork\AcManager\AcManager.csproj `
  /p:Configuration=Release /p:Platform=x86 `
  /p:CustomBeforeMicrosoftCommonTargets=F:\...\inject.targets /m /nologo /v:minimal
```

本机最终编译退出码 0，产物 `AcManager\bin\x86\Release\Content Manager.exe` 5,230,080 bytes（SHA-256 `693f83985372a329ae5317b2c7c76b585ce826fe9a40d83dd8d5b14a2a47560d`（v1.0.0，与 alpha12 二进制相同））。大量 MSB3884/CS0649 警告不阻断。注意 `AppStrings.Designer.cs` 是构建生成物，新增 resx 键时须让生成器更新，或像本次一样补齐对应静态属性；补丁已含生成后的版本。

## 隔离启动与中文加载

- 自编译产物自带自身依赖，不应与官方更新器刚下载的自包含 EXE 混用。
- 用 `Content Manager.exe --storage-location=<隔离目录>` 可独立测试，不写共享 LocalAppData 设置。把导出资源放到 `<隔离目录>\Locales\zh-CN\`，并在 `<隔离目录>\Arguments.txt` 写 `--force-locale=zh-CN`。
- `LocaleHelper` 仅当 `ResxLocalesMode` 为真且发现 `*.resx` 时优先 loose 资源，不会强制改动所有用户的语言。
- 构建产物不含 PDB 发布包；打包时仅收 `app/` 下非 pdb 文件和四张 .resx，禁止把 CSP/Pure/游戏资源塞进包里。

## 已知复现边界

- 只能复现公开源码基线版本；不能复现官方 0.8.2895.40668 的闭源部分。
- v1.0.0 的 CSP 动态短标签已全量覆盖，长说明仍部分覆盖。增量补丁不含只差一个文件末尾换行的 `ControllerDefinitionsDialog.xaml.cs` 改动。
- 本地实测用隔离副本与真实数据的只读/复制集，没有替换原版安装。用户正式使用前自行备份并保留回滚目录。
