# Mandelbrot & Julia Set Explorer

Explore how a complex map changes when you vary its parameter or starting point. This research visualization tool pairs fractal images with individual orbits across 11 map options.

## Try it

[Download Mandelbrot-Explorer.html](https://github.com/Ali91154216138/Mandelbrot-Explorer/raw/refs/heads/main/Mandelbrot-Explorer.html) and open the saved file in a modern desktop browser. It runs offline.

1. Choose **Quadratic · z² + c** and **Julia & orbit**. Set both parts of **Fixed c** to zero.
2. Compare the real starting points 0.5 and 2. Repeated squaring sends the first toward zero and the second away from it.
3. Choose **Video** → **Julia** → **Pentagon** and drag a corner to change the parameter path. Custom polygons support 3–256 sides.

**Save PNG** captures an image. **Save CSV** exports orbit data. **Render MP4** needs browser support for H.264 encoding. Alternatively, choose **Save render script** and run `node Mandelbrot-Video.cjs` with Node.js and FFmpeg with libx264 installed.

## Checks and limits

Tests covered quadratic orbits, both image planes for all 11 options, polygon paths and a 24-frame 720p offline MP4. Desktop browser checks covered the orbit view, animated preview, pause, custom polygons and render options. Browser downloads and phone use remain unverified.

“No escape by N” describes a finite computation. An orbit may still escape later.
