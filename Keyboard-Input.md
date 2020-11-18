The framework adds a number of events making it simpler to attach code to a particular keypress. The following example adjusts the value of the variable `xPosition` when the left arrow key is pressed.

```javascript
function myFunction() {
  writeln('You pressed left')
}

addEventListener("arrowleft", myFunction)
```