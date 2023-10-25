## The Dangers Of Ill-Thought-Out filter_statements.

* You are **SOLEY RESPONSIBLE** if you misconfigure your [filter_statements]() and delete large portions of your library.

* It is recommended to keep ```REMOVE_FILES: false``` until you are certain MUMC is configured exactly as you want it to be.

-------------

#### !!!DANGEROUS filter_statement Examples Below; BEWARE!!!

* What you **_NEVER_** want to do is to set the ```condition_days:``` for a _created_ [filter_statememt]() to a low value.

* Doing this **WILL delete MOST if not ALL** of your library.

-------------

##### Never do this unless you are 1000% confident it is doing exactly what you expect:

* Find movies **created** at least **0** days ago...
  - ```condition_days: 0```
  - ...

* Find episodes **created** at least **1** day ago...
  - ```condition_days: 1```
  - ...

* Find audio **created** at least **2** days ago...
  - ```condition_days: 2```
  - ...

* Find movies **created** at least **3** days ago...
  - ```condition_days: 3```
  - ...

For _created_ [filter_statememts](), **ALWAYS** use a high value for ```condition_days:```

## Implied negative filter_statement count

#### _Created_ filter_statements implying negative ```count: ``` will be evaluted as ```count: 0``` (i.e. unplayed media_items).

* Find episodes with a played count **<** **0**:
  - ...
  - ```count_equality: '<'```
  - ```count: 0```

* Find movies with a played count **<=** **0**:
  - ...
  - ```count_equality: '<='```
  - ```count: 0```

* Find movies with a played count **not >** **0**:
  - ...
  - ```count_equality: 'not >'```
  - ```count: 0```