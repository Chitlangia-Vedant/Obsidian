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
### Example
* **Example:** Start $(1, 1)$ to End $(10, 6)$ ($\Delta x = 9$, $\Delta y = 5$, $m = 0.55$)
* **Progression:** $(1, 1) \rightarrow (11, 1.55) \rightarrow (12, 2.11)$ – rounded to pixels
* **Characteristics:**
  * Uses Floating-Point Arithmetic
  * Simple to Implement
  * Slower due to rounding operations
  * Increments by $\Delta x$ and $\Delta y$

## Bresenham's Line Drawing Algorithm

The **Bresenham algorithm** uses only integer arithmetic to determine the nearest pixel, making it much faster and more efficient than the DDA algorithm.

**Bresenham's Line Drawing Algorithm** is a raster graphics algorithm used to draw a straight line between two points on a computer screen. It selects the pixel closest to the actual line using **only integer arithmetic**, making it faster and more efficient than the DDA algorithm.

### Why is Bresenham's Algorithm Used?

* To draw straight lines quickly.
* Uses only **integer addition and subtraction**.
* Avoids floating-point operations.
* Produces accurate and smooth lines.
### Working Principle

Suppose we want to draw a line from $(x_1, y_1)$ to $(x_2, y_2)$.

For the case where **$0 \le \text{slope} \le 1$**:

1. Calculate:
   * $\Delta x = x_2 - x_1$
   * $\Delta y = y_2 - y_1$
2. Compute the initial decision parameter:
   * $p_0 = 2\Delta y - \Delta x$
3. Start from the first point $(x_1, y_1)$.
4. At each step:
   * Increment $x$ by 1.
   * If $p < 0$:
     * Choose **East (E)** pixel.
     * $y$ remains the same.
     * Update: $p = p + 2\Delta y$
   * Otherwise ($p \ge 0$):
     * Choose **North-East (NE)** pixel.
     * Increase $y$ by 1.
     * Update: $p = p + 2\Delta y - 2\Delta x$
5. Repeat until the end point is reached.
### Advantages

* Very fast.
* Uses only integers (no decimal calculations).
* More accurate than the DDA algorithm.
* Widely used in computer graphics.

### Disadvantages

* The basic version works directly for lines with slope between **0 and 1**.
* Extra logic is needed for other slopes.

### Example
* **Example:** Start $(1, 1)$ to End $(10, 6)$ (compares distances $d_1, d_2$ to select integer pixel coordinates)
* **Characteristics:**
  * Uses Only Integer Arithmetic
  * Very Efficient and Fast
  * Avoids Floating-Point calculations
  * Chooses pixel based on error accumulation (decision variable $d$)

## Midpoint Line Drawing Algorithm

The **Midpoint Line Drawing Algorithm** is used to draw a straight line on a computer screen by selecting the pixel that is **closest to the actual line**. Instead of checking every possible pixel, it checks the **midpoint** between two candidate pixels to decide which one is closer to the line. Like Bresenham's algorithm, it uses **integer arithmetic**, so it is fast and efficient.

### Basic Idea

Suppose the current pixel is $(x, y)$. The next pixel can only be one of these:

* **East (E)** → $(x + 1, y)$
* **North-East (NE)** → $(x + 1, y + 1)$

The algorithm calculates the **midpoint** between these two pixels.  
If the midpoint lies **below the line**, choose **NE**.  
If the midpoint lies **above the line**, choose **E**.

### Steps of the Algorithm (Slope $0 \le m \le 1$)

1. **Step 1:** Find:
   * $\Delta x = x_2 - x_1$
   * $\Delta y = y_2 - y_1$
2. **Step 2:** Calculate the initial decision parameter:
   * $d = \Delta y - \frac{\Delta x}{2}$
