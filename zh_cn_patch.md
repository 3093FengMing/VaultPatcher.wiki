# 模块文件

模块又被称为补丁，下文统称模块。

模块文件是一个数组，数组中包含若干的对象。

第一个对象是且仅是[补丁信息](#补丁信息)。剩下的则是[翻译信息](#翻译信息)

## 补丁信息（PatchInfo）

补丁信息，用于描述该补丁的详细信息。

其中有5个键值，如下所示：

* `name`，字符串，代表该补丁的名称。
* `desc`，字符串，代表该补丁的描述信息。
* `authors`，字符串，代表编写该补丁的作者。
* `mods`，字符串，代表该补丁应该是应用于哪个模组上的。
* `dynamic`，布尔型，代表该补丁是否为动态替换，`true`为是，`false`为不是。如果一个补丁是动态替换，那么它在获取替换后的值时是遍历键值对数组，而不是直接从`原值`映射到`替换后的值`，这是为了半匹配服务的。
* `i18n`，布尔型，代表该模块是否要使用i18n服务，该服务会对存入的值根据所选语言替换为对应的值。

## 翻译信息（TranslationInfo）

翻译信息包含如下内容

* `pairs`，数组，代表该翻译信息的键值对数组。（必选）

    本质上是一个`Map`。数组中可以有若个键值对，每个键值对包含`key`和`value`两个键，分别代表`原值`和`替换后的值`，在替换时从`key`映射到`value`。

    对于每个`value`，如果该补丁是动态替换，并且`value`的首字母是`@`，那么该键值对会自动优化为**半匹配键值对**，会替换整个字符串中与`value`的值相匹配的**那部分**内容；如果`value`的首字母不是`@`，则该键值对属于**全匹配键值对**，如果整个字符串与`value`的值相匹配，则进行替换。

    对于半匹配键值对，VP会从其中找到符合条件的键值对，将与`key`匹配的部分字符串替换为`value`（不含首字母`@`）；对于全匹配键值对，直接将与`key`匹配的整个字符串替换为`value`。如果要表示首字母为`@`的`value`，那么请写成`@@`的形式。

    PS：如果你的`pairs`仅有一个键值对，那么你可以不需要使用`pairs`，转而变为`key`和`value`。如下面示范的第二个"target_class"所在位置

* `target_class`，对象，代表该翻译信息的目标类，包含4个键：（必选）

    1. `name`代表将被替换的文本所在的类的类名。（在`ASM`模式下**必填**，否则替换不会生效；在`动态替换`模式下，那么它可以被省略，但要有一个空的`target_class`。）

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

    4. `ordinal`代表此替换操作的**操作序数**，操作序数是该指令在方法体所有指令的索引，例如第一条指令为1，第二条指令为2，具体数值可使用debug输出查看。与当前指令不匹配的，VP不会替换，最大限度的缩小替换范围。（仅`ASM`模式，可选）
    
    对于多个`target_class`中需要用的同一个`pairs`的情况，可以转而使用`target_classes`。该值是一个数组，包含若干个`target_class`对象，每个`target_class`对象都会对应到该`pairs`。

   注意：对于同一个类被多个翻译信息引用的情况，只有**最后被加载的翻译信息**会生效。

Ps：此外，它们还有自己的首字母缩写名，分别为`key`->`k`、`value`->`v`、`target_class`->`t`、`name`->`n`、`method`->`m`、`local`->`l`、`pairs`->`p`、`target_glasses`->`s`、`ordinal`->`o`，这样你可以缩小文件的大小，VP一样可以读取它们。

## 示例

下面是一个示例补丁文件：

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
