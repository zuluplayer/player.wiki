## HTML

```HTML
<video id="player" controls src="http://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4"></video>
```
[Here](Supported-attributes) you can find more informations about supported attributes in this tag.

## JavaScript
```Javascript
const 
  videoElement = document.getElementById('player'),
  player = new GenericPlayer(videoElement);
```

`player` is an instance of [GenericPlayer](GenericPlayer)