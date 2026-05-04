As a common player, when you receive json modules, you need to put them into `vaultpatcher\modules` and add it's name(without extension name) to the array "modules" in the `config.json` or turn on the load_all_modules option(then the array will be ignored and VP will try to load every modules in that folder):

{

  "modules": ["example1","example2"], <--[HERE]

  "default_language": "en_us",

  "class_patch": false,

  "load_all_modules": true, <--[OR HERE]

  "debug_mode": {

    "is_enable": true,

    "output_mode": 0,

    "output_node_debug": false,

    "pairs_hide_limit": 7,

    "export_class": false,

    "use_cache": true

  }

}

When you receive class files, you need to turn on the "class_patch" option and run your game again to generate `vaultpatcher\patch` folder:

{

  "modules": ["example1","example2"],

  "default_language": "en_us",

  "class_patch": false, <--[HERE]

  "load_all_modules": true, 

  "debug_mode": {

    "is_enable": true,

    "output_mode": 0,

    "output_node_debug": false,

    "pairs_hide_limit": 7,

    "export_class": false,

    "use_cache": true

  }

}

Then, you need to put the **whole file path structure** in `vaultpatcher\patch` folder (like `com\s\example\aaa.class`).