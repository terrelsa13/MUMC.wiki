## Yes We Can Run Faster

- As mentioned here: [DEBUG](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-DEBUG)
   - The more we print to the console the slower MUMC runs
   - MUMC will run faster and process all media types for each user in parallel if we "mute" the two noisiest console outputs.
      - `DEBUG`
      - `console_controls` for `media_item`s


## Disable `DEBUG`

Debugging is easily disabled by setting `DEBUG: 0`

```yaml
DEBUG: 0
```

## Disable The Console Output Of All `media_item`s For Each User

Disabling the console output for all `media_item`s can be done by adding `console_contols:` under `advanced_settings:` in the configuration file.

```yaml
advanced_settings:
  console_controls:
    movie:
      delete:
        show: false
      keep:
        show: false
    episode:
      delete:
        show: false
      keep:
        show: false
    audio:
      delete:
        show: false
      keep:
        show: false
    audiobook:
      delete:
        show: false
      keep:
        show: false
```
_This only applies when MUMC is monitoring multiple `media_type`s (e.g. movies and episodes, movies and audio, episodes and audiobooks, etc...)._

_Enabling the multiprocesing capabilities when monitoring a single `media_type` may have no effect or may increase the runtime due to the overhead of multiprocesing._

## What Now?

The next time MUMC is run you will notice two things.
   1. The `DELETE` AND `KEEP` status for individual `media_item`s will no longer be shown.
   2. MUMC will finish in less time.

## How Did These Configuration Settings Make MUMC Faster?

Because we are not printing individual `media_item`s to the console, behind the scenes MUMC will enable multiprocessing. This allows MUMC to filter for each media type (_i.e. movies, episodes, audio, and audiobooks_) in parallel for each user. The same happens in the post-processing stage of MUMC.

## Why Not Always Use Multiprocessing?

When mulitprocessing is used, there is no easy way to control the order individual media items are printed to the console. There would be a seemingly random output of movies, episodes, audio, and audiobooks displayed. Because of this, certain critera must be met for MUMC to enable multiprocessing.

## But, More Information Is Better

Not always. But, you do you.

In this case less information is considered acceptable because the assumption is MUMC will be run during off-peak hours and MUMC is run periodically using something like cron in Linux.

## Don't Worry

The `Summary Of Deleted Media` is still shown to allow those who log the output of MUMC to keep a history of which `media_item`s were deleted.

If you do not like seeing less information. You can set all of the `show: false` values to `show: true`. Or delete the entire `console_controls` section. This will again show all of the sweet sweet information you crave.