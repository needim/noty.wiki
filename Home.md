![Noty](https://cdn.rawgit.com/needim/noty/5de5d206/docs/_media/noty-v3-logo.png)

> A dependency-free notification library.

# Features

* Dependency-free
* Web Push Notifications with Service Worker support - **v3.1.0-beta**
* UMD
* Named queue system
* Has 11 layouts, 5 notification styles, 5+ themes
* Custom container (inline notifications)
* Confirm notifications
* TTL with timeout option
* Progress bar indicator for timed notifications
* Supports css animations, [animate.css](https://github.com/daneden/animate.css), [mojs](https://github.com/legomushroom/mojs), [bounce.js](https://github.com/tictail/bounce.js), [velocity](https://github.com/julianshapiro/velocity) and other animation libraries
* 2 close options: click, button
* API & Callbacks
* Custom templating
* Document visibility control (blur, focus)

# Installation

Include **lib/noty.css** **&** **lib/noty.js**
or use Bower, NPM, Yarn or Composer

```javascript
<link href="lib/noty.css" rel="stylesheet"></script>
<script src="lib/noty.js" type="text/javascript"></script>
```

> NOTY v3 **is NOT dependent to jQuery** anymore.

### Install via [Bower](http://bower.io/)

```
$ bower install noty
```

### Install via [NPM](https://www.npmjs.org/)

```
$ npm install noty
```

### Install via [Yarn](https://yarnpkg.com/)

```
$ yarn add noty
```

### Install via [Composer](https://www.getcomposer.org/)

```
$ composer require needim/noty
```

### Usage: Creating a Notification

```javascript
new Noty({
    ...
    text: 'Some notification text',
    ...
}).show();
```

### ES6 import & Require Usages

```javascript
import Noty from 'noty';
new Noty({
    ...
    text: 'Some notification text',
    ...
}).show();

const Noty = require('noty');
new Noty({
    ...
    text: 'Some notification text',
    ...
}).show();
```



* [Installation & Features](https://github.com/needim/noty/wiki/1-Installation-&-Features)
* [Options & Defaults](https://github.com/needim/noty/wiki/2-Options-&-Defaults)
* [Types & Layouts](https://github.com/needim/noty/wiki/3-Types-&-Layouts)
* [Animations](https://github.com/needim/noty/wiki/4-Animations)
* [Web Push Notifications](https://github.com/needim/noty/wiki/5-Web-Push-Notifications)
* [Confirm Dialogs](https://github.com/needim/noty/wiki/6-Confirm-Dialogs)
* [API & Callbacks](https://github.com/needim/noty/wiki/7-API-&-Callbacks)