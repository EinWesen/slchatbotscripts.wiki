## Goal
Display a simple chat log, suitable as a overlay. (no user will logged in to twitch)

## Sample
```
overlay_tmi.html?channel=twitch
```

## Query Paramter 
### channel
Required, name of the channel to display

### enableUserColors
Default: true

Display usernames in the choosen color

### enableUserBadges
Default: true

### badgeBaseSize
Default: image_url_1x

Allowed Values (as of writing): image_url_1x, image_url_2x, image_url_4x

Image-Size to use for badges.

### enableActionColors
Default: true

### emoteBaseSize
Default: 1.0

Allowed Values (as of writing): 1.0, 2.0, 3.0

### emoteSize
Default: 16

Size set resize the emote to. Set to 0 to disable resizing

### autodelete
Default: true

Whether to delete old messages as soon as a message does not fit in the available vertical space anymore.

### autoscroll
Default: true

Whether the log should scroll automatically to the last message.  (Only if autodelete is disabled)

### debugLogTags
Default: false

Whether to log the tags - object to console