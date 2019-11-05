## HTML

```HTML
<video id="playlist-1" controls loop src="https://cdn.jwplayer.com/v2/playlists/IC99i7Fr"></video>

<video id="media-1" controls src="https://cdn.jwplayer.com/v2/media/QE5FnVRC"></video>

<video id="playlist-2" controls src="jw-playlist:IC99i7Fr"></video>

<video id="media-2" controls src="jw-media:QE5FnVRC"></video>
```
[Here](Supported-attributes) you can find more informations about supported attributes in this tag.

## JavaScript
```Javascript
// optional player-configuration
GenericPlayer.config.jwPlayer.playerScriptUrl = 'https://cdn.jwplayer.com/libraries/rs1pWqGT.js';

// playlist
const 
  videoElementPlaylist1 = document.getElementById('playlist-1'),
  playerPlaylist1 = new GenericPlayer(videoElementPlaylist),

  videoElementPlaylist2 = document.getElementById('playlist-2'),
  playerPlaylist2 = new GenericPlayer(videoElementPlaylist);

// single video
const
  videoElementMedia1 = document.getElementById('media-1'),
  playerMedia1 = new GenericPlayer(videoElementMedia),
  
  videoElementMedia2 = document.getElementById('media-2'),
  playerMedia2 = new GenericPlayer(videoElementMedia);
```

`videoElementPlaylist1`, `videoElementPlaylist2`, `playerMedia1` and `playerMedia2` are an instances of [GenericPlayer](GenericPlayer)

### Where can I find the url for customize my player-configuration?

**Follow this 4 easy steps:**
1. login to you JW-Player user-interface
2. click to "Player" in the navigation
3. choose the player you want to implement
4. copy the url to your "Cloud-Hosted Player Library"

![jwplayer-player-library.jpg](img/jwplayer-player-library.jpg)
