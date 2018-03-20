Take this example of a send-abstraction service:

```javascript
// 📁 send-service.js

exports.sendText = function(userId, msg) { 
  return this.$.send.text(userId, msg)
};

exports.sendTiles = function(userId, elements) {
  return this.$.send.tiles.generic(userId, elements)
};
```

An Evilbot service is similar in use to an ASP.NET or Angular service. In the most straightforward terms, it's an abstraction mechanism that employs simple injection of APIs and objects or other services.