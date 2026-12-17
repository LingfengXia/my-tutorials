# 黑苹果（Hackintosh）安装

> **【法律提醒】** 黑苹果违反 Apple 的 macOS 授权协议（EULA），仅限个人学习研究，不可商用。

## 1. 准备文件清单

以下是打包好的所有工具（夸克网盘 <https://pan.quark.cn/s/1a5e2f46488c?pwd=Zna6>  提取码：`Zna6`），先了解各自【用途】和【怎么用】。

### 1.1 FlClash 代理工具

位置：`1.准备文件清单\FlClash代理工具.exe`。用途：下载 GitHub 文件 / macOS 镜像慢或失败时，用它加速。怎么用：双击安装，打开后开启 `系统代理`（网络直连顺畅可不用）。

### 1.2 OpCore-Simplify 自动 EFI 工具

位置：`2.EFI制作\OpCore-Simplify\`。用途：自动检测硬件并生成 OpenCore EFI（核心工具，支持 Intel/AMD）。怎么用：右键里面的 `OpCore-Simplify.bat` → 以管理员身份运行（见 [2. EFI 制作](#2-efi-制作核心步骤)）。

### 1.3 Python 解释器

位置：`2.EFI制作\Python安装包.exe`。用途：OpCore-Simplify 运行所需。怎么用：双击安装，务必勾选 `Add python.exe to PATH`。

### 1.4 iasl（ACPI 编译器）

位置：`2.EFI制作\iasl-win\`。用途：OpCore-Simplify 处理 ACPI 表所需。怎么用：把里面的 `iasl.exe` 复制到 `OpCore-Simplify\Scripts\` 目录。

### 1.5 Hardware-Sniffer-CLI（硬件检测工具）

位置：`2.EFI制作\Hardware-Sniffer-CLI.exe`。用途：OpCore-Simplify 导出硬件报告所需。怎么用：复制到 `OpCore-Simplify\Scripts\` 目录。

### 1.6 macOS 完整镜像（示例为 Big Sur）

位置：`3.系统镜像\macOS-BigSur完整镜像.dmg`。用途：离线安装（装的时候不用再联网下载）。怎么用：用 balenaEtcher 写入 U 盘（见 [4. 系统盘制作](#4-系统盘制作)）。说明：装其他版本请自行下载对应镜像（见 [3. 系统镜像](#3-系统镜像)）。

### 1.7 macrecovery 恢复镜像下载脚本

位置：`3.系统镜像\macrecovery.py`。用途：从苹果官方服务器下载恢复镜像（在线安装用，体积小）。怎么用：在 cmd 里用 python 运行（见 [3. 系统镜像](#3-系统镜像)）。

### 1.8 balenaEtcher 写盘工具

位置：`4.系统盘制作\balenaEtcher-Windows.exe`（Windows 版）、`4.系统盘制作\balenaEtcher-macOS.dmg`（macOS 版）。用途：把完整镜像写入 U 盘。怎么用：双击安装并打开，选择镜像 + 选 U 盘 → `Flash`（见 [4. 系统盘制作](#4-系统盘制作)）。

### 1.9 DiskGenius 分区工具

位置：`4.系统盘制作\DiskGenius分区工具\DiskGenius.exe`。用途：U 盘分区转换、EFI 文件管理、硬盘分区、双系统缩盘。怎么用：双击 `DiskGenius.exe` 运行。

### 1.10 额外需要自备的东西

1. 一个 ≥16GB 的 U 盘（会格式化，先备份数据）。
2. 目标电脑（要装 macOS 的那台机器）。

## 2. EFI 制作（核心步骤）

> **【铁律】** OpCore-Simplify 必须在【目标电脑】上运行！它检测的是“运行它的那台机器”的硬件，在别的机器上跑会生成错误 EFI。

### 2.1 第一步：安装 Python

1. 双击 `2.EFI制作\Python安装包.exe`。
2. 安装界面务必勾选 `Add python.exe to PATH`。
3. 安装完成后，`Win+R` 输入 `cmd`，输入 `python --version` 验证。

### 2.2 第二步：安装 certifi 模块

`Win+R` 输入 `cmd` 回车打开命令提示符，输入：

```text
python -m pip install certifi
```

### 2.3 第三步：放置依赖

1. 把 `2.EFI制作\iasl-win\` 里的 `iasl.exe` 复制到 `2.EFI制作\OpCore-Simplify\Scripts\` 目录（若文件名不是 `iasl.exe`，重命名为 `iasl.exe`）。
2. 把 `2.EFI制作\Hardware-Sniffer-CLI.exe` 复制到 `2.EFI制作\OpCore-Simplify\Scripts\` 目录（文件名必须一字不差）。

### 2.4 第四步：运行生成 EFI

1. 右键 `2.EFI制作\OpCore-Simplify\OpCore-Simplify.bat` → 以管理员身份运行。
2. 若提示检查更新 `Do you want to skip the update process?` → 输入 `yes` 跳过。
3. 主菜单依次操作：
   1. 选 1（`Select Hardware Report`）→ 选 E（`Export hardware report`）→ 确认检测出的 CPU/显卡是目标机的正确硬件。
   2. 选 2（`Select macOS Version`）→ 输入版本对应数字。
   3. 选 6（`Build OpenCore EFI`）。
   4. 声卡 Codec Layout 直接回车用默认值。
   5. 出现 `Type AGREE to open the built EFI` → 输入 `AGREE`。
4. 把生成的 EFI 文件夹复制到安全位置保存（它在临时目录 `ocs_` 开头，易丢失）。

### 2.5 不同硬件的通用说明

1. Intel 平台：OpCore-Simplify 直接识别 CPU 与核显，无需额外操作。
2. AMD 平台：OpCore-Simplify 会自动集成 AMD Vanilla 内核补丁，按提示操作即可。
3. 只有核显：直接用核显驱动，无需屏蔽。
4. 核显 + NVIDIA 独显（10 系及更新）：macOS 无 NVIDIA 驱动，必须屏蔽独显、用核显显示。OpCore-Simplify 通常会自动屏蔽（显示 `Disabled Devices`）。
5. 核显 + AMD 独显（RX 5xx/6xxx 等）：AMD 独显多数原生支持，可直接用独显。
6. AMD CPU（无核显）+ 独显：直接用独显。

注意：老 NVIDIA 独显（10 系前）在 macOS 上基本无解，需换 AMD 卡或核显。

## 3. 系统镜像

两种方式任选。

### 3.1 方式 A：完整镜像（推荐，离线安装）

1. 已提供 Big Sur 完整镜像：`3.系统镜像\macOS-BigSur完整镜像.dmg`。
2. 装其他版本，从可信渠道下载对应版本的完整 `.dmg` / `.raw` 镜像（约 12GB）。
3. 优点：安装全程离线，不依赖安装时的网络。

### 3.2 方式 B：恢复镜像（在线安装，体积小）

1. 打开 cmd（`Win+R` 输入 `cmd` 回车），用 `cd` 命令进入 `3.系统镜像` 目录，再运行下面命令（需已装 Python）：

```text
python macrecovery.py -b <board-id> -m 00000000000000000 download
```

2. 各版本对应 board-id：

| macOS 版本 | board-id |
|---|---|
| High Sierra 10.13 | Mac-7BA5B2D9E42DDD94 |
| Mojave 10.14 | Mac-7BA5B2DFE22DDD8C |
| Catalina 10.15 | Mac-00BE6ED71E35EB86 |
| Big Sur 11 | Mac-42FD25EABCABB274 |
| Monterey 12 | Mac-FFE5EF870D7BA81A |
| Ventura 13 | Mac-4B682C642B45593E |
| Sonoma 14 | Mac-226CB3C6A851A671 |
| Sequoia 15 | Mac-937A206F2EE63C01 |

3. 下载后得到 `BaseSystem.dmg` + `BaseSystem.chunklist`（约 500~700MB）。
4. 缺点：安装时要联网下载 12GB 完整系统。

### 3.3 版本选择建议（按核显上限）

1. 更老核显（HD4000 及以前）：装 Catalina（10.15）或更早。
2. Haswell HD4400/4600：Big Sur（11）最稳，原生支持到 Monterey。
3. Skylake 及以后：可装较新版本。
4. 追求最新系统：需 OCLP 补丁，折腾且体验一般，不推荐新手。

## 4. 系统盘制作

### 4.1 方式 A：完整镜像法（balenaEtcher）

1. 安装并打开 `4.系统盘制作\balenaEtcher-Windows.exe`。
2. `Flash from file` → 选择完整镜像 `.dmg`。
3. `Select target` → 选择 U 盘（务必认准 U 盘，别选硬盘！）。
4. `Flash!` 写入（约 15-20 分钟）。
5. 写完后 U 盘被清空，需重新把生成的 EFI 文件夹拷入（见 [4.4 放置 EFI](#44-放置-efi)）。

### 4.2 方式 B：恢复镜像法（手动 FAT32）

1. 用 DiskGenius 格式化 U 盘为单个 FAT32 分区。
2. 把下载好的 `BaseSystem.dmg` + `BaseSystem.chunklist` 放到 U 盘根目录的 `com.apple.recovery.boot` 文件夹里。
3. 把 EFI 文件夹拷到 U 盘根目录。最终结构：

```text
U盘:\
├─ com.apple.recovery.boot\
│   ├─ BaseSystem.dmg
│   └─ BaseSystem.chunklist
└─ EFI\
    ├─ BOOT\
    └─ OC\
