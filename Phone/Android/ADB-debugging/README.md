# 手机Tips · 安卓手机调试与优化指南

## 第一章 电脑 ADB 调试

### 1.1 适用场景

ADB（Android Debug Bridge）是安卓官方的调试通道。在手机未解锁 BL、也没有 root 的情况下，它是唯一能改动系统级状态的入口。

常见用途包括：查看与卸载预装应用、提取已安装应用的安装包、降级安装、查看设备与包信息、批量执行系统命令。

需要明确边界：ADB 只能做 ADB 权限内的操作。它拿不到 root，改不了系统分区，也解锁不了 BL。

### 1.2 准备工作

以下操作以 Windows 为例，手机以小米、红米机型为例，其他品牌仅个别菜单名称不同。

1. 下载 Google 官方 platform-tools 压缩包（官方地址与备用网盘地址见下方「下载」）。
2. 解压到路径不含中文与空格的目录，例如 `D:\platform-tools`。
3. 手机进入“设置 → 我的设备 → 全部参数与信息”，连续点击“OS 版本”7 次，开启开发者选项。
4. 进入“更多设置 → 开发者选项”，打开“USB 调试”。
5. 继续打开“USB 调试（安全设置）”。

> 第五步的开关与“USB 调试”是两个独立项，仅在小米、红米机型上出现。不打开它，ADB 权限会被系统拦截，表现为能连上设备但执行命令时报权限错误。

### 1.3 连接与验证

1. 用支持数据传输的线连接手机与电脑。仅能充电的线不会出现调试授权弹窗。
2. 手机弹出“允许 USB 调试吗”，勾选“一律允许”后点确定。
3. 下拉通知栏，把 USB 用途改为“传输文件”。
4. 在 platform-tools 目录的地址栏输入 powershell 并回车，在该目录打开命令行。
5. 执行 `.\adb devices`，查看设备状态。

状态含义：`device` 表示正常；`unauthorized` 表示手机端尚未确认授权；`offline` 表示连接异常，通常是线材或 USB 口问题；列表为空表示未识别到设备。

### 1.4 常用命令

以下命令均在 platform-tools 目录下执行，开头的 `.\` 表示当前目录。

1. 列出全部应用包名：`.\adb shell pm list packages`
2. 按关键词筛选：`.\adb shell pm list packages | Select-String "browser"`
3. 查看应用安装路径：`.\adb shell pm path 包名`
4. 导出安装包到电脑：`.\adb pull "上一步输出的路径" C:\目标.apk`
5. 卸载当前用户的应用：`.\adb shell pm uninstall -k --user 0 包名`
6. 恢复被卸载的应用：`.\adb shell pm install-existing --user 0 包名`
7. 安装 APK：`.\adb install -r "C:\路径.apk"`
8. 允许降级的安装：`.\adb install -r -d "C:\路径.apk"`

> 路径中含空格或非 ASCII 字符时，必须用双引号包裹。中文路径若报 cannot open，先把文件复制到纯英文路径再执行。

### 1.5 卸载预装应用

`pm uninstall -k --user 0` 只对当前用户卸载，系统分区中的原包保持完整，因此可以随时用 `install-existing` 还原，恢复出厂设置也会全部回来。这是它比直接删除文件安全的原因。

建议一次只处理一到两个，卸载后立即重启，确认能够正常开机，再进行下一个。

以下组件属于红线，任何情况下都不要卸载：

- `com.miui.packageinstaller`（应用包安装程序）
- `com.android.webview`（WebView）
- `com.miui.securitycenter`（手机管家）
- `com.miui.home`（桌面）
- `com.android.settings`（设置）

误删会导致无法安装应用、桌面崩溃或无法开机。

### 1.6 Android 17 的变动

从 Android 17（对应澎湃 OS 4）开始，系统不再允许通过 ADB 删除位于系统分区中的应用，执行 `pm uninstall --user 0` 会返回 `Failure [only root can delete system app for a particular user]`。

冻结命令同样被拦截，返回 `java.lang.SecurityException: Cannot disable system packages`。

受限制的只有系统应用。预装在 data 分区的应用仍然可以卸载，例如小米商城 `com.xiaomi.shop`。

在 Android 17 及以上设备上的替代做法：进入“设置 → 应用设置 → 应用管理”，找到目标应用后选择“停用”。效果接近卸载，图标消失、后台不再运行，只是不释放存储空间。

### 1.7 常见问题

1. **adb devices 显示 unauthorized**：手机端未点“允许”。重新插拔数据线；仍无效则在开发者选项点“撤销 USB 调试授权”后重试。
2. **adb devices 列表为空**：USB 用途不是“传输文件”，或数据线不支持数据传输，或 USB 口供电不足。优先使用主板后置接口。
3. **提示“adb 不是内部或外部命令”**：命令行当前目录不在 platform-tools，检查提示符前的路径。
4. **报 INSTALL_FAILED_VERSION_DOWNGRADE**：目标版本低于已安装版本。加 `-d` 参数；若仍失败，先卸载再安装。
5. **报 INSTALL_FAILED_UPDATE_INCOMPATIBLE**：安装包签名与已安装版本不一致，只能卸载后重装。
6. **报 INSTALL_FAILED_OLDER_SDK**：安装包 targetSdk 过低，追加 `--bypass-low-target-sdk-block` 参数。
7. **中文路径报 cannot open**：ADB 对非 ASCII 路径存在编码问题，改为英文路径后重试。

## 下载

| 来源 | 地址 |
|------|------|
| 官方（首选） | https://dl.google.com/android/repository/platform-tools-latest-windows.zip |
| 备用（夸克网盘） | https://pan.quark.cn/s/595d07c0d324?pwd=KGpi  提取码：`KGpi` |

> 官方链接失效时，请使用备用网盘地址。

## 免责声明

本教程为本人学习所备忘，仅供各位学习参考。如涉及侵权，请联系修改或删除：

- 📧 lfxia953@gmail.com
- 📧 2248162926@qq.com
