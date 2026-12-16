# 老显卡添加 UEFI 启动

先备份原BIOS并准备核显或备用显卡，再区分NVIDIA和AMD的刷写方法。刷写中断可能使显卡无法启动；没有备份或备用显示方案时不宜操作。资料来源：用户提供的教程及以下视频。

<https://www.bilibili.com/video/BV1AP4y1p73K/>

<https://www.bilibili.com/video/BV1ydxPeGEzX/>

本文涉及的工具包（GPU-Z、GOP 更新工具、nvflash、Atiflash 等）下载：夸克网盘 <https://pan.quark.cn/s/91a286499657?pwd=wxjQ>  提取码：`wxjQ`。

## 1. 通用准备

### 1.1 确认退路

CPU 带核显（Intel 非 F 型号 / AMD APU），或者主板上有第二张能出画面的显卡，刷坏时拔掉坏卡、用核显开机，再刷回来，这是最省事的救砖方式。

### 1.2 备份原 BIOS

打开 `GPU-Z` → 显卡标签页右上角有个“小箭头/软盘”图标（`BIOS Version` 右边）→ 点它 → 保存为 `xxx_original.rom`。存一份到桌面、一份到 U 盘、一份传到网盘，并记下 `GPU-Z` 里的 BIOS 版本号、显存型号/容量，刷完要对照。

只能刷同型号、同显存容量、同显存品牌的 BIOS：GTX 750Ti 2G 不能刷 750Ti 4G 的，A 卡不同品牌（华硕/蓝宝石/迪兰）也尽量别互刷。拿不准就只做“给自己的原 BIOS 加 GOP”，不要下载别人的 BIOS。

### 1.3 环境准备

用 Windows 10/11 都行，但别在超频状态下刷，先恢复默认频率；关掉杀毒软件的实时防护（`nvflash`/`atiflash` 会被误报）。

> 笔记本插电、台式机接稳电源，刷写过程中绝对不能断电。

### 1.4 兜底工具（可选但建议备着）

