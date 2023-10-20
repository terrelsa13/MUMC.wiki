* __Parent__:
  * [background]()
-------------
* __Description__
```yaml
advanced_settings:
  console_controls:
    media_type:
      post_processing:
        formatting:
          background:
            color: string
```
* Format the console post processing [media_type]() output background color.
* Available colos are:
  * 'black'
  * 'red'
  * 'green'
  * 'yellow'
  * 'blue'
  * 'magenta'
  * 'cyan'
  * 'white'
  * 'bright black' - Must be supported by your command line utility
  * 'bright red' - Must be supported by your command line utility
  * 'bright green' - Must be supported by your command line utility
  * 'bright yellow' - Must be supported by your command line utility
  * 'bright blue' - Must be supported by your command line utility
  * 'bright magenta' - Must be supported by your command line utility
  * 'bright cyan' - Must be supported by your command line utility
  * 'bright white' - Must be supported by your command line utility
  * 'default' - As defined by your command line utility
  * '' - No formatting is used

-------------
Example:
```yaml
color: 'black'
```
Example:
```yaml
color: 'green'
```
Example:
```yaml
color: ''
```