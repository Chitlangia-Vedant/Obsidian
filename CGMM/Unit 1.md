# Components
- Computer
- Graphics Software
- Graphics Card (GPU)
- Monitor
- Input Devices (Mouse, Keyboard, Scanner)

# Types of Computer Graphics
1. Raster Graphics
	Made of pixels
	Used in photographs
	Examples: JPG, PNG
2. Vector Graphics
	images created using mathematical formulas
	Made using lines and shapes
	Can be resized without losing quality
	Examples: SVG, A1

| Feature | Raster Graphics | Vector Graphics |
| :--- | :--- | :--- |
| Basic Unit | Pixels | Mathematical Shapes |
| Resolution | Resolution Dependent | Resolution Independent |
| Quality on Zoom | Becomes blurry | Remains sharp |
| File Size | Large | Small |
| Editing | Pixel Editing | Object Editing |
| Best For | Photos | Logos, Icons, Illustrations |
| Printing | Less suitable at low resolution | Excellent |
| Zooming | Limited | Unlimited |
| Creation | Camera, Scanner | Drawing Software |

## Raster Graphics
* Mobile Camera Photos
* Facebook Images
* Instagram Pictures
* Wallpapers
* MRI Images
* CT Scans
## Vector Graphics
* Company Logos
* Traffic Signs
* Maps
* Engineering Drawings
* Icons
* Business Cards

# Digital Media Workflow

A digital media project usually follows these steps:

1. **Idea:** Conceptualize project goals, target audience, and core message.
2. **Planning:** Define scope, create a roadmap, allocate resources, and set timelines.
3. **Design:** Create visual elements, UI/UX mockups, and style guides.
4. **Development:** Build the project using code, media assets, and functionality.
5. **Testing:** Identify bugs, ensure functionality, and verify user experience.
6. **Publishing:** Launch the project to the target platforms (web, app stores, social).
7. **Marketing:** Promote the project to reach and engage the audience.

# Adaptive Bitrate Streaming
```mermaid
flowchart TD
    N1["1. Original Video"] --> N2["2. Video Encoder"]
    N2 --> N3["<b>3. Multiple Quality Versions Created</b><br/>• 240p (300 kbps)<br/>• 360p (700 kbps)<br/>• 480p (1 Mbps)<br/>• 720p (3 Mbps)<br/>• 1080p (5 Mbps)"]
    N3 --> N4["4. Streaming Server"]
    N4 --> N5["5. Internet / Network"]
    N5 --> N6["6. User Media Player"]
    N6 --> N7["<b>7. Adaptive Bitrate Logic</b><br/>Player continuously monitors network conditions<br/>(bandwidth, packet loss, latency) and selects<br/>the most suitable quality for smooth playback."]
    N7 --> N8["<b>8. Quality Selection Based on Network Speed</b><br/>• High speed → Play 1080p<br/>• Medium speed → Switch to 720p<br/>• Low speed → Switch to 480p/360p<br/>• Very low speed → Switch to 240p"]
    N8 -.->|Selects best quality for smooth playback| N6
```
## Working of Adaptive Bitrate Streaming

1. The original video is encoded into multiple resolutions and bitrates.
2. These versions are stored on a streaming server.
3. When the user starts watching, the player estimates the available
4. internet speed.
5. The player downloads the highest-quality segment that the network can
6. support.
7. If bandwidth decreases, the player automatically switches to a lower
8. bitrate.
9. If bandwidth improves, it switches back to a higher-quality stream.

# Colour System

| Feature | RGB | CMYK | HSV |
| :--- | :--- | :--- | :--- |
| Full Form | Red, Green, Blue | Cyan, Magenta, Yellow, Black | Hue, Saturation, Value |
| Type | Additive | Subtractive | Perceptual |
| Used In | Screens, TVs, mobiles | Printers | Image editing, graphics software |
| Base | Light | Ink | Human color perception |
| Example | (255, 0, 0) = Red | C=0, M=100, Y=100, K=0 = Red | H=120°, S=100%, V=100% = Bright Green |
# Graphics Pipeline
The Graphics Pipeline is a step-by-step process used by a computer to convert a 3D object
(made of points and shapes) into a 2D image that appears on your computer or mobile screen.

