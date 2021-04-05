# Playlist
### `script-message jftui-playlist-next`
### `script-message jftui-playlist-prev`

  The usual commands `playlist-next` and `playlist-prev` have no effect, as jftui uses a custom playlist format presenting files one at a time to mpv. Use the above commands instead to have the equivalent effect.

  (tip: `> playlist-next; script-message jftui-playlist-next` is fine if you want to use the same input.conf file for jftui and your usual mpv instances)



### `script-message jftui-playlist-print`

  This causes jftui to print the contents of its playback playlist to stdout and to the OSD (if present), highlighting the item currently being reproduced.

  (tip: the `osd-duration` property governs how long a message is displayed on the OSD. The default value is fairly low and you may want to increase it)



### `script-message jftui-playlist-shuffle`

  This causes jftui to randomly shuffle the contents of its playback playlist. The item that's currently playing will be left untouched.


### `options/loop-playlist`

  jftui honours the `loop-playlist` property, looping forever on values of `yes`, `inf` and `force` (the latter has no special effect) and following numerical values.

  (tip: `cycle-values options/loop-playlist inf no`)