3. **Step 3:** Start from the first point $(x_1, y_1)$ and plot it.
4. **Step 4:** Repeat until the end point $(x_2, y_2)$ is reached:
   * Increment $x$ by $1$ ($x = x + 1$).
   * If $d < 0$ (midpoint lies **above** the line):
     * Choose the **East (E)** pixel.
     * $y$ remains the same.
     * Update: $d = d + \Delta y$
   * Otherwise ($d \ge 0$, midpoint lies **below or on** the line):
     * Choose the **North-East (NE)** pixel.
     * Increment $y$ by $1$ ($y = y + 1$).
     * Update: $d = d + \Delta y - \Delta x$
   * Plot the new pixel $(x, y)$.

### Advantages

* Faster than DDA.
* Uses mostly integer arithmetic.
* Produces accurate lines.
* Efficient for raster graphics.

### Disadvantages

* The basic algorithm is designed for slopes between **0 and 1**.
* Additional logic is needed for steep or negative slopes.
### Example
* **Example:** Start $(1, 1)$ to End $(10, 6)$ (evaluates midpoint $M(x_i + 1, y_i + 0.5)$ between $E(x_i + 1, y_i)$ and $NE(x_i + 1, y_i + 1)$)
* **Characteristics:**
  * Uses Integer Arithmetic
  * Evaluates Midpoint to Determine Pixel
  * Similar efficiency to Bresenham's
  * Incremental approach based on $F(x, y) = 0$

## Comparison

| Feature            | DDA                       | Bresenham                                | Midpoint                                       |
| :----------------- | :------------------------ | :--------------------------------------- | :--------------------------------------------- |
| Calculation Method | Floating-point            | Integer                                  | Integer (Midpoint test)                        |
| Speed              | Slow                      | Fastest                                  | Fast                                           |
| Accuracy           | Moderate                  | High                                     | High                                           |
| Rounding Error     | Yes                       | No                                       | No                                             |
| Performance        | Good                      | Best                                     | Very Good                                      |
| Implementation     | Easy                      | Moderate                                 | Moderate                                       |
| Applications       | Learning, simple graphics | Games, CAD, printers, real-time graphics | Raster graphics, graphics libraries, education |

| Algorithm | Advantages                                    | Disadvantages                                             |
| :-------- | :-------------------------------------------- | :-------------------------------------------------------- |
| DDA       | Easy to understand and implement              | Slower, uses floating-point arithmetic, rounding errors   |
| Bresenham | Fast, accurate, integer arithmetic, efficient | Slightly more complex to implement                        |
| Midpoint  | Accurate, efficient, simple decision logic    | Basic version requires modifications for different slopes |
# Circle Drawing Algorithm

A Circle Drawing Algorithm is a step-by-step procedure that helps the computer decide which pixels should be turned ON to create the appearance of a circle.

## Why Do We Need a Circle Drawing Algorithm?

A computer screen consists of millions of tiny square pixels. For example, consider a small part of a screen:

□ □ □ □ □ □ □  
□ □ □ □ □ □ □  
□ □ □ □ □ □ □  

If we want to draw a circle, the computer must determine **which pixels should be colored** and **which should remain blank**.

## Types of Circle Drawing Algorithms

The most common circle drawing algorithms are:

1. **Polynomial Method (Equation Method)**
2. **Trigonometric Method**
3. **Bresenham Circle Algorithm**
4. **Midpoint Circle Algorithm (Most Popular)**

## 1. Polynomial Method (Equation Method)

**The Polynomial (Equation) Method is a circle drawing technique that uses the mathematical equation of a circle to calculate the coordinates $(x, y)$ of pixels lying on the circle.**

It is mainly used for **understanding the basic concept of circle drawing**. Modern graphics systems usually use faster algorithms such as the Midpoint Circle Algorithm.

### Basic Idea

Suppose you have a compass and want to draw a circle on paper.

The compass keeps the pencil at the **same distance from the center** while moving around it.

Similarly, in computer graphics:

* Every point on the circle is at the **same distance (radius)** from the center.
* The computer calculates these points using the circle equation.
### How Does the Algorithm Work?

