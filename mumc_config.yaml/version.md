```yaml
version: string
```
Version number of the script the configuration file was last modified with.
* The version number is used to:
  * Checking the version of the configuration is compatible with the version of the script
  * When possible, if new configuration options are added to the configuration, the version number is updated to match the script
* When a configuration version number is not compatible with the script:
  * A message is printed to the console
  * The script immediately exits
* When new configuration options are added to the script:
  * A message is printed to the console
  * The configuration file is updated with default values for the new configuration options
  * The script continues to execute normally

Example:
```yaml
version: 5.0.0
```