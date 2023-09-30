# 实战部分一：获取模组源代码

## ⚠警告：此教程对标 1.3.0+ 版本

首先，获取要汉化的模组源代码，是用来提取要汉化的硬编码的前提，提取的章节在下一章“[定位目标类](https://github.com/3093FengMing/VaultPatcher/wiki/zh_cn_locate)”中讲。

## 提取源代码所需工具及环境

* 反编译工具：IDEA 的 `java-decompiler`(推荐) 或 [jadx](https://github.com/skylot/jadx)（jadx不会再这里教，自己看资料用，[教程链接](https://blog.csdn.net/weixin_39142112/article/details/80356244)）


* 环境：`JDK17`或`java8`（并配置[JAVAHOME](https://blog.csdn.net/MrsHorse/article/details/82695353)）

## java-decompiler 反编译

在选择好汉化硬编码的模组后，你要三件事：

:one: 获取这个模组.jar的目录地址

:two: 下载一个java-decompiler（[下载链接](https://www.123pan.com/s/MMQ9-1tnzv.html)，密码：vpvp），然后获取存放目录地址

:three: 提前创建好一个存放内容的文件夹，复制目录地址

PS：这里的 java-decompiler 有一个简易汉化版本，可在VP交流群中下载，用其他软件反编译汉化的（

调用它来为你反编译`模组.jar`文件，需要你写一个`XXX.bat`文件（文件**编码必须是**`ANSI`），模板及示范如下：

```batch
java -cp "<java-decompiler.jar的地址>" org.jetbrains.java.decompiler.main.decompiler.ConsoleDecompiler -dgs=true "<模组.jar的地址>" "<输出文件夹地址>"
java -cp "D:\java-decompiler\lib\java-decompiler.jar" org.jetbrains.java.decompiler.main.decompiler.ConsoleDecompiler -dgs=true "D:\.gz\Minecraft\DawnCraft-Tweaks-1.18.2-1.2.1i.jar" "D:\.gz\Minecraft\jd-output"
```

运行完毕后，你的输出文件夹里会多一个jar文件，打开里面会发现，原来的`.class`后缀文件现在被反编译为`.java`后缀文件，这就是反编译的结果了，`.java`是明文存储的状态

最后，把它解压出来，同时复制文件夹目录地址，备用

此外，选择jadx软件或其他的反编译软件，只要能看到源代码的地步就算可以了