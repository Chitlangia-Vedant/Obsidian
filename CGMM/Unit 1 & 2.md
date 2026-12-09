# UNIT I: Introduction to Computer Graphics

## 1. History and Evolution of Computer Graphics
* **1950s:** Early vector displays (e.g., MIT Whirlwind computer) used for military radar and flight simulators.
* **1960s:** Ivan Sutherland created **Sketchpad** (1963), pioneering interactive graphics and GUI concepts.
* **1970s:** Shift from vector to **raster displays**; foundational algorithms developed (Z-buffer, Phong shading, Bresenham).
* **1980s:** Rise of personal computers, GUIs (Apple Macintosh, Windows), and early 3D CGI (Pixar, OpenGL roots).
* **1990s–Present:** Dedicated **GPUs**, real-time 3D gaming, photorealistic VFX, VR/AR, ray tracing, and AI-assisted graphics.

---

## 2. Applications of Computer Graphics
* **CAD/CAM:** Architectural blueprints, automotive, and mechanical engineering design.
* **Entertainment & Media:** Video games, 3D animation, movies (CGI/VFX).
* **Medical Imaging:** MRI, CT scans, ultrasound visualization, and surgical simulations.
* **Education & Training:** Flight/driving simulators and interactive scientific models.
* **UI/UX & Graphic Design:** Operating systems, websites, mobile apps, branding, and marketing.
* **Data Visualization:** Charts, graphs, maps (GIS), and scientific plotting.

---

## 3. Raster and Vector Graphics

### Types of Computer Graphics
1. **Raster Graphics**
   * Made of pixels (bitmap grid).
   * Used in photographs and detailed images.
   * Examples: JPG, PNG, BMP, GIF.
2. **Vector Graphics**
   * Images created using mathematical formulas (lines, curves, and shapes).
   * Can be resized infinitely without losing quality.
   * Examples: SVG, AI, EPS, PDF.

| Feature             | Raster Graphics                 | Vector Graphics             |
| :------------------ | :------------------------------ | :-------------------------- |
| **Basic Unit**      | Pixels                          | Mathematical Shapes         |
| **Resolution**      | Resolution Dependent            | Resolution Independent      |
| **Quality on Zoom** | Becomes blurry (pixelated)      | Remains sharp               |
| **File Size**       | Large                           | Small                       |
| **Editing**         | Pixel Editing                   | Object Editing              |
| **Best For**        | Photos                          | Logos, Icons, Illustrations |
| **Printing**        | Less suitable at low resolution | Excellent at any scale      |
| **Zooming**         | Limited                         | Unlimited                   |
| **Creation**        | Camera, Scanner                 | Drawing Software            |
|                     |                                 |                             |

### Examples
* **Raster Graphics:** Mobile Camera Photos, Facebook Images, Instagram Pictures, Wallpapers, MRI Images, CT Scans.
* **Vector Graphics:** Company Logos, Traffic Signs, Maps, Engineering Drawings, Icons, Business Cards.

---

## 4. Pixels, Resolution, and Aspect Ratio
* **Pixel (Picture Element):** The smallest addressable unit of a digital image or display screen, storing color/intensity data.
* **Resolution:** The total number of pixels displayed horizontally and vertically (e.g., $1920 \times 1080$ Full HD, $3840 \times 2160$ 4K). Also measured as pixel density in **PPI** (Pixels Per Inch) for screens or **DPI** (Dots Per Inch) for print.
* **Aspect Ratio:** The proportional relationship between width and height of an image or screen (e.g., **16:9** widescreen, **4:3** classic monitors, **1:1** square social posts, **9:16** mobile vertical).

---

## 5. Coordinate Systems
* **World (Model) Coordinates:** Real-world or scene-based floating-point Cartesian coordinates used to define objects (origin at $(0,0)$, $+Y$ upward).
* **Normalized Device Coordinates (NDC):** Device-independent coordinates mapped to a standard range (typically $[-1, 1]$ or $[0, 1]$).
* **Screen (Device) Coordinates:** Integer pixel coordinates of the display. Typically, origin $(0,0)$ is at the **top-left**, $X$ increases to the right, and $Y$ increases **downward**.

---

## 6. Graphics Hardware and Software

### Core Components
* Computer (CPU & RAM)
* Graphics Software
* Graphics Card (GPU)
* Monitor (Display Device)
* Input Devices (Mouse, Keyboard, Scanner, Stylus/Graphics Tablet)

### Graphics Software Categories
* **Graphics APIs / Libraries:** OpenGL, DirectX, Vulkan, WebGL (bridge between code and GPU).
* **Application Software:** Image editors (Photoshop, GIMP), vector tools (Illustrator), 3D modeling (Blender, Maya), and design platforms (Canva).

---

## 7. Display Devices
* **CRT (Cathode Ray Tube):** Legacy electron-beam displays using phosphor screens.
  * **Random-Scan (Vector) Display:** Electron beam draws only the required lines/shapes directly.
  * **Raster-Scan Display:** Electron beam sweeps row by row (scan lines) across the entire screen, refreshing at 60+ Hz.
