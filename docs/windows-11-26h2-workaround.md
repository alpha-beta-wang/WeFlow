# Windows 11 26H2（build 26300）启动卡在 runtime_parent 的替代方案

## 现象

WeFlow-Lite 1.7.0 在 Windows 11 26H2（build 26300）上可以启动 Electron 窗口，但
`weflow-lite-runtime-release.exe` 完成 `startup_detail_runtime_catalog` 后就不再发出阶段事件：

- 单核 CPU 接近 100%，没有文件/注册表/网络活动；
- Procmon 显示它读取父进程 `WeFlow-Lite.exe` 的前 1,048,576 字节后进入纯 CPU 循环；
- 240 秒（本仓库已提高到 600 秒）预算耗尽后仍报
  `LITE_RUNTIME_STARTUP_TIMEOUT` / `824095720099140`。

该阶段位于未开源的预编译 `resources/runtime-payload/weflow-lite-runtime-release.exe` 中，
仓库内的桌面壳代码无法改变它的行为。实测换成官方原版 1.7.0、回退官方 1.4.1、管理员运行、
全新 userData、排除 Windhawk / Nahimic / 搜狗等第三方注入后现象均存在。

## 已验证可用的替代安装

使用旧版 **WeFlow 5.0.0** 的社区热修复版（另一个代码库，不是本仓库的 WeFlow-Lite）：

- 仓库：<https://github.com/AnonymousUser443/WeFlow-Community-Patch>
- 安装包：`WeFlow-5.0.0-Community-Hotfix.3-Setup.exe`
- 安装包 SHA-256：`fbe8d7a2367299145c838215c4733cbcc8d7e4da8f403d731a9ab5b917520625`
- 安装后默认位置：`%LOCALAPPDATA%\Programs\WeFlow`
- 该安装包内的 `wcdb_api.dll` 已禁用 2026-09-30 的构建过期开关，其
  SHA-256 为 `1536606b1b1b2a0dc9de631a27f45504f5d466de0979e50b3f94548ae124993d0`
  （与仓库 `binaries/wcdb_api.dll` 一致）。

> 这是非官方社区热修复，会绕过 `wcdb_api.dll` 的过期检查；仅确认在本机的
> Windows 11 26H2 + 微信 4.x 数据目录上能启动并读取聊天列表。使用前请自行评估风险。

## 本机验证记录

- 安装后桌面快捷方式 `WeFlow.lnk` 指向新安装的 `WeFlow.exe`（5.0.0）。
- 若从已设置 `ELECTRON_RUN_AS_NODE=1` 的自动化/IDE 终端启动，需要先清除该环境变量，
  否则 Electron 会以 Node 模式运行并立即退出；从资源管理器双击快捷方式不受影响。
- 启动后 `%APPDATA%\weflow\logs\wcdb.log` 出现 `open ok handle=1`，账号与联系人查询成功；
  切换到“聊天”后会话列表能正常从本地数据库加载。
- 原 WeFlow 5.0.0 的 `%APPDATA%\weflow` 数据可直接复用。
