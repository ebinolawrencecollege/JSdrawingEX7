# Ex. No: 07 JavaScript-Based Drawing Application

Name: Ebino Lawrence  
Register Number: 26000927  
Date: 01-12-2026

## Aim

To design and develop a drawing application using HTML Canvas, CSS and JavaScript.

## Algorithm

1. Create an HTML page with a canvas and a toolbar.
2. Style the interface using CSS.
3. Get the drawing context using `getContext("2d")`.
4. Let the user select Line, Rectangle, Circle or Erase.
5. Let the user choose the drawing color and line width.
6. On pointer down, store the starting point and a snapshot of the canvas.
7. On pointer move, preview the selected shape, or erase along the path.
8. On pointer up, draw the final shape.
9. Clear the whole canvas when Clear Canvas is clicked.

## Program

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS Drawing App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>🎨 Drawing Application</h1>

  <div class="toolbar">
    <button class="tool active" data-tool="line">Line</button>
    <button class="tool" data-tool="rectangle">Rectangle</button>
    <button class="tool" data-tool="circle">Circle</button>
    <button class="tool" data-tool="eraser">Erase</button>

    <label>Color <input type="color" id="color" value="#1e3a8a"></label>
    <label>Width
      <input type="range" id="width" min="1" max="30" value="4">
      <span id="widthValue">4</span>
    </label>

    <button id="clear">Clear Canvas</button>
  </div>

  <canvas id="canvas" width="900" height="500"></canvas>

  <footer>Developed by Ebino Lawrence (26000927)</footer>
  <script src="script.js"></script>
</body>
</html>
```

### style.css

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  padding: 20px;
  font-family: "Segoe UI", Arial, sans-serif;
  background: linear-gradient(135deg, #e0e7ff, #fce7f3);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #1f2937;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
  justify-content: center;
  background: white;
  padding: 12px 18px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  margin-bottom: 16px;
}

button {
  padding: 8px 16px;
  border: 2px solid #4f46e5;
  border-radius: 8px;
  background: white;
  color: #4f46e5;
  font-weight: 600;
  cursor: pointer;
}

button:hover { background: #eef2ff; }
button.active { background: #4f46e5; color: white; }
#clear { border-color: #dc2626; color: #dc2626; }

label { display: flex; align-items: center; gap: 6px; }

canvas {
  width: 100%;
  max-width: 900px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.15);
  cursor: crosshair;
  touch-action: none;
}

footer { margin-top: 16px; font-size: 14px; }
```

### script.js

```javascript
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const colorInput = document.getElementById("color");
const widthInput = document.getElementById("width");
const widthValue = document.getElementById("widthValue");
const toolButtons = document.querySelectorAll(".tool");

let tool = "line";
let drawing = false;
let startX, startY, snapshot;

// Select a tool
toolButtons.forEach(button => {
  button.addEventListener("click", () => {
    toolButtons.forEach(b => b.classList.remove("active"));
    button.classList.add("active");
    tool = button.dataset.tool;
  });
});

widthInput.addEventListener("input", () => {
  widthValue.textContent = widthInput.value;
});

// Convert mouse position to canvas coordinates
function getPosition(e) {
  const rect = canvas.getBoundingClientRect();
  return {
    x: (e.clientX - rect.left) * (canvas.width / rect.width),
    y: (e.clientY - rect.top) * (canvas.height / rect.height)
  };
}

canvas.addEventListener("pointerdown", e => {
  const { x, y } = getPosition(e);
  drawing = true;
  startX = x;
  startY = y;
  canvas.setPointerCapture(e.pointerId);

  ctx.lineWidth = Number(widthInput.value);
  ctx.lineCap = "round";
  ctx.strokeStyle = tool === "eraser" ? "#ffffff" : colorInput.value;

  // Save the canvas for live preview
  snapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);

  if (tool === "eraser") {
    ctx.beginPath();
    ctx.moveTo(x, y);
  }
});

canvas.addEventListener("pointermove", e => {
  if (!drawing) return;
  const { x, y } = getPosition(e);

  if (tool === "eraser") {
    ctx.lineTo(x, y);
    ctx.stroke();
    return;
  }

  drawShape(x, y);
});

canvas.addEventListener("pointerup", e => {
  if (!drawing) return;
  const { x, y } = getPosition(e);
  if (tool !== "eraser") drawShape(x, y);
  drawing = false;
});

canvas.addEventListener("pointercancel", () => drawing = false);

function drawShape(x, y) {
  ctx.putImageData(snapshot, 0, 0);
  ctx.beginPath();

  if (tool === "line") {
    ctx.moveTo(startX, startY);
    ctx.lineTo(x, y);
  } else if (tool === "rectangle") {
    ctx.rect(startX, startY, x - startX, y - startY);
  } else if (tool === "circle") {
    const radius = Math.hypot(x - startX, y - startY);
    ctx.arc(startX, startY, radius, 0, Math.PI * 2);
  }

  ctx.stroke();
}

document.getElementById("clear").addEventListener("click", () => {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
});
```

## Output

**Line, rectangle and circle**

![Line, rectangle and circle](output1.png)

**After using Erase**

![After using Erase](output2.png)

**After Clear Canvas**

![After Clear Canvas](output3.png)

## Result

Thus, a drawing application was designed and developed using HTML Canvas, CSS and JavaScript. Users can draw lines, rectangles and circles, change color and line width, erase and clear the canvas.
