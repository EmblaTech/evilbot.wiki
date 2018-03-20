# EvilBot library documentation

## Requirements

The `.env` file contains the app's `PAGE_ACCESS_TOKEN` given by Messenger Platform and `VERIFY_TOKEN` contains a token of your choice that is reflected in the App's Messenger integration config.

The dependencies for the current version are as follows:

```json
{
  ...,
  "dependencies": {
    "express": "4.16.2",
    "body-parser": "1.18.2",
    "request": "2.83.0"
  },
  ...
}
```

## Startup server

```javascript
const app = require('./evil/core')

const SendService = {
  send: function (userId, msg) { 
    return this.$.send.text(userId, msg)
  }
}

const EchoHandler = {
  setup: function () { 
    this.$.listenTo.text(_ => {
      SendService.send(_.userId, _.message).subscribe()
    })
  }
}

app({
  interactions: [
    EchoHandler,
  ],
  services: [
    SendService,
  ]
})
```