# 郭健

**求职意向：高级移动端 / 跨平台开发工程师（React Native · Android · HarmonyOS · AOSP）**

- **邮箱**：`tiglapiles@gmail.com`
- **GitHub**：[github.com/janegwaww](https://github.com/janegwaww)
- **电话**：`13049393610`
- **所在城市**：福州

---

## 个人优势

- **全栈移动端与跨平台深度实践**：具备从应用层跨平台开发（React Native 新架构 / Android / iOS / HarmonyOS NEXT / Web）到系统层定制（Android 15 Device Owner / AOSP & LineageOS 22.2 / C++ Native / SELinux）的端到端研发能力。
- **大型企业级产品独立交付经验**：主导研发企业级移动 ERP 与协同办公平台 `TingHaiYunApp`（8.2 万+ 行 TypeScript、480+ 页面、2,200+ 次提交）及企业级 Android MDM 管控系统 `TingHaiYunIntent`（近 2 万行 Kotlin、1,100+ 次提交）。
- **多端统一与原生生态攻坚**：基于同一 React Native 代码库落地 **Android / iOS / 鸿蒙 HarmonyOS NEXT（RNOH）/ Web（PWA）** 四端适配，具备 32+ 鸿蒙 HAR 原生库集成、第三方 RN 原生模块源码修复及应用商店合规上架经验。
- **底层系统与端侧 AI 能力**：熟悉 AOSP Soong (`Android.bp`) 离线构建体系、ShadowHook 动态库注入、无锁 `mmap` 异步日志、C++ Binder IPC 守护进程、SELinux/MLS 策略编写，以及端侧 ML Kit / Vosk / Piper ONNX 离线 AI 落地。

---

## 专业技能

- **跨平台与前端**：React Native 0.85（新架构 / Hermes）、TypeScript、React 19、HarmonyOS NEXT（RNOH / ArkTS / BiSheng / HAR）、React Native Web（Webpack 5 / PWA）、UniApp（Vue 3 / H5）、Vue 3 / Element Plus、Reanimated v4、Skia、React Navigation v7、Formik / Yup
- **Android 原生与 MDM**：Kotlin、Java、Android 15（API 35）、DevicePolicyManager（Device Owner）、Direct Boot（DE/CE 存储隔离）、WorkManager、Room、DataStore、EncryptedSharedPreferences（Tink）、Retrofit / OkHttp、Tinder Scarlet WebSocket、PackageInstaller Session API、高德定位 SDK、Jetpack Compose、Hilt
- **AOSP / LineageOS 与 Native C++**：LineageOS 22.2 / AOSP 源码定制、Soong（`Android.bp`）、C++17、ShadowHook、无锁 `mmap` I/O、Android Binder IPC & AIDL、SELinux（`sepolicy` / `mlstrustedsubject`）、`init` 启动脚本、Zygote 注入、私有 OTA 升级
- **工程化与工具链**：多分支发布与语义化版本管理、Android / iOS / HarmonyOS 证书签名与应用市场合规、Gradle、CocoaPods、Linux / NixOS（Flakes）、Mermaid 架构与交接文档体系建设

---

## 工作经历

### 庭海云（TingHaiYun） | 高级移动端 / 跨平台开发工程师
**2024.12 – 2026.12** · 温州

- 负责公司核心移动端产品线（企业级移动 ERP、内嵌 IM、Android MDM 管控终端及定制 ROM 组件）的架构设计、核心模块开发与多端发布交付。
- 主导 React Native 跨平台技术升级与 **HarmonyOS NEXT / Web** 多端扩展，解决新架构下的原生依赖兼容、性能与合规上架问题。
- 负责基于 **LineageOS 22.2 / AOSP** 的企业工作手机系统定制，打通 Gradle 与 Soong 双构建体系、Device Owner 预置注入、原生 C++ 监控守护进程及离线语音助手集成。
- 建立多项目知识交接（KT）与架构文档体系（`HandoverDocument`），编写包含架构图、时序图、构建发布规范与技术债审计的完整工程文档。

---

## 核心项目经历

### 1. 庭海云企业级移动 ERP 与协同办公平台（`TingHaiYunApp`）
**角色**：移动端核心负责人（2,220+ Commits） | **时间**：2024.12 – 2026.12  
**技术栈**：React Native 0.85（New Arch / Hermes）、React 19、TypeScript、RNOH（HarmonyOS NEXT）、React Native Web、UniApp H5、Vision Camera v4、ML Kit、阿里云 EMAS 推送

- **项目规模**：覆盖 CRM、订单、生产、库存采购、设备维保、财务、人事、外协、统计、企业云盘、报价合同、扫码、考勤等 **13 大业务域**及内嵌 IM；源码涵盖 **777 个 TS/TSX 文件（82,700+ 行代码）**、**480+ 业务页面**与 **96 个接口服务模块**，支持内部员工与外部合作方双导航体系。
- **四端跨平台架构与落地（Android / iOS / HarmonyOS NEXT / Web）**：
  - 持续演进 React Native `^0.85.3` 新架构（Android API 26–36 / iOS 15.5+），维护私有修复分支解决 `@bam.tech/react-native-image-resizer` 在 RN 0.85 下的 CocoaPods 兼容及 `react-native-receive-sharing-intent` 等原生模块问题。
  - 主导 **鸿蒙 HarmonyOS NEXT**（`TingHaiYunAppHM`）迁移适配，基于 **RNOH（`@react-native-oh/react-native-harmony`）** 与 BiSheng 编译器集成 **32+ `@react-native-ohos/*` HAR 原生库**（Reanimated、Skia、Vision Camera、WebView、Gesture Handler、Bottom Sheet、定位等），解决鸿蒙 Drawer 交互、系统语言探测与华为应用市场隐私/权限合规问题。
  - 实现 **Web / PWA** 端适配（`TingHaiYunAppWeb`），基于 `react-native-web` + Webpack 5 完成原生模块 Mock、摄像头/人脸/扫码页面平台隔离与 PWA 清单配置。
- **核心子系统设计**：
  - **生命周期分层状态管理与 RBAC**：基于 React Context + `useReducer` 设计按登录态分层挂载的 Provider 架构，登出自动卸载清理资源；构建本地缓存优先的 RBAC 权限控制与深浅色主题体系。
  - **网络层与路由级自动中断（`routeAbortManager`）**：支持登录前动态切换多租户服务器 `baseURL`、Keychain 安全凭据存储；将 `AbortSignal` 与 React Navigation `route.key` 绑定，页面退出自动取消未完成请求，降低无效网络开销与状态泄漏风险。
  - **内嵌 H5 IM 与本地静态服务**：将 `im-uniapp-main` 子模块打包并托管于本地 HTTP 静态服务（`127.0.0.1:8866` + SPA `mod_rewrite`），设计 APK 资源版本比对自动解压与互斥锁（`runExclusive`）防启停竞态；结合 WebSocket 长连接、远程踢下线及阿里云 EMAS + 6 大国产厂商推送通道实现双端角标同步。
  - **端侧视觉与实时国际化**：基于 Vision Camera v4 实现人脸识别登录与全局条码/二维码扫描；采用端侧 **ML Kit**（`@react-native-ml-kit/translate-text`）配合本地翻译缓存实现动态多语言渲染。

---

### 2. 企业级 Android MDM 与终端合规管控系统（`TingHaiYunIntent`）
**角色**：Android 系统应用负责人（1,129+ Commits） | **时间**：2025.07 – 2026.12  
**技术栈**：Kotlin、Android 15（API 35）、DevicePolicyManager、Direct Boot、WorkManager、Room、Tinder Scarlet WebSocket、Retrofit/OkHttp、PackageInstaller、高德 SDK、AOSP Soong

- **项目规模**：以特权系统应用（`android.uid.system`）及 **Device Owner** 身份运行于定制 LineageOS / AOSP 系统，包含 **211 个 Kotlin/Java 源码文件（19,600+ 行代码）** 与 **28 个 WorkManager `CoroutineWorker`**。
- **Direct Boot 与高可靠启动编排**：
  - 实现 `directBootAware` 架构，严格隔离设备加密存储（DE）与凭据加密存储（CE）；在 DE 存储下采用 `EncryptedSharedPreferences`（AES256-SIV/GCM）及 KeyStore 异常降级机制，延迟初始化 WorkManager 至用户解锁后，并通过 1 秒错峰调度避免开机资源争抢。
- **实时指令下发（C2）与设备策略管控**：
  - 基于 **Tinder Scarlet + OkHttp** 构建常驻前台 WebSocket 服务（30s 心跳 + 线性退避重连），稳定分发 **14 类实时控制指令**（远程锁屏/解锁、重启/关机、应用黑白名单、静默隐藏/卸载、风控策略同步、远程截屏/录音及系统/应用 OTA）。
  - 封装 `DevicePolicyManager` 与 `PackageInstaller` Session API，实现应用安装限制、静默卸载与 APK 静默覆盖升级（含动态域名路由与鉴权头域名隔离防 Token 泄露）。
- **通信录音、媒体分片上传与定时定位**：
  - 实现通话录音（`VOICE_CALL`）与 **企业 VoIP 双声道录音**（分别采集 RX/TX 原始 PCM 流并交错合成为 16kHz 双声道 AAC/M4A 编码上传）。
  - 基于位掩码控制的 `MediaStore` `ContentObserver` 监控图片/视频/音频/文档，大文件通过 `init`/`listParts`/`part`/`merge` 实现 **可断点续传的分片 OSS 上传**；集成高德 SDK 与精准闹钟实现按时段定时定位上报。
- **Gradle + AOSP Soong 双构建与 ROM 预置**：
  - 维护 Gradle 与 `Android.bp`（预置离线 JAR/AAR、`java_genrule` 自动生成 `BuildConfig.kt`、`@Keep` R8 规则）双构建体系；编写 `on post-fs-data` `init` 脚本与 SELinux 策略实现开机免激活预置 Device Owner 及拨号暗码（`*#*#1234#*#*`）隐藏图标恢复机制。

---

### 3. AOSP / LineageOS 22.2 定制 ROM 与原生 C++ 监控模块（`th_monitor`）
**角色**：AOSP / Native C++ 研发工程师（47+ Commits + 5 个 LineageOS 定制仓） | **时间**：2025.12 – 2026.11  
**技术栈**：AOSP / LineageOS 22.2、C++17、Soong（`Android.bp`）、ShadowHook、mmap、Android Binder / AIDL、SELinux / MLS、tinyxml2

- **微信运行时 SQLite Hook 共享库（`libwechat_hook`）**：
  - 结合 Zygote 进程注入机制，基于 **ShadowHook** 对 `libwcdb_legacy.so` 的 **9 个核心 SQLite/WCDB 函数**（语句生命周期与参数绑定）进行 Hook，实现语句懒发现、动态列索引映射与联系人昵称缓存。
  - 设计并实现 **512 KB 无锁 `mmap` 异步日志器（`MmapHookLogger`）**，主线程通过原子 `fetch_add` 快速写入映射页缓存，后台线程按 3 秒周期或 75% 水位阈值异步刷盘并按小时切分日志，显著降低宿主进程 I/O 阻塞。
- **特权原生 Binder IPC 守护进程（`wechat_reader`）**：
  - 编写由 `init` 拉起的独立 C++ Binder 服务（`wechat_reader_service`），通过 `@hide` AIDL 接口（`IWechatDataReader`）向 `system_app` 提供基于 `tinyxml2` 的配置解析与只读 `ParcelFileDescriptor` 跨进程传递，并支持 `dumpsys` 运维诊断。
- **SELinux 策略与企业 ROM 定制**：
  - 完整编写 `wechat_reader.te`、`file_contexts`、`service_contexts`、`th_monitor.te` 等 SEPolicy 规则，通过 `mlstrustedsubject` 与 Linux Capabilities（`DAC_OVERRIDE`、`DAC_READ_SEARCH`）解决 Android 多级安全（MLS）隔离访问难题，并适配 Binder Fuzzer 构建检查。
  - 定制 LineageOS 22.2 多个系统仓库：`Updater` 接入私有企业 OTA 服务器与每日静默检查调度、`Settings` 禁用开发者选项加固、`vendor_lineage` 品牌定制及系统 SEPolicy 适配。

---

### 4. WorkAI 端侧离线语音助手与 AOSP 系统集成（`dicio-android`）
**角色**：Android / AOSP 集成工程师（77+ Commits） | **时间**：2026.10 – 2026.11  
**技术栈**：Kotlin、Jetpack Compose、Hilt、Protobuf、DataStore、Vosk ASR、Piper ONNX TTS、AOSP Soong（`Android.bp`）

- 基于开源离线语音助手 Dicio 进行品牌化与中文（简体）定制（重塑为 **WorkAI**），扩展中文语音拨号等指令语义模板与唤醒词本地化，集成 **Vosk** 离线语音识别与 **Piper ONNX** 中文语音合成模型（`zh_CN-xiao_ya-medium`）。
- 从零打通复杂 Jetpack Compose + Hilt + Protobuf + DataStore + JNI 工程在 **AOSP / LineageOS 22.2 Soong (`Android.bp`)** 下的原生编译集成，解决主机端语法编译器预构建（`dicio-sentences-compiler`、`dicio-numbers`）、Vosk JNI 动态库打包、Kotlinx Serialization/Coil/Compose 依赖版本冲突及 Manifest 合并难题。

---

## 其他项目与工程实践

- **企业手机监管 Web 后台（`th-wk-ui`）**：参与 Vue 3 + Element Plus + TypeScript 管理后台功能优化，完善设备信息展示、浮窗交互与 SIM 卡管理列表。
- **跨项目知识交接与工程规范（`HandoverDocument`）**：系统化沉淀 `TingHaiYunApp`、`TingHaiYunIntent`、`th_monitor` 及多端发布签名资产的 KT 文档，输出 Mermaid 架构/时序图、排障手册与已知风险/技术债改进方案。
- **开源与 Linux 工程效率（`nixos-hyprland-emacs-config`）**：在 GitHub 长期维护声明式 NixOS Flakes + Hyprland + Emacs 个人开发环境配置（125+ Commits），具备扎实的 Linux 系统与自动化工具链功底。

---

## 教育背景

- **集美大学** | 会计信息系统 · 本科 | 2008 – 2013
