## The basics of building a generic Filter Statement.

Generic Filter Statement Parts (each [media_type]() has their own Filter Statement Parts):
* **Part #1** - condition_days
* **Part #2** - count_equality
* **Part #3** - count
* **Part #4** - behavioral_control _only applies to created filer statements; more information can be found [here]()_

Starting with generic Filter Statements:
* Find media items Played/Created at least **Part #1** days ago with a played count **Part #2** **Part #3**.

  - Example A: Filling in the blanks for a generic media_item played Filter Statement:
    - Part #1** - **60**
    - Part #2** - **'>='**
    - Part #3** - **1**
      - Find media items _played_ at least **60** days ago with a played count **>=** **1**.

  - Example B: Filling in the blanks for a generic media item created Filter Statement:
    - Part #1 - **3650**
    - Part #2 - **'<'**
    - Part #3 - **2**
      - Find media items _created_ at least **3650** days ago with a played count **<** **2**.
## Building Filter Statements for specific media types.

* Find movies played at least **22** days ago with a played count **>=** **1**.
  - played_filter_movie=[22,'>=',1]

* Find episodes played at least **55** days ago with a played count **not <=** **0**.
  - played_filter_episode=[55,'not <=',0]

* Find audio tracks played at least **123** days ago with a played count **==** **4**.
  - played_filter_audio=[123,'==',4]

* Find episodes created at least **3456** days ago with a played count **>** **0**.
  - episode_created_days=3456
  - episode_created_played_count_comparison='>'
  - episode_created_played_count=0

* Find movies created at least **4567** days ago with a played count **not ==** **0**.
  - movie_created_days=4567
  - movie_created_played_count_comparison='not =='
  - movie_created_played_count=0

* Find audio tracks created at least **5678** days ago with a played count **not >=** **11**.
  - audio_created_days=5678
  - audio_created_played_count_comparison='not >='
  - audio_created_played_count=11

There are many possible combinations!

## The dangers of ill-thought-out Filter Statements.

You are **SOLEY RESPONSIBLE** if you misconfigure your Filter Statement and delete large portions of your library.
I recommend staying in dry-run mode until you are certain things are working exactly as you want them to.
#### !!!DANGEROUS Filter Examples Below BEWARE!!!
What you **_NEVER_** want to do is to set ```*_created_days=TO_SOME_LOW_NUMBER```.
Doing this WILL delete MOST if not ALL of your library.
##### Never do this unless you are 1000% confident it is doing exactly what you expect:
* Find movies created at least **0** days ago...
  - movie_created_days=0
  - ...

* Find episodes created at least **1** day ago...
  - episode_created_days=1
  - ...

* Find audio track created at least **2** days ago...
  - audio_created_days=2
  - ...

* Find movie created at least **3** days ago...
  - movie_created_days=3
  - ...

You get the point right?

## A couple things to remember when building Filter Statements.

Filter Statements implying negative played counts will be evaluted as ```*_played_count=0``` (i.e. unplayed media items).

* ...with a played count **<** **0**.
  - ...
  - episode_played_count_comparison='<'
  - episode_played_count=0

* ...with a played count **not >=** **0**.
  - ...
  - movie_created_played_count_comparison='not >='
  - movie_created_played_count=0

_Played_ Filter Statements overlapping zero and postive numbered played counts will only delete the media items with postive numbered played counts (i.e. the played media items).

* Find episodes played at least # days ago with a played count **<=** **1**.
  - ...
  - episode_played_count_comparison='<='
  - episode_played_count=1

* Find movies played at least # days ago with a played count **>=** **0**.
  - ...
  - movie_played_count_comparison='>='
  - movie_played_count=0

## Example Filter Statements.

#### Filter Statement to find movies played 90 or more days ago.

* Find movies played at least **90** days ago with a played count **>=** **1**.
  - movie_played_days=90
  - movie_played_count_comparison='>='
  - movie_played_count=1

#### Filter Statement to find episodes played less than twice, 30 or more days ago.

* Find episodes played at least **30** days ago with a played count **<** **2**.
  - episode_played_days=30
  - episode_played_count_comparison='<'
  - episode_played_count=2

#### Filter Statement to find "old" played and unplayed movies.

* Find movies created at least **365** days ago with a played count **>=** **0**.
  - movie_created_days=365
  - movie_created_played_count_comparison='>='
  - movie_created_played_count=0

#### Filter Statement to find "old" unplayed episodes.

* Find episodes created at least **365** days ago with a played count **==** **0**.
  - episode_created_days=365
  - episode_created_played_count_comparison='=='
  - episode_created_played_count=0

#### Filter Statement to find "old" played episodes.

* Find episodes created at least **365** days ago with a played count **not ==** **0**.
  - episode_created_days=365
  - episode_created_played_count_comparison='not =='
  - episode_created_played_count=0

### Using Both Played And Created Filter Statements Together:
#### Filter Statement to find movies played exactly once, 60 or more days ago.
#### Combined with...
#### Filter Statement to find unplayed movies created 180 or more days ago.

* Find movies played at least **60** days ago with a played count **==** **1**.
  - movie_played_days=60
  - movie_played_count_comparison='=='
  - movie_played_count=1

* Find movies created at least **180** days ago with a played count **==** **0**.
  - movie_created_days=180
  - movie_created_played_count_comparison='=='
  - movie_created_played_count=0