# vivo X200s（V2458A / PD2415M）能 root 吗？一次未成功的实机尝试

> 测试日期：2026-12-25  
> 设备：vivo X200s，型号 V2458A，产品代号 PD2415M，MediaTek MT6991 / 天玑 9400 系列  
> 结论先说：**按本次公开工具和当前固件实测，没有取得 root，也没有成功启动内核提权链。** 这不等同于“永远不能 root”，只代表截至测试时，公开的 LSPrivilege 预发布版和联发科 PreLoader 路线没有在这台机器上走通。

## 1.  TL;DR

| 项目 | 实测结果 |
|---|---|
| Bootloader | `ro.boot.flash.locked=1`，`ro.boot.verifiedbootstate=green` |
| Android / 安全补丁 | Android 16 / `2026-09-01` |
| 内核 | `6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k` |
| SELinux | `Enforcing` |
| ADB 身份 | `uid=2000(shell)`，不是 root |
| MediaTek 路线 | 成功握手，识别 `MT6991 / HW code 0x1357 / subcode 0x8A00`；但内置 DA loader 不支持 `0x1357`，看门狗寄存器命令也失败，未上传 DA、未写分区 |
| LSPrivilege 官方默认状态 | **不支持：未找到匹配的内核配置** |
| 打开应用内“强制攻击测试” | 点击“执行”仍只提示“未找到匹配本机内核的配置”，没有启动提权 |
| 强制导入去掉前置门槛的实验配置 | 应用显示“利用方案：自动（1 个可用）”，但点击执行提示 **“配置参数不合法，请先修正红色标记的项”**，仍未启动 |
| 最终 root 状态 | **未取得 root**；测试 APK 与临时文件已清除，手机重新开机正常 |

## 2. 测试对象与原始环境

手机恢复开机后，通过 ADB 重新采集到的信息如下（只读属性）：

```text
MODEL=V2458A
PRODUCT=PD2415
FINGERPRINT=vivo/PD2415M/PD2415:16/BP2A.250605.031.A3_V000L1/compiler261012170621:user/release-keys
DISPLAY=PD2458D_A_16.1.13.1.W10
VIVO=16.0
PATCH=2026-09-01
UNLOCK=1
VERIFY=green
ABI=arm64-v8a
KERNEL=6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k
UID=uid=2000(shell)
SELINUX=Enforcing
```

设备识别的名称为 `vivo X200s`，LSPrivilege 主界面也显示同样的设备和内核字符串。`DISPLAY` 与 `FINGERPRINT` 中的产品代号并不相同，这里原样记录实际值，不替厂商解释原因。

## 3. 路线一：MediaTek PreLoader / mtkclient

### 3.1 尝试

最初思路是取得高权限后抓取本机应用的明文回环流量。由于手机未 root、应用不可调试，普通被动抓包只能看到 TLS 密文，因此先尝试了联发科低层入口。

`adb reboot edl` 后，Windows 短暂枚举到：

```text
USB\VID_0E8D&PID_2000
USB 串行设备 (COM8)
```

由于 Windows 上 pyusb 没有可用的 WinUSB backend，最终使用 mtkclient 的串口 CDC 模式对 `COM8` 通信。此前附带的原始日志见 [`evidence/mtkclient-handshake-attempt.log`](evidence/mtkclient-handshake-attempt.log)，关键输出是：

```text
Port - Detected 0xe8d:0x2000 device at: COM8
Port - Handshake successful.
Preloader - CPU: MT6991(Dimensity 9400 Ultra)
Preloader - HW code: 0x1357
Preloader - HW subcode: 0x8a00
Preloader - HW Ver: 0xca01
Preloader - SW Ver: 0x1
DaHandler - Device is unprotected.
DaHandler - Device is in Preloader-Mode.
```

这是本次实验中最接近底层的一次进展，但后面立即失败：