The algorithm follows these steps:

1. **Step 1: Choose the center and radius**
   * **Example:** $\text{Center} = (0, 0)$, $\text{Radius} = 5$
2. **Step 2: Use the circle equation**
   * $x^2 + y^2 = 25$
3. **Step 3: Calculate $y$ for each value of $x$**
   * Rearranging the equation: $y = \sqrt{r^2 - x^2}$
   * The computer starts with $x = 0$ and continues until $x = r$.
4. **Step 4: Plot the calculated pixel**
   * After finding the value of $y$, the corresponding pixel is turned ON.
5. **Step 5: Use Symmetry**
   * A circle is symmetrical. Once one point is calculated, the remaining points can be obtained by reflecting it across the axes.
   * For example, if one point is $(3, 4)$, then the other symmetric points are:
     * $(3, 4), (-3, 4)$
     * $(3, -4), (-3, -4)$
     * $(4, 3), (-4, 3)$
     * $(4, -3), (-4, -3)$
   * Thus, one calculation generates **eight points**, reducing the amount of computation.

### Advantages

* Very easy to understand and implement.
* Directly uses the mathematical equation of a circle.
* Useful for learning the fundamentals of computer graphics.
* Produces accurate mathematical points on the circle.

### Disadvantages

* Requires **square root calculations**, which are computationally expensive.
* Produces floating-point values that must be rounded to the nearest pixel.
* Slower than modern algorithms such as the **Midpoint Circle Algorithm** and **Bresenham Circle Algorithm**.
* Not suitable for high-speed real-time graphics applications.

## Trigonometric Method for Circle Drawing

The **Trigonometric Method** is one of the simplest methods used to draw a circle in computer graphics. It uses the mathematical functions **sine (sin)** and **cosine (cos)** to calculate the coordinates of points on the circle.

In simple words: **The Trigonometric Method draws a circle by moving around its center at different angles (0° to 360°) and calculating the $x$ and $y$ coordinates of each point using sine and cosine functions.**

Although this method is easy to understand, it is slower than the **Bresenham Circle Algorithm** and the **Midpoint Circle Algorithm** because trigonometric calculations require more computation.

### Basic Idea

A circle can be represented mathematically by:

* **Center** $= (h, k)$, **Radius** $= r$

The coordinates of any point on the circle are calculated as:

* $x = h + r \cos \theta$
* $y = k + r \sin \theta$

Where:

* $h =$ x-coordinate of the center
* $k =$ y-coordinate of the center
* $r =$ radius
* $\theta =$ angle ($0^\circ$ to $360^\circ$)
### Step-by-Step Algorithm

1. **Step 1: Input**
   * Enter: Center $(h, k)$, Radius $(r)$
   * **Example:** $\text{Center} = (0, 0)$, $\text{Radius} = 5$
2. **Step 2: Start from $0^\circ$**
   * $\theta = 0^\circ$
   * Calculate:
     * $x = 5 \cos 0^\circ = 5$
     * $y = 5 \sin 0^\circ = 0$
   * **Pixel:** $(5, 0)$
3. **Step 3: Increase the Angle**
   * Increase the angle by a small amount (e.g., $30^\circ$, $10^\circ$, $5^\circ$, or $1^\circ$).
   * **Example:** $\theta = 30^\circ$
     * $\cos 30^\circ = 0.866$
     * $\sin 30^\circ = 0.5$
   * Therefore:
     * $x = 5 \times 0.866 = 4.33$
     * $y = 5 \times 0.5 = 2.5$
   * **Rounded pixel:** $(4, 3)$
4. **Step 4: Continue Until $360^\circ$**
   * Repeat the calculations for: $0^\circ, 30^\circ, 60^\circ, 90^\circ, 120^\circ, 150^\circ, 180^\circ, 210^\circ, 240^\circ, 270^\circ, 300^\circ, 330^\circ, 360^\circ$

### Advantages

