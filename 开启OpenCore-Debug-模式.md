- 使用debug版本的 opencore.efi, bootx64.efi 以及其他的debug版的 efi

    - 参数设置 (Number)
        ````
        Target=67 (0x1 + 0x2 + 0x40 的hex转换)
        DisplayLevel=2147483714 (0x00000002 + 0x00000040 0x80000000 的hex转换)
        HaltLevel=2147483648 (0x80000000 的hex转换)
        ````
    - hex的意思参考opencore的doc.