* __Parent__:
  * [created]()
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        behavioral_control: boolean
```
* Behavioral Control : Determine if [conditional_behaviors]() apply to media_items meeting the [filter_statement]().
  * False - [media_items]() meeting the [filter_statement]() will be deleted regardless of the [conditional_behaviors]()
  * True - [media_items]() meeting the [filter_statement]() will also have to meet the [conditional_behaviors]() 

-------------
Example:
```yaml
behavioral_control: true
```