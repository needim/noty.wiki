# Show & Hide Animations

Using with class names. (like animate.css)

```javascript
new Noty({
    text: 'NOTY - Dependency-free notification library!',
    animation: {
        open: 'animated bounceInLeft', // Animate.css class names
        close: 'animated bounceOutLeft', // Animate.css class names
    }
}).show();
```

#### Other cool ways

- [Animating with **bounce.js**](/noty/animations.bouncejs.html) 
- [Animating with **mo.js**](/noty/animations.mojs.html) 
- [Animating with **velocity.js**](/noty/animations.velocityjs.html)

Example css animation;

```css
.noty_effects_open {
  opacity: 0;
  transform: translate(50%);
  animation: noty_anim_in 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.noty_effects_close {
  animation: noty_anim_out 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

@keyframes noty_anim_in {
  100% {
    transform: translate(0);
    opacity: 1;
  }
}

@keyframes noty_anim_out {
  100% {
    transform: translate(50%);
    opacity: 0;
  }
}
```

> **jQuery animations** are **deprecated**.

