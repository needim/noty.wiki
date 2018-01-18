## Property Details

### Usage: Read Only

__Get:__ `Object`

* Returns a JavaScript Object containing two properties: show, and close.

__Example:__

```js

import Noty from 'noty'
const notify = new Noty({ text: 'Oh man Rick!' }).show()

notify.close().promises.close.then(() => {
  console.log('Message closed')
})

```

## Description

The `promises` property returns a JavaScript Object containing two properties; show and close. Each of these properties is set to a Promise that will resolve at completion of the show or close function call. The promises will not resolve until the notification has fully completed the close or show animation.

## Example

### Show Promise

The following example will log to the console on full completion of the show function call:

```js

import Noty from 'noty'

new Noty({ text: 'Oh man Rick!' })
  .show().promises.show.then(() => {
    console.log('Noty is showing the notification. Animation complete.')
})

```

### Close Promise

The following example will log to the console on full completion of the close function call:

```js

import Noty from 'noty'

const notify = new Noty({ text: 'Oh man Rick!' }).show()

notify.close().promises.close.then(() => {
    console.log('Noty has closed the notification. Animation complete.')
})

```