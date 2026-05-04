# Why you need this mod?

You may encountered some situations like--I've already replaced/added the language file or used localization mod. However, some texts are still remain the same.

That's because those text is different from the common texts that is written in .lang/.json file, which can be translated easily. Those texts are 'Hard Coded', which means they are embedded in the code of the program rather than getting from external sources or generating during the runtime.

VaultPatcher(hereafter referred as VP) is made for this. VP can replace those hard-coded texts through relatively simple json file. It can also let you patch the mod with .class file directly but externally(avoid modifying the mod itself).

# Supported Version

For json file replacing, VP has two modes: ASM(Default) and Dynamic. We will talk about them later. Now, you only need to know:

| |ASM & Class Patch|Dynamic|
|-|-----------------|-------|
|Forge|1.6+|1.17+|
|Fabric|Sync with the loader|Sync with the loader|
|Quilt|Sync with the loader|Sync with the loader|
|NeoForge|Sync with the loader|Sync with the loader|

# Getting Start

When VP runs for the first time, it registers `config.json` under `config/vaultpatcher_asm` as the VP configuration file and creates a `vaultpatcher` folder in the Minecraft root directory.

`vaultpatcher\cache` is used to store cache files;

`vaultpatcher\i18n` is used to store i18n language files;

`vaultpatcher\modules` is used to store json module files;

`vaultpatcher\patch` is used to store class patches;

`vaultpatcher\plugins` is used to store plugins;
<br><br><br>
If you are a player who only want to use json modules or class patches made by others, then turn to _Tutorial for Common Players_.

If you are a translator, a modpack developer or a player want to do some work, then turn to _Tutorial for Translators_.

