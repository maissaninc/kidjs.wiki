The framework provides simplified access to the Canvas API. A canvas element is added automatically to the DOM, and there is no need to first create a context.

## Drawing Commands

The drawing commands and properties are modelled after the Canvas API, with a few key differences. 

- Angles are specified in degrees rather than radians.
- Fills and strokes are applied automatically.
- You may pass coordinates as percentage in a string, for example `moveTo('50%', '50%')`

### arc

```javascript
arc(x, y, radius, angle1, angle2)
```
Draw an arc centered at the point `x, y` with radius `radius`. `angle1` and `angle2` specify the start and end angles in degrees.

### bezierCurveTo

```javascript
bezierCurveTo(x1, y1, x2, y2, x3, y3)
```
Draw a Bezier curve from the current pen position to the point `x3, y3` using the points `x1, y1` and `x2 y2` as control points.

### circle

```
circle(x, y, radius)
```
Draw a circle centered at the point `x, y` with radius `radius`.

### clear

```javascript
clear()
```
Clear all drawing.

### clearRect

```javascript
clearRect(x, y, width, height)
```
Clear any drawing within the rectangle at the point `x, y` with width `width` and height `height`.

### drawImage

```javascript
drawImage(filename, x, y, width, height)
```
Draw an image with the URL specified in `filename` at point `x, y`. You may optionally specify a `width` and `height`.

### fillCircle

```
fillCircle(x, y, radius)
```
Draw a filled circle centered at the point `x, y` with radius `radius`.

### fillRect

```javascript
fillRect(x, y, width, height)
```
Draw a filled in rectangle at point `x, y` with width `width` and height `height`

### moveTo

```javascript
moveTo(x, y)
```
Move the pen position to point `x, y` without drawing.

### lineTo

```javascript
lineTo(x, y)
```
Draw a line from the current pen position to point `x, y`.

### rect

```javascript
rect(x, y, width, height)
```
Draw a rectangle at point `x, y` with width `width` and height `height`.

### write

```javascript
write(text)
```
Write the text `text` at the current pen position.

### writeln

```javascript
writeln(text)
```
Write the text `text` at the current pen position and move the pen position to the beginning of the next line.

## Drawing Properties
 
### fillStyle

```javascript
fillStyle = "red"
```
Set the current fill color.

### font

```javascript
font = "Arial 30px"
```
Set the current font style and size.

### lineWidth

```javascript
lineWidth = 10
```
Set the current line width.

### strokeStyle

```javascript
strokeStyle = "red"
```
Set the current stroke color.

### textAlign

```javascript
textAlign = "center"
```
Set horizontal text alignment. Acceptable values include `left`, `right` and `center`.