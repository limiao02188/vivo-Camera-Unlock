# vivo 相机解锁（VivoCameraUnlock）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![LSPosed](https://img.shields.io/badge/LSPosed-Module-4CAF50.svg)](https://github.com/LSPosed/LSPosed)
[![Version](https://img.shields.io/badge/version-1.2-orange.svg)](CHANGELOG.md)

一个面向 **vivo X300（PD2509 / V2509A），vivo X300Pro（PD2502 / V2502A），Android 17，相机 16.3.2.42/16.3.2.62** 的 **LSPosed 模块**：
在不修改相机 APK、不刷机的前提下，把若干被固件隐藏或限制的相机功能重新打开。

> ⚠️ 本项目仅供个人学习、研究与自用设备折腾。修改系统相机行为可能带来稳定性、保修或数据风险，请自行评估并备份。
> 详细免责声明见文末。

---

## ✨ 功能（v1.2）

| 功能 | 说明 | 默认 |
|---|---|---|
| 经典电影滤镜 | 在拍照/滤镜列表中加入「经典电影」（`classicmovie`），使用本机自带 LUT 素材 | 开 |
| 5 秒动态照片 | 动态照片时长改为 5 秒（`isSupportLongLivePhoto` + `LivePhotoFeatureConfig.mDuration=5000`） | 开 |
| Log 实时烧录 LUT | 专业录像（Pro）开启 Log 后可在 LUT 面板选择 LUT 并实时烧录（含 3A 面板 LUT 按钮） | 开 |
| 专业录像 Pro | 在「更多」中加入专业录像入口，`getAdvancedModuleVersion=4`，跳过首次进入引导 | 开 |
| 调色盘导入分享 | 放开色彩风格/调色盘的导入与分享入口（`isSupportImportAndShareForBIT=true`） | 开 |
| 实况照片全焦段 | 放开实况照片全焦段变焦（`isLivePhotoAllZoomSupport=true`） | 开 |
| AI 高像素优化（实验） | 放开高像素模式的 AI 优化/增强（`isSupportAI200MP` / `isSupport200MP` 按 X500 口径返回 true） | 开 |
| 前置关闭算法 | 只在前置生效，关闭 AI 场景/风格、前置视频 HDR、夜景推荐、后处理、美颜、脸部畸变、人像虚化+美颜 | **关** |
| 详细日志 | 输出被 hook 方法的原值/强制值、配置类信息等，便于排障 | 开 |
| 配置同步 | 保存配置时用 root 把开关写成 JSON 给相机进程读取（解决 Android 7+ 跨进程读不到 SharedPreferences） | — |
| 查看相机日志（诊断） | 模块内按钮：root 读取 LSPosed/logcat 中本模块日志，便于确认模块是否在相机进程加载 | — |
| **HEIF** | **完全禁用**：模块无 HEIF 开关/配置/hook；相机侧 `isSupportHeifEncode()` 恒为 false、HEIF 设置键强制关闭，设置中不再出现 HEIF | 强制关 |

> 每次修改开关后请点 **「保存配置」**，再 **强制停止相机** 重新打开（覆盖安装后建议重启手机）。

## 📱 适用环境

- **设备**：vivo X300（`V2509A` / 项目代号 `PD2509`），X300 Pro（`V2502A` / 项目代号 `PD2502`） Android 17，相机 `16.3.2.42/16.3.2.42`
  - 其他机型（X300 Ultra / X500 等）、其他相机版本**未验证**；配置类名或方法签名不同可能完全无效。
- **框架**：LSPosed（Zygisk 或 KernelSU / SukiSU 环境均可，只要 LSPosed 能正常注入 `com.android.camera`）
- **root（su）**：
  - 必须授予模块 App（`com.vivo.camera.unlock`）root，**保存配置** 才能把开关同步给相机进程；
  - 「查看相机日志（诊断）」也需要 root；
  - 不授予 root 时，模块仍会使用代码内置默认值（大多数功能默认开），但你在 App 里改的开关不会生效。

## 📦 安装

1. 从 [Releases](../../releases) 下载 `VivoCameraUnlock-v1.2.apk`（或自行构建，见下）；
2. 安装 APK（覆盖安装会保留开关状态；如从其他签名版本切换，请先卸载）；
3. 打开 **LSPosed 管理器 → 模块**，启用「vivo 相机解锁」，并在 **作用域** 中勾选 **相机（`com.android.camera`）**；
4. **重启手机**（最稳妥；只强停相机有时不会重新注入新版本模块）；
5. 打开模块 App，按需勾选开关 → 点 **「保存配置」**（首次会弹 root 授权，请允许）→ 看到「已保存并同步」；
6. 打开相机测试；之后每次改开关都要 **保存配置 → 强停相机重开**。

## 🧭 使用与排查

### 正常使用

- 「前置关闭算法」默认**不勾选**；想关闭前置算法处理时勾上并保存。
- 「AI 高像素优化」为实验项：若高像素模式仍无优化，属于固件/算法限制；如遇异常可关掉。
- 录像 Pro 的 LUT：更多 → 专业录像（Pro）→ 打开 Log → 在 3A 参数面板找到 **LUT** 圆形按钮 → 选 LUT / 烧录开关 → 录制。
- 配置 JSON 优先级（高 → 低）：
  1. `/data/data/com.android.camera/files/vivo_camera_unlock.json`
  2. `/data/local/tmp/vivo_camera_unlock.json`
  3. `/data/local/tmp/vcam_unlock.json`
  4. `/sdcard/vivo_camera_unlock.json`
  5. 模块 App 的 SharedPreferences（实际在相机进程里通常读不到）
  6. 代码内置默认值

  保存配置时模块会写前两个位置。示例见 [`config/vivo_camera_unlock.sample.json`](config/vivo_camera_unlock.sample.json)。

### 为什么「全部功能都不生效」？

先别怀疑代码——按顺序查：

1. **开关是否勾选**：v1.2 大多数功能默认开，但「前置关闭算法」默认关；如果之前点过「全部关闭」并保存过，配置 JSON 会全是 `false`，覆盖安装后仍然生效 → 重新勾选并保存。
2. **保存是否成功**：点「保存配置」看 Toast：
   - 「已保存并同步。强制停止相机后重开生效。」→ 成功；
   - 「没有 root 权限无法同步…」→ 去 root 管理器允许 `com.vivo.camera.unlock` 再保存；
   - 「同步失败：…」→ 把内容提 Issue。
3. **LSPosed**：模块启用了吗？作用域勾了「相机 com.android.camera」吗？装完 / 改完是否**重启过手机**？
4. **看日志确认**：模块 App →「查看相机日志（诊断）」，应能看到类似：
   - `loaded, UnlockConfig{... videoPro=true, logLutBurn=true, ...}`
   - `merged movie29_filter_names_string_ricoh +1`
   - `live photo 5s duration hooks: N`
   - `front-algo-off hooks: N`
   - `ai-200mp hooks: N`
   - `video-log-lut-on-hdr forced true: N`
   - `lut temp button hook installed`
   - `HEIF fully disabled: isSupportHeifEncode hooks=N, setting key forced off`
   - `installed N method hooks on com.android.camera.featureconfig...`

   **如果一条 `VivoCamUnlock` 都没有**：说明模块根本没有进入相机进程（LSPosed 启用/作用域/重启问题），不是功能代码问题。

### 其他注意

- 相机进程的工作目录/数据目录权限可能被 root 操作改乱；若曾手动 `chmod/chown` 过 `/data/data/com.android.camera/files`，可重启恢复。
- 不要同时开启多个修改相机的 Xposed 模块，容易互相覆盖。

## 🧱 仓库结构

```
vivo-camera-unlock/
├─ module/                     # Android 模块源码（包名 com.vivo.camera.unlock）
│  ├─ AndroidManifest.xml
│  ├─ assets/xposed_init       # 入口类：com.vivo.camera.unlock.HookEntry
│  ├─ res/values/              # 应用名、xposedscope（com.android.camera）
│  └─ src/com/vivo/camera/unlock/
│     ├─ HookEntry.java        # LSPosed 入口
│     ├─ HookInstaller.java    # 所有 hook 的安装与实现（核心）
│     ├─ UnlockConfig.java     # 配置模型与加载（JSON / XSharedPreferences / 默认值）
│     ├─ ConfigSync.java       # root 写入 JSON、诊断日志读取
│     ├─ FilterPatcher.java    # 经典电影滤镜列表补丁
│     ├─ FeatureCatalog.java   # 历史开关目录（旧版遗留，当前不作为 UI）
│     └─ MainActivity.java     # 模块 App 界面（纯代码构建，无 layout）
├─ config/vivo_camera_unlock.sample.json   # 配置 JSON 示例
├─ docs/                       # 使用说明、技术原理
├─ tools/build_module.ps1      # 无 Gradle 的命令行构建脚本
├─ release/VivoCameraUnlock-v1.2.apk       # 预编译发布包
├─ CHANGELOG.md
└─ LICENSE
```

## 🛠 构建

本项目刻意不依赖 Android Studio / Gradle，使用「JDK + Android SDK 命令行工具 + Xposed API」直接打包（`tools/build_module.ps1`）。

### 前置条件（Windows）

- Windows + PowerShell 5.1 或 7+
- JDK 17
- Android SDK：`build-tools;34.0.0`、`platforms;android-34`（需要 `android.jar`）
- `xposed-api-82.jar`（`de.robv.android.xposed:api:82`，仅编译期使用）
- 详细工具布局见 [`tools/README.md`](tools/README.md)

### 构建命令

```powershell
# 把 JDK / Android SDK / xposed-api-82.jar 放到 tools\ 下（见 tools/README.md）
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\build_module.ps1 `
    -SrcDir .\module `
    -OutApk .\build\VivoCameraUnlock.apk `
    -ToolRoot .\tools
```

- 默认使用 `tools\probe.jks`（不存在会自动生成；默认密码 `android`，**仅供自测，勿用于正式发布**）。
- 正式签名请传入自己的密钥：

```powershell
... -Keystore "D:\keys\my-release.jks" -KsAlias "myalias" -KsPass "***" -KeyPass "***"
```

- 脚本会输出 APK 路径、大小、SHA-256、`aapt2` 解析的包名/版本与 v2 签名校验结果。
- 构建产物：`build\VivoCameraUnlock.apk`（包名 `com.vivo.camera.unlock`，versionName `1.2`，versionCode `64`）。

> Linux/macOS 用户可参考脚本中的步骤（aapt2 compile/link → javac → d8 → zipalign → apksigner）自行写等价脚本，或改用 Android Studio 新建模块工程（需自行引入 Xposed API 与 manifest 的 `xposedmodule` 元数据）。

## 🔬 工作原理（简版）

- 模块入口 `HookEntry` 只在 `com.android.camera` 进程注入；`HookInstaller` 通过 hook
  `FeatureConfig_MEAT` 构造函数与 `FeatureConfig.tryCreateInstance()`，拿到运行时的配置对象及其父类链
  （设备上为 `FeatureConfig_meat_PD2509` / `$$MEAT` 等），再按功能改写配置方法返回值；
- 对 `SettingManager.isSupportSetting()` 做白名单放行（如 `pref_advanced_mode_type`、`pref_video_advanced_log_mode`、AI 200MP 相关键等）；
- `FilterPatcher` 把 `classicmovie` 合并进 `FilterDataBase.movie29/movie30_filter_names_string_ricoh`（拍照/专业模式滤镜列表）；
- 高像素：`isSupportAI200MP` / `isSupport200MP` 按 X500 口径返回 true（PD2509 继承 `FeatureConfig_common` 的 false）；
- 专业录像 LUT：`isSupportVideoLogLutOnHDR → true` 让 Pro 录像注册 LUT UI；`getTempRecyclerviewData()` 注入 `lut` 临时按钮；
  `isVideoLogLutBurnOn()` 仅在 `video_advanced` 强制 true；
- 前置关闭算法：8 个 `front` 相关判断（后处理/AI 场景/风格/HDR/夜景推荐/美颜/脸部畸变/视频虚化+美颜）在前置上下文返回 false；
- **HEIF 完全禁用**：`isSupportHeifEncode → false`，并强制 `pref_heif_image_storage_switch` 不支持 / 值 `"0"` / 禁止写入；
- 配置同步：`MainActivity` 保存时调用 `ConfigSync.sync()`，通过 `su` 写 JSON 到相机可读路径；`UnlockConfig.load()` 优先读 JSON。

更详细的 hook 点、目标类与实测记录见 [`docs/TECHNICAL.md`](docs/TECHNICAL.md)。

## ⚠️ 已知限制

- 仅针对 **vivo X300（PD2509 / V2509A）+ 相机 16.3.2.42** 实测；系统/相机升级后可能失效。
- **视频「经典电影」滤镜**：普通录像风格走 HAL 数值 LUT（`vivo.control.portraitLutPreview`），
  `classicmovie` 的 `movieValue=159` 是照片滤镜编号，视频 HAL 不识别，成片仍是鲜明 → 已从模块移除（拍照滤镜仍保留）。
- **60fps 变焦曲线**：app 侧关闭 `isNeedHighFpsNewZoom` 后仍受 HAL 曲线影响，实测无感 → 已移除。
- **4K 动态照片变焦**：强开 `isLiveSupportSat("2")` 会导致相机打不开 → 已移除。
- **X500 专属滤镜（晴天/银盐等）**：HAL 不支持，成片回落 → 已移除。
- **HEIF**：v1.2 起彻底禁用（见上）。
- 修改相机配置可能影响系统相机的云同步/设置项显示；如遇异常，关掉模块并重启相机即可恢复原生行为。
- 模块**不修改相机 APK**、无网络权限、不收集/上传任何数据；root 仅用于配置同步与诊断日志。

## ❓ FAQ

**Q：安装后模块 App 里没有「HEIF」选项？**
A：正常，v1.2 已完全移除 HEIF。

**Q：不想启用某个功能怎么办？**
A：模块 App 里取消勾选 → 保存配置 → 强停相机重开。

**Q：怎么完全恢复原厂行为？**
A：LSPosed 里停用本模块（或卸载）→ 重启相机/手机即可；本模块不修改相机 APK，禁用即恢复。

**Q：相机升级到新版本后还能用吗？**
A：不保证。若配置类名/方法变化，hook 会静默失败或无效；请提 Issue 并附「查看相机日志」与相机版本号。

## 🤝 贡献

- 欢迎提交 Issue / PR：请注明设备型号、系统版本、相机版本，并附上「查看相机日志（诊断）」内容或 LSPosed 日志（搜索 `VivoCamUnlock`）。
- 若适配新机型：参照 `docs/TECHNICAL.md`，先确认 `FeatureConfig_meat_*` 类名、`getProject()` 与目标方法签名。

## 📄 License

[MIT](LICENSE) © 2026 VivoCameraUnlock contributors

## 🙏 致谢

- [LSPosed](https://github.com/LSPosed/LSPosed) / Xposed Framework
- Android SDK 命令行工具
- [jadx](https://github.com/skylot/jadx)（用于分析相机 APK 的配置类与调用链）

## ⚠️ 免责声明

本项目仅用于**个人学习、安全研究与自用设备的个性化设置**，与 vivo 官方无关，也未获得 vivo 任何授权。
使用本模块可能违反设备保修条款、系统使用协议或当地法律法规；修改相机行为可能导致功能异常、数据丢失或设备不稳定。
**使用风险由使用者自行承担**，作者不对任何直接或间接损失负责。请勿将本项目用于商业用途或任何非法目的；请在 24 小时内删除你不认可的修改。
