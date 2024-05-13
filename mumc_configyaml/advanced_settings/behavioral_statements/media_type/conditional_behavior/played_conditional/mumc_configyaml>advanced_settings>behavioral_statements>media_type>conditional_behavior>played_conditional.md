* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        played_conditional: string
```
* ```played_conditional``` : Specify how monitored users must satisfy the played **filter_statement** and/or the created **filter_statement**.
  * **all_all** - Every monitored user(s) must satisfy the **count** and **count equality** of both the played **filter_statement** and the created **filter_statement**
  * **any_any** - One or more monitored user(s) must satisfy the **count** and **count equality** of either the played **filter_statement** or the created **filter_statement**
  * **all_any** - Every monitored user(s) must satisfy the **count** and **count equality** of either the played **filter_statement** or the created **filter_statement**
  * **any_all** - One or more monitored user(s) must satisfy the **count** and **count equality** of both the played **filter_statement** and the created **filter_statement**
  * **all_played** - Every monitored user(s) must satisfy the **count** and **count equality** of the played **filter_statement**
  * **any_played** - One or more monitored user(s) must satisfy the **count** and **count equality** of the played **filter_statement**
  * **all_created** - Every monitored user(s) must satisfy the **count** and **count equality** of the created **filter_statement**
  * **any_created** - One or more monitored user(s) must satisfy the **count** and **count equality** of the created **filter_statement**
  * **ignore** - Ignore if monitored user(s) satisfy the **count** and **count equality** of both the played **filter_statement** and the created **filter_statement**

-------------
Example:
```yaml
played_conditional: any_any
```
```yaml
played_conditional: all_played
```
```yaml
played_conditional: ignore
```