* **Flat-Panel Displays (Modern):**
  * **LCD (Liquid Crystal Display):** Uses liquid crystals illuminated by a backlight.
  * **LED Display:** LCD with LED backlighting (thinner, more power-efficient).
  * **OLED (Organic LED):** Each pixel emits its own light—offers true blacks, high contrast, and flexible screens.

---

## 8. Frame Buffer
* A dedicated block of high-speed video memory (**VRAM**) that stores the color/intensity values for every pixel on the screen for the current frame.
* **Color Depth (Bit Planes):** Number of bits per pixel (bpp) determines color range (e.g., 24-bit True Color = 8 bits each for R, G, B $\rightarrow 16.7$ million colors).
* **Double Buffering:** Uses a *front buffer* (currently displayed) and a *back buffer* (being drawn) to prevent screen tearing and flickering.

---

## 9. Graphics Processing Unit (GPU)
* A specialized processor engineered for **massive parallel processing** (thousands of smaller cores vs. a CPU's few powerful cores).
* Optimized for high-speed matrix transformations, shading, texture mapping, and simultaneous pixel calculations.

---

## 10. Graphics Pipeline
The **Graphics Pipeline** is a step-by-step process used by a computer to convert a 3D object (made of points and shapes) into a 2D image that appears on your computer or mobile screen.

1. **Application Stage (CPU):** Scene logic, input handling, and geometry submission.
2. **Vertex Processing (GPU):** Transforms 3D vertex coordinates into screen space and calculates per-vertex lighting.
3. **Clipping & Primitive Assembly:** Groups vertices into triangles/lines and removes geometry outside the view frustum.
4. **Rasterization:** Converts geometric primitives into discrete pixels (fragments).
5. **Fragment/Pixel Processing:** Applies textures, shading, lighting, and color.
6. **Output Merging:** Runs depth testing (Z-buffer) and writes final pixels to the **Frame Buffer**.

---

## 11. CPU–GPU Rendering Workflow
```mermaid
flowchart LR
    A["<b>CPU</b><br/>Game logic, physics,<br/>scene prep, draw calls"] --> B["<b>System Bus (PCIe)</b><br/>Sends vertices, textures,<br/>& shaders"]
    B --> C["<b>GPU</b><br/>Parallel vertex shading,<br/>rasterization & pixel shading"]
    C --> D["<b>Frame Buffer (VRAM)</b><br/>Stores final 2D pixel grid"]
    D --> E["<b>Display Device</b><br/>Refreshes screen"]
```
* **CPU (Sequential/General):** Prepares frame data, runs application logic, and issues draw commands.
* **GPU (Parallel/Specialized):** Processes millions of vertices and pixels concurrently and outputs the completed frame to the display.

---

## 12. Color Models & Color Psychology

### Colour System Comparison
| Feature | RGB | CMYK | HSV | HSL |
| :--- | :--- | :--- | :--- | :--- |
| **Full Form** | Red, Green, Blue | Cyan, Magenta, Yellow, Key (Black) | Hue, Saturation, Value | Hue, Saturation, Lightness |
| **Type** | Additive | Subtractive | Perceptual (Cylinder) | Perceptual (Bi-cone/Cylinder) |
| **Used In** | Screens, TVs, mobiles | Printers, physical media | Image editing, graphics software | Web design (CSS), UI color picking |
| **Base** | Light (Black + Light = White) | Ink (White paper − Ink = Black) | Human color perception (Brightness) | Human color perception (Lightness) |
| **Example** | `(255, 0, 0)` = Red | `C=0, M=100, Y=100, K=0` = Red | `H=120°, S=100%, V=100%` = Bright Green | `H=120°, S=100%, L=50%` = Pure Green |

### Color Psychology & Front-of-Pack Labelling (FOPL)
Color psychology studies how colors influence emotions, perception, attention, and purchasing behavior before text is read.

| Color      | Psychological Associations                              | Marketing & FOPL Applications                                                                            |
| :--------- | :------------------------------------------------------ | :------------------------------------------------------------------------------------------------------- |
| **Red**    | Danger, warning, urgency, energy, excitement            | Fast-food (Coca-Cola), "LIMITED TIME OFFER" tags, high-nutrient warnings (sugar, salt, sat. fat) in FOPL |
| **Green**  | Health, nature, freshness, safety, sustainability       | Organic/eco packaging, health foods, "low"/healthier nutrient levels in traffic-light FOPL               |
| **Yellow** | Happiness, optimism, warmth, high visibility            | Standing out on shelves, kids' products, "SUMMER SALE", moderate/cautionary FOPL levels                  |
| **Orange** | Energy, enthusiasm, friendliness, social stimulation    | Refreshing beverages (Fanta), inviting calls-to-action                                                   |
| **Blue**   | Trust, reliability, security, calmness, professionalism | Banks, healthcare, tech/cybersecurity, trustworthy packaged foods                                        |
| **Purple** | Luxury, royalty, wisdom, sophistication                 | High-end beauty lines and premium goods                                                                  |
| **Black**  | Luxury, authority, power, seriousness                   | Premium chocolates, specialty coffee, luxury goods                                                       |
| **White**  | Cleanliness, simplicity, purity, openness               | Minimalist packaging signaling clean, minimally processed foods                                          |

* **Case A — Brand Color Consistency:** Consistent color branding (e.g., Coca-Cola's red vs. Fanta's orange) drives instant recognition, unlike inconsistent snack packaging.
* **Case B — FOPL Impact:** Comparing a "Healthy Snack" vs. an "Energy Boost" pack shows how front-of-pack color cues and nutrition labels directly sway consumer choices.

---

## 13. Visual Communication
**Visual Communication** is the communication of information through visual aids such as images, symbols, diagrams, graphs, animations, videos, colors, and typography to make information easier to understand.

```mermaid
flowchart TD
    N1["<b>1. SENDER</b><br/>The person or organisation<br/>who creates the message<br/>and wants to communicate<br/>it to others."]
    N2["<b>2. VISUAL MESSAGE</b><br/><i>(Image/Chart/Video)</i><br/>The idea or information<br/>is encoded in a visual<br/>form for easy and quick<br/>understanding."]
    N3["<b>3. COMMUNICATION MEDIUM</b><br/><i>(Screen, Poster, Book)</i><br/>The channel or medium<br/>through which the visual<br/>message is sent to the<br/>receiver."]
    N4["<b>4. RECEIVER</b><br/>The person or audience<br/>who receives the visual<br/>message."]
    N5["<b>5. UNDERSTANDING</b><br/>The receiver interprets<br/>the message and<br/>understands its meaning."]

    N1 --> N2 --> N3 --> N4 --> N5
```

---

## 14. Principles of Graphic Design
Graphic design principles organize text, images, colors, and shapes to guide viewer attention and communicate rapidly:

* **Balance:** Visual weight distribution preventing designs from feeling unstable.
  * *Symmetrical:* Equal weight across a central axis (e.g., formal wedding invitation).
  * *Asymmetrical:* Different elements balanced by equal visual weight (e.g., large photo left, multiple text blocks right).
  * *Radial:* Elements radiating from a center point (e.g., clock face, circular logo).
* **Contrast:** Sharp differences (light vs. dark, large vs. small, thick vs. thin, distinct fonts/colors) to boost readability (e.g., bold white "SUMMER SALE" on black).
* **Emphasis (Focal Point):** Making one key element stand out first (e.g., "50% OFF" via size, bright color, or isolation).
* **Hierarchy:** Arranging elements by reading priority (see *Visual Hierarchy* below).
* **Alignment:** Lining up elements along shared edges/grids (Left, Right, Center, Justified) for visual order.
* **Proximity:** Grouping related items close together and separating unrelated groups with space (e.g., grouping Pizza items separately from Beverages on a menu).
* **Repetition:** Reusing consistent colors, fonts, icons, and styles across materials to build unity.
* **Color & White Space:** Purposeful palettes combined with breathing room (negative space) to prevent clutter.

**Practical Example (Coffee Shop Poster — "FRESH COFFEE, EVERY MORNING"):**
Integrates Focal Point (cup photo) $\rightarrow$ Hierarchy (largest title, smaller details) $\rightarrow$ Contrast (dark text on light bg) $\rightarrow$ Alignment $\rightarrow$ Proximity (grouped roast/hours) $\rightarrow$ White Space $\rightarrow$ Repetition $\rightarrow$ Balance $\rightarrow$ Warm Color Palette.
*Visual Path:* $\text{Coffee Image} \rightarrow \text{"FRESH COFFEE"} \rightarrow \text{Supporting Message} \rightarrow \text{Opening Hours} \rightarrow \text{Shop Logo}$

---

## 15. Typography
**Typography** is the art and technique of arranging type to make written language legible, readable, and visually appealing.
* **Typeface vs. Font:** A *typeface* is the design family (e.g., Helvetica); a *font* is a specific weight/size/style (e.g., Helvetica Bold 14pt).
* **Major Categories:**
  * **Serif:** Decorative strokes at letter ends; traditional, formal, good for print body text (e.g., Times New Roman, Georgia).
  * **Sans-Serif:** Clean edges without strokes; modern, crisp, ideal for digital screens (e.g., Arial, Roboto, Helvetica).
  * **Script:** Mimics handwriting/calligraphy; used for invitations or elegant accents.
  * **Display/Decorative:** Stylized fonts reserved for large headlines and logos.
* **Key Spacing Metrics:**
  * **Kerning:** Space between two specific characters.
  * **Tracking:** Uniform spacing across an entire word or block of text.
  * **Leading:** Vertical space between lines of text (line height).

---

## 16. Layout and Composition
**Layout** is the structural arrangement of text, images, and UI elements on a page or screen; **Composition** is how those elements work together as a unified whole.
* **Grids:** Column/row frameworks (e.g., 12-column web grid) ensuring alignment and consistency.
* **Rule of Thirds:** Dividing the canvas into a $3 \times 3$ grid and placing focal points along intersections for dynamic balance.
* **Golden Ratio ($\approx 1.618$):** Mathematical proportion used to create naturally pleasing layouts and scaling.
* **Margins & White Space:** Breathing room that separates content blocks and improves comprehension.

---

## 17. Visual Hierarchy
**Visual Hierarchy** ranks design elements in order of importance to control the viewer's eye movement using size, color, weight, contrast, and position.
* **Reading Priority Levels:** $\text{Level 1 (Main Heading)} \rightarrow \text{Level 2 (Subheading)} \rightarrow \text{Level 3 (Supporting Details)} \rightarrow \text{Level 4 (Fine Print)}$.
* **Example (Concert Poster):** **ROCK NIGHT** (1st) $\rightarrow$ *Live at City Hall* (2nd) $\rightarrow$ Saturday, 8 PM (3rd) $\rightarrow$ Tickets: ₹500 (4th).

---

## 18. Branding Fundamentals
**Branding** is the systematic process of creating a distinctive identity, position, personality, and consumer perception that differentiates a product or organization.

### The Branding Hierarchy
* **Brand (The Perception — "Gut Feeling"):** Public impression, reputation, and emotional perception (e.g., *Apple* = Innovative, Sleek, Premium, User-Friendly).
* **Branding (The Process — "Ongoing Journey"):** Active management across four pillars: Marketing & Advertising, Customer Experience, Product Development, and Design Choices.
* **Brand Identity (The Elements — "Face of the Company"):** Tangible visual/verbal assets (e.g., *Nike* = Name, Swoosh logo, "Just Do It", color palette, ad style).

### Core Strategic Pillars
* **Brand Name & Logo:** Memorable, pronounceable, legally protectable name (e.g., Tata, Amul) paired with a simple, scalable logo (e.g., Apple icon, Nike Swoosh).
* **Colors & Tagline:** Purposeful palette + short memorable slogan (e.g., McDonald's *"I'm Lovin' It"*, L'Oréal *"Because You're Worth It"*).
* **Brand Positioning:** Answers *"Why choose us?"* (e.g., affordable everyday coffee for students vs. premium single-origin coffee for enthusiasts).
* **Target Audience (8 Parameters):** Age, Gender, Income, Location, Lifestyle, Education, Interests, and Buying Behavior.
* **Personality, Promise & Consistency:** Human traits (friendly, premium, innovative) backed by consistent delivery across Logo, Colors, Typography, Packaging, Website, Social Media, Ads, and Service.
* **Awareness, Loyalty & Equity:**
  * *Awareness Levels:* $\text{Recognition} \rightarrow \text{Recall} \rightarrow \text{Top-of-Mind Awareness}$.
  * *Brand Equity:* Added commercial value from trust/reputation (e.g., paying ₹30 for a trusted bottled water brand vs. ₹10 for an unknown bottle).
  * *Formula:* $\text{Awareness} \rightarrow \text{Positive Associations} \rightarrow \text{Trust} \rightarrow \text{Loyalty} \rightarrow \text{Higher Perceived Value}$.
* **Consumer Psychology & FOPL Warning:** Labels like "Natural" or green visuals can imply health even with high sugar/salt/fat—making transparent FOPL essential.
* **Blueprint Example ("NutriBite"):** Leaf + food logo, green/white palette, young working adults, *"Smart Snacking, Every Day."*, transparent FOPL packaging.

### The 9-Step Branding Journey
1. **Market Research** $\rightarrow$ 2. **Consumer Targeting** $\rightarrow$ 3. **Brand Purpose & Values** $\rightarrow$ 4. **Positioning Strategy** $\rightarrow$ 5. **Visual Identity** $\rightarrow$ 6. **Packaging & Communication** $\rightarrow$ 7. **Customer Experience** $\rightarrow$ 8. **Awareness & Loyalty** $\rightarrow$ 9. **Continuous Evolution**.

---

## 19. Overview of Graphic Design Software (GIMP, Photoshop, Canva)

| Feature | GIMP | Adobe Photoshop | Canva |
| :--- | :--- | :--- | :--- |
| **Type** | Raster Editor (Desktop) | Raster Editor (Desktop/Cloud) | Template-Based Design Platform (Web/App) |
| **Cost** | Free & Open-Source | Paid Subscription | Freemium (Free + Pro tiers) |
| **Learning Curve** | Moderate | Steep (Professional) | Very Easy (Beginner-friendly) |
| **Key Strengths** | Photo retouching, custom plugins, free alternative to PS | Industry-standard photo editing, AI tools, CMYK/print precision | Fast social posts, presentations, posters, drag-and-drop collaboration |
| **Best For** | Budget-conscious editors, Linux users | Professional designers, photographers | Marketers, students, quick branding collateral |

---

## 20. Additional Digital Media Concepts

### Digital Media Workflow
A digital media project usually follows these steps:
1. **Idea:** Conceptualize project goals, target audience, and core message.
2. **Planning:** Define scope, create a roadmap, allocate resources, and set timelines.
3. **Design:** Create visual elements, UI/UX mockups, and style guides.
4. **Development:** Build the project using code, media assets, and functionality.
5. **Testing:** Identify bugs, ensure functionality, and verify user experience.
6. **Publishing:** Launch the project to target platforms (web, app stores, social).
7. **Marketing:** Promote the project to reach and engage the audience.

### Adaptive Bitrate Streaming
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
#### Working of Adaptive Bitrate Streaming
1. The original video is encoded into multiple resolutions and bitrates.
2. These versions are stored on a streaming server.
3. When the user starts watching, the player estimates the available internet speed.
4. The player downloads the highest-quality segment that the network can support.
5. If bandwidth decreases, the player automatically switches to a lower bitrate.
6. If bandwidth improves, it switches back to a higher-quality stream.

---
---

# UNIT II: 2D Computer Graphics

## 1. 2D Graphics Primitives
**Graphics Primitives** are the basic geometric building blocks used to construct complex 2D scenes:
* **Points:** Single pixel coordinates $(x, y)$.
* **Lines & Polylines:** Straight segments connecting two or more vertices.
* **Polygons:** Closed multi-sided shapes (triangles, rectangles, etc.).
* **Circles, Ellipses & Curves:** Curved primitives (arcs, Bézier, splines).

---

## 2. Point and Line Representation
* **Point Representation:** Defined by a coordinate pair $P = (x, y)$ mapped to the nearest pixel on the raster grid.
* **Line Representation:**
  * **Endpoint Form:** Defined by two endpoints $P_1(x_1, y_1)$ and $P_2(x_2, y_2)$.
  * **Slope-Intercept Form:** $y = mx + c$, where slope $m = \frac{y_2 - y_1}{x_2 - x_1} = \frac{\Delta y}{\Delta x}$ and $c = y_1 - m x_1$.
  * **Parametric Form:** $x(t) = x_1 + t(x_2 - x_1)$, $y(t) = y_1 + t(y_2 - y_1)$ for $0 \le t \le 1$.

---

## 3. Line Drawing Algorithms
In Computer Graphics, a line drawing algorithm determines the pixels that should be illuminated on a raster display to represent a straight line between two points while minimizing computation time.

The three most commonly used line drawing algorithms are:
1. Digital Differential Analyzer (DDA) Algorithm
2. Bresenham's Line Drawing Algorithm
3. Midpoint Line Drawing Algorithm

### 3.1 Digital Differential Analyzer (DDA) Algorithm
The **DDA algorithm** is an incremental scan conversion algorithm that calculates intermediate points of a line using floating-point arithmetic.

#### Algorithm
1. Given endpoints $(x_1, y_1)$ and $(x_2, y_2)$, calculate:
   * $dx = x_2 - x_1$
   * $dy = y_2 - y_1$
2. Compute: $\text{steps} = \max(\vert{}dx\vert{}, \vert{}dy\vert{})$
3. Calculate increments:
   * $X_{\text{inc}} = dx / \text{steps}$
   * $Y_{\text{inc}} = dy / \text{steps}$
4. Start from $(x_1, y_1)$.
5. Add increments repeatedly and round coordinates to the nearest integer.

#### Advantages
1. **Simple to implement** – Easy to understand and code.
2. **Works for all line slopes** – Handles positive, negative, steep, and shallow slopes.
3. **Produces smooth lines** – Calculates intermediate points accurately using small increments.

#### Disadvantages
1. **Uses floating-point arithmetic** – Slower than integer-based algorithms like Bresenham's.
2. **Rounding errors** – Floating-point rounding causes small inaccuracies.
3. **Less efficient** – Performs more computations than Bresenham's.
4. **Accumulated error** – Repeated fractional additions introduce cumulative drift over long lines.

#### Example
* **Example:** Start $(1, 1)$ to End $(10, 6)$ ($\Delta x = 9$, $\Delta y = 5$, $m \approx 0.55$)
* **Progression:** $(1, 1) \rightarrow (2, 1.55) \rightarrow (3, 2.11) \dots$ (rounded to nearest pixels)

---

### 3.2 Bresenham's Line Drawing Algorithm
**Bresenham's Line Drawing Algorithm** selects the pixel closest to the actual line using **only integer arithmetic** (addition and subtraction), making it faster and more efficient than DDA.

#### Working Principle (Slope $0 \le m \le 1$)
1. Calculate $\Delta x = x_2 - x_1$ and $\Delta y = y_2 - y_1$.
2. Compute initial decision parameter: $p_0 = 2\Delta y - \Delta x$.
3. Start from $(x_1, y_1)$.
4. At each step:
   * Increment $x$ by 1.
   * If $p < 0$: Choose **East (E)** pixel ($y$ unchanged); update $p = p + 2\Delta y$.
   * Else ($p \ge 0$): Choose **North-East (NE)** pixel ($y = y + 1$); update $p = p + 2\Delta y - 2\Delta x$.
5. Repeat until $(x_2, y_2)$ is reached.

#### Advantages
* Very fast; uses only integers (no floating-point/rounding overhead).
* More accurate than DDA; widely used in real-time graphics.

#### Disadvantages
* Basic version applies directly only to slopes $0 \le m \le 1$; extra logic is needed for other slopes.

#### Example
* **Example:** Start $(1, 1)$ to End $(10, 6)$ (compares distances $d_1, d_2$ via integer decision variable $p$ to select exact integer pixel coordinates).

---

### 3.3 Midpoint Line Drawing Algorithm
The **Midpoint Line Drawing Algorithm** evaluates the **midpoint** between two candidate pixels—**East (E)** $(x+1, y)$ and **North-East (NE)** $(x+1, y+1)$—using integer arithmetic.
* If the midpoint lies **below** the line, choose **NE**.
* If the midpoint lies **above** the line, choose **E**.

#### Steps (Slope $0 \le m \le 1$)
1. Find $\Delta x = x_2 - x_1$ and $\Delta y = y_2 - y_1$.
2. Initial decision parameter: $d = \Delta y - \frac{\Delta x}{2}$ (or $2\Delta y - \Delta x$ to avoid fractions).
3. Start at $(x_1, y_1)$ and plot it.
4. Repeat until $(x_2, y_2)$:
   * Increment $x = x + 1$.
   * If $d < 0$: Choose **E** ($y$ unchanged); update $d = d + \Delta y$.
   * Else ($d \ge 0$): Choose **NE** ($y = y + 1$); update $d = d + \Delta y - \Delta x$.
   * Plot $(x, y)$.

#### Advantages & Disadvantages
* **Advantages:** Faster than DDA, accurate, integer-based, incremental ($F(x, y) = 0$).
* **Disadvantages:** Basic version requires modification for steep or negative slopes.

### Comparison of Line Drawing Algorithms
| Feature | DDA | Bresenham | Midpoint |
| :--- | :--- | :--- | :--- |
| **Calculation Method** | Floating-point | Integer | Integer (Midpoint test) |
| **Speed** | Slow | Fastest | Fast |
| **Accuracy** | Moderate | High | High |
| **Rounding Error** | Yes | No | No |
| **Performance** | Good | Best | Very Good |
| **Implementation** | Easy | Moderate | Moderate |
| **Applications** | Learning, simple graphics | Games, CAD, printers, real-time | Raster graphics, libraries, education |

---

## 4. Circle Drawing Algorithms
A **Circle Drawing Algorithm** determines which pixels on a raster grid should be turned ON to form a circle. Because a circle has **8-way symmetry**, computing 1 octant ($1/8$ of the circle) yields all 8 symmetric points for every $(x, y)$:
$$(x, y),\ (y, x),\ (-x, y),\ (-y, x),\ (-x, -y),\ (-y, -x),\ (x, -y),\ (y, -x)$$

### 4.1 Polynomial Method (Equation Method)
Uses the circle equation $x^2 + y^2 = r^2 \implies y = \sqrt{r^2 - x^2}$ from $x = 0$ to $x = r$ and applies 8-way symmetry.
* **Advantages:** Easy to understand; mathematically exact before rounding.
* **Disadvantages:** Slow due to expensive **square root** and floating-point rounding operations.

### 4.2 Trigonometric Method
Uses polar coordinates $x = h + r \cos\theta$ and $y = k + r \sin\theta$ as $\theta$ steps from $0^\circ$ to $360^\circ$.
* **Advantages:** Simple formula; uniform angular spacing.
* **Disadvantages:** Computationally expensive due to `sin`/`cos` calls and floating-point rounding.

### 4.3 Bresenham Circle Drawing Algorithm
Draws a circle using **only integer addition and subtraction** via a decision parameter and 8-way symmetry.

#### Steps
1. Input radius $r$.
2. Initialize $x = 0, y = r$.
3. Initial decision parameter: $d = 3 - 2r$.
4. Repeat while $x \le y$:
   * Plot all 8 symmetric points.
   * If $d < 0$: $d = d + 4x + 6$
   * Else: $d = d + 4(x - y) + 10$; $y = y - 1$
   * $x = x + 1$

* **Advantages:** Very fast, integer-only, no square roots/trig, efficient with 8-way symmetry.
* **Disadvantages:** Specific to circles; low-resolution displays still show pixel jaggedness.

### 4.4 Midpoint Circle Algorithm
One of the fastest and most widely used circle algorithms. At each step from $(x, y)$, it checks the midpoint between **East (E)** $(x+1, y)$ and **South-East (SE)** $(x+1, y-1)$:
* Midpoint inside circle ($p < 0$) $\rightarrow$ choose **East (E)**.
* Midpoint outside/on circle ($p \ge 0$) $\rightarrow$ choose **South-East (SE)**.

#### Steps (Center $(0,0)$, Radius $r$)
1. Start at $x = 0, y = r$.
2. Initial decision parameter: $p = 1 - r$.
3. Repeat while $x < y$:
   * Plot all 8 symmetric points.
   * Increment $x = x + 1$.
   * If $p < 0$: $p = p + 2x + 1$ ($y$ unchanged).
   * Else ($p \ge 0$): $y = y - 1$; $p = p + 2x + 1 - 2y$.

### Comparison of Circle Drawing Algorithms
| Method | Basic Idea | Mathematical Operations | Speed | Accuracy | Applications |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Polynomial Method** | Uses $x^2 + y^2 = r^2$ | Square roots | Slow | Good | Education, simple programs |
| **Trigonometric Method** | Uses $r\cos\theta, r\sin\theta$ | Sin & Cos | Slow | Very good | CAD, simulations, animation |
| **Bresenham Circle** | Integer decision parameter | Addition & subtraction | Fast | High | Games, legacy/embedded graphics |
| **Midpoint Circle** | Evaluates midpoint between E & SE | Integer calculations only | Very Fast | High | Modern graphics, games, GUIs |

---

## 5. Polygon Representation & Types of Polygons
A **polygon** is a closed 2D shape formed by joining three or more straight line segments (edges) at vertices (e.g., triangle, rectangle, pentagon, hexagon).

### Polygon Representation
1. **Vertex List:** Ordered sequence of vertex coordinates $(x_1, y_1), (x_2, y_2), \dots, (x_n, y_n)$.
2. **Edge Table:** Stores edges connecting pairs of vertices (used in Scan-Line filling).
3. **Pixel/Spatial Array:** Directly marking boundary and interior pixels in the frame buffer.

### Types of Polygons
* **Convex Polygon:** Every interior angle is $< 180^\circ$; any line connecting two interior points stays completely inside.
* **Concave Polygon:** At least one interior angle is $> 180^\circ$; a line between two interior points may pass outside.
* **Complex (Self-Intersecting) Polygon:** Edges cross over one another (e.g., a 5-pointed star).
* **Regular vs. Irregular:** Regular polygons have all equal sides and angles; irregular polygons do not.

---

## 6. Polygon Filling Techniques
**Polygon Filling** is the process of coloring all pixels inside a closed polygon while leaving outside pixels unchanged.

### 6.1 Scan-Line Polygon Filling
Fills a polygon **one horizontal scan line at a time** between left and right edge intersections.
1. **Define Polygon:** Store edges and build the Active Edge Table (AET).
2. **Find $Y_{\min}$ and $Y_{\max}$:** Determine vertical scan range.
3. **Iterate Scan Lines:** Move from $Y_{\min}$ to $Y_{\max}$.
4. **Find Intersections:** Compute $X$-intersections with polygon edges.
5. **Sort Intersections:** Sort $X$-coordinates in ascending order.
6. **Fill Spans:** Fill pixels between pairs of intersections (odd-even parity rule).
* **Pros:** Very fast, low memory, hardware-friendly (games/CAD). **Cons:** Complex vertex handling.

### 6.2 Boundary-Fill Algorithm
Starts from an interior seed pixel and recursively/iteratively fills neighboring pixels (**4-connected** or **8-connected**) until reaching a specified **boundary color**.
1. Select interior seed pixel $(x, y)$.
2. If pixel color $\neq$ boundary color and $\neq$ fill color, fill it.
3. Repeat for neighboring pixels until the boundary is reached.
* **Pros:** Simple to implement. **Cons:** Boundary must be completely closed; slower; high recursion/stack memory.

### 6.3 Flood-Fill Algorithm
Replaces all connected pixels matching a **target/original interior color** with a new fill color (used by the **Paint Bucket Tool**). Stops wherever a different color is encountered.
1. Select starting pixel and record its original color.
2. Replace with new color.
3. Recursively check 4- or 8-connected neighbors matching the original color.
* **Pros:** Easy to implement; no uniform boundary color needed. **Cons:** Slower and memory-heavy for large areas.

### Comparison of Polygon Filling Techniques
| Feature | Scan-Line Fill | Boundary Fill | Flood Fill |
| :--- | :--- | :--- | :--- |
| **Filling Method** | Fills between edge intersections per scan line | Fills until boundary color is reached | Fills all connected pixels of the same color |
| **Starting Point Required** | No | Yes | Yes |
| **Boundary Color Needed** | No | Yes | No |
| **Speed** | Very Fast | Medium | Medium |
| **Memory Usage** | Low | Medium | Medium to High |
| **Best Applications** | Games, CAD, Rendering | Closed Shapes | Paint & Image Editing Software |

---

## 7. 2D Transformations
2D Transformations alter the position, size, orientation, or shape of 2D objects by modifying their coordinate points $(x, y) \rightarrow (x', y')$.

1. **Translation:** Moves an object by distances $(t_x, t_y)$:
   $$x' = x + t_x, \quad y' = y + t_y$$
2. **Rotation:** Rotates an object counterclockwise by angle $\theta$ about the origin:
   $$x' = x\cos\theta - y\sin\theta, \quad y' = x\sin\theta + y\cos\theta$$
3. **Scaling:** Resizes an object by scaling factors $(s_x, s_y)$:
   $$x' = x \cdot s_x, \quad y' = y \cdot s_y$$
   *(Uniform scaling: $s_x = s_y$; Non-uniform: $s_x \neq s_y$.)*
4. **Reflection:** Produces a mirror image across an axis or line:
   * About X-axis: $(x', y') = (x, -y)$
   * About Y-axis: $(x', y') = (-x, y)$
   * About Origin: $(x', y') = (-x, -y)$
   * About $y = x$: $(x', y') = (y, x)$
5. **Shearing:** Slants/distorts the shape along an axis:
   * X-Shear: $x' = x + sh_x \cdot y, \quad y' = y$
   * Y-Shear: $x' = x, \quad y' = y + sh_y \cdot x$

---

## 8. Homogeneous Coordinates & Transformation Matrices
In standard 2D coordinates, translation is **addition** while rotation/scaling are **multiplication**. **Homogeneous Coordinates** represent a 2D point $(x, y)$ as a 3-element vector $(x, y, 1)$ so **all** 2D transformations become uniform $3 \times 3$ matrix multiplications: $P' = M \cdot P$.

### Standard $3 \times 3$ Transformation Matrices
* **Translation $T(t_x, t_y)$:**
  $$\begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{bmatrix}$$
* **Rotation $R(\theta)$:**
  $$\begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$$
* **Scaling $S(s_x, s_y)$:**
  $$\begin{bmatrix} s_x & 0 & 0 \\ 0 & s_y & 0 \\ 0 & 0 & 1 \end{bmatrix}$$
* **Reflection (X-axis / Y-axis):**
  $$Ref_x = \begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad Ref_y = \begin{bmatrix} -1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$
* **Shearing (X-shear / Y-shear):**
  $$Sh_x = \begin{bmatrix} 1 & sh_x & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad Sh_y = \begin{bmatrix} 1 & 0 & 0 \\ sh_y & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

---

## 9. Composite Transformations
**Composite Transformations** combine multiple sequential transformations into a single composite matrix $M$ by multiplying individual matrices:
$$P' = (M_n \cdots M_2 \cdot M_1) \cdot P$$
* **Efficiency:** Pre-multiplying matrices once avoids transforming every vertex multiple times.
* **Order Matters:** Matrix multiplication is **not commutative** ($T \cdot R \neq R \cdot T$).
* **Example — Rotation about an Arbitrary Pivot Point $(x_p, y_p)$:**
  1. Translate pivot to origin: $T(-x_p, -y_p)$
  2. Rotate by $\theta$: $R(\theta)$
  3. Translate back: $T(x_p, y_p)$
  $$M = T(x_p, y_p) \cdot R(\theta) \cdot T(-x_p, -y_p)$$
  *(Same pattern applies to Fixed-Point Scaling.)*

---

## 10. Windowing, Viewport, and Clipping

### 10.1 Windowing & Viewport
* **Window (World Coordinates):** A selected rectangular area of a larger scene/image that we want to view (defines *what* is seen).
* **Viewport (Device/Screen Coordinates):** The rectangular region on the display device where the window's contents are mapped and drawn (defines *where* it is seen).
* **Window-to-Viewport Transformation:** Maps a point $(x_w, y_w)$ in the window $[xw_{\min}, xw_{\max}] \times [yw_{\min}, yw_{\max}]$ to $(x_v, y_v)$ in the viewport $[xv_{\min}, xv_{\max}] \times [yv_{\min}, yv_{\max}]$:
  $$x_v = xv_{\min} + (x_w - xw_{\min}) \cdot s_x, \quad y_v = yv_{\min} + (y_w - yw_{\min}) \cdot s_y$$
  where $s_x = \frac{xv_{\max} - xv_{\min}}{xw_{\max} - xw_{\min}}$ and $s_y = \frac{yv_{\max} - yv_{\min}}{yw_{\max} - yw_{\min}}$.

### 10.2 Clipping
**Clipping** removes parts of graphical objects lying outside the selected window while keeping the parts inside.

| Feature | Windowing | Clipping |
| :--- | :--- | :--- |
| **Purpose** | Selects the viewing area | Removes objects outside the viewing area |
| **Operation** | Defines the visible region | Cuts unwanted portions |
| **Changes Original Object** | No | Yes (discards invisible portions) |
| **Order** | First step (before clipping) | Second step (before display) |
| **Example** | Choosing a camera frame | Cropping a photograph |

### 10.3 Types of Clipping
1. **Point Clipping:** Keeps points inside the window ($xw_{\min} \le x \le xw_{\max}$ and $yw_{\min} \le y \le yw_{\max}$).
2. **Line Clipping:** Trims lines intersecting the window; discards lines entirely outside.
3. **Polygon Clipping:** Retains only the polygon area inside the window (e.g., Sutherland–Hodgman algorithm).
4. **Curve Clipping:** Clips parametric curves (Bézier, splines) against the window.
5. **Text Clipping:** Removes or trims characters/strings lying partially or fully outside the window.

### 10.4 Line Clipping Algorithms
* **Cohen–Sutherland Algorithm:**
  1. Divides 2D space into 9 regions around the window, assigning each endpoint a **4-bit Region Code (TBRL — Top, Bottom, Right, Left)**. Inside window = `0000`.
  2. **Trivial Accept:** Both endpoints are `0000` (`code1 OR code2 == 0000`) $\rightarrow$ draw entire line.
  3. **Trivial Reject:** Bitwise `AND` is non-zero (`code1 AND code2 != 0000`) $\rightarrow$ both endpoints share an outside region $\rightarrow$ discard line.
  4. **Clip & Repeat:** Otherwise, find the intersection with the crossed window boundary, replace the outside endpoint, and re-test.
* **Liang–Barsky Algorithm:** Uses parametric line equations ($0 \le t \le 1$) and inequalities to compute clipping intersections faster than Cohen–Sutherland.

---

## 11. Applications of 2D Transformations
* **2D Games & Animation:** Moving characters (translation), spinning objects (rotation), zooming effects (scaling), and sprite flipping (reflection).
* **CAD & Drafting:** Duplicating, rotating, mirroring, and resizing engineering blueprints.
* **Image & Photo Editing:** Cropping, rotating, flipping, perspective skewing (shearing), and resizing layers.
* **UI/UX & Web Design:** CSS transforms, responsive layouts, hover animations, and window-to-viewport scaling.
* **GIS & Mapping:** Panning, zooming, and rotating digital maps.