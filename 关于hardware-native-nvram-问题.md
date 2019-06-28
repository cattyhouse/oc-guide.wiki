现在已经可以从最新的udk来编译 VariableRuntimeDxe.efi 并用于OpenCore了, 解决没有hardware/native nvram主板的一系列问题

```sh
git clone https://github.com/acidanthera/audk UDK
cd UDK
source edksetup.sh
make -C BaseTools
build -a X64 -b RELEASE -t XCODE5 -p MdeModulePkg/MdeModulePkg.dsc -m MdeModulePkg/Universal/Variable/RuntimeDxe/VariableRuntimeDxe.inf --pcd=PcdEmuVariableNvModeEnable=1
cp Build/MdeModule/RELEASE_XCODE5/X64/VariableRuntimeDxe.efi ~/Desktop/
```
- 复制 VariableRuntimeDxe.efi 到EFI/OC/Drivers/
- 然后在config.plist里面的UEFI/Drivers/加入VariableRuntimeDxe.efi
- Asrock B360M-HDV 测试完美.