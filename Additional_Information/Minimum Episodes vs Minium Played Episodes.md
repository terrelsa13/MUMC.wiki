## Minimum Episodes & Minimum Played Episodes Options During Setup
```yaml
advanced_settings:
  episode_control:
    minimum_episodes: integer
    minimum_played_episodes: integer
    series_ended:
      delete_episodes: boolean
```

### Use `minimum_episodes` when:
- In general, you want MUMC to keep a minimum number of episodes regardless of played status

### Use `minimum_played_episodes` when:
- In general, you want MUMC to keep a minimum number of played episodes

### Use `delete_episodes` when:
- In general, you want MUMC to delete episodes kept using `minimum_episodes` and/or `minimum_played_episodes` when the series has fully ended.

## Notes

- If **minimum_episodes** is greater than zero and less than **minimum_played_episodes**; **minimum_episodes** will be adjusted to equal **minimum_played_episodes**.
  - This is because it is not possible to have less combined played and unplayed episodes compared to played episodes.

## Definitions

`minimum_episodes` can range from:
- 0 - Disabled
- 1 thru 730500 - Number of episodes

-------------

`minimum_played_episodes` can range from:
- 0 - Disabled
- 1 thru 730500 - Number of played episodes

-------------

`delete_episodes` can be:
- false - Disabled
- true - Enabled

## Evaluation

### `minimum_episodes`
* Setting `minimum_episodes=0` disables this feature
* Setting `minimum_episodes`=# (1 and 730500) will delete episodes meeting the criteria for deletion:
   - Unless the number of remaining episodes is less than `minimum_episodes`=#
   - When this happens one or more of the episodes are removed from the deletion list until the number of remaining episodes is equal to `minimum_episodes`=#
      - The season number and episode number are used to determine which episodes on the deletion list are removed first (aka kept):
         - Episodes are kept according to the highest sequential season number and episode number
            - This means; the first episode of season four will be deleted before the second episode of season four
            - This means; the last episode of season three will be deleted before the first episode of season four

### minimum_played_episodes
* Setting `minimum_played_episodes=0` disables this feature
* Setting `minimum_played_episodes`=# (1 and 730500) will delete watched episodes meeting the criteria for deletion:
   - Unless the number of remaining episodes is less than `minimum_played_episodes`=#
   - When this happens one or more of the episodes are removed from the deletion list until the number of remaining episodes is equal to `minimum_played_episodes`=#
      - The season number and episode number are used to determine which episodes on the deletion list are removed first (aka kept):
         - Episodes are kept according to the highest sequential season number and episode number
            - This means; the first episode of season four will be deleted before the second episode of season four
            - This means; the last episode of season three will be deleted before the first episode of season four

### delete_episodes
* Setting `delete_episodes=false` disables this feature
* Setting `delete_episodes=true` will delete any remaining episodes meeting the filter_statement after the series has ended:

## Usage

### **`minimum_episodes`** Examples:

#### Fully Watched Series:
`minimum_episodes=0` (disabled)

* Series0
  - Season1
    - Episode11 - Watched
    - Episode12 - Watched
    - Episode13 - Watched
    - Episode14 - Watched
    - Episode15 - Watched
  - Season2
    - Episode1 - Watched
    - Episode2 - Watched
    - Episode3 - Watched
    - Episode4 - Watched
    - Episode5 - Watched

- All episodes will be deleted.

#### Fully Watched Series:

`minimum_episodes=1`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - Episode3 - Watched
      - Episode4 - Watched
      - **Episode5 - Watched**

- **Season2/Episode5** will be kept to meet `minimum_episodes=1`.
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_episodes=0` (disabled)

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - Episode3 - Watched
      - **Episode4 - Unwatched**
      - **Episode5 - Unwatched**

- **Season2/Episode4-5** will be kept; because they are unwatched.
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_episodes=2`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - Episode3 - Watched
      - **Episode4 - Watched**
      - **Episode5 - Unwatched**

- **Season2/Episode5** will be kept; because it is unwatched.
- **Season2/Episode4** will be kept to meet `minimum_episodes=2`
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_episodes=2`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - **Episode3 - Unwatched**
      - **Episode4 - Unwatched**
      - **Episode5 - Unwatched**

- **Season2/Episode3-5** will be kept; because they are unwatched.
- `minimum_episodes=2` met with unwatched episodes.
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_episodes=6`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - **Episode13 - Unwatched**
      - Episode14 - Watched
      - **Episode15 -Unwatched**
   - Season2
      - Episode1 - Watched
      - **Episode2 - Watched**
      - **Episode3 - Watched**
      - **Episode4 - Unwatched**
      - **Episode5 - Watched**

- **Season1/Episode13**, **Season1/Epsiode15**, and **Season2/Episode4** will be kept; because they are unwatched.
- **Season2/Episode2-3** and **Season2/Episode5** will be kept to meet `minimum_episodes=6`
- All other episodes will be deleted.

### **`minimum_played_episodes`** Examples:

#### Fully Watched Series:

`minimum_played_episodes=0` (disabled)

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - Episode3 - Watched
      - Episode4 - Watched
      - Episode5 - Watched

- All episodes will be deleted.

#### Fully Watched Series:

`minimum_played_episodes=1`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - Episode3 - Watched
      - Episode4 - Watched
      - **Episode5 - Watched**

- **Season2/Episode5** will be kept to meet `minimum_played_episodes=1`.
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_played_episodes=0` (disabled)

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - Episode3 - Watched
      - **Episode4 - Unwatched**
      - **Episode5 - Unwatched**

- **Season2/Episode4-5** will be kept; because they are unwatched.
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_played_episodes=2`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - Episode1 - Watched
      - Episode2 - Watched
      - **Episode3 - Watched**
      - **Episode4 - Watched**
      - **Episode5 - Unwatched**

- **Season2/Episode5** will be kept; because it is unwatched.
- **Season2/Episode3-4** will be kept to meet `minimum_played_episodes=2`
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_played_episodes=2`

* Series0
   - Season1
      - Episode11 - Watched
      - Episode12 - Watched
      - Episode13 - Watched
      - Episode14 - Watched
      - Episode15 - Watched
   - Season2
      - **Episode1 - Watched**
      - **Episode2 - Watched**
      - **Episode3 - Unwatched**
      - **Episode4 - Unwatched**
      - **Episode5 - Unwatched**

- **Season2/Episode3-5** will be kept; because they are unwatched.
- **Season2/Episode1-2** will be kept to meet `minimum_played_episodes=2`
- All other episodes will be deleted.

#### Partially Watched Series:

`minimum_played_episodes=6`

* Series0
   - Season1
      - Episode11 - Watched
      - **Episode12 - Watched**
      - **Episode13 - Unwatched**
      - **Episode14 - Watched**
      - **Episode15 -Unwatched**
   - Season2
      - **Episode1 - Watched**
      - **Episode2 - Watched**
      - **Episode3 - Watched**
      - **Episode4 - Unwatched**
      - **Episode5 - Watched**

- **Season1/Episode13**, **Season1/Epsiode15**, and **Season2/Episode4** will be kept; because they are unwatched.
- **Season1/Episode12**, **Season1/Episode14**, **Season2/Episode1-3** and **Season2/Episode5** will be kept to meet `minimum_played_episodes=6`
- All other episodes will be deleted.

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.