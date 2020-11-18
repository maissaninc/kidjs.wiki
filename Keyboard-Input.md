## Events 

The framework adds an event for each key making it simpler to attach code to particular keypresses, without needing to inspect the event object or understand character codes.

### arrowleft

```javascript
function myFunction() {
  writeln('You pressed left')
}

addEventListener("arrowleft", myFunction)
```

### arrowright

```javascript
function myFunction() {
  writeln('You pressed right')
}

addEventListener("arrowright", myFunction)
```

### arrowup

```javascript
function myFunction() {
  writeln('You pressed up')
}

addEventListener("arrowup", myFunction)
```

### arrowdown

```javascript
function myFunction() {
  writeln('You pressed down')
}

addEventListener("arrowdown", myFunction)
```