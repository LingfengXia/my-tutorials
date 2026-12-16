# 关闭 Microsoft Defender

本章按关闭篡改防护、修改注册表、重启验证依次整理，全程手动操作、无需第三方工具。Windows Defender 有时会干扰程序正常运行、占用系统资源导致性能下降，关闭后可提升系统流畅度。资料来源：用户提供的教程及以下视频。

<https://www.bilibili.com/video/BV1TTcBe2E9t/>

## 1. 操作前准备

> 关闭Defender后，如果没有其他杀毒软件，电脑可能处于无防护状态。请先评估风险。

> "永久"并非绝对：Windows功能更新或补丁可能重置这些设置，更新后需要复查。

> 公司或学校管理的设备可能受组织策略约束，不宜自行修改。

操作前建议创建系统还原点，并备份注册表。按 `Win+R`，输入 `regedit` 并回车；在注册表编辑器中点击 `文件→导出`，选择 `全部`，保存为 `.reg` 文件。

若只是某个程序被误报，优先在 `Windows安全中心→病毒和威胁防护→管理设置→排除项` 中添加受信任的文件或文件夹。

## 2. 手动修改注册表

以下手动方法与下一节的注册表文件导入方法二选一。两种方法都应先关闭 `篡改防护` 并备份注册表。

打开 `Windows安全中心→病毒和威胁防护→管理设置`，关闭 `篡改防护`（Tamper Protection）。若开关呈灰色，可能由组织策略托管。

按 `Win+R`，输入 `regedit` 并回车，在用户账户控制提示中点击 `是`。定位到以下路径；若 `Policies` 下没有 `Windows Defender` 项，可在 `Microsoft` 项上右键新建同名项。

`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender`

在 `Windows Defender` 项中新建下列 DWORD（32位）值，数据均设为 1（十六进制）；已有的值直接修改，不要重复创建。

`DisableAntiSpyware` = 1

`DisableAntiVirus` = 1

`DisableRealtimeMonitoring` = 1

`DisableSpecialRunningModes` = 1

`DisableRoutinelyTakingAction` = 1

`ServiceKeepAlive` = 1

在 `Windows Defender` 项下新建以下三个子项，并分别设置对应的 DWORD（32位）值，数据均为 1。

`Real-Time Protection`: `DisableBehaviorMonitoring`, `DisableOnAccessProtection`, `DisableRealtimeMonitoring`, `DisableScanOnRealtimeEnable`

`Signature Updates`: `ForceUpdateFromMU`

`Spynet`: `DisableBlockAtFirstSeen`

关闭注册表编辑器，重启电脑。

## 3. 导入注册表文件

此方法与上一节的手动修改二选一。先关闭 `篡改防护`、备份注册表，并核对路径及组织策略；再将以下内容原样复制到记事本，另存为 `关闭Defender.reg`（保存类型选 `所有文件`，编码选 `ANSI` 或 `Unicode`）。双击导入并确认，随后重启。

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender]

"DisableAntiSpyware"=dword:00000001

"DisableAntiVirus"=dword:00000001

"DisableRealtimeMonitoring"=dword:00000001

"DisableSpecialRunningModes"=dword:00000001

"DisableRoutinelyTakingAction"=dword:00000001

"ServiceKeepAlive"=dword:00000001

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection]

"DisableBehaviorMonitoring"=dword:00000001

"DisableOnAccessProtection"=dword:00000001

"DisableRealtimeMonitoring"=dword:00000001

"DisableScanOnRealtimeEnable"=dword:00000001

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Signature Updates]

"ForceUpdateFromMU"=dword:00000001

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender\Spynet]

"DisableBlockAtFirstSeen"=dword:00000001
```

## 4. 验证与恢复

重启后打开 `Windows安全中心→病毒和威胁防护`，检查 `实时保护` 是否变灰或无法持续开启，以及是否显示 `由你的组织管理`。也可在任务管理器中查看 `MsMpEng.exe` 的 CPU 占用，或按 `Win+R` 输入 `services.msc`，查看 Microsoft Defender Antivirus Service 的状态。单一现象不足以保证设置已生效。

使用注册表备份恢复：双击此前导出的 `.reg` 文件，确认后重启。

手动恢复：删除上述新建的 DWORD 值（或改为 0），删除 `Real-Time Protection`、`Signature Updates` 和 `Spynet` 子项；重启后在 Windows 安全中心重新打开 `篡改防护` 和 `实时保护`。

重置默认设置：以管理员身份打开命令提示符，运行以下命令，然后重启。

```
"C:\Program Files\Windows Defender\MpCmdRun.exe" -RestoreDefaults
```

## 5. 常见问题与替代方案

重启后设置恢复：检查 `篡改防护` 是否关闭，或是否受到系统更新、组织策略影响。必要时重新核对注册表设置。

`篡改防护` 开关为灰色：设备可能由组织托管，也可能有优化或安全软件留下的策略。受管设备不建议继续操作。

Windows 更新或应用商店异常：按上节方法恢复设置。

是否真的"永久"：原教程指重启后不会立刻自动恢复；功能更新或补丁仍可能重置策略。

更温和的替代方案：为可信程序添加排除项；仅临时关闭实时保护（重启后通常恢复）；或安装第三方杀毒软件，使 Defender 进入被动模式。

## 免责声明

本教程为本人学习所备忘，仅供各位学习参考。如涉及侵权，请联系修改或删除：

- 📧 lfxia953@gmail.com
- 📧 2248162926@qq.com
