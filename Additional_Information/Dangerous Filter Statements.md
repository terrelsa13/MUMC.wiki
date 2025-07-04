## The Dangers Of Ill-Thought-Out `filter_statements`.

* You are **SOLEY RESPONSIBLE** if you misconfigure your filter_statements and delete large portions of your library.

* It is HIGHLY recommended to backup all of your media.

* It is HIGHLY recommended to keep ```REMOVE_FILES: false``` until you are certain MUMC is configured exactly as you want it to be.

-------------

#### !!!DANGEROUS filter_statement Examples Below; BEWARE!!!

* What you **_NEVER_** want to do is to set the ```condition_days:``` for a _created_ filter_statement to a low value.

* Doing this **WILL delete MOST if not ALL** of your library.

-------------

##### Never do this unless you are 1000% confident it is doing exactly what you expect:

* Find movies **created** at least **0** days ago...
  ```
  basic_settings:
    filter_statements:
      media_type:
        created:
          condition_days: 0
  ```

* Find episodes **created** at least **1** day ago...
  ```
  basic_settings:
    filter_statements:
      media_type:
        created:
          condition_days: 1
  ```

* Find audio **created** at least **2** days ago...
  ```
  basic_settings:
    filter_statements:
      media_type:
        created:
          condition_days: 2
  ```

* Find movies **created** at least **3** days ago...
  ```
  basic_settings:
    filter_statements:
      media_type:
        created:
          condition_days: 3
  ```

For _created_ filter_statements, **ALWAYS** use a high value for ```condition_days:```

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.