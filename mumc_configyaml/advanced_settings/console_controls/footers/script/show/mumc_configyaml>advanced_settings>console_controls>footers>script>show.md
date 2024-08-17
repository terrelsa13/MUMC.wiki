* __Parent__:
  * [script](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-console_controls-footers-script)
-------------
* __Description__
```yaml
advanced_settings:
  console_controls:
    footers:
      script:
        show: boolean
```
* Suppress or ```show``` the different **console script footer** outputs.
* Anytime something is printed to the **console** the script has to wait for the print to finish.
* The more being printed to **console**, the _slower_ the script will run.
  * The categories with the most data printing to **console** are:
    * **advanced_settings > console_control > media_type > keep**
    * **advanced_settings > console_control > media_type > delete**
  * ```false``` - Do not print this output type to the **console**
  * ```true``` - Print this output type to the **console**

-------------
Example:
```yaml
show: true
```