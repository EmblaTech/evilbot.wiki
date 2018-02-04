# EvilBot library documentation

The library functions are split into two conceptual categories.

## Startup

```javascript
const evil = require('./evil/startup').ref;

evil({
  flow: {
    on_message: (x) => {
      send_text(x.user_id, 'Hello humanity!');
    },
});
```

This starts up a bot server that handles all texts sent with a generic reply.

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

## Handle messages

* `on_message`: Handle text messages
* `on_postback`: Handle (non-URL) button clicks and quick replies
* `on_attachment`: Handle attachments (files and stickers)
* `on_other`: Handle message types not falling into the above categories
* `on_get_started`: Handle first interaction (this needs to be setup with CURL as in the `curl-configs.sh` file.

```javascript
const evil = require('./evil/startup').ref;
const send_text = require('./evil/send_text').ref;

evil({
  flow: {
    on_message: (x) => send_text(x.user_id, 'Welcome!');
  },
});
```

## Send functions

* `send_text`: Send a text message to the user
* `send_tiles`: Send rich UI items with images, text and buttons
* `send_attachment`: Send a file attachment

```javascript
const send_text = require('./evil/send_text').ref;
const send_tiles = require('./evil/send_tiles').generic; // generic, list, media
const send_attachment = require('./evil/send_attachment').ref;

send_text(x.user_id, 'Welcome!');

```

## Object constructors
