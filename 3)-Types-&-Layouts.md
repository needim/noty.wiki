# Types & Layouts

**Layouts**: top, topLeft, topCenter, topRight, center, centerLeft, centerRight, bottom, bottomLeft, bottomCenter, bottomRight

**Types**: alert, success, warning, error, info/information

Creating a notification;

```javascript
new Noty({
    text: 'Some notification text',
}).show();
```


Custom container usage example;

```javascript
new Noty({
    text     : 'Some notification text',
    container: '.custom-container'
}).show();
```