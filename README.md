# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 7/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Canvas Drawing Studio</title>
    <style>
        /* Reset & Base Typography */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0f172a;
            color: #f8fafc;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        /* Header */
        .app-header {
            background-color: #1e293b;
            padding: 14px 28px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #334155;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo-icon {
            background-color: #3b82f6;
            color: #ffffff;
            width: 36px;
            height: 36px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 8px;
            font-size: 1.2rem;
        }

        .logo h1 {
            font-size: 1.35rem;
            font-weight: 600;
            letter-spacing: 0.5px;
        }

        .header-actions {
            display: flex;
            gap: 12px;
        }

        .action-btn {
            padding: 9px 18px;
            border: none;
            border-radius: 6px;
            font-size: 0.92rem;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.15s, background-color 0.2s;
        }

        .action-btn:active {
            transform: scale(0.97);
        }

        .danger-btn {
            background-color: #ef4444;
            color: #ffffff;
        }

        .danger-btn:hover {
            background-color: #dc2626;
        }

        .primary-btn {
            background-color: #3b82f6;
            color: #ffffff;
        }

        .primary-btn:hover {
            background-color: #2563eb;
        }

        /* Main Workspace Layout */
        .workspace {
            flex: 1;
            display: flex;
            gap: 20px;
            padding: 20px 28px;
        }

        /* Sidebar Toolbar */
        .toolbar {
            width: 270px;
            background-color: #1e293b;
            border-radius: 12px;
            padding: 20px;
            border: 1px solid #334155;
            display: flex;
            flex-direction: column;
            gap: 24px;
            flex-shrink: 0;
        }

        .tool-section h3 {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #94a3b8;
            margin-bottom: 12px;
        }

        .tool-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .tool-btn {
            background-color: #0f172a;
            color: #e2e8f0;
            border: 1px solid #334155;
            padding: 10px 8px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 500;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: all 0.2s;
        }

        .tool-btn:hover {
            border-color: #3b82f6;
            background-color: #1e293b;
        }

        .tool-btn.active {
            background-color: #3b82f6;
            color: #ffffff;
            border-color: #3b82f6;
            box-shadow: 0 2px 8px rgba(59, 130, 246, 0.4);
        }

        /* Checkbox */
        .checkbox-label {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.92rem;
            cursor: pointer;
            color: #e2e8f0;
        }

        .checkbox-label input {
            width: 17px;
            height: 17px;
            accent-color: #3b82f6;
            cursor: pointer;
        }

        /* Range Slider */
        .slider {
            width: 100%;
            accent-color: #3b82f6;
            cursor: pointer;
        }

        /* Color Picker & Swatches */
        .color-picker-row {
            display: flex;
            align-items: center;
            gap: 12px;
            background-color: #0f172a;
            padding: 8px 12px;
            border-radius: 8px;
            border: 1px solid #334155;
            margin-bottom: 12px;
        }

        #colorPicker {
            width: 36px;
            height: 32px;
            border: none;
            background: none;
            cursor: pointer;
        }

        #colorHex {
            font-family: monospace;
            font-size: 0.95rem;
            color: #cbd5e1;
        }

        .swatches {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        .swatch {
            height: 30px;
            border-radius: 6px;
            border: 2px solid transparent;
            cursor: pointer;
            transition: transform 0.15s;
        }

        .swatch:hover {
            transform: scale(1.08);
        }

        .swatch.active {
            border-color: #ffffff;
            box-shadow: 0 0 0 2px #3b82f6;
        }

        /* Canvas Area */
        .canvas-container {
            flex: 1;
            display: flex;
            flex-direction: column;
            background-color: #1e293b;
            border-radius: 12px;
            padding: 14px;
            border: 1px solid #334155;
        }

        #drawingCanvas {
            flex: 1;
            width: 100%;
            min-height: 500px;
            background-color: #ffffff;
            border-radius: 8px;
            cursor: crosshair;
            display: block;
        }

        .status-bar {
            display: flex;
            justify-content: space-between;
            padding-top: 10px;
            font-size: 0.85rem;
            color: #94a3b8;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 12px;
            background-color: #1e293b;
            border-top: 1px solid #334155;
            font-size: 0.88rem;
            color: #94a3b8;
        }

        footer strong {
            color: #3b82f6;
        }

        /* Responsive Layout */
        @media (max-width: 820px) {
            .workspace {
                flex-direction: column;
            }
            .toolbar {
                width: 100%;
            }
        }
    </style>
