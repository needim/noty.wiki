## Property Details

### Usage: Read Only

__Get:__ `Object`

* Returns a JavaScript Object containing two properties: show, and close.

__Example:__

```js

import Noty from 'noty'
const notify = new Noty({ text: 'Oh man Rick!' })

notify.close().promises.close.then(() => {
  console.log('Message closed')
})

```