* Simple and easy to understand.
* Directly based on mathematical formulas.
* Produces accurate points on the circle.
* Suitable for learning geometry and computer graphics concepts.

### Disadvantages

* Requires **sine** and **cosine** calculations, which are computationally expensive.
* Slower than **Bresenham** and **Midpoint Circle** algorithms.
* Rounding floating-point values to pixel positions may cause small inaccuracies.
* Not preferred for real-time graphics or game rendering.

## Bresenham Circle Drawing Algorithm

**Bresenham Circle Drawing Algorithm** is an efficient algorithm used in computer graphics to draw a circle using **only integer arithmetic (addition and subtraction)**. It avoids slow operations such as square roots, multiplication, division, and trigonometric functions.

**Simple Definition:** Bresenham Circle Algorithm is a fast method for drawing a circle by selecting the nearest pixels using a decision parameter and the symmetry of the circle.

### Why Do We Need Bresenham Circle Algorithm?

A computer screen is made of tiny square **pixels**. When we want to draw a circle, the computer cannot draw a smooth curve directly. Instead, it must decide **which pixels are closest to the ideal circle**.

**Example: Ideal Circle — Pixels on Screen**

```text
    ■ ■
   ■   ■
  ■     ■
   ■   ■
    ■ ■
```

### Steps of the Algorithm

1. Input radius $r$.
2. Initialize $x = 0$ and $y = r$.
3. Calculate the initial decision parameter: $d = 3 - 2r$.
4. Repeat while $x \le y$:
   * Plot all 8 symmetric points.
   * If $d < 0$:
     * $d = d + 4x + 6$
   * Else:
     * $d = d + 4(x - y) + 10$
     * $y = y - 1$
   * $x = x + 1$

### Pseudocode

```text
Input radius r
x = 0, y = r
d = 3 - 2r
while x <= y
    Plot 8 symmetric points
    if d < 0
        d = d + 4x + 6
    else
        d = d + 4(x - y) + 10
        y = y - 1
    x = x + 1
```

### Advantages

* Very fast
* Uses only integer arithmetic
* No square roots or trigonometric functions
* Efficient due to 8-way symmetry
* Simple to implement
* Suitable for real-time graphics

### Disadvantages

* Mainly used for circles; other curves require different algorithms.
* On low-resolution displays, the circle edges may still appear slightly jagged because pixels are square.

## Midpoint Circle Algorithm

The **Midpoint Circle Algorithm** is one of the **fastest and most widely used algorithms** in computer graphics for drawing a circle on a raster (pixel-based) display. It was developed as an improvement over the **Polynomial** and **Trigonometric** methods because it uses **only integer arithmetic (addition and subtraction)** instead of square roots and trigonometric functions.

> "The Midpoint Circle Algorithm is an efficient algorithm that draws a circle by selecting the nearest pixel at each step using a decision parameter and the eight-way symmetry of a circle."

### Basic Idea

At every step, there are **two possible pixels** to choose from:

```text
      Current Pixel
            •
           / \
    East (E)  South-East (SE)
```

The algorithm checks the **midpoint** between these two candidate pixels.

* If the midpoint is **inside the circle**, choose the **East (E)** pixel.
* If the midpoint is **outside or on the circle**, choose the **South-East (SE)** pixel.

This decision is made using a **decision parameter**.

### Why only one-eighth of the circle?

A circle is **symmetric**. Once you calculate one point $(x, y)$, you automatically get the other **7 points**. For every point $(x, y)$, plot:

* $(x, y)$
* $(y, x)$
* $(-x, y)$
* $(-y, x)$
* $(-x, -y)$
* $(-y, -x)$
* $(x, -y)$
* $(y, -x)$

So the algorithm only computes **1/8 of the circle**, making it much faster.
### How it works

Suppose the circle has:

* **Center** $= (0, 0)$
* **Radius** $= r$

Start from the **top of the circle**:

* $x = 0$
* $y = r$

Initial decision parameter: $p = 1 - r$

Then repeat:

