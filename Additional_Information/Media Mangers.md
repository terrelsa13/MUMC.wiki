## Media Mangers

### **Remove vs Delete On This Wiki Page**:
- **Removing** a media_item only removes the entry from Radarr/Sonarr/etc...
   - The media_item still exists on disk.
- **Deleting** a media_item completely erases it from the disk.
   - Deleting media_items is ONLY done using the Emby/Jellyfin API.

### **Radarr**:
- Unmonitor movies in Radarr
- Remove movies from Radarr

#### Point MUMC to one or more instances of Radarr

```yaml
admin_settings:
  media_managers:
      radarr:
      - enabled: true
        url: http://192.168.1.234:7878
        api_key: 0123456789fedcbaabcdef9876543210
      - enabled: true
        url: http://localhost.com:7878/radarr
        api_key: 1123456789fedcbaabcdef9876543211
```

#### Configure MUMC to unmonitor and/or remove for each instance of Radarr

```yaml
advanced_settings:
  radarr:
    movie:
    - unmonitor: true
      remove: false
    - unmonitor: false
      remove: true
```

##

### **Sonarr**:
- Unmonitor series in Sonarr
- Remove series from Sonarr
- Unmonitor episodes in Sonarr
- ~~Remove episode from Sonarr~~
   - No API endpoint in Sonarr to **remove** an episode
   - Deleting an episode from Sonarr is possible
   - Removing a single episode from the parent series is not possible

#### Point MUMC to one or more instances of Sonarr

```yaml
admin_settings:
  media_managers:
      sonarr:
      - enabled: true
        url: http://192.168.1.234:8989
        api_key: 9876543210abcdeffedbca0123456789
      - enabled: true
        url: http://localhost.com:8989/sonarr
        api_key: 8876543210abcdeffedbca0123456788
```

#### Configure MUMC to unmonitor and/or remove for each instance of Radarr

```yaml
advanced_settings:
  sonarr:
    series:
    - unmonitor: false
      remove: true
    - unmonitor: true
      remove: false
    episode:
    - unmonitor: true
    - unmonitor: true
```

#### Configure MUMC to manage parent folders for episodes

- MUMC will not unmonitor or remove a series unless both `season` and `series` are `true`.

```yaml
advanced_settings:
  remove_empty_folders:
    episode:
      season: true
      series: true
```