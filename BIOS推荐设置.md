> 首先把BIOS语言设置为英文, 因为中文的BIOS会将下面的一些名词翻译成中文, 然后你可能会找不到.

> 其次, 将BIOS升级为最新版

> 再次, 将BIOS恢复默认出厂设置

1. **CFG Lock** 必须关闭

    - 如果找不到选项, 则必须将Clover的config.plist的 `Kernel and Kext Patches` 的 **KernelPM** 勾选

1. **Execute Disable Bit** 必须开启

1. **Legacy USB** 开启

1. **XHCI Hand-off** 开启

1. **EHCI Hand-off** 开启

1. **VT-x** 开启

1. **VT-d** 开启

1. **CSM** 关闭 

1. SATA 设置, 开启 **AHCI**

1. **Serial Ports** 关闭

1. **Super IO** 下面的选项全部关闭

1. **Fast Boot** 关闭

1. **Secure Boot** 关闭

> 为了更快找到以上选项, 建议去主板官网下载英文的PDF的说明书, 搜索说明书, 快速定位.

