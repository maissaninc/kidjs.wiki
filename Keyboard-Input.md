Kid.js adds a number of events making it simpler to attach code to a particular keypress. The following example adjusts the value of the variable `xPosition` when the left arrow key is pressed.

```javascript
function moveCharacterLeft() {
  xPosition = xPosition - 1
}

addEventListener('arrowleft', moveCharacterLeft)
```