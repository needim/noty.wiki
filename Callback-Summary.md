## Callbacks Summary

```javascript
new Noty({
    ...
    callbacks: {
        beforeShow: function() {},
        onShow: function() {},
        afterShow: function() {},
        onClose: function() {},
        afterClose: function() {},
        onHover: function() {},
        onTemplate: function() {
            this.barDom.innerHTML = '<div class="my-custom-template noty_body">' + this.options.text + '<div>';
            // Important: .noty_body class is required for setText API method.
        }
    }
    ...
}).show();
```

#### Callbacks Alternative Usage

```javascript
new Noty({
    ...
}).on('onShow', function() {
    ...
}).on('afterShow', function() {
    ...
}).show();

// Important: You need to call on() methods before the show() method.
```
