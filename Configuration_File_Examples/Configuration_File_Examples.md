# `mumc_config.yaml`
* There are serveral configuration variables that can be used to customize MUMC to run exactly the way you want it to.
* The configuration file holding these variables can be in any of these locations:
   1. `../MUMC/config/mumc_config.yml`
   2. `../MUMC/config/mumc_config.yaml`
   3. When using the [command line argument](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments) `-c '/path/to/your/config.yaml'`
   4. When using Docker `-v '/path/to/your/config.yaml:/usr/src/app/config/mumc_config.yaml'`
* MUMC [v5.8.0-beta](https://github.com/terrelsa13/MUMC/releases) and later no longer require having EVERY configuration variable in the `mumc_config.yaml`.
   * Moving forward MUMC will allow a subset of configuration variables.
   * Additional configuration variables can be added individually.
   * Any missing configuration variables will assume their default value.
   * Setting `DEBUG: 1` will print the full config as MUMC uses it, at the top of the debug file.

   ## Minimum Configuration Example
   * [See Minimum `mumc_config.yaml` Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Minimum_Configuration_File_Example)

   ## Full Configuration Example
   * [See Full `mumc_config.yaml` Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Full_Configuration_File_Example)

   ## General Configuration Examples
   * basic_settings > [filter_statements](https://github.com/terrelsa13/MUMC/wiki/Basic_Filter_Statement_Examples)
   * basic_settings > [filter_tags](https://github.com/terrelsa13/MUMC/wiki/Basic_Filter_Tag_Examples)

   ####

   * advanced_settings > [filter_statements](https://github.com/terrelsa13/MUMC/wiki/Advanced_Filter_Statement_Examples)
   * advanced_settings > [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/Advanced_Behavioral_Statement_Examples)
   * advanced_settings > [blacktags](https://github.com/terrelsa13/MUMC/wiki/Advanced_Blacktag_Examples)
   * advanced_settings > [whitetags](https://github.com/terrelsa13/MUMC/wiki/Advanced_Whitetag_Examples)
   * advanced_settings > [behavioral_tags](https://github.com/terrelsa13/MUMC/wiki/Advanced_Behavioral_Tag_Examples)

###
[Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) - See what each configuration option does and how to use them.

###
[Check Out Additional Information About MUMC](https://github.com/terrelsa13/MUMC/wiki/Additional_Information)