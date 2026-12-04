# 自动签到 APK

一款用于管理 HoYoLAB（米游社国际版）和森空岛账号的 Android 应用，支持将签到云函数一键部署到华为云函数工作流（FunctionGraph）。

## 下载应用

<https://github.com/ruhui12621-hub/zidongqiandaoapk/releases/tag/debug-latest>

**[点击下载最新版 APK](https://github.com/ruhui12621-hub/zidongqiandaoapk/releases/tag/debug-latest)**

下载页面会在 `main` 分支的 APK 构建成功后自动更新。请优先从此处获取最新版本。

## 功能说明

- 管理 HoYoLAB 和森空岛账号及对应的游戏签到配置。
- 在应用内完成登录信息获取和保存。
- 将内置的云函数程序部署或更新到华为云。
- 查看账号签到结果及云函数运行日志；日志按账号分组，保留签到引擎原始返回内容，并提供成功、失败、跳过汇总。
- 对账号和凭据进行本地保护，避免将敏感信息写入代码仓库。

## 使用与部署

### 1. 账号与 CSV

- HoYoLAB 和森空岛均支持在同一个平台云函数中管理多个账号；每个账号在 CSV 中占一行。
- HoYoLAB 云函数使用 `config/accounts.csv`，森空岛云函数使用 `code/accounts.csv`。
- `games` 字段用竖线分隔游戏键，例如 `genshin|zzz`；`enabled` 使用 `true/false` 或 `1/0`。
- 启用账号必须包含 CSV 设备身份：`device_manufacturer`、`device_model` 和 `android_version`。缺少任意字段时，部署或执行都会拒绝该账号，不会回退到代码内置手机型号。
- 当前使用 19 列 CSV。旧 12 列 CSV 仅保留读取兼容；旧格式中的启用账号缺少设备字段时，必须重新登录并补齐设备信息后才能部署。
- HoYoLAB 的国服/国际服账号通过 `server` 区分；森空岛的 `server` 必须为空。

### 2. 登录与部署到华为云

- HoYoLAB 在应用内打开登录页面，应用从内置网页 Cookie 存储中读取凭据。
- 森空岛通过应用内登录流程获取 Token，并使用 Android Keystore 加密保存。
- 在应用内登录华为云，然后点击 **一键部署 / 更新云函数**。
- 每次部署都会把该平台的完整账号 CSV 写入对应云函数程序包；不会再使用 HoYoLAB YAML、森空岛 JSON/TOKEN 文件作为账号来源。
- 两个平台均按 CSV 顺序逐个执行启用账号。某个账号失败不会中止后续账号；未选择任何游戏的账号会跳过且不发送签到请求。
- 每个账号的游戏选择、凭据和设备身份相互隔离，不会沿用上一个账号的运行配置。
- 内置云函数使用 Python 3.10。HoYoLAB 入口为 `index.main_handler`，森空岛入口为 `index.handler`。

## 构建说明

可以使用 Android Studio 打开项目并执行：

```bash
./gradlew :app:assembleDebug
```

也可以在 GitHub 仓库的 **Actions（自动化工作流）** 中运行 **Build Android APK**。

APK 构建工作流会自动从云函数仓库获取最新的 HoYoLAB 和森空岛净化版 ZIP 程序包，并将其打包进 APK。应用运行时不需要再从网络下载云函数程序包。

## 安全与凭据保护

- 华为云 AK/SK 使用应用本地的加密凭据库保存。
- HoYoLAB Cookie 保留在应用内网页的 Cookie 存储中，仅在部署 HoYoLAB 云函数时写入部署程序包。
- 森空岛 Token 使用 Android Keystore 加密后保存在本地。
- 请勿将真实 Cookie、Token、推送凭据、密码或华为云 AK/SK 提交到代码仓库。

## 云端优先恢复与账号变更保护

- 应用启动时会查询配置区域中的 FunctionGraph，并读取现有 HoYoLAB 与森空岛云函数程序包中的 CSV 账号列表。
- 获取云函数 ZIP 时，优先读取华为云返回的 Base64 编码 `func_code.file`；该字段为空时，再通过华为云提供的临时 HTTPS 地址 `func_code.link` 下载。下载过程有大小限制，并会验证 ZIP 文件格式。
- 如果发生身份验证失败、网络错误、云端程序包内容缺失、ZIP 格式错误或 CSV 缺失/损坏，应用会将其视为同步失败，而不会误判为云端没有旧配置；账号变更会保持锁定。
- 只有成功查询并确认两个云函数都不存在时，才会将云端状态视为首次使用的空状态。
- 部署使用平台级完整 CSV，而不是只上传当前选中的单个账号，避免更新一个账号时覆盖或丢失同平台其他账号。

## 请求保护

- 同一账号凭据不允许在账号 CSV 中重复配置，避免同一凭据被重复执行。
- HoYoLAB 请求关闭传输层自动重试；明确确认认证失效后，停止该账号后续游戏请求。
- 只有接口明确返回认证失效时，才会尝试刷新 Cookie 或 Token，且最多尝试一次。
- 如果签到状态已经确认完成，不再额外发送奖励查询或签到提交请求。
- 不依赖 LTS 历史日志进行跨运行的 48 小时有效性判断；LTS 仅用于保留原有运行日志。

---

使用前请妥善保管华为云访问凭据及各平台登录信息。

## 开源许可

本仓库的原创程序代码采用 [BSD Zero Clause License（0BSD）](LICENSE)。欢迎用于任何用途，包括商业使用、修改和再发布，无需署名。

许可涵盖本项目的原创 Android、前端和构建代码。第三方依赖及配套云函数包中的上游代码沿用各自的许可证。