* If $p < 0$:
  * Choose **East**
  * $x = x + 1$
  * $y$ remains the same
  * Update: $p = p + 2x + 1$
* If $p \ge 0$:
  * Choose **South-East**
  * $x = x + 1$
  * $y = y - 1$
  * Update: $p = p + 2x + 1 - 2y$
* Continue until: $x \ge y$

## Comparison

| Method | Basic Idea | Mathematical Operations | Speed | Accuracy | Applications |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Polynomial Method (Equation Method)** | Uses the circle equation $x^2 + y^2 = r^2$ to calculate points | Square root calculations | Slow | Good | Educational purposes, simple graphics programs |
| **Trigonometric Method** | Uses $x = r \cos \theta$ and $y = r \sin \theta$ | Sin and Cos calculations | Slow | Very good | CAD software, simulations, animation |
| **Bresenham Circle Algorithm** | Uses integer calculations to choose the nearest pixel | Addition and subtraction only | Fast | High | Computer graphics, games, old graphics systems |
| **Midpoint Circle Algorithm** | Checks the midpoint to decide the next pixel | Integer calculations only | Very Fast | High | Modern graphics systems, games, GUI design |
# Polygon Filling Techniques

## What is Polygon Filling?

A **polygon** is a closed shape made by joining three or more straight lines.

Examples of polygons:

* Triangle
* Rectangle
* Pentagon
* Hexagon

After drawing only the boundary of a polygon, the inside remains empty.

**Polygon Filling** is the process of **coloring or filling the inside area of a polygon**.

**Polygon Filling is the process of coloring all the pixels inside a closed polygon while leaving the outside pixels unchanged.**

## Types of Polygon Filling Techniques

There are three main polygon filling techniques:

1. **Scan-Line Fill Algorithm**
2. **Boundary Fill Algorithm**
3. **Flood Fill Algorithm**

---

## 1. Scan-Line Fill Algorithm

The **Scan-Line Fill Algorithm** fills a polygon **one horizontal line (scan line) at a time**. Instead of checking every pixel individually, it fills the pixels **between the left and right edges** of the polygon on each scan line. It is one of the **fastest and most commonly used** polygon filling methods.

### Basic Idea
Imagine moving a ruler from the **top** of a polygon to the **bottom**. For every horizontal line:
1. Find where the line enters the polygon.
2. Find where it leaves the polygon.
3. Fill all pixels between these two points.

### Algorithm Steps
1. **Define Polygon:** Store edges and build the Active Edge Table.
2. **Find Min/Max Y:** Determine the vertical scan range.
3. **Iterate Scan Lines:** Move the scan line from $Y_{\min}$ to $Y_{\max}$.
4. **Intersect Scan Line with Edges:** Find the $X$-intersections along the current scan line.
5. **Sort Intersections:** Order the intersection points by $X$-coordinate.
6. **Fill Spans:** Shade pixels between pairs of intersections (e.g., on scan line $Y = 5$, entering at $P_1(3, 5)$ and leaving at $P_2(8, 5)$ fills pixels $(3, 5), (4, 5), \dots, (8, 5)$).

### Advantages
* Very fast.
* Efficient for large polygons.
* Requires less memory.
* Used in computer graphics hardware.
* Suitable for games and CAD software.

### Disadvantages
* More difficult to implement.
* Requires careful handling of vertices.

### Applications
* **Computer Graphics:** Filling 2D and 3D shapes.
* **Video Games:** Rendering game objects.

---

## 2. Boundary Fill Algorithm

The **Boundary Fill Algorithm** starts from a point inside the polygon and continues filling pixels **until it reaches the boundary color**.

### Basic Idea
Imagine pouring water inside a closed container. The water spreads everywhere until it touches the walls.
* **Water** = Fill color
* **Container wall** = Boundary color

### Algorithm Steps
1. Select a point inside the polygon.
2. Check whether it is the boundary color.
3. If not, fill the pixel.
4. Move to neighboring pixels.
5. Repeat until the boundary is reached.

