The following attributes can be set in video-tag to customize the player. You can use it as normal attributes or as data-attributes.

```html
<!-- as normal attribute -->
<video autoplay muted controls fullscreen="0" src="..."></video>

<!-- or as data-attributes -->
<video 
  data-autoplay
  data-muted
  data-controls
  data-fullscreen="0" 
  data-src="..."></video>

```

If you enable the [consent-dialog](ConfigurationManager#consent), the data-attributes are recommended. So you can be sure, the browser will not connect the data-providers before the user accepted the consent.


## autoplay

if this attribute is present, the player automatically begins to play

**Note:** Most browsers block autoplay with sound. For this reason, GenericPlayer mutes automatically on autoplay.



## controls

If this attribute is present, the player will offer controls to allow the user to control  playback.

**Note:** For hidden controls with the [vimeo-player](How-to-implement-Vimeo) you need a [vimo-plus-account](https://vimeo.com/de/upgrade) or higher.



## fullscreen

if `fullscreen="0"` the player hides the fullscreen-button.

**Note:** The basic-html5-videoplayer doesn't support this feature.



## loop

If this attribute is present, the player will automatically seek back to the start upon reaching the end of the video.



## muted

If this attribute is present, the player will mute the video.