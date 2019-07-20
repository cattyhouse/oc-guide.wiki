# OpenCore ACPI Patch Count and Skip 举例

> 这个功能可以达到 `Clover` 的 `Tgtbridge` 的效果, 甚至更好. 比如我想要把Wi1.Fi所在的 `RP12` 的 `PXSX` 改名为 `ARPT`

1. 用MaciASL打开系统的DSDT
1. 搜索PXSX, 总计 549个结果, Holy Shit! 但是别慌
1. 我们找第一个PXSX,发现在RP01下面, 第二个也在RP01下面
1. 继续往下搜, 我们发现每个RPxx包含2个PXSX, 那么到RP12里面就是第23和第24个PXSX
1. 我的目的是把第23和第24个PXSX改名为ARPT, 这时候OpenCore的Skip和Count就能派上用场了
1. 所以我需要Skip = 22, Count = 2, 什么意思呢? Skip (跳过) 前面22个搜索结果, 对接下来的2个搜索结果做改名. 
1. 在写之前我们先把关键字的HEX准备好, 我们用TEXT to HEX 转换得到:
1. PXSX = 50 58 53 58  , ARPT = 41 52 50 54 , DSDT = 44 53 44 54
1. 用PlistEdit Pro 或者 Xcode 打开 OpenCore 的 config.plist, 作如下填写

    ![skipcount](pic/skipcount.png)