```text
Preloader - Disabling Watchdog...
Preloader - [LIB]: Error on da_write32, addr 0x1c010000, send cmd
Preloader - [LIB]: Received wrong SetReg_DisableWatchDogTimer response
Preloader - [LIB]: No da_loader config set up
DAXML
DAXML - [LIB]: No valid da loader found... aborting.
DaHandler
DaHandler - [LIB]: Failed to upload da.
```

### 3.2 为什么没有继续

对工具随源码附带的 DA 文件逐个解析后，`MTK_DA_V5.bin`、`MTK_DA_V6.bin`、`MTK_AllInOne_DA_*.bin` 等均没有 MT6991 的 `0x1357` 条目。虽然工具已经认识这个芯片并打印了正确代号，但没有可上传的 DA，因此后续命令无法执行。

`Device is unprotected` 也**不等于解锁或 root**。它只描述 PreLoader 握手阶段的状态，不能据此声称已经绕过安全启动。

### 3.3 黑屏插曲

尝试退出 PreLoader 时，手机一度黑屏且电脑不再出现 ADB。没有向任何存储分区执行写入、没有刷 boot/vbmeta、没有清 data。之后手机恢复正常开机，ADB 与电量读数均正常；测试结束后再次确认 `BOOT=1`、未 root。这一段说明 PreLoader 尝试并不适合作为日常主力机的操作路径。

## 4. 路线二：LSPrivilege 临时内核提权

### 4.1 工具来源与完整性

