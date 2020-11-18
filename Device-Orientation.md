The framework provides simplified access to the Device Orientation and Device Motion APIs.

- If permission is required for access to the Device Orientation API, the framework will prompt automatically.
- In some cases HTTPS is required to access the Device Orientation API.

## Events

The framework adds a number of events making it simpler respond to device orientation and movements. 

### tiltleft

A `tiltleft` event is triggered when the device is tilted to the left more than the threshold of 10 degrees.

```javascript
function myFunction() {
  clear()
  write("Tilting left")
}

addEventListener("tiltleft", myFunction)
```

### tiltright

A `tiltright` event is triggered when the device is tilted to the right more than the threshold of 10 degrees.

```javascript
function myFunction() {
  clear()
  write("Tilting right")
}

addEventListener("tiltright", myFunction)
```

### tiltup

A `tiltup` event is triggered when the device is tilted up (or forward) more than the threshold of 10 degrees.

```javascript
function myFunction() {
  clear()
  write("Tilting up")
}

addEventListener("tiltup", myFunction)
```

### tiltdown

A `tiltdown` event is triggered when the device is tilted down (or backward) more than the threshold of 10 degrees.

```javascript
function myFunction() {
  clear()
  write("Tilting down")
}

addEventListener("tiltdown", myFunction)
```