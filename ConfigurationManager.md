This property is used to configure the different player-classes.

At the moment there is only one player with a configurable value - die JWPlayer.

## properties

### consent

This property allows you to activate and customize the consent-manager.

#### example
```scss
@import "~@codeecke/generic-player/dist/scss/ConsentManager";
```

```javascript
GenericPlayer.config.consent.enabled = true;
GenericPlayer.config.consent.info = 'Here you can define a new content.';
GenericPlayer.config.consent.accept = 'Here you can define the label for the accept-button';
```

### jwplayer.player

The value helps you to define your "Cloud-Hosted Player Library".

#### example

``` javascript
GenericPlayer.config.jwplayer.player = 'https://cdn.jwplayer.com/libraries/rs1pWqGT.js';
```

#### Where can I find this value?

Follow [this instructions](How-to-implement-JWPlayer#where-can-i-find-the-url-for-customize-my-player-configuration) to find this value


```