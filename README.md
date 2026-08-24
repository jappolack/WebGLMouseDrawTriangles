# WebGL Mouse Draw Triangles

A minimal WebGL 1.0 example that draws colored triangles from mouse clicks.

## Run

WebGL shader scripts should be loaded through a local web server. From the project directory, run:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000/mouseDrawTriangles.html](http://localhost:8000/mouseDrawTriangles.html) in a browser with WebGL enabled.

## Use

Click the canvas three times to create a triangle. Each additional group of three clicks creates another triangle. Vertex colors cycle through black, red, yellow, green, blue, magenta, and cyan.

The canvas is 512 x 512 pixels and supports up to 200 triangles.

## Project Files

- `mouseDrawTriangles.html` contains the canvas and inline vertex and fragment shaders.
- `mouseDrawTriangles.js` initializes WebGL, stores click vertices, assigns colors, and renders the triangles.
- `Common/MV.js` provides the vector and flattening helpers used by the demo.
- `Common/InitShaders.js` compiles and links the inline shaders.
- `Common/webgl-utils.js` creates the WebGL context and provides animation-frame compatibility.

## Requirements

- A modern browser with WebGL support.
- Python 3, or another local static HTTP server.

File names are case-sensitive on Linux, so `Common/InitShaders.js` must retain its capital `I`.