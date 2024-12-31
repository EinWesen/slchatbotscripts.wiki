## Goal
Display a simple chat log, suitable as a overlay. (no user will logged in to twitch)

## Sample
```
overlay_tmi.html?channel=twitch
```

## Query Paramter 

| Name| Description | Default | Allowed Values
| --- | --- | --- | --- |
|channel|Required, name of the channel to display||
|fontSize|set fontSize as CSS-Value|18px|
|enableUserColors|Display usernames in the choosen color|true|true,false
|enableDerivedUserColor|Assign a color to users who did not choose one|true|true,false
|enableUserBadges|Display badges|false|true,false
|clientId|ClientId to use to access the HELIX API to get badge information|Required for badges|
|accessToken|Acesstokento use to access the HELIX API to get badge informatio|Required for badges|
|badgeBaseSize|Image-Size to use for badges.|image_url_1x|image_url_1x, image_url_2x, image_url_4x
|badgeSize|Size set resize the badge to. Set to 0 to disable resizing|0|
|enableActionColors|Color action lines in the user color|true|true,false
|emoteBaseSize|Which image size to choose before resizing.|1.0|1.0, 2.0, 3.0
|emoteSize|Size set resize the emote to. Set to 0 to disable resizing|16|
|emoteTheme|Emote the to use|light|light,dark
|emoteJoinEnabled|Remove single spaces between emotes|false|true,false
|messageOverflow|define handling of messages|hidden|hidden,auto,scroll [**_*explaination_**](#messageoverflow-detailed-options)|
|maxMessages|How many messages to keep on cleanup for messageOverflow=auto|10|
|debugLogTags|Whether to log the tags - object to console|false|true,false

### messageOverflow (detailed options)
| Option value | Description | 
| --- | --- | 
|hidden|Delete old messages until the new messages fits on screen|
|auto|Automatically scroll to the bottom after adding a message, delete old message on a timer|
|scroll|just add messages at the bottom|

## Customize style
You can use custom CSS in OBS to change the style. Here is a list of possible selectors:

| Selector | Description |
| --- | --- |
|body.chatlog|The complete log (add the class to the selector be more specific than the default body style)|
|img.badge|Badges|
|span.usr|Username|
|span.usr.nc|Usernames, which had no color defined|
|span.msg|Message part of the line|
|div.action|Lines containing the result of /me|
|div.js-error|Error message from the script|
