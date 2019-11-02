## HTML

```HTML
<video id="player" controls src="https://vimeo.com/1084537"></video>
```
**Note:** For hidden controls you need a [vimo-plus-account](https://vimeo.com/de/upgrade) or higher.

[Here](Supported-attributes) you can find more informations about supported attributes in this tag.

## JavaScript
```Javascript
const 
  videoElement = document.getElementById('player'),
  player = new GenericPlayer(videoElement);
```

`player` is an instance of [GenericPlayer](GenericPlayer)