# 常见问题

(spl_download)=
## SPL烧录

> **本章节仅适用于PCIe EP设备开发厂商，若购买的是商用产品（比如[芯茧® 人工智能算力卡](#m2_card_xinjian)），因FLASH中已经由厂商预置了SPL，故不需要此步骤。**

EP设备的FLASH中需要预置SPL程序。当EP上电后，芯片ROM会首先加载并运行FLASH中的SPL程序。SPL执行以下关键初始化流程：

1. 初始化 DDR
2. PCIe EP模式配置
   - 配置EP配置空间（Type 0 Header）
   - 配置BAR空间和地址映射
   - 初始化和使能LTSSM（Link Training and Status State Machine）
3. 和RC端建链和速率协商。

::: {note}
3.6.5以前的版本中spl的初始化流程是上边的1、2、3，但3.6.5以后的版本spl的初始化流程是2、1、3；
:::

若FLASH没有烧录SPL程序，请参考如下步骤：

- FLASH烧录器（推荐）
- AXDL
  - 按照硬件物料配置SPL，主要是DDR和FLASH。
  - 按照[SDK编译](#sdk_compile)编译出 **AX650_card_Vxxx.axp**，比如*AX650_card_V3.17.0_yyyymmddhhmmss.axp*。
  - 使用Windows烧录工具**AXDL**烧写这个axp镜像。


::: {note}

若用AXDL烧写，建议时序：

EP设备上电  ➡  AXDL下载开始  ➡ SYS_RSTN_IN 复位

![m.2_rstn](../res/m.2_rstn.png)

:::



### 替换子卡 pac

以下场景需要替换子卡 pac：

- 设备侧固件有更新 --- 如kernel、slave_daemon、slave_worker 等。
- 需要验证新的子卡固件版本或临时问题修复包。

 `ax650_card.pac` 的编译可参考 [SDK 编译](#sdk_compile) 章节生成。

Host 安装后的 pac 路径为：

```bash
/lib/firmware/axcl/ax650_card.pac
```

替换方法：

```bash
$ sudo cp ax650_card.pac /lib/firmware/axcl/ax650_card.pac
$ sync
```

替换后重新加载驱动或重启主机，使 Host 重新加载子卡固件。

```bash
$ sudo modprobe -r axcl_host
$ sudo modprobe axcl_host
```

检验方法：

```bash
$ ls -l /lib/firmware/axcl/ax650_card.pac
$ md5sum /lib/firmware/axcl/ax650_card.pac ax650_card.pac
$ axcl-smi
```

若两个 `md5sum` 一致，且 `axcl-smi` 能正常识别设备，说明 pac 已替换并加载正常。



### 替换 slave_daemon / slave_worker 并重新编译 pac

`slave_daemon` 和 `slave_worker` 是子卡 rootfs 中的设备侧核心程序。修改或替换这两个程序后，需要重新打包 rootfs 并生成新的 pac。

相关源码路径：

```bash
axcl/device/daemon/
axcl/device/worker/
```

修改源码后，重新编译并安装 AXCL device 侧程序：

```bash
$ cd axcl/device
$ make clean all install
```

编译安装后会更新到：

```bash
msp/out/bin/axclSlave/slave_daemon
msp/out/bin/axclSlave/slave_worker
```

如果是直接替换已经编好的二进制，也替换到上述目录：

```bash
$ cp slave_daemon msp/out/bin/axclSlave/slave_daemon
$ cp slave_worker msp/out/bin/axclSlave/slave_worker
$ chmod +x msp/out/bin/axclSlave/slave_daemon
$ chmod +x msp/out/bin/axclSlave/slave_worker
```

然后重新编译 pac：

```bash
$ cd build
$ make p=AX650_card clean all install axp -j128
```

生成文件：

```bash
build/out/AX650_card/ax650_card.pac
```

编译完成后，可按“替换子卡 pac”小节将新的 `ax650_card.pac` 替换到 Host 的 `/lib/firmware/axcl/` 目录并重新加载驱动。



## PCIe

### 理论带宽

AX650N 最大支持PCIe 2.0 x2。

| 版本 | 编码     | 传输速率  | X1           | X2         | X4      | X8      | X16     |
| ---- | -------- | --------- | ------------ | ---------- | ------- | ------- | ------- |
| 1.0  | 8/10b    | 2.5 GT/s  | 250 MB/s     | 500 MB/s   | 1 GB/s  | 2 GB/s  | 4 GB/s  |
| 2.0  | 8/10b    | 5.0 GT/s  | **500 MB/s** | **1 GB/s** | 2 GB/s  | 4 GB/s  | 8 GB/s  |
| 3.0  | 128/130b | 8.0 GT/s  | 1 GB/s       | 2 GB/s     | 4 GB/s  | 8 GB/s  | 16 GB/s |
| 4.0  | 128/130b | 16.0 GT/s | 2 GB/s       | 4 GB/s     | 8 GB/s  | 16 GB/s | 32 GB/s |
| 5.0  | 128/130b | 32.0 GT/s | 4 GB/s       | 8 GB/s     | 16 GB/s | 32 GB/s | 64 GB/s |


(faq_lspci_description)=
### 查询设备

**lspci**是一个用于Linux系统的命令行工具，它能够显示系统中所有PCI总线以及连接到这些总线的设备信息。通过 lspci ，用户可以获取设备的详细信息，包括设备的厂商ID、设备ID、设备类、设备驱动程序以及设备的配置空间信息等。

> AXERA PCIe Vendor ID： 0x1F4B， AX650默认的Device ID：0x0650

```bash
$ lspci
0000:01:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
```

::: {important}

EP设备FLASH内预置了SPL程序，当EP上电后，SPL将初始化DDR，初始化PCIe配置空间，使能LTSSM状态机，因此若主控**lspci**无法找到EP设备，请确认：

1. FLASH中是否有烧录过SPL程序？若没有，按照[SPL烧录](#spl_download)章节描述编译和烧录SPL。确认SPL执行正常的方法步骤如下：
   1. EP设备飞线UART TX/RX/GND，连接到PC
   2. 给EP设备上电，串口是否有"**DPEI**"字符串(**D**: DDR初始化   **P**: PCIE驱动 **EI**:  Endpoint初始化)？比如: VNONORS**DPEI**。如果有DPEI，SPL工作正常。(**注**：3.6.5以后spl里边ddr初始化在pcie初始化后边，所以正常上电后是"**PEI**"，而不是"**DPEI**")

2. 将EP设备连接到主控后重启主控。
3. 上述步骤仍然不能识别设备，可尝试更换PCIe插槽重启尝试，仍然无法识别，需要检查金手指以及联系硬件工程师排查（如测量PCIe时钟等）。

:::



#### 查询PCIe拓扑结构

```bash
$ lspci
00:00.0 Host bridge: Intel Corporation 8th Gen Core Processor Host Bridge/DRAM Registers (rev 07)
00:01.0 PCI bridge: Intel Corporation 6th-10th Gen Core Processor PCIe Controller (x16) (rev 07)
00:02.0 VGA compatible controller: Intel Corporation CoffeeLake-S GT2 [UHD Graphics 630]
01:00.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:00.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:02.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:03.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:04.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:06.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:07.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:08.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:0a.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:0b.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:0c.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:0e.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
02:0f.0 PCI bridge: ASMedia Technology Inc. ASM2824 PCIe Gen3 Packet Switch (rev 01)
03:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
04:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
05:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
09:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
0a:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
0b:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
0d:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
0e:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)

$ lspci -vt
-[0000:00]-+-00.0  Intel Corporation 8th Gen Core Processor Host Bridge/DRAM Registers
           +-01.0-[01-0e]----00.0-[02-0e]--+-00.0-[03]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               +-02.0-[04]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               +-03.0-[05]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               +-04.0-[06]--
           |                               +-06.0-[07]--
           |                               +-07.0-[08]--
           |                               +-08.0-[09]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               +-0a.0-[0a]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               +-0b.0-[0b]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               +-0c.0-[0c]--
           |                               +-0e.0-[0d]----00.0  Axera Semiconductor Co., Ltd Device 0650
           |                               \-0f.0-[0e]----00.0  Axera Semiconductor Co., Ltd Device 0650
           +-02.0  Intel Corporation CoffeeLake-S GT2 [UHD Graphics 630]
```

如上所示：

> ` +-01.0-[01-0e]----00.0-[02-0e]-`

- `01.0`是一个PCI桥设备，[01 - 0e] 是01.0 PCI桥下面挂的PCI bus总线，其中01总线和00:01.0 设备相连接的总线
- 01总线下的设备01:00.0又是一个PCI桥设备，下面挂了 [02 - 0e] 总线，其中02总线和01:00.0 设备（ASM2824 up stream port) 相连接的总线
- 02总线下挂了03,04,05,06,07,08,09,0a,0b,0c,0d,0e总线，其中8条总线连接了AX650 EP，分别和ASM2824的down stream port连接。

![pci-bus-tupo](../res/pci-bus-tupo.png)



#### 查询设备详细信息

```bash
$ sudo lspci -s 04:00.0 -vvv
04:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
        Subsystem: Axera Semiconductor Co., Ltd Device 0650
        Control: I/O- Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx+
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Latency: 0, Cache Line Size: 64 bytes
        Interrupt: pin A routed to IRQ 147
        Region 0: Memory at b6000000 (32-bit, prefetchable) [size=8M]
        Region 1: Memory at b6900000 (32-bit, prefetchable) [size=64K]
        Region 4: Memory at b6800000 (64-bit, prefetchable) [size=1M]
        Capabilities: [40] Power Management version 3
                Flags: PMEClk- DSI- D1+ D2- AuxCurrent=375mA PME(D0+,D1+,D2-,D3hot+,D3cold-)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [50] MSI: Enable+ Count=4/4 Maskable+ 64bit+
                Address: 00000000fee00618  Data: 0000
                Masking: 0000000e  Pending: 00000000
        Capabilities: [70] Express (v2) Endpoint, MSI 00
                DevCap: MaxPayload 128 bytes, PhantFunc 0, Latency L0s unlimited, L1 unlimited
                        ExtTag- AttnBtn- AttnInd- PwrInd- RBE+ FLReset- SlotPowerLimit 0.000W
                DevCtl: CorrErr+ NonFatalErr+ FatalErr+ UnsupReq+
                        RlxdOrd+ ExtTag- PhantFunc- AuxPwr- NoSnoop-
                        MaxPayload 128 bytes, MaxReadReq 512 bytes
                DevSta: CorrErr- NonFatalErr- FatalErr- UnsupReq- AuxPwr- TransPend-
                LnkCap: Port #0, Speed 5GT/s, Width x2, ASPM not supported
                        ClockPM- Surprise- LLActRep- BwNot- ASPMOptComp+
                LnkCtl: ASPM Disabled; RCB 64 bytes, Disabled- CommClk+
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 5GT/s (ok), Width x1 (downgraded)
                        TrErr- Train- SlotClk+ DLActive- BWMgmt- ABWMgmt-
                DevCap2: Completion Timeout: Not Supported, TimeoutDis+ NROPrPrP- LTR+
                         10BitTagComp- 10BitTagReq- OBFF Not Supported, ExtFmt- EETLPPrefix-
                         EmergencyPowerReduction Not Supported, EmergencyPowerReductionInit-
                         FRS- TPHComp- ExtTPHComp-
                         AtomicOpsCap: 32bit- 64bit- 128bitCAS-
                DevCtl2: Completion Timeout: 50us to 50ms, TimeoutDis- LTR+ OBFF Disabled,
                         AtomicOpsCtl: ReqEn-
                LnkCap2: Supported Link Speeds: 2.5-5GT/s, Crosslink- Retimer- 2Retimers- DRS-
                LnkCtl2: Target Link Speed: 5GT/s, EnterCompliance- SpeedDis-
                         Transmit Margin: Normal Operating Range, EnterModifiedCompliance- ComplianceSOS-
                         Compliance De-emphasis: -6dB
                LnkSta2: Current De-emphasis Level: -6dB, EqualizationComplete- EqualizationPhase1-
                         EqualizationPhase2- EqualizationPhase3- LinkEqualizationRequest-
                         Retimer- 2Retimers- CrosslinkRes: unsupported
        Capabilities: [100 v2] Advanced Error Reporting
                UESta:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP- ECRC- UnsupReq- ACSViol-
                UEMsk:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP- ECRC- UnsupReq- ACSViol-
                UESvrt: DLP+ SDES+ TLP- FCP+ CmpltTO- CmpltAbrt- UnxCmplt- RxOF+ MalfTLP+ ECRC- UnsupReq- ACSViol-
                CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr-
                CEMsk:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr+
                AERCap: First Error Pointer: 00, ECRCGenCap+ ECRCGenEn- ECRCChkCap+ ECRCChkEn-
                        MultHdrRecCap- MultHdrRecEn- TLPPfxPres- HdrLogCap-
                HeaderLog: 00000000 00000000 00000000 00000000
        Capabilities: [148 v1] Latency Tolerance Reporting
                Max snoop latency: 71680ns
                Max no snoop latency: 71680ns
        Capabilities: [150 v1] L1 PM Substates
                L1SubCap: PCI-PM_L1.2+ PCI-PM_L1.1+ ASPM_L1.2+ ASPM_L1.1+ L1_PM_Substates+
                          PortCommonModeRestoreTime=55us PortTPowerOnTime=10us
                L1SubCtl1: PCI-PM_L1.2- PCI-PM_L1.1- ASPM_L1.2- ASPM_L1.1-
                           T_CommonMode=0us LTR1.2_Threshold=0ns
                L1SubCtl2: T_PwrOn=10us
        Capabilities: [160 v1] Vendor Specific Information: ID=0002 Rev=4 Len=100 <?>
        Capabilities: [260 v1] Vendor Specific Information: ID=0006 Rev=0 Len=018 <?>
        Capabilities: [278 v1] Physical Resizable BAR
                BAR 4: current size: 1MB, supported: 1MB
                BAR 5: current size: 1MB, supported: 1MB
        Capabilities: [2b8 v1] Virtual Resizable BAR
                BAR 4: current size: 8MB, supported: 1MB 2MB 4MB 8MB
        Kernel driver in use: ax_pcie_dev_host
        Kernel modules: ax_pcie_host_dev
```

其中比较关键的信息：

-  *Capabilities: [70] Express (v2) Endpoint, MSI 00*： 指明是EP设备，如果是上面拓扑的01:00.0设备，则显示*Upstream Port*，而02:00.0 - 02:0f.0则显示*Downstream port*。
- *LnkCap: Port #0, Speed 5GT/s, Width x2, ASPM not supported*：  设备能力是PCIe 2.0 x2，不支持ASPM，这个信息指示设备的能力，不代表实际协商的传输速率。
- *LnkSta: Speed 5GT/s (ok), Width x1 (downgraded)：*链路协商后的速率是PCIe 2.0 x1，即实际传输的速率。
- Bar 信息
  - *Region 0: Memory at b6000000 (32-bit, prefetchable) [size=8M]*
  - *Region 1: Memory at b6900000 (32-bit, prefetchable) [size=64K]*
  - *Region 4: Memory at b6800000 (64-bit, prefetchable) [size=1M]*
- *CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr-*： 链路传输状态，当该状态异常(+) 时，优先考虑信号质量和时钟。



#### 查询配置空间寄存器

```bash
$ sudo lspci -s 04:00.0 -xxx
04:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
00: 4b 1f 50 06 06 04 11 00 01 00 00 04 10 00 00 00
10: 08 00 00 b6 08 00 90 b6 00 00 00 00 00 00 00 00
20: 0c 00 80 b6 00 00 00 00 00 00 00 00 4b 1f 50 06
30: 00 00 00 00 40 00 00 00 00 00 00 00 0b 01 00 00
40: 01 50 d3 5b 08 00 00 00 00 00 00 00 00 00 00 00
50: 05 70 a5 03 18 06 e0 fe 00 00 00 00 00 00 00 00
60: 0e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
70: 10 00 02 00 c0 8f 00 00 1f 20 00 00 22 c0 40 00
80: 40 00 12 10 00 00 00 00 00 00 00 00 00 00 00 00
90: 00 00 00 00 10 08 00 00 00 04 00 00 06 00 00 00
a0: 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
b0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
c0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
d0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
e0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
f0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```


(faq-pcie-bar-window)=
### 主板 PCIe BAR 窗口不足

#### 典型现象

当主控 PCIe 控制器的内存资源窗口不足，导致内核未能为 AX650 分配 BAR（尤其是 8 MB 的 `BAR0`）时，常见现象如下：

1. `dmesg` 在 PCIe 枚举阶段出现 `BAR 0: no space for [mem size ...]` 或 `failed to assign`，且 `ax_pcie_host_dev` 日志中出现 `[bar0:0x0]`；
2. `sudo lspci -vvv -d 1f4b:` 中 `Region 0`（或 `Region 1 / 4`）缺失，或显示 `<unassigned>`、`<ignored>`、`[disabled]`；
3. 安装或开机加载 `axcl_host` 下载 `UBOOT` 固件时，驱动访问未映射的 `bar_virt[0]`（偏移 `0x0c`）触发内核空指针异常（Oops）：

```text
=====================IMG Header=====================
szID: UBOOT
...
Unable to handle kernel NULL pointer dereference at virtual address 000000000000000c
...
pc : axcl_firmware_load+0x.../0x... [axcl_host]
```

:::{note}

注意区分以下两类不同问题：

- 若 `lspci` 完全查不到 `1f4b:0650` 设备，属于建链或 SPL 问题，请先按[查询设备](#faq_lspci_description)排查；
- 若 `Region 0 / 1 / 4` 带有 `[virtual]` 且 `Control` 显示 `Mem-`，通常是主控休眠或掉卡导致链路断开，请按[通信异常](#faq-comm-fatal)排查；
- 从 `V3.17.0` 起，若主控 PCIe 控制器不支持将 `BAR4` 通过 ReBAR 调整为 1 MB，驱动会在 `dmesg` 打印 `BAR4 does not support 1M rebar resize, supported sizes: 0x..., skip.` 并跳过 resize 继续加载。只要 `lspci` 中 `Region 4` 已分配到有效地址且驱动加载正常，该日志属于正常现象，无需按 BAR 窗口不足处理。

:::

#### 排查步骤

*(若开机自动加载 `axcl_host` 直接触发 Oops，可先临时屏蔽 `axcl_host` 开机加载或先拔下子卡进入系统排查。)*

```bash
# 1. 查看 PCIe 拓扑与同控制器下其他设备的 BAR 占用情况
$ lspci -tv
$ sudo lspci -vvv -d 1f4b:

# 2. 查看内核 PCIe 枚举、BAR 分配、iATU 及驱动日志
$ dmesg | grep -iE "pcie|pci |bar |iatu|axdev|rebar"

# 3. 查看内核实际解析的 PCIe 内存窗口
$ cat /proc/iomem | grep -i pci

# 4. （ARM 平台）按大端序查看运行中设备树 PCIe 节点的 ranges 和 num-ob-windows
$ for f in /proc/device-tree/pcie@*/ranges; do
    echo "=== $f ==="
    od -tx4 --endian=big -w28 -An "$f"
  done
$ for f in /proc/device-tree/pcie@*/num-ob-windows; do
    echo "=== $f ==="
    od -tx4 --endian=big -An "$f"
  done
```

根据排查结果判断处理方式：

| 现象判断 | 处理方向 |
| --- | --- |
| 同控制器下所有设备 32-bit BAR 总和**小于**当前窗口，但因默认排布/对齐导致分配失败 | 可先尝试在内核启动参数（`bootargs` / `GRUB`）追加 `pci=realloc` 重新分配资源 |
| 同控制器下所有设备 BAR 总需求（例如多卡或经 PCIe Switch 共用）或单个 BAR **超过**当前窗口上限 | 必须扩大主控 PCIe 内存窗口：ARM 平台修改设备树（DTS）`ranges`；x86 平台在 BIOS 中开启 `Above 4G Decoding` 并检查 PCIe MMIO 空间配置 |

#### ARM 平台 DTS 修改原则与示例（以 RK3576 为例）

以 RK3576 的 `pcie0`（`pcie@2a200000`）为例：设备树默认 32-bit Non-Prefetchable MEM 窗口（`0x82000000`）仅为 `0x00e00000`（14 MB，位于 `0x20200000 ~ 0x20ffffff`）。若该控制器经 PCIe Switch 同时挂载了其他设备（例如另一张加速卡已占用 7 MB），剩余 7 MB 在物理上无法容纳 AX650 所需的 8 MB BAR0。

调整设备树 `ranges` 时需遵循以下 4 条原则：

1. **禁止原地放大低 4G 固定小窗口**：如 RK3576 的 `0x20000000 ~ 0x20ffffff` 总共仅 16 MB，直接改大 `0x00e00000` 会越界覆盖其他外设地址；
2. **从高位 64-bit PCIe 窗口拆分**：从控制器预留的高位 64-bit 窗口（如 RK3576 `pcie0` 的 `0x9_00000000 ~ 0x9_7fffffff`，共 2 GB）拆出一块（例如 256 MB），通过 iATU 映射为 32-bit Non-Prefetchable MEM，剩余部分保留给 64-bit 窗口；
3. **PCI 总线地址必须避开主控 DDR 物理地址区间**：例如 RK3576 外部 DDR 从 `0x40000000` 开始，32-bit PCI 总线地址可选 `0x30000000`（256 MB 对齐且严格小于 `0x40000000`，同时避开 `0x20000000` 的 Config/IO 区间），避免子卡 Inbound DMA 访问主控内存时与桥窗口冲突；
4. **注意 `num-ob-windows` 数量与条目顺序**：直接替换原 14 MB 的 `0x82000000` 行而非额外新增 MEM 行，并保持需要地址翻译的 `0x82000000` 行排在 1:1 直通的 `0x83000000` 行之前，以兼容 `num-ob-windows = <2>` 的控制器配置。

RK3576 `pcie0`（`pcie@2a200000`）修改前后对照如下（在板级 `.dts` 中覆写 `&pcie0`）：

- 修改前（默认 32-bit MEM 仅 14 MB）：

```dts
ranges = <0x00000800 0x0 0x20000000 0x0 0x20000000 0x0 0x00100000
          0x81000000 0x0 0x20100000 0x0 0x20100000 0x0 0x00100000
          0x82000000 0x0 0x20200000 0x0 0x20200000 0x0 0x00e00000
          0x83000000 0x9 0x00000000 0x9 0x00000000 0x0 0x80000000>;
```

- 修改后（从 `0x9_00000000` 拆出 256 MB 作为 32-bit Non-Prefetchable MEM，剩余 1.75 GB 保留给 64-bit MEM）：

```dts
&pcie0 {
    ranges = <0x00000800 0x0 0x20000000 0x0 0x20000000 0x0 0x00100000
              0x81000000 0x0 0x20100000 0x0 0x20100000 0x0 0x00100000
              0x82000000 0x0 0x30000000 0x9 0x00000000 0x0 0x10000000
              0x83000000 0x9 0x10000000 0x9 0x10000000 0x0 0x70000000>;
};
```

:::{important}

- Linux 运行态无法动态修改 PCIe Host Bridge 的 `ranges` 窗口，修改设备树后需要重新编译/更新 DTB（或重新打包刷写 `boot.img`）并重启系统生效。
- 不同 SoC 平台（或同一 SoC 的不同 PCIe 控制器，如 RK3576 `pcie0` 与 `pcie1`）的物理窗口地址、DDR 起始地址及 `ranges` flags（如 `0x82/0x83` 与 `0x02/0x03/0xc3`）各有差异，修改前请务必以主控 TRM 及板端实际查询到的 `ranges` 原文为准。

:::

#### 验证方法

更新 DTB 并重启后，接入 AX650 加速卡执行以下检查：

```bash
$ dmesg | grep -iE "pci |bar |atu|axdev"
$ sudo lspci -vvv -d 1f4b: | grep -E "Region|Control|Kernel"
$ axcl-smi
```

确认满足以下条件即表示修复生效：

1. `dmesg` 不再出现 `BAR 0: no space`、`failed to assign` 或 `Resources exceed number of ATU entries`；
2. `ax_pcie_host_dev` 输出的 `[bar0:...]` 为有效非零地址，且 `lspci` 中 `Region 0 / 1 / 4` 均已正常分配；
3. `axcl_host` 固件加载正常完成，无内核 Oops，`axcl-smi` 可正常识别并显示设备信息（若同总线接有其他 PCIe 设备，请一并复核其工作正常）。


(faq-comm-fatal)=
### 通信异常

如果主控和PCIe设备通信异常，比如：

```bash
[2025-06-06 09:43:55.891][8779][E][channel][send][166]: send 2807 bytes, but 0 bytes sent
[2025-06-06 09:43:55.891][8804][E][pcie][send_data_by_dma][341]: [1-21] recv dma size 614400 is not equal to 9743
[2025-06-06 09:43:55.891][8804][E][channel][send][166]: send 9743 bytes, but 0 bytes sent
```

如果发生通信异常，建议按照如下步骤排查是否PCIe设备异常导致的通信异常：

1. 检查主控的dmesg日志，查看是否有设备`dead`日志，比如：` [heartbeat_recv_thread, 578]: device 4: dead!`。

2. `sudo lspci -s BDF -vvv` 查看PCIe链路是否断开，如下所示Region 0、Region 1和Region 4的状态是**[virtual]**

   ```bash
   $ sudo lspci -s 03:00.0 -vvv
   03:00.0 Multimedia video controller: Axera Semiconductor Co., Ltd Device 0650 (rev 01)
           Subsystem: Axera Semiconductor Co., Ltd Device 0650
           Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
           Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
           Interrupt: pin A routed to IRQ 87
           NUMA node: 0
           Region 0: Memory at e0800000 (32-bit, non-prefetchable) [virtual] [size=8M]
           Region 1: Memory at e1100000 (32-bit, non-prefetchable) [virtual] [size=64K]
           Region 4: Memory at e1000000 (64-bit, non-prefetchable) [virtual] [size=1M]
   ```

| 设备无心跳 dead | PCIe链路断开 | 可能的原因                                                   | 解决方法         |
| --------------- | ------------ | ------------------------------------------------------------ | ---------------- |
| ✅               |              | -  设备核心应用(slave_daemon) 崩溃（比如coredump）           | 子卡接入串口分析 |
| ✅               | ✅            | - 主控系统休眠<br />- PCIe switch或者EP过温<br />- 设备系统崩溃（panic) | 下面章节描述     |



#### 主控系统休眠

AX650N不支持ASPM，因此**HOST需要关闭休眠**功能，否则会导致设备掉卡。

从主控dmesg的日志中可以看到系统进入了休眠模式。

```bash
[ 2065.530453] [heartbeat_recv_thread, 578]: device 4: dead!
[ 2086.012066] [heartbeat_recv_thread, 578]: device 4: dead!
[ 2103.682752] PM: suspend entry (deep)
[ 2106.493464] [heartbeat_recv_thread, 578]: device 4: dead!
[ 2108.440554] Filesystems sync: 4.757 seconds
[ 2109.226893] Freezing user space processes
[ 2109.228564] Freezing user space processes completed (elapsed 0.001 seconds)
[ 2109.228567] OOM killer disabled.
[ 2109.228567] Freezing remaining freezable tasks
[ 2109.229577] Freezing remaining freezable tasks completed (elapsed 0.001 seconds)
[ 2109.229616] printk: Suspending console(s) (use no_console_suspend to debug)
[ 2109.231782] serial 00:02: disabled
[ 2109.231849] e1000e: EEE TX LPI TIMER: 00000011
[ 2109.257414] sd 2:0:0:0: [sda] Synchronizing SCSI cache
[ 2109.259622] ata3.00: Entering standby power mode
[ 2109.681897] ACPI: PM: Preparing to enter system sleep state S3
[ 2110.922369] ACPI: PM: Saving platform NVS memory
[ 2110.922403] Disabling non-boot CPUs ...
[ 2110.923601] smpboot: CPU 1 is now offline
[ 2110.925061] smpboot: CPU 2 is now offline
[ 2110.926414] smpboot: CPU 3 is now offline
[ 2110.927791] smpboot: CPU 4 is now offline
[ 2110.929131] smpboot: CPU 5 is now offline
```



#### 过温

AX650 设备硬件复位温度阈值是Tj **120**度，当工作温度超过设备或switch的Tj复位温度，都会导致复位掉卡。

::: {note}

PCIe板卡通常会用switch芯片进行多个EP设备桥接，如果PCIe板卡被动散热硬件设计不良，且超过了switch芯片结温Tj，也会导致板卡整体复位。

请查阅switch芯片文档了解switch芯片的工作结温Tj。

:::



#### 系统崩溃

参阅[sysdump章节](#faq-sysdump)抓取sysdump提供研发工程师分析。





### 中断

- HOST 通知 设备（EP）在协议上没有规定，AX650N方案中使用EP的mailbox中断（BAR1 inbound）

- 设备（EP）通知 HOST，使用标准 MSI 中断，AX650N不支持MSI-X中断。

  ```bash
  $ cat /proc/interrupts | grep MSI
   143:          0         75          0          0          0          0  IR-PCI-MSI-0000:03:00.0    0-edge      0000:03:00.0
   147:          0          0         70          0          0          0  IR-PCI-MSI-0000:04:00.0    0-edge      0000:04:00.0
   151:          0          0          0          0          0         70  IR-PCI-MSI-0000:05:00.0    0-edge      0000:05:00.0
   155:         70          0          0          0          0          0  IR-PCI-MSI-0000:09:00.0    0-edge      0000:09:00.0
   159:          0         70          0          0          0          0  IR-PCI-MSI-0000:0a:00.0    0-edge      0000:0a:00.0
   163:          0          0         70          0          0          0  IR-PCI-MSI-0000:0b:00.0    0-edge      0000:0b:00.0
   167:          0          0          0         70          0          0  IR-PCI-MSI-0000:0d:00.0    0-edge      0000:0d:00.0
   171:          0          0          0          0         70          0  IR-PCI-MSI-0000:0e:00.0    0-edge      0000:0e:00.0
  ```





## 驱动安装

(ftrivial-auto-var-init=zero)=
### -ftrivial-auto-var-init=zero

![](../res/ftrivial_auto_var_init.png)

`gcc -v`和`cat /proc/version`查看当前系统内核所用的gcc版本不一致：

```bash
$ gcc -v
Using built-in specs.
COLLECT_GCC=gcc
... ...
gcc version 11.4.0 (Ubuntu 11.4.0-1ubuntu1~22.04)

$ cat /proc/version
Linux version 6.8.0-57-generic (buildd@lcy02-amd64-104) (x86_64-linux-gnu-gcc-12 (Ubuntu 12.3.0-1ubuntu1~22.04) 12.3.0, GNU ld (GNU Binutils for Ubuntu) 2.38) #59~22.04.1-Ubuntu SMP PREEMPT_DYNAMIC Wed Mar 19 17:07:41 UTC 2
```

升级到内核gcc-12解决

```bash
$ apt install gcc-12
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 12
```



(linux-header-not-match)=
### 未安装对应版本 linux headers

**问题现象**：

![](../res/linux_headers_not_match.png)

**原因说明**：

AXCL 安装包在安装阶段会通过 `/lib/modules/$(uname -r)/build` 编译并安装 PCIe 驱动内核模块，编译时需要使用**当前正在运行内核对应版本的 `linux headers` 及构建环境**。如果未安装，或安装的 headers 版本与 `uname -r` 显示的内核版本不一致，驱动编译会失败。

**如何判断安装方式**：

能否直接通过 `apt` / `yum` 安装，核心看**当前运行的内核（`uname -r`）是否已经具备匹配的构建树，或能否从已启用的软件源安装对应版本的 headers/devel 包**（通常内核和文件系统均为完整发行版，或厂商软件源专门提供配套内核包时可直接在线安装；若开发板仅移植/定制了 Ubuntu / Debian 文件系统，而内核是厂商 BSP 或自行编译的，软件源中一般没有对应包）。

建议按以下顺序在目标机上检查：

1. **先检查构建树是否已存在**（若已指向有效目录且 `include/config/kernel.release` 与 `uname -r` 一致，则无需重复安装）：

```bash
$ uname -r
$ ls -l /lib/modules/$(uname -r)/build
```

2. **再检查本地已安装包和软件源**：

- ubuntu等debian系：

```bash
$ dpkg -s linux-headers-$(uname -r) 2>/dev/null
$ sudo apt update && apt-cache policy linux-headers-$(uname -r)
```

- centos等redhat系：

```bash
$ rpm -q kernel-headers-$(uname -r) kernel-devel-$(uname -r)
$ yum info kernel-headers-$(uname -r) kernel-devel-$(uname -r)
```

根据结果选择对应处理方式：

- **软件源能查到当前 `uname -r` 对应的 headers/devel 包** → 按下方「完整发行版系统（通过包管理器安装）」直接安装。
- **属于完整发行版系统，但当前运行的旧内核包已被软件源下线**（或软件源未更新/未启用）→ 优先按下方「完整发行版系统」中的提示更新系统并重启进入新内核，再安装对应 headers/devel 包。
- **确认当前内核为厂商 BSP 或自编译内核**（软件源中无配套 headers 包，即使文件系统是 Ubuntu / Debian 或基于其定制）→ 按下方「定制内核 / 非完整发行版系统（基于内核源码自编译安装）」处理。

#### 完整发行版系统（通过包管理器安装）

ubuntu等debian系统：

```bash
$ uname -r
$ sudo apt update
$ sudo apt install -y linux-headers-$(uname -r)
```

centos等redhat系统：

```bash
$ uname -r
$ sudo yum install -y kernel-headers-$(uname -r) kernel-devel-$(uname -r)
```

:::{note}
仅适用于内核由包管理器管理的完整发行版系统：若软件源中已下线当前旧内核对应的 headers/devel 包，可先更新系统并重启到新内核后再安装对应版本。若当前内核为厂商 BSP 或自编译内核，**请勿安装版本不匹配的 `linux-headers-generic`，也不要尝试通过 `apt upgrade` 升级内核**（独立分区加载的 BSP 内核通常不会随之切换），请直接按下方自编译方式处理。
:::

(custom-linux-headers)=
#### 定制内核 / 非完整发行版系统（基于内核源码自编译安装）

当系统运行的是厂商 BSP 或自编译内核（常见于 ARM64 / RK3588 / 飞腾等开发板：即使文件系统使用或基于 Ubuntu / Debian 定制，软件源中通常也没有与 `uname -r` 对应的 `linux-headers` 包），且厂商未提供配套 headers 包时，需使用**当前运行内核对应的内核源码与 `.config`** 自行编译并安装匹配的 `linux-headers`。

**前提确认**：

在目标机上确认当前运行的内核版本及编译信息：

```bash
$ uname -r
$ cat /proc/version
```

- 必须使用与当前运行内核**完全一致的内核源码、`.config` 以及内核版本后缀（`LOCALVERSION`）**，否则生成的 headers 路径或驱动模块 `vermagic` 将与运行内核不匹配。
- 如果目标机内核启用了 `/proc/config.gz`，可通过 `zcat /proc/config.gz > .config` 获取当前内核配置；否则请使用厂商 BSP 或编译该内核时保留的 `.config`。
- 建议使用与 `/proc/version` 中一致主版本的 `gcc` 编译器。

**方式一：从内核源码打包并安装 `linux-headers-*.deb`（推荐）**

**Step1：安装编译与打包依赖**（在编译机或目标机上执行）

```bash
$ sudo apt update
$ sudo apt install -y build-essential bc bison flex libssl-dev libelf-dev rsync kmod cpio fakeroot debhelper dpkg-dev
```

:::{note}
- 若使用交叉编译，请同时安装对应目标架构的交叉编译工具链（例如在 x86 主机编译 ARM64 需安装 `gcc-aarch64-linux-gnu`）。
- 若内核 `.config` 启用了 BTF 调试信息（`CONFIG_DEBUG_INFO_BTF=y`），还需安装 `dwarves`（提供 `pahole`）。
:::

**Step2：准备内核配置并核对内核版本号**

- 本地编译（在目标机或同架构环境，**最推荐**，可避免交叉编译带来的宿主工具架构不匹配问题）：

```bash
$ cd <kernel_source_dir>
$ cp <matching_config> .config
$ make olddefconfig
$ make kernelrelease
```

- 交叉编译（以 x86 主机编译 ARM64 内核为例，请按实际平台调整 `ARCH` 和 `CROSS_COMPILE`）：

```bash
$ cd <kernel_source_dir>
$ cp <matching_config> .config
$ make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
$ make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- kernelrelease
```

:::{note}
请确认 `make kernelrelease` 的输出与目标机 `uname -r` **完全一致**。若后缀多出 `+`、`-dirty` 或 Git hash，请检查 `.config` 中的 `CONFIG_LOCALVERSION` / `CONFIG_LOCALVERSION_AUTO` 设置，或保持源码树状态与运行内核一致，也可在编译命令中显式指定 `LOCALVERSION` 对齐。
:::

**Step3：编译并生成 `linux-headers-*.deb`**

- 本地编译：

```bash
$ make -j$(nproc) bindeb-pkg
```

- 交叉编译（以 x86 主机编译 ARM64 为例）：

```bash
$ make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) bindeb-pkg
```

编译完成后，会在源码目录的上级目录（`../`）生成 `linux-headers-<kernel_version>_<arch>.deb`（同时生成的 `linux-image-*.deb` 等包无需重复安装）。

**Step4：在目标机上安装 `linux-headers-*.deb`**

将生成的 `linux-headers-*.deb` 拷贝到目标机并安装：

```bash
$ sudo dpkg -i linux-headers-*.deb
```

:::{important}
如果 `linux-headers-*.deb` 是在 x86 主机上为 ARM64 / LoongArch / RISC-V 等架构**交叉编译**生成的，包内 `scripts/` 目录下的辅助工具（如 `scripts/basic/fixdep`、`scripts/mod/modpost`、`scripts/mod/mk_elfconfig` 等）会是 x86 可执行文件，在目标机本地编译 AXCL 驱动时会报 `Exec format error`（可用 `file /usr/src/linux-headers-$(uname -r)/scripts/mod/modpost` 确认架构）：

- 若 `/usr/src/linux-headers-$(uname -r)` 包含完整 `Kconfig` 与 `Kbuild`（如部分发行版或厂商完整头文件包），请在目标机清除旧架构工具后执行 `modules_prepare` 重建（含 `fixdep` 与 `modpost`）：

```bash
$ cd /usr/src/linux-headers-$(uname -r)
$ sudo rm -f scripts/basic/fixdep scripts/mod/modpost scripts/mod/mk_elfconfig scripts/mod/*.o
$ sudo make modules_prepare
```

- 若为上游内核 `bindeb-pkg` 生成的精简头文件包（目录中不含 `Kconfig`/`Kbuild`，**直接执行 `make modules_prepare` 会因缺少 `Kconfig` 报错并可能删除 `include/generated/autoconf.h`**），建议**优先在目标机（或同架构环境）原生打包**，或改用下方**方式二**在目标机对完整内核源码目录执行 `make modules_prepare`。
:::

**方式二：直接准备内核构建树并软链到 `/lib/modules/$(uname -r)/build`**

如果不便打包 `.deb`（例如非 Debian 系定制系统，或需要避免交叉编译 `bindeb-pkg` 精简包缺少目标机 `scripts` 工具的问题），可直接将与当前运行内核完全一致的完整内核源码/构建目录放到目标机，重建本地构建工具并创建软链接：

```bash
$ cd <kernel_source_or_build_dir>
# 若该构建目录是从 x86 交叉编译机拷贝而来，先清理旧宿主架构的辅助工具
$ rm -f scripts/basic/fixdep scripts/mod/modpost scripts/mod/mk_elfconfig scripts/mod/*.o
$ make modules_prepare
$ sudo ln -sfn "$(pwd)" /lib/modules/$(uname -r)/build
```

:::{note}
若目标内核启用了 `CONFIG_MODVERSIONS`，该目录中**必须保留与当前运行内核同一次完整编译生成的 `Module.symvers`**，否则驱动加载时可能报符号版本不匹配。
:::

**验证安装**：

安装或链接完成后，在目标机上确认 `/lib/modules/$(uname -r)/build` 有效且版本匹配，然后再重新安装 AXCL 驱动包：

```bash
$ ls -l /lib/modules/$(uname -r)/build
$ cat /lib/modules/$(uname -r)/build/include/config/kernel.release
$ ls -l /lib/modules/$(uname -r)/build/Module.symvers
```



(upgrade-without-uninstall)=
### 版本升级前未卸载旧版本

**问题现象**：

![](../res/upgrade_without_uninstall.png)

**原因说明**：

AXCL 版本升级时，如果旧版本未卸载，系统中可能残留旧版本驱动模块，导致新版本安装失败，比如：Module axcl host not found等。

**处理方法**：

安装新版本前先卸载旧版本，再安装新版本 AXCL 安装包。

ubuntu等debian系统：

```bash
$ sudo apt remove axclhost
$ sudo apt install -y ./xxx.deb
```

centos等redhat系统：

```bash
$ sudo yum remove axcl_host
$ sudo yum install -y ./xxx.rpm
```

:::{important}
SDK V3.4.0 以前的版本，ubuntu等debian系统请使用 `sudo dpkg -r axclhost` 卸载；centos等redhat系统请使用 `sudo rpm -e axcl_host` 卸载（**注**：如果卸载时出现某个驱动在使用，需要把使用该驱动的进程杀掉再卸载，最终确保`lsmod | grep ax` 没有axcl相关的驱动）。
:::



(gccupdate)=
### gcc更新

AXCL运行时刻采用C++17标准，因此GCC要求最低为[9.4.0](https://ftp.gnu.org/gnu/gcc/gcc-9.4.0/gcc-9.4.0.tar.gz)，以下章节以[UOS 1070 HWE操作系统](https://www.chinauos.com/resource/download-professional)为例描述如何离线编译和安装gcc 9.4.0。

:::{note}
为避免污染root环境，请以user账户操作。
:::

**Step1:  安装依赖**

```bash
$ sudo apt update
$ sudo apt install -y build-essential wget gcc make gawk bison flex libgmp-dev libmpfr-dev libmpc-dev libz-dev
```

**Step2：下载gcc源码**

```bash
$ wget https://ftp.gnu.org/gnu/gcc/gcc-9.4.0/gcc-9.4.0.tar.gz
$ tar -xvf gcc-9.4.0.tar.gz
$ cd gcc-9.4.0
```

**Step3：下载依赖库**

运行脚本自动下载依赖（isl、cloog等），此过程依赖网络速度，请耐心等待完成。

```bash
$ ./contrib/download_prerequisites
```

**Step4：配置编译选项**

```bash
$ mkdir build && cd build
$ ../configure --prefix=/usr/local/gcc-9.4.0 --enable-threads=posix --disable-checking  --disable-multilib
```

- `--prefix`：指定安装路径（默认为`/usr/local`）。
- `--disable-multilib`：禁用多库支持（如仅需64位）

**Step5：编译与安装**

```bash
$ make -j$(nproc)
$ sudo make install
```

**Step6：配置环境变量**

```bash
$ echo 'export PATH=/usr/local/gcc-9.4.0/bin:$PATH' >> ~/.bashrc
$ echo 'export LD_LIBRARY_PATH=/usr/local/gcc-9.4.0/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
$ source ~/.bashrc
```

**Step7：验证安装**

```bash
$ gcc -v  # 应显示 "gcc (GCC) 9.4.0"
```





## 维测日志

### 设备日志

[**axcl-smi**](#doc-axcl-smi) 工具支持将设备侧的日志（内核、syslog和runtime log）抓取到HOST本地，使用方法如下：

```bash
$ axcl-smi --help
usage: axcl-smi [<command> [<args>]] [--device] [--version] [--help]
Commands
    log                                     Dump logs from device
        -t[mask], --type=[mask]                 Specifies which logs to dump by a combination (bitwise OR) value of blow:
                                                  -1: all (default) 0x01: daemon 0x02: worker 0x10: syslog 0x20: kernel
        -o[path], --output=[path]               Specifies the path to save dump logs (default: ./)
-d, --device                            Card index [0, connected cards number - 1]
-h, --help                              Show this help menu
```

如下示例所示，抓取#device 0的日志：

```bash
$ axcl-smi log -d 0
[2025-05-19 18:54:58.252][687704][C][log][dump][73]: log dump finished: ./dev3_log_20250519185454.tar.gz
```


(faq-sysdump)=
### sysdump

当[设备系统崩溃(panic)](#faq-comm-fatal)时，HOST 驱动支持dump设备侧DDR用于调试分析。在HOST `/proc/ax_proc/pcie/sysdump`提供如下节点控制和配置sysdump，分别是

| #    | 节点                             | 默认值     | 说明                                                         |
| ---- | -------------------------------- | ---------- | ------------------------------------------------------------ |
| 1    | /proc/ax_proc/pcie/sysdump/debug | 0          | 1：使能sysdump  0: 不使能<br />`echo 1 > /proc/ax_proc/pcie/sysdump/debug` |
| 2    | /proc/ax_proc/pcie/sysdump/path  | /opt       | 指定存放dump文件路径<br />`echo -n /mnt > /proc/ax_proc/pcie/sysdump/path`<br /> **-n** : 去除echo自动带的 `/n`；<br />保证路径目录有足够大的空间存储 dump 文件，否则部分数据丢失) |
| 3    | /proc/ax_proc/pcie/sysdump/size  | 1073741824 | 指定dump的DDR大小，默认1GB。size为10进制，**不推荐修改**。   |



#### 操作步骤

> [操作视频](https://github.com/AXERA-TECH/axcl-docs/tree/main/res/sysdump.mp4)

1. 保持设备状态不掉电，强杀（如：`killall -9`）主控应用进程。
2. `sudo su` 切换到root用户。
3. 手动卸载主控 **axcl_host** 驱动： `modprobe -r axcl_host` 或 `rmmod axcl_host`
4. 使能sysdump，配置dump路径：

```bash
$ echo 1 > /proc/ax_proc/pcie/sysdump/debug
$ echo -n /mnt > /proc/ax_proc/pcie/sysdump/path
```

5. 重新加载主控 **axcl_host** 驱动： `modprobe axcl_host` 或 `insmod axcl_host.ko` 驱动加载过程中，自动开始dump panic的设备，并重新加载设备固件。
6. 将sysdump文件和**该固件版本对应的vmlinux文件**提供给技术支持工

:::{important}

- 以上操作卸载驱动，会**复位所有设备**，并且驱动会拉启所有设备，并dump 有异常的设备。

- 如果在业务执行过程中，某个设备异常重启了，如只需dump 异常设备数据，需要在应用代码中(`axclrtRebootDevice`) 启动指定异常设备，这个过程只会单独dump这张异常设备数据，不会影响其它正常设备的运行。

- 应用代码调用`axclrtRebootDevice`也需要配置`/proc/ax_proc/pcie/sysdump`。

- 时间戳：在 sysdump 后，sysdump 文件名时间戳可能不对，需要进行以下设置（**此步骤不影响dump的数据内容，非必须**）:

  - 确认 RTC 是否设置为本地时区：

    使用以下命令检查 RTC 是否设置为本地时区：`timedatectl | grep RTC`

  - 将 RTC 设置为本地时区：

    使用以下命令将 RTC 设置为本地时区：`sudo timedatectl set-local-rtc 1`

  - 同步系统时间到 RTC：

    如果需要，您可以将系统时间同步到 RTC：`sudo hwclock --systohc`

:::



### 设备信息

(faq_device_ddr_bw)=

#### DDR带宽

SDK V3.6.1（含）后续版本支持通过axcl-smi抓取设备DDR带宽，操作步骤如下：

```bash
$ axcl-smi sh "insmod /soc/ko/ax_perf_monitor.ko && sleep 1 && cat /proc/ax_proc/bw/bw && rmmod ax_perf_monitor" -d 0
```



(faq_device_npu_tilization)=

#### NPU利用率

- **axcl-smi** 可以查询NPU的平均利用率

- 如需要获取更详细的npu各个核的利用率，操作步骤如下：

  ```bash
  $ axcl-smi sh "cat /proc/ax_proc/npu/top" -d 0
  $ axcl-smi sh "cat /proc/ax_proc/npu/top_sum" -d 0
  ```

:::{note}

  如果NPU空闲状态，设备将返回 `nputop info is empty!` 或者 `nputop info not updated over xxx ms!`

:::




(faq_axcl_json)=
### axcl.json

AXCL 提供`axcl.json` 文件调整日志级别，DMA传输缓存大小等，格式如下：

```json
{
	"log": {
		"host": {
			"path": "/tmp/axcl/axcl_logs.txt",
			"//   ": "0: trace, 1: debug, 2: info, 3: warn, 4: error, 5: critical, 6: off",
			"level": 2
		},
		"device": {
			"//   ": "0: trace, 1: debug, 2: info, 3: warn, 4: error, 5: critical, 6: off",
			"level": 2
		}
	},
    "dma buf size": "0x400000"
}
```

| 关键字       | 默认值                  | 说明                                                         |
| ------------ | ----------------------- | ------------------------------------------------------------ |
| path         | /tmp/axcl/axcl_logs.txt | HOST runtime日志文件路径                                     |
| level        | 2 (info)                | 日志级别                                                     |
| dma buf size | "0x400000"              | DMA传输缓存大小，默认4MBytes。SDK DMA传输缓存总大小 = *dma buf size x 2* |



## 设备内存

### 内存布局

```
 0x100000000
      |          Linux OS           |   ramdisk   |                    CMM                    |
```

- **DDR地址起始地址**：0x100000000

- **ramdisk**

  - **分区大小** （`rootfs/card/Makefile`）：

    ```bash
    $(HOME_PATH)/tools/mkext4fs/make_ext4fs -l 128M $(BUILD_PATH)/out/$(PROJECT)/images/rootfs.ext4 $(BUILD_ROOT_DIR)/rootfs
    $(HOME_PATH)/tools/mkext4fs/make_ext4fs -l 128M -s $(BUILD_PATH)/out/$(PROJECT)/images/rootfs_sparse.ext4 $(BUILD_ROOT_DIR)/rootfs
    ```

  - **内核DTS ramdisk配置 **  (`kernel/linux/linux-5.15.73/arch/arm64/boot/dts/axera/AX650_card.dts`)

| 字段 | 说明                                                         | 示例                                                         |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| reg  | <起始地址高32位   起始地址低32位     大小高32位   大小低32位> | `<0x1 0x40000000 0x0 0x8000000>`<br />起始地址0x140000000,  大小 0x8000000 (128MB) |
| addr | <起始地址高32位   起始地址低32位>                            | `<0x1 0x40000000>`  起始地址0x140000000                      |
| size | <大小高32位   大小低32位>                                    | `<0x0 0x8000000>` 大小 0x8000000 (128MB)                     |

- **子卡固件rootfs的下载地址** (`tools/mkaxp/AX650X_card_pac.xml`)
  Base: ramdisk的地址

  ```
  <Img flag="1" name="ROOTFS" select="1">
  			<ID>ROOTFS</ID>
  			<Type>CODE</Type>
  			<Block>
  				<Base>0x140000000</Base>
  				<Size>0x0</Size>
  			</Block>
  			<File>rootfs.ext4</File>
  			<Auth algo="0" />
  			<Description>Download ROOTFS image file</Description>
  </Img>
  ```

- **Makefile** (`build/projects/AX650_card.mak`)
  - **OS_MEM**:  OS+ramdisk的总大小
  - **CMM_POOL_PARAM**： CMM的partiton分区名；flag（= 0）；起始地址；partition总大小。 其中起始地址 = LinuxOS + ramdisk的偏移地址



### 推荐配置

#### 4+4 8G容量

| Linux OS | ramdisk |  CMM   |
| :------: | :-----: | :----: |
|  1024MB  |  128MB  | 7040MB |

```
kernel/linux/linux-5.15.73/arch/arm64/boot/dts/axera/AX650_card.dts：
		ramdisk_mem@140000000 {
			compatible = "axera, ramdisk";
			reg = <0x1 0x40000000 0x0 0x8000000>;
			addr = <0x1 0x40000000>;
			size = <0x0 0x8000000>;
			no-map;
		};

build/projects/AX650_card.mak：
# OS:RAMDISK:CMM
OS_MEM         := mem=1152M
# cmm memory config
CMM_POOL_PARAM := anonymous,0,0x148000000,7040M

tools/mkaxp/AX650X_card_pac.xml：
		<Img flag="1" name="ROOTFS" select="1">
			<ID>ROOTFS</ID>
			<Type>CODE</Type>
			<Block>
				<Base>0x140000000</Base>
				<Size>0x0</Size>
			</Block>
			<File>rootfs.ext4</File>
			<Auth algo="0" />
			<Description>Download ROOTFS image file</Description>
		</Img>
```



#### 2+2 4G容量

| Linux OS | ramdisk |  CMM   |
| :------: | :-----: | :----: |
|  1024MB  |  128MB  | 2944MB |

```
kernel/linux/linux-5.15.73/arch/arm64/boot/dts/axera/AX650_card.dts：
		ramdisk_mem@140000000 {
			compatible = "axera, ramdisk";
			reg = <0x1 0x40000000 0x0 0x8000000>;
			addr = <0x1 0x40000000>;
			size = <0x0 0x8000000>;
			no-map;
		};

build/projects/AX650_card.mak：
# OS:RAMDISK:CMM
OS_MEM         := mem=1152M
# cmm memory config
CMM_POOL_PARAM := anonymous,0,0x148000000,2944M

tools/mkaxp/AX650X_card_pac.xml：
		<Img flag="1" name="ROOTFS" select="1">
			<ID>ROOTFS</ID>
			<Type>CODE</Type>
			<Block>
				<Base>0x140000000</Base>
				<Size>0x0</Size>
			</Block>
			<File>rootfs.ext4</File>
			<Auth algo="0" />
			<Description>Download ROOTFS image file</Description>
		</Img>
```



### 不同DDR物料的软件兼容方案

以下为同一个软件兼容不同的DDR物料（比如2+2和4+4 DDR）的设计方案说明。

:::{note}

- **以下方案中Linux OS的内存为SDK版本默认的1024MB，RAMDISK 128MB**。
- 示例添加了board id = 4和board id = 5两种硬件配置。

:::


(faq_hw_board_id)=
#### 硬件设计

- ADC通道连接**THM_VINS0**。
- board id = 1和2为AXERA SDK默认使用，分别对应AX650N demo和EVB开发板，建议board id从3开始。

![hw-board-id](../res/hw-board-id.png)

| board id | ADC DATA[9:0]   | R_Up(R21) | R_Down(R22) | 备注            |
| -------- | --------------- | --------- | ----------- | --------------- |
| 0        | 0x000 - 0x020   | NC        | 0           |                 |
| **1**    | **0x020~0x060** | **1.5K**  | **100**     | **AX650N demo** |
| **2**    | **0x060~0x0A0** | **1.4K**  | **200**     | **AX650N_EVB**  |
| 3        | 0x0A0~0x0E0     | 1.3K      | 301         |                 |
| 4        | 0x0E0~0x120     | 1.21K     | 402         |                 |
| 5        | 0x120~0x160     | 1.1K      | 511         |                 |
| 6        | 0x160~0x1A0     | 1K        | 604         |                 |
| 7        | 0x1A0~0x1E0     | 908       | 715         |                 |
| 8        | 0x1E0~0x220     | 806       | 806         |                 |
| 9        | 0x220~0x260     | 715       | 908         |                 |
| 10       | 0x260~0x2A0     | 604       | 1K          |                 |
| 11       | 0x2A0~0x2E0     | 511       | 1.1K        |                 |
| 12       | 0x2E0~0x320     | 402       | 1.21K       |                 |
| 13       | 0x320~0x360     | 301       | 1.3K        |                 |
| 14       | 0x360~0x3A0     | 200       | 1.4K        |                 |
| 15       | 0x3A0~0x3E0     | 100       | 1.5K        |                 |
| 16       | 0x3E0~0x3FF     | 0         | NC          |                 |



#### 软件设计

##### DDR和CMM容量配置

- ***build/projects/AX650_card_board.json*** 定义了DDR属性和CMM的容量配置，格式如下：

  ```json
  // Example：board id 4 & board id 5
  {
      "boards": [
          {
              "board_id": 4,
              "ddr_num": 2,
              "rank_num": 2,
              "lpdd4x": 1,
              "cmm": "anonymous,0,0x148000000,7040M"
          },
          {
              "board_id": 5,
              "ddr_num": 1,
              "rank_num": 2,
              "lpdd4x": 1,
              "cmm": "anonymous,0,0x148000000,3072M"
          }
      ]
  }
  ```

  | 字段     | 默认值                        | 描述                                     |
  | -------- | ----------------------------- | ---------------------------------------- |
  | board_id |                               | board id，必须配置，且board id不重复     |
  | cmm      | anonymous,0,0x148000000,3072M | CMM配置，参阅<06 - AX SYS API 文档.docx> |
  | ddr_num  | 2                             | DDR颗粒数量                              |
  | lpddr4x  | 1                             | 1：LPDDR4X  0：LPDDR                     |
  | rank_num | 2                             | DDR rank数量                             |

- **SPL**：在编译SPL时 ***boot/bl1/tools/load_board_config.py***脚本解析***build/projects/AX650_card_board.json*** 生***boot/bl1/driver/ddr/ddr_board_config.h***。SPL运行后将读取board id，根据***ddr_board_config.h***配置DDR。

- **rootfs**：在编译rootfs时，***rootfs/card/scripts/load_board_config.py*** 脚本解析***build/projects/AX650_card_board.json*** 生成***rootfs/card/soc/scripts/board_comm.conf。***启动时读取board id，根据***board_comm.conf***配置CMM。



##### UBOOT

添加board id:

- ***boot/uboot/u-boot-2020.04/arch/arm/include/asm/arch-axera/boot_mode.h***

  ```C
  typedef enum board_type {
      AX650A_Demo = 0,
      AX650N_Demo = 1,
      AX650A_EVB = 3,
      AX650N_EVB = 2,
      // 根据硬件设计添加或修改board id, Example:
      AX650N_CUSTOM_BOARD4 = 4,
      AX650N_CUSTOM_BOARD5 = 5,
      AX650N_PCIE = 7,
      AX650_BOARD_MAX = 8,
  } board_type_t;
  ```

- ***boot/uboot/u-boot-2020.04/arch/arm/mach-axera/ax650/board.c***

  ```C
  static const char * board_name[AX650_BOARD_MAX] = {
      [AX650A_Demo] = "AX650A_Demo",
      [AX650N_Demo] = "AX650N_Demo",
      [AX650A_EVB] = "AX650A_EVB",
      [AX650N_EVB] = "AX650N_EVB",
      // 添加或修改board name，Example:
      [AX650N_CUSTOM_BOARD4] = "AX650N_CUSTOM_BOARD4",
      [AX650N_CUSTOM_BOARD5] = "AX650N_CUSTOM_BOARD5",
      [AX650N_PCIE] = "AX650N_PCIE",
  };
  ```

- ***boot/uboot/u-boot-2020.04/board/axera/ax650_card/pinmux.c***

  ```C

  struct pinmux ax650A_pinmux_tbl[] = {
      [AX650A_Demo] =
          {ax650A_demo_pinmux,
           sizeof(ax650A_demo_pinmux) / sizeof(unsigned int)},
      [AX650N_Demo] =
          {ax650N_demo_pinmux,
           sizeof(ax650N_demo_pinmux) / sizeof(unsigned int)},
      [AX650A_EVB] =
          {ax650A_evb_pinmux,
           sizeof(ax650A_evb_pinmux) / sizeof(unsigned int)},
      [AX650N_EVB] =
          {ax650N_evb_pinmux,
           sizeof(ax650N_evb_pinmux) / sizeof(unsigned int)},

      // 添加pinmux table, table复用ax650N_demo_pinmux
      [AX650N_CUSTOM_BOARD4] =
         {ax650N_demo_pinmux,
          sizeof(ax650N_demo_pinmux) / sizeof(unsigned int)},
      [AX650N_CUSTOM_BOARD5] =
         {ax650N_demo_pinmux,
          sizeof(ax650N_demo_pinmux) / sizeof(unsigned int)},
  };

  int pinmux_init(void)
  {
      int index, i;
      int emmc_phy_flag = 0, sd_phy_flag = 0, sdio_phy_flag = 0, rtc_sys_flag = 0;
      index = get_board_id();
      /* 如果新增board id 大于8，此处要相应修改 */
      if (index < 0 || index > 8)
          return 0;
      ... ...
  }
  ```

- ***boot/uboot/u-boot-2020.04/arch/arm/mach-axera/ax650/ax650.c***

  ```C
  static int pcie_sata_mode_init(void)
  {
      u32 wdata, rdata;
      u32 sata0_spdmode = 0x2;
      u32 sata1_spdmode = 0x2;
      u32 sata2_spdmode = 0x2;
      u32 sata3_spdmode = 0x2;
      int ref_clk_en = 0;

  #ifdef PCIE_SATA_CFG_VIA_BOARDID
      u32 adc_data;
      board_type_t board_id = get_board_id();

      //for RD dailybuild test
      adc_read_boardid(2,&adc_data);
      switch (board_id) {
      case AX650N_Demo:
      case AX650N_CUSTOM_BOARD4:          // 新增Board的PCIe CTRL配置
      case AX650N_CUSTOM_BOARD5:          // 新增Board的PCIe CTRL配置
          pipe_pcs0_model_sel = 2;        // CTRL0 for PCIE EP
          pipe_pcs1_model_sel = 2;        // CTRL1 for PCIE RC
          sata0_spdmode = 0x1;
          sata1_spdmode = 0x1;
          sata2_spdmode = 0x1;
          sata3_spdmode = 0x1;
          break;
      ... ...
  }
  ```



##### KERNEL

- ***kernel/linux/linux-5.15.73/drivers/soc/axera/ax_hwinfo/ax_hwinfo.h***

  ```C
  typedef enum board_type {
      AX650A_Demo = 0,
      AX650N_Demo = 1,
      AX650A_EVB = 3,
      AX650N_EVB = 2,
      // 根据硬件设计添加或修改board id, Example:
      AX650N_CUSTOM_BOARD4 = 4,
      AX650N_CUSTOM_BOARD5 = 5,
      AX650N_PCIE = 7,
      AX650_BOARD_MAX = 8,
  } board_type_t;
  ```

- ***kernel/linux/linux-5.15.73/drivers/soc/axera/ax_hwinfo/ax_hwinfo.c***

  ```C
  static const char *ax650x_board_id_to_board_name(int id)
  {
      static const char *board_name[AX650_BOARD_MAX] = {
          [AX650A_Demo] = "AX650A_Demo",
          [AX650N_Demo] = "AX650N_Demo",
          [AX650A_EVB] = "AX650A_EVB",
          [AX650N_EVB] = "AX650N_EVB",
          // 添加或修改board name，Example:
          [AX650N_CUSTOM_BOARD4] = "AX650N_CUSTOM_BOARD4",
          [AX650N_CUSTOM_BOARD5] = "AX650N_CUSTOM_BOARD5",
          [AX650N_PCIE] = "AX650N_PCIE",
      };

      if (AX650C_CHIP == ax_get_chip_type()) {
          board_name[AX650N_Demo] = "AX650C_Demo";
          board_name[AX650N_PCIE] = "AX650C_PCIE";
      }

      if (id >= 0 && id < AX650_BOARD_MAX) {
          return board_name[id];
      } else {
          return "Unknow board id";
      }
  }
  ```



## 硬件设计

### board id

[不同DDR物料的软件兼容方案](#faq_hw_board_id)



### 调速风扇

推荐：**PWM17** 1.8V/3.3V



### 心跳灯

推荐：**GPIO1_A14**