```

### 4.3 重要：U 盘分区表尽量用 MBR

1. balenaEtcher 烧录后 U 盘默认是 GPT 分区表，部分老主板可能无法启动。
2. 若 U 盘无法启动，用 DiskGenius：磁盘 → 转换分区表类型为 MBR → 重建主引导记录(MBR)。
3. 完整镜像烧录后 Windows 看不到 U 盘是正常的（macOS 格式 Windows 读不了）。

### 4.4 放置 EFI

1. 完整镜像法：烧录后用 DiskGenius 打开 U 盘，找到约 200MB 的 FAT32(ESP) 分区，把 EFI 文件夹拷进去。
2. 若 EFI 分区为空或没有 ESP，直接把 EFI 文件夹放到 U 盘根目录（UEFI 会找 `\EFI\BOOT\BOOTx64.efi`）。

## 5. BIOS 设置

开机按 `F2` / `Del` 进 BIOS，逐项检查：

1. Secure Boot（安全启动）→ Disabled（关闭）★ 最关键。
2. Boot Mode / 启动模式 → UEFI。
3. CSM → 关闭（Disabled）。
4. SATA 模式 → AHCI。
5. VT-d → 能关就关（关不了也没事，config 里 `DisableIoMapper` 已兜底）。
6. CFG Lock → 关不了没事（config 里 `AppleCpuPmCfgLock` 已兼容）。

启动快捷键参考：多数笔记本 `F7`/`F12` 是启动菜单，`F2`/`Del` 是 BIOS 设置（蓝天/Clevo/神舟通用 `F7` 启动菜单）。

## 6. 启动装机（单系统和双系统）

### 6.1 通用启动步骤

1. 插 U 盘、插网线（恢复法需要）、插电源。
2. 开机狂按 `F7`（或 `F12`）进启动菜单。
3. 选带 `UEFI` 字样的 U 盘项。
4. 进 OpenCore 菜单 → 选 `macOS Base System`（恢复法）或 `Install macOS ...`（完整镜像法）。
5. 等待加载，出现苹果 logo + 进度条是正常。

### 6.2 单系统（整个硬盘都装 macOS）

1. 进入安装器后选 `磁盘工具`。
2. 左上角菜单 `显示` → `显示所有设备`。
3. 选中内置硬盘的【物理磁盘】（认准容量，别选 U 盘或磁盘映像）。
4. 点 `抹掉`：名称 `Macintosh HD`、格式 `APFS`、方案 `GUID 分区图`。
5. 抹掉完成，退出磁盘工具。
6. 点 `重新安装 macOS` → 选 `Macintosh HD` → 开始安装。

### 6.3 双系统（保留 Windows + 装 macOS）

> **★ 关键**：macOS 无法缩小 NTFS（Windows）分区，必须先回 Windows 缩盘。

1. 先正常进 Windows，用 DiskGenius 选中 C 盘 → 右键 `调整分区大小` → 缩小 C 盘，留出 100GB 以上未分配空间给 macOS → 保存更改。
2. 再重启进 macOS 恢复界面。
3. 磁盘工具 → 把未分配空间抹成 APFS（名称随意，如 `Macintosh HD`）。
4. 重新安装 macOS → 选该 APFS 分区安装。
5. 装完后开机用 OpenCore 菜单选择进 Windows 还是 macOS。

### 6.4 安装过程注意事项

1. 恢复法需在线下载 12GB，时间取决于网速，保持网络+电源连接。
2. 过程中会多次自动重启、黑屏、白苹果，属正常，勿手动关机。
3. 安装完成后进入系统设置向导。

## 7. 排错（常见问题）

### 7.1 U 盘无法启动，一直进 Windows

1. 检查是否选带 UEFI 前缀的启动项。
2. U 盘分区表转 MBR（见 [4.3 U 盘分区表尽量用 MBR](#43-重要u-盘分区表尽量用-mbr)）。
3. Secure Boot 是否真的关了。
4. 换 USB 2.0 口试试。

### 7.2 花屏 / 黑屏 / 白苹果后画面乱

核显 framebuffer 参数与屏幕不匹配，排查顺序：

1. 检查 `config.plist` 的 `DeviceProperties` 里核显条目（`PciRoot(0x0)/Pci(0x2,0x0)`）。
2. 移除不必要的 `device-id` 伪装：OpCore-Simplify 可能把原生支持的核显设备 ID 误判为不支持、伪装成别的 ID 导致花屏。若核显本身原生支持，删掉 `device-id` 即可。
3. `ig-platform-id` 是否正确（不同 CPU 核显值不同，需查对应值，如 Haswell HD4600 移动版 = `0x0A260006`）。
4. 必要时加 `framebuffer-stolenmem` / `framebuffer-fbmem` 修 DVMT，但注意：若 BIOS 的 DVMT 本来就够，加了反而更糟（先试不加）。
5. 花屏若只在恢复界面、文字看不清但能点击，说明系统已进，是渲染问题，按上面调参数。

### 7.3 OpCore-Simplify 报 No module named 'certifi'

→ 安装 certifi（见 [2.2 第二步：安装 certifi 模块](#22-第二步安装-certifi-模块)）。

### 7.4 OpCore-Simplify 报 Could not locate or download iasl

→ 手动下载 `iasl.exe` 放到 Scripts 目录（见 [2.3 第三步：放置依赖](#23-第三步放置依赖)）。

### 7.5 OpCore-Simplify 下载 Hardware Sniffer 超时

→ 手动下载 `Hardware-Sniffer-CLI.exe` 放到 Scripts 目录。

### 7.6 OpCore-Simplify 报 HTTP Error 429 / 连接超时

→ GitHub 被限流，开 FlClash 代理或跳过更新检查（输入 `yes`）。

### 7.7 下载 macOS 镜像太慢 / 中断

→ 开 FlClash 代理走全局模式重下。

### 7.8 Build EFI 时补丁报错 No unique pad found

→ 某 ACPI 补丁在 DSDT 里找不到补丁位置，是工具兼容问题。主菜单选 3（`Customize ACPI Patch`），把报错对应的补丁（如 `FixHPET`）从 `[*]` 切换成 `[ ]` 关闭，再重新 Build。

### 7.9 抹盘时找不到物理磁盘

→ 磁盘工具左上角 `显示` → `显示所有设备`。

### 7.10 装完没声音

→ 换声卡 `layout-id`（Codec Layout 数字），逐个试。

### 7.11 装完没网 / 无线不可用

1. 有线网卡加 `RealtekRTL8111.kext`。
2. 无线若是 Realtek 内置卡则无解，换博通卡（如 DW1560）或用有线。
3. Intel 无线网卡用 `AirportItlwm` 驱动（AirDrop 不可用）。

### 7.12 提示需要 USB 映射

→ 装完系统后用 USBToolBox 做 USB 映射，属安装后优化，可后做。

## 8. 安装后完善（可选）

1. USB 映射：用 USBToolBox 生成 `UTBMap.kext`，替换 `UTBDefault.kext`。
2. 声卡：换 `layout-id` 直到出声。
3. 序列号：生成自己的三码（`SystemSerialNumber` / `MLB` / `UUID`），用 iMessage/FaceTime 需此步。
4. 换网卡：如需 AirDrop/接力，换博通卡（如 DW1560）。
5. OpenCore 从 U 盘搬到硬盘 EFI 分区，实现免 U 盘启动。

## 9. 附：核心工具官方来源（联网下载参考，非必须）

1. OpCore-Simplify：<https://github.com/lzhoang2801/OpCore-Simplify>
2. OpenCore 官方指南：<https://dortania.github.io/OpenCore-Install-Guide/>
3. iasl：<https://github.com/acpica/acpica/releases> 或 <https://github.com/corpnewt/iasl-legacy>
4. Hardware-Sniffer：<https://github.com/lzhoang2801/Hardware-Sniffer>
5. balenaEtcher：<https://www.balena.io/etcher>
6. Python：<https://www.python.org/downloads/>

祝安装顺利！

## 免责声明

本教程为本人学习所备忘，仅供各位学习参考。如涉及侵权，请联系修改或删除：

- 📧 lfxia953@gmail.com
- 📧 2248162926@qq.com
