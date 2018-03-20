## Introduction by example

Take this example of a send-abstraction service:

```javascript
//📁/send-service.js

exports.sendText = function(userId, msg) { 
  return this.$.send.text(userId, msg)
};

exports.sendTiles = function(userId, elements) {
  return this.$.send.tiles.generic(userId, elements)
};
```

An Evilbot service is similar in use to an ASP.NET or Angular service. In the most straightforward terms, it's an abstraction mechanism that employs simple injection of APIs as objects.

`this.$` is the access-point of references necessary for a service.

## `this.$` children available for services

|API|Description|
|---|-----------|
|`factories`|Construction methods for rich response creation|
|`send`|Send methods for different supported types of responses|

### `factories` methods

```javascript
//📁/tiles-factory.js

exports.createSimpleTile = function() { 
  return this.$.factories.tile.generic(
    'My tile', 
    'Lorem ipsum dolor sit amet', 
    'https://cdn.glitch.com/5655c833-6ba1-4cae-a038-c785bce441e8%2FBot%20hackathon%20logo.png?1521530633748', 
    this.createSimpleAction(),
    [ 
      this.createSimpleButton('Tap me!', 'demo.simpleTile.buttons.1'), 
      this.createSimpleButton('Tap me!', 'demo.simpleTile.buttons.2'),
    ]
  )
};

const createSimpleButton = function(title, id) {
  return this.$.factories.button.postback(title, id)
};

const createSimpleAction = function() {
  return this.$.factories.action.url('https://medium.com/emblatech')
};
```