# Visual Communication
Visual Communication is the communication of information through visual aids such
as images, symbols, diagrams, graphs, animations, videos, colors, and typography to
make information easier to understand.

```mermaid
flowchart TD
    N1["<b>1. SENDER</b><br/>The person or organisation<br/>who creates the message<br/>and wants to communicate<br/>it to others."]
    N2["<b>2. VISUAL MESSAGE</b><br/><i>(Image/Chart/Video)</i><br/>The idea or information<br/>is encoded in a visual<br/>form for easy and quick<br/>understanding."]
    N3["<b>3. COMMUNICATION MEDIUM</b><br/><i>(Screen, Poster, Book)</i><br/>The channel or medium<br/>through which the visual<br/>message is sent to the<br/>receiver."]
    N4["<b>4. RECEIVER</b><br/>The person or audience<br/>who receives the visual<br/>message."]
    N5["<b>5. UNDERSTANDING</b><br/>The receiver interprets<br/>the message and<br/>understands its meaning."]

    N1 --> N2 --> N3 --> N4 --> N5
```

# Drawing Algorithms
In Computer Graphics, a line drawing algorithm is used to determine the pixels that should be illuminated on a raster display to
represent a straight line between two points. The main objective is to draw a line accurately while minimizing computation time.

The three most commonly used line drawing algorithms are:
1. Digital Differential Analyzer (DDA) Algorithm
2. Bresenham's Line Drawing Algorithm
3. Midpoint Line Drawing Algorithm

## Digital Differential Analyzer (DDA) Algorithm

The **DDA algorithm** is an incremental scan conversion algorithm that calculates intermediate points of a line using floating-point arithmetic.

### Algorithm

1. Given two endpoints $(x_1, y_1)$ and $(x_2, y_2)$, calculate:
   * $dx = x_2 - x_1$
   * $dy = y_2 - y_1$
2. Compute:
   * $\text{steps} = \max(|dx|, |dy|)$
3. Calculate increments:
   * $X_{\text{inc}} = dx / \text{steps}$
   * $Y_{\text{inc}} = dy / \text{steps}$
4. Start from $(x_1, y_1)$.
5. Add the increments repeatedly and round the coordinates to the nearest integer.

### Advantages of DDA (Digital Differential Analyzer) Algorithm

1. **Simple to implement** – The algorithm is easy to understand and code.
2. **Works for all line slopes** – It can draw lines with positive, negative, steep, or shallow slopes.
3. **Produces smooth lines** – It calculates intermediate points accurately using small increments.

### Disadvantages of DDA Algorithm

1. **Uses floating-point arithmetic** – This makes it slower than integer-based algorithms like Bresenham's.
2. **Rounding errors** – Floating-point calculations require rounding, which can cause small inaccuracies in the plotted line.
3. **Less efficient** – It performs more computations than Bresenham's Line Algorithm.
4. **Accumulated error** – Repeated addition of fractional values can introduce cumulative errors over long lines.

## Bresenham's Line Drawing Algorithm

The **Bresenham algorithm** uses only integer arithmetic to determine the nearest pixel, making it much faster and more efficient than the DDA algorithm.

**Bresenham's Line Drawing Algorithm** is a raster graphics algorithm used to draw a straight line between two points on a computer screen. It selects the pixel closest to the actual line using **only integer arithmetic**, making it faster and more efficient than the DDA algorithm.

### Why is Bresenham's Algorithm Used?

* To draw straight lines quickly.
* Uses only **integer addition and subtraction**.
* Avoids floating-point operations.
* Produces accurate and smooth lines.

