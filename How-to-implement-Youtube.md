## HTML

```HTML
<video id="player" controls src="https://youtu.be/aqz-KE-bpKQ"></video>
```
[Here](Supported-attributes) you can find more informations about supported attributes in this tag.

## JavaScript
```Javascript
const 
  videoElement = document.getElementById('player'),
  player = new GenericPlayer(videoElement);
```

`player` is an instance of [GenericPlayer](GenericPlayer)