### Advantages
* Simple to understand.
* Easy to implement.
* Works well for closed polygons.

### Disadvantages
* The boundary must be completely closed.
* Slower than Scan-Line Fill.
* May use more memory for large regions.

---

## 3. Flood Fill Algorithm

The **Flood Fill Algorithm** fills **all connected pixels that have the same color**. It does **not stop because of a boundary color**; instead, it stops when the neighboring pixels have a different color. This is the algorithm used in the **Paint Bucket Tool** of many drawing programs.

### Basic Idea
Imagine spilling ink on white paper. The ink spreads to every connected white area but stops where another color begins.

### Algorithm Steps
1. Select a starting pixel.
2. Save its original color.
3. Replace it with the new color.
4. Check neighboring pixels.
5. Continue until no connected pixels of the original color remain.

### Real-Life Example
Suppose you have a white wall with a blue door. When you paint the wall, only the connected white area changes color while the blue door remains unchanged.

### Advantages
* Very easy to implement.
* Works well in paint programs.
* Suitable for connected regions.

### Disadvantages
* Slower for very large images.
* Consumes more memory due to recursive or stack-based processing.

---

## Comparison of Polygon Filling Techniques

| Feature | Scan-Line Fill | Boundary Fill | Flood Fill |
| :--- | :--- | :--- | :--- |
| **Filling Method** | Fills between edge intersections on each horizontal scan line | Fills until the boundary color is reached | Fills all connected pixels of the same color |
| **Starting Point Required** | No | Yes | Yes |
| **Boundary Color Needed** | No | Yes | No |
| **Speed** | Very Fast | Medium | Medium |
| **Memory Usage** | Low | Medium | Medium to High |
| **Best Applications** | Games, CAD, Graphics Rendering | Closed Shapes | Paint and Image Editing Software |
# Windowing and Clipping

When drawing graphics on a computer screen, sometimes we do **not want to display the entire image**. Instead, we display only a selected part of it using **Windowing** and **Clipping**.

These techniques are widely used in:
* Computer Graphics
* CAD Software
* GIS (Maps)
* Video Games
* Mobile Applications
* Animation

---

## 1. What is Windowing?

**Windowing is the process of selecting a specific rectangular area of a larger image or scene that we want to display.**

* **Example:** A window acts like a camera or a frame through which we view only a selected part of a large picture.

## 2. What is Clipping?

**Clipping is the process of removing the parts of graphical objects that lie outside the selected window while keeping the parts inside the window.**

* **In simple words:** Clipping cuts away everything outside the window.

---

## 3. Difference Between Windowing and Clipping

| Feature | Windowing | Clipping |
| :--- | :--- | :--- |
| **Purpose** | Selects the viewing area | Removes objects outside the viewing area |
| **Operation** | Defines the visible region | Cuts unwanted portions |
| **Changes Original Object** | No (does not remove objects) | Yes (removes invisible portions; only the visible portion is displayed) |
| **Order / Used Before** | First step (used before clipping) | Second step (used before display) |
| **Example** | Choosing a camera frame | Cropping a photograph |

---

## 4. Types of Clipping

Clipping determines which parts of graphic elements are visible within a defined viewport or window. There are **five major clipping techniques**:

1. **Point Clipping:** Keeps only points that lie *inside* the defined clipping window and discards points outside.
2. **Line Clipping:** Trims lines that intersect the clipping window, keeping only the portions *inside*. Lines entirely outside are discarded.
3. **Polygon Clipping:** Clips a polygon against a clipping window. Only the area of the polygon *inside* the window is retained, creating new polygons if necessary.
4. **Curve Clipping:** Clips parametric curves (e.g., Bézier, spline) against a clipping window. Only the curve segments *inside* are retained.
5. **Text Clipping:** Clips text against a clipping window. Characters or words partially outside are either completely removed or partially hidden (trimmed), depending on the implementation.