CH341A 编程器 + 1.8V 转接板（新一点的卡 BIOS 芯片是 1.8V，直接夹会烧芯片）。软件用 `1.8v芯片编程器程序\AsProgrammer.exe`，或 `CH341A编程器软件\` 里的土豪金编程器软件。原理：把 BIOS 芯片夹下来直接读写，显卡彻底黑屏也能救回来。用不到最好，但真刷黑了，这是唯一的路。

## 2. Python 环境安装

GOP 更新工具（`GOPupd.bat`）依赖 Python 运行。

1. 先检测是否已装：打开命令提示符，输入 `python --version`。
   - 能出版本号 → 已经装好了，直接跳到 [3. GOP 环境依赖](#3-gop-环境依赖colorama)。
   - 提示“不是内部或外部命令” → 没装，继续下一步。
2. 安装：运行 Python 目录里的安装包（`python-3.9.x-amd64.exe`），务必勾选 “`Add Python 3.9 to PATH`”，再点 `Install Now`。
3. 装完检测：重新打开命令提示符，输入 `python --version`，能出版本号即成功。

## 3. GOP 环境依赖（colorama）

`GOPupd.bat` 运行时还需要 Python 的 `colorama` 模块。管理员身份打开命令提示符，输入：

```
pip install colorama
```

回车（需要联网，装完不报错即可）。

## 4. NVIDIA 显卡添加 UEFI 启动

### 4.1 添加 GOP 微码

把 [1.2 备份原 BIOS](#12-备份原-bios) 导出的 `xxx_original.rom` 复制到 `GOP更新工具` 文件夹里（和 `GOPupd.bat` 放同一层）。

1. 把 `xxx_original.rom` 拖到 `GOPupd.bat` 上松手，会弹出命令行窗口。
2. 询问是否更新 GOP → 输入 `Y` 回车；询问是否备份原 ROM → 输入 `B` 回车（不同版本提示文字略有差异，看清 Y/B 的含义再按）。
3. 窗口跑完后，同目录会多出一个新的 rom 文件（一般叫 `xxx_original_updGOP.rom` 之类，名字带 GOP）。

### 4.2 验证新 BIOS

用 `GPU-Z` 打开新生成的 rom（`GPU-Z` 右上角可以打开文件）：“`BIOS Version`” 旁边会多出 UEFI 相关标识，有的版本直接显示 “`UEFI`” 打勾。

这一步能过，说明微码加成功了；没变化就是没加上，重做 [4.1 添加 GOP 微码](#41-添加-gop-微码) 步骤。

### 4.3 BIOS 刷写

解压 `NVDIA显卡刷BIOS程序\nvflash_5.692.zip` 到 C 盘根目录（路径别带中文和空格，例如 `C:\nvflash`），把新 rom 也复制到这个目录，改个短名字，比如 `new.rom`。管理员身份打开命令提示符：

```
cd /d C:\nvflash
nvflash64 --protectoff
nvflash64 -6 <new.rom>
```

参数说明：

1. `--protectoff`：解除写保护，老卡必须加。
2. `-6`：强制刷写并校验，新版 `nvflash` 用这个参数。老版本可能要写 `-4 -5 -6`，以程序提示为准。
3. 命令里的 `<new.rom>` 换成你实际的新 rom 文件名。

> 写保护关不掉、刷不进去时：可能是 Win10 版本不兼容，换成 Win7 系统再试；或去 <https://www.techpowerup.com/download/bios-flashing/> 下载其他版本的 `nvflash` 测试（不同版本兼容性不同）。

出现 “`Reboot required`” 之类提示 → 重启电脑。

### 4.4 刷写结果验证

进系统后打开 `GPU-Z` → 看 `BIOS Version` 那一行，`UEFI` 应该打勾；进 BIOS 把 CSM 关掉（纯 UEFI 启动），能正常进系统、开机 logo 不再是低分辨率，就成功了。跑个 `3DMark` 或甜甜圈 10 分钟，确认没有花屏/黑屏/风扇狂转。

常见报错：

1. “`No NVIDIA display adapters found`” → 没管理员权限，或者显卡被驱动占用，进安全模式再刷。
2. “`Invalid firmware image`” → rom 文件不对（型号/容量不匹配），换回自己的原 BIOS 重做。

> 刷到一半报错 → 千万别重启，重新执行一次刷写命令。

## 5. AMD 显卡添加 UEFI 启动

A 卡的流程和 N 卡类似，但工具链不同：用 `GOP更新工具` 处理 rom，再用 `Atiflash`（`amdvbflashWin.exe`）刷入。以下步骤与 `本地使用文档.txt` 完全一致，并补上了每一步的注意事项。

### 5.1 添加 GOP 微码

用 [1.2 备份原 BIOS](#12-备份原-bios) 导出的 `xxx_original.rom`，把它复制到 `GOP更新工具` 文件夹（同时复制一份到 `AMD显卡刷BIOS程序\Atiflash` 备用）。回到 `GOP更新工具` 文件夹，把 `xxx_original.rom` 拖到 `GOPupd.bat` 上，按提示输入 `Y` 回车（确认更新），再输入 `B` 回车（备份原 ROM），同目录生成新的 rom 文件。把这个新 rom 复制到 `AMD显卡刷BIOS程序\Atiflash` 文件夹里。

### 5.2 验证新 BIOS

用 `GPU-Z` 打开新生成的 rom（`GPU-Z` 右上角可以打开文件）：“`BIOS Version`” 旁边会多出 UEFI 相关标识，有的版本直接显示 “`UEFI`” 打勾。这一步能过，说明微码加成功了；没变化就是没加上，重做 [5.1 添加 GOP 微码](#51-添加-gop-微码) 步骤。

### 5.3 BIOS 刷写

把整个 `Atiflash` 文件夹复制到 C 盘根目录，即 `C:\Atiflash`（路径不要带中文）。双击运行 `AMDVBFlashDriverInstaller.exe` 安装驱动，安装时会有风险提示，选“`仍然安装/忽略`”。右键“`以管理员身份运行`”命令提示符，依次输入：

```
cd /
cd Atiflash
amdvbflashWin.exe -unlockrom 0
amdvbflashWin.exe -p -f 0 <新BIOS文件名.rom>
```

参数说明：

1. `-unlockrom 0`：解锁 0 号显卡的 ROM 写保护（本地文档里写成 `-unlokrom`，以程序帮助为准）。
2. `-p -f 0 file`：强制刷写 0 号显卡，把 `<新BIOS文件名.rom>` 换成你生成的新 rom 文件名。

> 写保护关不掉、刷不进去时：可能是 Win10 版本不兼容，换成 Win7 系统再试；或去 <https://www.techpowerup.com/download/bios-flashing/> 下载其他版本的 `atiflash` 测试（不同版本兼容性不同）。

> 过程中屏幕可能闪烁、黑一下，属正常，不要动键盘鼠标、不要断电。

提示重启 → 重启电脑。

备选方案（HD 7000 系列）：如果 `GOPupd` 这条路走不通，`A卡一键添加UEFI` 文件夹里有一个 `HD7xxx Series UEFI Patch Tool BETA.exe`，是专门给 HD 7000 系列打 UEFI 补丁的工具，双击后选择你的 rom 文件即可，原理相同。

### 5.4 刷写结果验证

`GPU-Z` 看 `UEFI` 是否打勾；BIOS 里关闭 CSM，能正常进系统；用 `AIDA64` 或甜甜圈烤 10 分钟，确认稳定。

常见报错：

1. “`Adapter not found`” → 没用管理员权限，或者没先跑 `AMDVBFlashDriverInstaller.exe`。
2. 刷完黑屏、风扇全速 → BIOS 和卡不匹配，用核显亮机后刷回原备份（命令同上，文件换成 `xxx_original.rom`）。
3. 提示 “`ROM not unlocked`” → 再执行一次 `-unlockrom 0`。

## 6. 疑难杂症

按严重程度分三档，从轻到重：

### 6.1 花屏与分辨率异常

直接重刷：用 `nvflash` / `amdvbflash` 再刷一次原 BIOS 备份即可，命令和刷入时一样，文件换成 `xxx_original.rom`。

### 6.2 开机黑屏（核显可用）

拔掉坏卡（或 BIOS 里设核显优先），用核显进系统；装回坏卡（有的主板需要插着才能刷），用 `nvflash`/`atiflash` 刷回原 BIOS；刷完重启，确认恢复正常。

### 6.3 显卡不识别（编程器恢复）

断电，把显卡 BIOS 芯片（8 脚 SOP8）用夹子夹住，或拆下来焊到转接板上。CH341A 编程器插 USB，注意电压：

> 1.8V 芯片必须用 1.8V 转接板，直接 3.3V 会烧芯片。

3.3V 芯片可直接夹。

打开 `AsProgrammer.exe`（`1.8v芯片编程器程序` 目录里）或土豪金编程器软件：选芯片型号 → 读取（先备份当前内容）→ 打开原 BIOS 文件 → 写入 → 校验。装回显卡，开机验证。

备选：`Flashrom` 目录里的工具可以在 Linux/DOS 下刷写，适合做自动救砖 U 盘（配合 `Rufus` 做启动盘）。

## 7. 配套工具说明

1. `ASROCK 300SeriesBIOS`：华擎 300 系主板的官方 BIOS 合集。老显卡加 UEFI 后，如果主板太老不认，需要先升级主板 BIOS；文件名里的（P6.71）这类就是版本号，只刷你自己主板型号的。
2. `Rufus`：做 DOS/UEFI 启动 U 盘，救砖和盲刷时用。
3. `AIDA64`：看显卡型号、显存、烤机稳定性。
4. `Python`：`GOPupd` 的运行环境，装的时候一定勾 `Add to PATH`。
5. `GPU-Z`：备份/验证 BIOS 的核心工具，全程都要用。

## 8. 常见问题

Q1：刷完 UEFI 打勾了，但开机还是黑屏几秒？

主板自检时间，属正常。想更快可以开主板 BIOS 里的 `Fast Boot`，但要注意部分老卡 `Fast Boot` 下会花屏。

Q2：能刷别的品牌的 BIOS 吗？

同核心同显存可以尝试（比如同是 GTX 1060 6G），但风扇策略、电压、显存时序都可能不同，风险自负。最稳的是只给自己的原BIOS 加 GOP。

Q3：刷完能开 `Secure Boot` 吗？

能。加了 GOP 微码后就是标准 UEFI 显卡，`Secure Boot` 可以正常开；但注意开了 `Secure Boot` 后，部分老版本驱动/工具会被拦。

Q4：笔记本显卡能刷吗？

极少数可拆 MXM 的可以，绝大多数板载显卡刷不了（BIOS 在主BIOS 里），别试。

Q5：刷完超频变差了/电压锁了？

新 BIOS 的策略可能更保守，属正常。可以用微星小飞机重新调，但别在刷完立刻大超，先稳定跑几天。

Q6：为什么一定要备份原 BIOS？

因为它是你唯一的“后悔药”。刷坏了、想回退、想对比，都靠它，备份三份别嫌麻烦。

## 免责声明

本教程为本人学习所备忘，仅供各位学习参考。如涉及侵权，请联系修改或删除：

- 📧 lfxia953@gmail.com
- 📧 2248162926@qq.com
