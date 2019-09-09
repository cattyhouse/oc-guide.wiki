# 如何 debug macOS

## 检查kext

```bash
sudo kextstat | grep -v com.apple
# grep -v 表示排除, 此处排除了 macOS 自带的 kext, 所以可以看到第三方的kext
# 这些kext有可能是从 Clover 的 Other 文件夹加载的
# 也有可能是被安装到了 LE (/Library/Extensions/) 或者 SLE (/System/Library/Extensions/)
# 此处也可以看到 kext 版本, 与 github 上的 [原作者的版本](https://github.com/acidanthera/bugtracker)做比较, 能知道是否有必要更新一下.
# InfoPlist patch 的 kext 不会显示在这里, 比如 Hackintool 生成的 USBports.kext

sudo kextcache -i /
# 重建缓存, 如果输出是一行 KernelCache ID, 表示 LE SLE 没有第三方 kext
# 如果输出多行, 且有 Signature 未签名的提示, 说明 LE 或者 SLE 里面有第三方 kext, 或者 macOS 自带的 kext 被修改过.
# 这样可以区分哪些 kext 是在 Clover 的 Other 文件夹, 哪些在 LE , SLE.
# 如果 LE SLE Other 里面有同名的 kext, Other里面的 kext 默认不会加载, 所以建议所有第三方 kext 都放到 Other
```
## 更新kext

- 如果 kext 是在 Other, 直接覆盖重启就可以生效
- 如果 kext 是安装在 LE SLE, 建议**移动**到 Other 然后重建缓存.
- 如果删除 LE SLE 的 kext, 也需要重建缓存.

## 声卡问题

- 不要修改 macOS 自带的kext, 具体请看 **检查kext** 部分, 如果已经被修改了, 需要还原.
- 建议用**启动参数** `alcid=声卡id` 的方式驱动声卡, 不建议用 Clover 的 Audio Inject. [参考](https://github.com/acidanthera/AppleALC/wiki/Installation-and-usage)
- 最好的还是采用 Device Properties 的方式设置 id, [gfxutil](https://github.com/acidanthera/gfxutil) -f HDEF 可以打印出声卡设备的路径.
