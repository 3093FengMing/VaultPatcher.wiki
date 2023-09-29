# 路径
上文提到，VP是通过简单的`json`文件作为接口来实现替换的。VP的所有可配置内容都是通过`json`实现的，所以在编写第一个配置之前，请务必了解并熟练运用json。

参见[菜鸟教程](https://www.runoob.com/json/json-tutorial.html)

在游戏根目录下，你可以看见`config`文件夹，这是Fabric和Forge共有的，大部分模组的配置文件都存放在其中，VP也不例外。

VP的配置文件的路径位于`.\config\vaultpatcher_asm`下，在第一次启动游戏时，即该目录不存在或为空时，VP会在里面自动生成两个json文件。这两个json文件分别为`config.json`和`example.json`，关于`config.json`请见[配置文件](https://github.com/3093FengMing/VaultPatcher/wiki/zh_cn_configs)，关于`example.json`请见[补丁文件（模块）](https://github.com/3093FengMing/VaultPatcher/wiki/zh_cn_patch)。

两者都是json文件，请不要重命名`config.json`文件！