</head>
<body>

    <header class="app-header">
        <div class="logo">
            <span class="logo-icon">&#9998;</span>
            <h1>Canvas Drawing Studio</h1>
        </div>
        <div class="header-actions">
            <button id="clearBtn" class="action-btn danger-btn">Clear Canvas</button>
            <button id="saveBtn" class="action-btn primary-btn">Save as Image</button>
        </div>
    </header>

    <main class="workspace">
        <!-- Left Toolbar -->
        <aside class="toolbar">
            <div class="tool-section">
                <h3>Drawing Tools</h3>
                <div class="tool-grid">
                    <button class="tool-btn active" data-tool="brush" title="Freehand Brush">
                        <span>&#128396;</span> Brush
                    </button>
                    <button class="tool-btn" data-tool="line" title="Straight Line">
                        <span>&#9585;</span> Line
                    </button>
                    <button class="tool-btn" data-tool="rectangle" title="Rectangle">
                        <span>&#9645;</span> Rectangle
                    </button>
                    <button class="tool-btn" data-tool="circle" title="Circle">
                        <span>&#9711;</span> Circle
                    </button>
                    <button class="tool-btn" data-tool="eraser" title="Eraser">
                        <span>&#9003;</span> Eraser
                    </button>
                </div>
            </div>

            <div class="tool-section">
                <h3>Shape Style</h3>
                <label class="checkbox-label">
                    <input type="checkbox" id="fillShape">
                    <span>Fill Shapes (Rect / Circle)</span>
                </label>
            </div>

            <div class="tool-section">
                <h3>Stroke Width: <span id="widthValue">5</span>px</h3>
                <input type="range" id="lineWidth" min="1" max="40" value="5" class="slider">
            </div>

            <div class="tool-section">
                <h3>Color Palette</h3>
                <div class="color-picker-row">
                    <input type="color" id="colorPicker" value="#1e293b">
                    <span id="colorHex">#1E293B</span>
                </div>
                <div class="swatches">
                    <button class="swatch active" style="background-color: #1e293b;" data-color="#1e293b"></button>
                    <button class="swatch" style="background-color: #ef4444;" data-color="#ef4444"></button>
                    <button class="swatch" style="background-color: #f97316;" data-color="#f97316"></button>
                    <button class="swatch" style="background-color: #eab308;" data-color="#eab308"></button>
                    <button class="swatch" style="background-color: #22c55e;" data-color="#22c55e"></button>
                    <button class="swatch" style="background-color: #3b82f6;" data-color="#3b82f6"></button>
                    <button class="swatch" style="background-color: #8b5cf6;" data-color="#8b5cf6"></button>
                    <button class="swatch" style="background-color: #ec4899;" data-color="#ec4899"></button>
                </div>
            </div>
        </aside>

        <!-- Drawing Canvas Area -->
        <section class="canvas-container">
            <canvas id="drawingCanvas"></canvas>
            <div class="status-bar">
                <span id="activeToolText">Tool: Brush</span>
                <span id="coordsText">X: 0, Y: 0</span>
            </div>
        </section>
    </main>

    <footer>
        <p>HTML5 Canvas Drawing Application &bull; Designed &amp; Developed by <strong>[Your Name Here]</strong></p>
    </footer>

    <script>
        const canvas = document.getElementById("drawingCanvas");
        const ctx = canvas.getContext("2d");

        // UI Controls
        const toolButtons = document.querySelectorAll(".tool-btn");
        const colorPicker = document.getElementById("colorPicker");
        const colorHex = document.getElementById("colorHex");
        const swatches = document.querySelectorAll(".swatch");
        const lineWidthSlider = document.getElementById("lineWidth");
        const widthValueText = document.getElementById("widthValue");
        const fillShapeCheckbox = document.getElementById("fillShape");
        const clearBtn = document.getElementById("clearBtn");
        const saveBtn = document.getElementById("saveBtn");
        const activeToolText = document.getElementById("activeToolText");
        const coordsText = document.getElementById("coordsText");

        // Application State
        let isDrawing = false;
        let currentTool = "brush";
        let currentColor = "#1e293b";
        let brushWidth = 5;
        let startX = 0;
        let startY = 0;
        let canvasSnapshot = null;

        // Initialize Canvas Resolution & White Background
        function initCanvas() {
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
            fillWhiteBackground();
        }

        function fillWhiteBackground() {
            ctx.fillStyle = "#ffffff";
            ctx.fillRect(0, 0, canvas.width, canvas.height);
        }

        window.addEventListener("load", initCanvas);

        // Preserve drawing when window resizes
        window.addEventListener("resize", () => {
            const tempImage = ctx.getImageData(0, 0, canvas.width, canvas.height);
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
            fillWhiteBackground();
            ctx.putImageData(tempImage, 0, 0);
        });

        // Get accurate mouse/touch coordinates relative to canvas
        function getCoordinates(e) {
            const rect = canvas.getBoundingClientRect();
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            return {
                x: Math.round(clientX - rect.left),
                y: Math.round(clientY - rect.top)
            };
        }

        // Drawing Shape Functions
        function drawLine(x1, y1, x2, y2) {
            ctx.beginPath();
            ctx.moveTo(x1, y1);
            ctx.lineTo(x2, y2);
            ctx.stroke();
        }

        function drawRectangle(x1, y1, x2, y2) {
            const width = x2 - x1;
            const height = y2 - y1;
            ctx.beginPath();
            if (fillShapeCheckbox.checked) {
                ctx.fillRect(x1, y1, width, height);
            } else {
                ctx.strokeRect(x1, y1, width, height);
            }
        }

        function drawCircle(x1, y1, x2, y2) {
            const radius = Math.sqrt(Math.pow(x2 - x1, 2) + Math.pow(y2 - y1, 2));
            ctx.beginPath();
            ctx.arc(x1, y1, radius, 0, 2 * Math.PI);
            if (fillShapeCheckbox.checked) {
                ctx.fill();
            } else {
                ctx.stroke();
            }
        }

        // Mouse / Touch Event Handlers
        function startDrawing(e) {
            isDrawing = true;
            const pos = getCoordinates(e);
            startX = pos.x;
            startY = pos.y;

            ctx.beginPath();
            ctx.lineWidth = brushWidth;
            ctx.lineCap = "round";
            ctx.lineJoin = "round";

            const strokeStyle = currentTool === "eraser" ? "#ffffff" : currentColor;
            ctx.strokeStyle = strokeStyle;
            ctx.fillStyle = strokeStyle;

            // Save canvas state before dragging shapes (Line, Rectangle, Circle)
            canvasSnapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);

            if (currentTool === "brush" || currentTool === "eraser") {
                ctx.moveTo(startX, startY);
                ctx.lineTo(startX, startY);
                ctx.stroke();
            }
        }

        function drawing(e) {
            const pos = getCoordinates(e);
            coordsText.textContent = `X: ${pos.x}, Y: ${pos.y}`;

            if (!isDrawing) return;

            if (currentTool === "brush" || currentTool === "eraser") {
                ctx.lineTo(pos.x, pos.y);
                ctx.stroke();
            } else {
                // Restore previous canvas state for live shape preview
                ctx.putImageData(canvasSnapshot, 0, 0);

                if (currentTool === "line") {
                    drawLine(startX, startY, pos.x, pos.y);
                } else if (currentTool === "rectangle") {
                    drawRectangle(startX, startY, pos.x, pos.y);
                } else if (currentTool === "circle") {
                    drawCircle(startX, startY, pos.x, pos.y);
                }
            }
        }

        function stopDrawing() {
            isDrawing = false;
            ctx.closePath();
        }

        // Canvas Listeners (Mouse + Touch support)
        canvas.addEventListener("mousedown", startDrawing);
        canvas.addEventListener("mousemove", drawing);
        canvas.addEventListener("mouseup", stopDrawing);
        canvas.addEventListener("mouseleave", stopDrawing);

        canvas.addEventListener("touchstart", (e) => { e.preventDefault(); startDrawing(e); });
        canvas.addEventListener("touchmove", (e) => { e.preventDefault(); drawing(e); });
        canvas.addEventListener("touchend", stopDrawing);

        // Tool Selection
        toolButtons.forEach((btn) => {
            btn.addEventListener("click", () => {
                document.querySelector(".tool-btn.active").classList.remove("active");
                btn.classList.add("active");
                currentTool = btn.dataset.tool;
                activeToolText.textContent = `Tool: ${currentTool.charAt(0).toUpperCase() + currentTool.slice(1)}`;
            });
        });

        // Stroke Width Control
        lineWidthSlider.addEventListener("input", () => {
            brushWidth = lineWidthSlider.value;
            widthValueText.textContent = brushWidth;
        });

        // Color Picker & Swatches
        function updateColor(newColor) {
            currentColor = newColor;
            colorPicker.value = newColor;
            colorHex.textContent = newColor.toUpperCase();
        }

        colorPicker.addEventListener("input", (e) => {
            document.querySelector(".swatch.active")?.classList.remove("active");
            updateColor(e.target.value);
        });

        swatches.forEach((swatch) => {
            swatch.addEventListener("click", () => {
                document.querySelector(".swatch.active")?.classList.remove("active");
                swatch.classList.add("active");
                updateColor(swatch.dataset.color);
            });
        });

        // Clear Canvas
        clearBtn.addEventListener("click", () => {
            fillWhiteBackground();
        });

        // Download Artwork as PNG
        saveBtn.addEventListener("click", () => {
            const link = document.createElement("a");
            link.download = `canvas-drawing-${Date.now()}.png`;
            link.href = canvas.toDataURL("image/png");
            link.click();
        });
    </script>
</body>
</html>


## OUTPUT
<img width="1917" height="1071" alt="Screenshot 2026-12-09 212433" src="https://github.com/user-attachments/assets/6df4ff0c-c3af-4cbc-916c-933d51812426" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
