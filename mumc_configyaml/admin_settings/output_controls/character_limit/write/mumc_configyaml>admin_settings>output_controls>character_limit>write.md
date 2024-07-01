* __Parent__
  * [character_limit](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-output_controls-character_limit)
-------------
* __Description__
```yaml
admin_settings:
  output_controls:
    character_limit:
      write: integer
```
* ```write``` : control the number of character fed to the write() function
* When there is a large number of characters to write to a file; MUMC may appear to lag
  * In reality MUMC is waiting for the write() function and the OS to finish writing the requested characters to a file
  * The larger the number of characters, the longer the lag (e.g. writing millions of characters at once)
* The ```write``` **character_limit** will allow any media_items with long or repetitive data to write without noticeable lag
* ALL characters are written to a file regardless of this value
* **1-730500** - Maximum number of characters written to a file at the same time
* **-1** - Disable writing to a file (**THIS WILL OVERRIDE** `DEBUG:`)

-------------
Example:
```yaml
write: 128
```