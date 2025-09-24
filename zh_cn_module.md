# 模块文件

模块文件是一个数组，数组中包含若干的对象。

第一个对象是且仅是[模块信息](#模块信息)。剩下的则是[翻译信息](#翻译信息)。

PS：**在1.4.5+2及以后的版本中，该格式被修改且不会兼容旧版！**
本文会以`\*`标识1.4.5+2更新的内容，以`(已过期)`标识旧版内容。

对于新版格式，你可以使用[M3MEMonster](https://github.com/M3MEMonster)编写的[格式转换器](https://gist.github.com/M3MEMonster/8bec22c78a14f640d48a50a8d1b3a38c)来进行快速地转换。

## 模块信息（ModuleInfo）

模块信息，用于描述该模块的详细信息。

其中有5个键值，如下所示：

* `name`，字符串，代表该模块的名称。
* `desc`，字符串，代表该模块的描述信息。
* `authors`，字符串，代表编写该模块的作者。
* `mods`，字符串，代表该模块应该是应用于哪个模组上的。
* `dynamic`，布尔型，代表该模块是否为动态替换，`true`为是，`false`为不是。如果一个模块是动态替换，那么它在获取替换后的值时是遍历键值对数组，而不是直接从`原值`映射到`替换后的值`，这是为了半匹配服务的。
* `i18n`，布尔型，代表该模块是否要使用i18n服务，该服务会对存入的值根据所选语言替换为对应的值。

## 翻译信息（TranslationInfo）

翻译信息包含如下内容

* `pairs`，数组，代表该翻译信息的键值对数组。（必选）

  本质上是一个`Map`。数组中可以有若个键值对，每个键值对包含`key`和`value`两个键，分别代表`原值`和`替换后的值`，在替换时从`key`映射到`value`。

  对于每个`value`的值，如果该模块是`动态替换`，并且`value`的首字母是`@`，那么该键值对会自动优化为**半匹配键值对**，会替换整个字符串中与`value`的值相匹配的**那部分**内容；如果`value`的首字母不是`@`，则该键值对属于**全匹配键值对**，如果整个字符串与`value`的值相匹配，则进行替换。

  * 对于半匹配键值对，VP会从其中找到符合条件的键值对，将与`key`匹配的部分字符串替换为`value`（不含首字母`@`）
  * 对于全匹配键值对，直接将与`key`匹配的整个字符串替换为`value`。如果要表示首字母为`@`的`value`，那么请写成`@@`的形式。

  _(已过期)_ PS：如果你的`pairs`仅有一个键值对，那么你可以不需要使用`pairs`，转而变为`key`和`value`。如下面示范的第二个"target_class"所在位置。

* `target_class`，数组，代表该翻译信息的目标类。（必选）

  * 只填写类名称，不论在`ASM`模式还是`动态替换`模式下都必须存在。
  * 作为数组，可以填写多个类名，替换时会在这些类中进行替换。
    如果在其它翻译信息中有重复存在的类名，则该类会被替换两次。

* `info`，对象，辅助定位类中的内容，与旧版的`target_class`类似。（可选）

  1. `method`代表将被替换的文本所在的方法，如果是字段，那么请忽略它。VP不考虑方法重载的问题，只要是与该值相等的方法名均会进行替换。（可选）
  2. `local`代表将要被替换的文本是哪个方法的返回值或局部变量的名称，这适用于一些仅在运行时得知具体值的场景下，形如`FT`。（仅`ASM`模式，可选）

     下面列出`F`的所有取值。
     * `M`：替换调用一个方法的返回值，`T`是将要替换的方法的名称。

       例子：`local`为`MdoSomething`，那么相当于`name.doSomething(); -> vp_replace(name.doSomething());`。
     * `V`：在一个变量读写时替换，`T`是将要替换该方法体内局部变量（包括实参）的名称。

       例子：`local`为`VaHCS`，那么相当于`this.name = aHCS; -> this.name = vp_replace(aHCS);`、`aHCS = anotherName; -> aHCS = vp_replace(anotherName);`

       _PS: `HCS`即`Hardcoded String`_

     * `G`/`F`：在一个全局变量（字段）读写时替换，`T`是将要替换是全局变量（字段）的名称。

       与`V`一致。

     * `R`：替换该方法的返回值，`T`是将要替换的方法的名称。

       例子：`local`为`RmethodName`，那么相当于在`methodName`这个方法中进行替换：`return var; -> return vp_replace(var);`。
  3. `ordinal`代表要替换的指令在方法体所有指令中的索引，以1开始，具体数值可使用debug输出查看。
     与当前指令不匹配的，VP不会替换，最大限度的缩小替换范围。（仅`ASM`模式，可选）
     关于`ordinal`，新版中允许两种类型的输入：范围、整数
     * 范围：形如`[A-B]`的字符串，其中`A`为起始指令索引（包含），`B`为结束指令索引（包含），如果`B`为`e`则为最后一条指令的索引。VP会尝试替换该范围内的所有指令。
       例如，`[0-e]`相当于尝试替换全部指令，`[30-93]`相当于尝试替换第30到第93条指令，`[42-e]`相当于替换从第42到最后一条指令。
     * 整数：精确包含该操作的索引，例如输入`24`，那么只会尝试替换第24条指令。

<details>
<summary>(已过期)部分旧版内容</summary>
以下为旧版内容。
* `target_class`，对象，代表该翻译信息的目标类，包含4个键：（必选）

  1. `name`代表将被替换的文本所在的类的类名。（在`ASM`模式下**必填**，否则替换不会生效；在`动态替换`模式下，那么它可以被省略，但至少要有一个空的`target_class`）
  2. `method`代表将被替换的文本所在的方法，如果是字段，那么请忽略它。VP不考虑方法重载的问题，只要是与该值相等的方法名均会进行替换。（可选）
  3. `local`代表将要被替换的文本是哪个方法的返回值或局部变量的名称，这适用于一些仅在运行时得知具体值的场景下，以`标志+目标`为填写标准。（仅`ASM`模式，可选）

     * 方法调用：如果`标志`为`M`，那么`目标`是将要替换的方法的名称。

       代码逻辑：替换一个方法的返回值，`name.method(); -> vp_replace(name.method());`。
     * 局部变量：如果`标志`为`V`，那么`目标`是将要替换该方法体内局部变量（局部变量包括实参）的名称。

       代码逻辑：在写入与读取前替换，`this.name = lname; -> this.name = vp_replace(lname);`、`lname = anotherName; -> lname = vp_replace(anotherName);`
     * 方法返回：如果`标志`为`R`，那么`目标`是将要替换的方法的名称。

       代码逻辑：替换该方法体内的返回值，`return var; -> return vp_replace(var);`。
     * 全局变量：如果`标志`为`G`，那么`目标`是将要替换是字段的名称。

       代码逻辑：与`标志`为`V`相同。

     ```mermaid
     flowchart TD
         A["局部变量输入"] --> B{"标志"}
         B -->|"V"| C["局部变量模式"]
         B -->|"M"| D["方法返回模式"]
         B -->|"R"| E["调用返回模式"]
         B -->|"G"| F["全局变量模式"]

         C --> H["定位局部变量"]
         D --> I["定位方法返回值"]
         E --> J["定位方法调用返回结果"]
         F --> K["定位全局/字段变量"]
     ```

     <details>
     <summary>PS.关于`R`和`M`的区别：</summary>

     ```java
     public String renderUI() {
         // "M"模式的目标是该方法的返回值
         return getMessage();  // "R"模式将针对getMessage()的返回值
     }

     private String getMessage() {  
         return "Welcome to the game!";  
     }
     ```

     选择取决于您需要在代码流中的哪个位置拦截字符串：

     1. 在以下情况下使用 “R” (`"local": "RgetMessage"`)：
        * 您想要翻译的字符串由目标方法中调用的方法返回
        * 您知道返回要翻译的字符串的方法的名称
        * 您需要在调用方法使用字符串之前对其进行拦截
     2. 在以下情况下使用 “M” (`"local": "MrenderUI"`)：
        * 您要翻译的字符串是目标方法的最终返回值
        * 您想将方法返回的内容翻译给调用者
        * 您需要在字符串离开方法时对其进行拦截

     </details>
  4. `ordinal`代表此替换操作的**操作序数**，操作序数是该指令在方法体所有指令的索引，例如第一条指令为1，第二条指令为2，具体数值可使用debug输出查看。与当前指令不匹配的，VP不会替换，最大限度的缩小替换范围。（仅`ASM`模式，可选）

  对于多个`target_class`中需要用的同一个`pairs`的情况，可以转而使用`target_classes`。该值是一个数组，包含若干个`target_class`对象，每个`target_class`对象都会对应到该`pairs`。

</details>

  _(已过期)_ 此外，它们还有自己的首字母缩写名，分别为`key`->`k`、`value`->`v`、`target_class`->`t`、`name`->`n`、`method`->`m`、`local`->`l`、`pairs`->`p`、`target_glasses`->`s`、`ordinal`->`o`，这样你可以缩小文件的大小，VP一样可以读取它们。

  此外，它们还有自己的首字母缩写名，分别为`target_class`/`target_glasses`->`t`/`s`、`method`->`m`、`local`->`l`、`ordinal`->`o`，这样你可以缩小文件的大小，VP一样可以读取它们。

## 示例

下面是一个示例模块文件：

```json
[
    {
        "authors": "ME",
        "name": "My Name",
        "desc": "My Description",
        "mods": "My Target Mods",
        "dynamic": false,
        "i18n": false
    },
    {
        "target_class": ["com.example.mod.SomethingClass"],
        "info": {
            "method": "doSomething"
            "local": "Vname",
            "ordinal": 209
        },
        "pairs": [
            {
                "key":"Original Text",
                "value":"Modified Text"
            }
        ]
    }
]
```

<details>
<summary>(已过期)</summary>

```json
[
  {
    "authors": "我",
    "name": "汉化包",
    "desc": "只是汉化而已",
    "mods": "XXXX",
    "dynamic": false
  },
  {
    "target_class": {
      "name": "com.robertx22.age_of_exile.vanilla_mc.items.misc.RarityStoneItem",
      "method": ""
    },
    "pairs": [
      {
        "key": " durability.",
        "value": "点耐久。"
      }
    ]
  },
  {
    "target_class": {
      "name": "com.robertx22.age_of_exile.uncommon.utilityclasses.TooltipUtils",
      "method": ""
    },
    "key": "[Drag onto gear to use]",
    "value": "[放在装备上以使用]"
  },
  {
    "target_class": {
      "name": "iskallia.vault.gear.VaultGearRarity",
      "method": "getDisplayName",
      "local": "Mcapitalize"
    },
    "pairs": [
      {
        "key": "Scrappy",
        "value": "破烂"
      },
      {
        "key": "Common",
        "value": "普通"
      },
      {
        "key": "Rare",
        "value": "稀有"
      }
    ]
  },
  {
    "target_classes": [
      {
        "name": "com.example.mod.SomethingClass",
        "method": "doSomething",
        "local": "Lsomething",
        "ordinal": 209
      },
      {
        "name": "com.example.mod.AnotherClass",
        "method": "doAnotherSomething",
        "local": "LAnothersomething",
        "ordinal": 222
      }
    ],
    "pairs": [
      {
        "key": "xxx",
        "value": "xxx"
      }
    ]
  }
]
```

</details>
