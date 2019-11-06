[[toc]]

## Index
* [properties](#properties)
    * [autosize](#autosize)
    * [config](#config)
* [methods](#methods)
    * [play()](#play)
    * [pause()](#pause)
    * [stop()](#stop)
    * [mute()](#mute)
    * [unmute()](#unmute)
    * [getCurrentTime()](#getcurrenttime)
    * [setCurrentTime(seconds)](#setcurrenttimeseconds)
    * [addEventListener(eventName, callback)](#addeventlistenereventname-callback)
    * [enterFullscreen()](#enterfullscreen)
    * [exitFullscreen()](#exitfullscreen)
* [events](#events)
    * [ready](#ready)
    * [play](#play)
    * [pause](#pause)
    * [stop](#stop)
    * [ended](#ended)

## properties

### autosize

This is a property of [AutosizeManager](AutosizeManager).

This property helps you to manipulate the ratio or deactivate the autosize-functionality.



### config

This is a property of [ConfigurationManager](ConfigurationManager).

This property is used to configure the different player-classes.






## methods

### constructor(element: HTMLElement)

Creates a GenericPlayer-Instance with a valid element. The GenericPlayer try to find out, which player you want to import and replace the given element with this player. When the class couldn't find a player, it will ignore your tasks.


#### parameters

| name         | type        | description                                                         |
| ------------ | ----------- | ------------------------------------------------------------------- |
| element      | HTMLElement | Defines the element to parse. In current version can be interpreted |


### play()

This method will play your video.

#### example

```javascript
const player = new GenericPlayer(document.getElementById('player'));
player.play();
```



### pause()

This method will pause your video.

#### example

```javascript
const player = new GenericPlayer(document.getElementById('player'));
player.play();
setTimeout(() => player.pause(), 5000);
```



### stop()

This method will stop your video and jumps back to the beginning.

#### example

```javascript
const player = new GenericPlayer(document.getElementById('player'));
player.play();
setTimeout(() => player.stop(), 5000);
```



### mute()

This method will mute your video.

#### example

```javascript
const player = new GenericPlayer(document.getElementById('player'));
player.mute();
```



### unmute()

This method will unmute your video.


#### example

```javascript
const player = new GenericPlayer(document.getElementById('player'));
player.unmute();
```



### getCurrentTime()

Return the current playback position in seconds as a promise of number.

``` javascript
const videoTag = document.qetElementById('player'),
      position = document.getElementById('position'),
      player = new GenericPlayer(videoTag);

setInterval(() => {
  player.getCurrentTime().then(time => {
    position.innerHtml = time.toString()
  })
}, 500);
````



### setCurrentTime(seconds)

Changes the current playback position.

```javascript
const videoTag = document.qetElementById('player'),
      button = document.getElementById('button'),
      player = new GenericPlayer(videoTag);

// Set the playback position to 30s after click on a button
button.addEventListener('click', player.setCurrentTime(30));
````



### addEventListener(eventName, callback)

```javascript
const videoTag = document.qetElementById('player'),
      player = new GenericPlayer(videoTag);

player.addEventListener('play', () => console.log('player is playing));
```

#### parameters

| name      | type     | description                      |
| --------- | -------- | -------------------------------- |
| eventName | string   | see [events](#events)            |
| callback  | function | what happens when event is fired |



### enterFullscreen()

Open the video in fullscreen..



### exitFullscreen()

Close the fullscreen to normal content-element.



## events

### ready

Is fired when the player is ready to use.



### play

Is fired when the player is playing a video.



### pause

Is fired when the player is paused.



### stop

Is fired when the player stopped.



### ended

is fired then the player the playback is ended.