工具来自开源项目 [LSPosed/LSPrivilege](https://github.com/LSPosed/LSPrivilege) 的 [pre-release 发布页](https://github.com/LSPosed/LSPrivilege/releases/tag/pre-release)。

本次取得的文件：

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `LSPrivilege-release.apk` | 3,067,107 B | `4d6a38cbf7ed29e88373a4920428972f902330687dd57efd2466bf64ee3cac35` |
| `LSPrivilege-kernel-profiles.zip` | 98,658 B | `5e0397994203ecf1c557a8c272a2d94ccfeef9233ee0f15109acf71f64442e1a` |
| `lsprivilege`（原生 CLI） | 322,336 B | `17d72583ac58c00fd3557930223456ee5139487912c15578c9c2d0b3811f8bf9` |

三者的实际 SHA-256 与发布页 `sha256sum.txt` 一致，原文保存在 [`evidence/LSPrivilege-official-sha256sum.txt`](evidence/LSPrivilege-official-sha256sum.txt)。

APK 静态信息：

```text
package: org.lsposed.lsprivilege
versionCode: 632
versionName: 1.2
primaryCpuAbi: arm64-v8a
签名方案: APK Signature Scheme v3
Signer DN: C=5, ST=4, L=3, O=2, OU=1, CN=YuKongA
证书 SHA-256: a997df357d1e3a42d3d68f6a2797e3ecec79b21c8972cafc1834c5386920d428
```

APK 通过 `adb install -r -g` 正常安装。以下测试都是在这份官方 APK 上完成，没有重打包、没有修改 APK、没有向系统分区写入任何内容。

### 4.2 默认状态：明确不支持

首次打开应用，界面直接显示：

```text
LSPrivilege
不支持
未找到匹配的内核配置

设备
vivo X200s

芯片
Mediatek MT6991

内核
6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k
```

![LSPrivilege 默认状态：不支持](assets/01-official-unsupported.png)

原因不是简单的“版本号都是 6.6.127 就能用”。项目 `main` 分支发布包内 88 个内核 profile 中，唯一的 6.6.127 profile 属于 Motorola Edge 40，其提交号和编译号均与这台 vivo 不同；当前源码里检查到的 profile 也不含这台设备的完整 `uname -r`。

项目对 CVE-2026-43499 后端要求**精确的 `uname -r` 匹配**。把 Motorola 的偏移套到 vivo 上不是可接受的实验方法，因此没有强行导入其他机型 profile。

### 4.3 打开“强制攻击测试”后仍然不能执行

进入“高级选项”，启用应用自带的：

```text
强制攻击测试
忽略已加载的 KernelSU/APatch 直接运行攻击；结束后丢弃 root child
```

同时也开启了应用的 Debug 日志导出与内核日志选项。

![高级选项中的强制攻击测试](assets/02-advanced-force-test.png)

返回主界面，底部“执行”不可用，点击后弹出：

```text
未找到匹配本机内核的配置，请前往配置参数导入或调整
```

![默认拒绝：未找到匹配内核配置](assets/03-official-run-blocked.png)

核对项目当前源码可见：`强制攻击测试`只影响“已有可执行 profile 时是否绕过已加载的 root manager”，它**不能补出缺失的内核偏移，也不能绕过 `kernelSupported` 判断**。

### 4.4 实验性 DirtyWrap 后端为什么也被拒

官方 APK 内含实验性 `dirtywrap-default.conf` 与 `dirtywrap-android15-6.6.ko`。其配置声明：

```hocon
pipeline {
  frontend = "umh_forward"
  backend = "cve_2026_145930"
}
requires = [ "ktls_enabled" ]
match {
  kernels = [
    { kmi = "android15-6.6", max = "6.6.164" }
  ]
}
```

单看内核版本范围 `6.6.127 <= 6.6.164` 似乎落入范围，但候选还必须同时满足 `requires`。主界面没有出现可用的通用方案，说明 `ktls_enabled` 探测未满足。

应用通过新建 TCP socket 后调用 `setsockopt(IPPROTO_TCP, TCP_ULP, "tls")` 探测 kTLS；这不是仅凭内核版本判断。设备 shell 侧能看到的模块信息里：

```text
vr 36864 0 [permanent], Live ...
```

`/proc/modules` 中没有看到 `tls` 模块。源码说明 DirtyWrap 需要已加载/启用的 kTLS、`CONFIG_KPROBES`、`CONFIG_SECURITY_SELINUX_DEVELOP`、`CONFIG_RANDSTRUCT_NONE`、模块签名未强制、特定 SELinux 转换与 log buffer 等条件；这些不能靠点一下“强制攻击测试”就变出来。

### 4.5 我们额外做的风险实验：强制导入修改版策略

为了尽量回答“把未验证路径真的试一下”，我们不只停在灰置按钮，还做了以下**非官方、明确不受支持的测试**：

1. 复制官方 `dirtywrap-default.conf`；
2. 把 `requires = [ "ktls_enabled" ]` 改为空的 `requires = [ ]`；
3. 修改 `id`、标题和超时参数，使它不被当作内置配置去重；
4. 通过 ADB 把测试文件放到手机 `Download`，再在应用“高级选项 → 参数配置 → 加载配置 → 导入 offsets.conf (v2)”里手动选择导入；
5. 开启“强制攻击测试”，尝试点“执行”。

第一版没有 `release` 字段，应用提示“偏移已存在（内置）”，因为该版本导入器只把带非空 `release` 的条目加入用户配置。第二版给实验策略关联了本机精确内核字符串后，界面显示：

```text
导入结果
偏移已导入
```

回到主界面，状态确实从“不支持”变成了：

```text
利用方案
自动（1 个可用）
```

方案列表中只有一个条目：`X200s forced DirtyWrap preflight (UNSUPPORTED experiment)`。

![强制导入后的唯一实验方案](assets/04-forced-strategy-imported.png)

这说明导入动作本身被应用接受，但这个“可用”只是绕过前端匹配门槛后的候选，**不是支持声明**。

点击“执行”后，应用立即弹出：

```text
配置参数不合法，请先修正红色标记的项
```

![实验方案被参数校验拦下](assets/05-forced-validation-block.png)

没有出现运行日志面板、没有新生成 `/sdcard/Download/lsprivilege-debug-log`；ADB 进程列表只有应用自身的 `org.lsposed.lsprivilege`，没有看到原生 `lsprivilege` 子进程。也就是说，提权链在应用参数校验层就被拦住，未进入 `preflight/patch_helper/patch_module/...` 任何一步，更没有 root 输出。

随后核对项目当前源码，DirtyWrap 的校验函数仍强制要求声明 `ktls_enabled`；删掉它虽然能通过“匹配”部分，却必然在“profile 合法性”部分失败。这是该工具有意设置的闸门，而不是一个可以靠改标题绕过的 bug。若要继续，需要先让真实设备满足 kTLS 等前提，或维护者完成对 vivo 该代防护的适配；只改配置文件不够。

本次修改版配置仅作为失败实验留档：[`evidence/dirtywrap-x200s-forced.conf.txt`](evidence/dirtywrap-x200s-forced.conf.txt)。不建议在主力机照做。

### 4.6 原生 CLI 的尝试

官方原生 CLI `lsprivilege` 也被推送到 `/data/local/tmp` 检查过。其用法只有：

```text
usage: /data/local/tmp/lsprivilege [--lsprivilege-app-call | --load-prebuilt-profile <bin>] [--dump-kernel-log <dir>] [--force-attack] [--enable-status-record]
```

直接带 `--force-attack` 不带入口会被拒绝：

```text
[!] no entrypoint: pass --lsprivilege-app-call or --load-prebuilt-profile <bin>
```

没有预构建 profile 就无法靠它强行起链。完整帮助输出见 [`evidence/lsprivilege-cli-help.txt`](evidence/lsprivilege-cli-help.txt)。

## 5. 最终状态与清理

- **没有取得 root**；最终 `id -u` 仍是 `2000`，SELinux 仍为 `Enforcing`；
- 没有解锁 Bootloader，`ro.boot.flash.locked` 仍为 `1`；
- LSPrivilege 没有成功运行内核链，没有加载 KernelSU/APatch，也没有写入 boot/vbmeta；
- 已卸载 `org.lsposed.lsprivilege`，删除推送到 `/data/local/tmp` 的 CLI 和 `Download` 中的实验配置；
- 手机重新开机正常，测试结束时电量约 50%。

## 6. 那么 X200s 到底能不能 root？

基于本次实测，准确表述是：

> **这台运行 Android 16、2026-09-01 安全补丁、内核 `6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k` 的 vivo X200s，使用 LSPrivilege 官方 v1.2 预发布版未能 root；公开的 MediaTek mtkclient 包也因缺 MT6991 签名 DA 未能继续。**

不能从这次失败推出以下结论：

- “MT6991 绝对无法 root”：不成立；
- “`Device is unprotected` 等于成功”：不成立；
- “强制导入一个配置就能用”：不成立；
- “修改版本号或套其他机型偏移即可”：不成立，且很危险。

要让结论变成“可以 root”，至少需要一条新证据：适配该精确内核并考虑 `vr.ko`/`hooks_defend.ko` 等 vivo 防护的可用 profile、满足 DirtyWrap 全部前置条件且预检通过的构建，或经工具厂商书面确认支持此固件的商业工具实测成功。我们目前没有拿到这种证据。

## 7. 复现线索与验证文件

关键输出摘要：

```text
默认主界面：不支持 / 未找到匹配的内核配置
强制测试按钮：未找到匹配本机内核的配置，请前往配置参数导入或调整
强制导入：偏移已导入；应用给出 1 个候选
强制执行：配置参数不合法，请先修正红色标记的项
结果：未启动原生提权，未取得 root
```

仓库内包含截图与原始输出摘要；[`SHA256SUMS.txt`](SHA256SUMS.txt) 记录每个文件的 SHA-256。截图来自真实连接的机身屏幕，只收录了 LSPrivilege 界面；文件选择器等无关画面未收录，也未使用合成图。

> 免责声明：本文记录的是本人设备的离线安全测试与失败复现。不同固件、安全补丁和内核编译号可能完全不同；请勿直接将本实验配置用于其他设备或主力机。
