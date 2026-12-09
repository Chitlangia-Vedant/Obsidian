# UNIT III: 3D Computer Graphics

## 1. Introduction to 3D Computer Graphics

**3D Computer Graphics** creates, represents, manipulates, and displays objects across three spatial dimensions: **width ($X$-axis, horizontal)**, **height ($Y$-axis, vertical)**, and **depth ($Z$-axis)**.

* **2D vs. 3D Coordinates:** A 2D point uses two coordinates $P(x, y)$ (e.g., $P(4, 3)$), whereas a 3D point adds depth as $P(x, y, z)$ (e.g., $P(4, 3, 5)$ where $x=4, y=3, z=5$).
* **3D Geometric Building Blocks:**
  1. **Points (Vertices):** The smallest geometric element in 3D space, $P(x, y, z)$.
  2. **Lines (Edges):** Straight segments connecting two 3D vertices $A$ and $B$.
  3. **Polygons (Faces):** Flat surfaces enclosed by three or more vertices, such as a triangle defined by $A(x_1, y_1, z_1)$, $B(x_2, y_2, z_2)$, and $C(x_3, y_3, z_3)$.
  4. **Polygon Mesh:** An interconnected network of vertices, edges, and polygon faces representing complex 3D forms (such as a 3D human character model made of thousands of polygons).

---

## 2. 3D Coordinate Systems, Points, Vectors & Coordinate Frames

### 2.1 3D Coordinate Systems
3D space is defined by three mutually perpendicular axes ($X, Y, Z$) meeting at an origin $(0, 0, 0)$.
* **Right-Handed Coordinate System:** Thumb along $+X$, index finger along $+Y$, middle finger points along **$+Z$ (out of the screen toward the viewer)**. Used in OpenGL, Blender, Maya, and standard math.
* **Left-Handed Coordinate System:** Thumb along $+X$, index finger along $+Y$, middle finger points along **$+Z$ (into the screen away from the viewer)**. Used in DirectX and Unity.

### 2.2 Points and Vectors
* **Point $P(x, y, z)$:** Represents a fixed **location** in 3D space (homogeneous form: $\begin{bmatrix} x & y & z & 1 \end{bmatrix}^T$).
* **Vector $\vec{v} = \langle v_x, v_y, v_z \rangle$:** Represents **direction and magnitude** (length), not a fixed position (homogeneous form: $\begin{bmatrix} v_x & v_y & v_z & 0 \end{bmatrix}^T$).
* **Key Vector Operations:**
  * **Magnitude:** $\vert{}\vec{v}\vert{} = \sqrt{v_x^2 + v_y^2 + v_z^2}$; **Unit Vector (Normalization):** $\hat{v} = \frac{\vec{v}}{\vert{}\vec{v}\vert{}}$.
  * **Dot Product ($\vec{a} \cdot \vec{b} = \vert{}\vec{a}\vert{}\vert{}\vec{b}\vert{}\cos\theta$):** Scalar result used to find angles between vectors and compute lighting/shading.
  * **Cross Product ($\vec{a} \times \vec{b}$):** Vector result perpendicular to both $\vec{a}$ and $\vec{b}$; used to compute **surface normals** and build coordinate frames.

### 2.3 Coordinate Frames (Spaces)
A **Coordinate Frame** consists of an origin and three orthogonal basis vectors ($\hat{u}, \hat{v}, \hat{n}$). 3D objects pass through several coordinate frames during rendering:
1. **Local (Object) Space:** Coordinates relative to the object's own origin.
2. **World Space:** Shared global coordinate system where all objects, lights, and cameras are placed.
3. **Camera (View/Eye) Space:** Coordinates relative to the virtual camera at the origin looking down the $-Z$ (or $+Z$) axis.
4. **Clip / NDC Space:** Normalized cube ($[-1, 1]^3$) after projection and clipping.
5. **Screen (Viewport) Space:** Final 2D pixel coordinates on the display.

---

## 3. 3D Geometric Transformations

3D transformations modify an object's position, size, orientation, or shape. Using **homogeneous coordinates**, a 3D point $P(x, y, z)$ is written as a 4D column vector $P = \begin{bmatrix} x & y & z & 1 \end{bmatrix}^T$ so every transformation is computed via a $4 \times 4$ matrix $M$ ($P' = M \cdot P$).

### 3.1 3D Translation
Moves an object by distances $(T_x, T_y, T_z)$ without changing its size, shape, or orientation:
$$x' = x + T_x, \quad y' = y + T_y, \quad z' = z + T_z$$
$$T = \begin{bmatrix} 1 & 0 & 0 & T_x \\ 0 & 1 & 0 & T_y \\ 0 & 0 & 1 & T_z \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
* **Worked Example:** Translate $P(2, 3, 4)$ by $T_x = 5, T_y = 2, T_z = 3$ (e.g., moving a 3D car along a virtual road):
  $$x' = 2 + 5 = 7, \quad y' = 3 + 2 = 5, \quad z' = 4 + 3 = 7 \implies P'(7, 5, 7)$$

### 3.2 3D Scaling
Changes an object's size along the $X, Y, Z$ axes using scale factors $(S_x, S_y, S_z)$:
$$x' = x \cdot S_x, \quad y' = y \cdot S_y, \quad z' = z \cdot S_z$$
$$S = \begin{bmatrix} S_x & 0 & 0 & 0 \\ 0 & S_y & 0 & 0 \\ 0 & 0 & S_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
* **Uniform Scaling ($S_x = S_y = S_z$):** Preserves proportions.
  * *Examples:* Scaling $P(2, 3, 4)$ by $S_x = S_y = S_z = 2$ yields $P'(4, 6, 8)$. Scaling a cube of $\text{Side} = 5$ by factor $2$ produces a cube of $\text{Side} = 10$.
* **Non-Uniform Scaling:** Different scale factors per axis.
  * *Example:* $S = \text{diag}(2, 1, 0.5)$ maps $P(x, y, z) \rightarrow P'(2x, y, 0.5z)$, turning a $1 \times 1 \times 1$ unit cube into a $2 \times 1 \times 0.5$ box. Used in zooming, character growth, architectural modeling, and medical imaging.

### 3.3 3D Rotation
Turns an object by angle $\theta$ around a coordinate axis:
* **About X-axis** ($x$ fixed; rotates in $YZ$-plane):
  $$R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta & 0 \\ 0 & \sin\theta & \cos\theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
  * *Example:* Rotate $P(0, 1, 0)$ by $\theta = 90^\circ$ around X-axis $\implies P'(0, 0, 1)$.
* **About Y-axis** ($y$ fixed; rotates in $XZ$-plane):
  $$R_y(\theta) = \begin{bmatrix} \cos\theta & 0 & \sin\theta & 0 \\ 0 & 1 & 0 & 0 \\ -\sin\theta & 0 & \cos\theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
  * *Example:* Rotate $P(1, 0, 0)$ by $\theta = 90^\circ$ around Y-axis $\implies P'(0, 0, -1)$.
* **About Z-axis** ($z$ fixed; rotates in $XY$-plane):
  $$R_z(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta & 0 & 0 \\ \sin\theta & \cos\theta & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
* **Applications:** Aircraft flight controls (**yaw, pitch, roll**), articulated **robot arm joints**, **camera movements** (pan, tilt, roll), **planetary rotation/orbit**, and **skeletal character animation** (neck, hips).

### 3.4 3D Reflection
Generates a mirror image across a coordinate plane or the origin:
* **About XY-plane:** $(x, y, z) \rightarrow (x, y, -z)$:
  $$M_{xy} = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & -1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
  * *Example:* Reflecting $P(3, 5, 4)$ about the XY-plane gives $P'(3, 5, -4)$.
* **About YZ-plane:** $(-x, y, z)$ | **About ZX-plane:** $(x, -y, z)$ | **About Origin:** $(-x, -y, -z)$.
* **Applications:** Mirror effects, medical visualization, CAD modeling, and symmetric object creation.

### 3.5 3D Shearing
Slants or distorts an object's shape by shifting coordinates proportionally to another axis; parallel lines remain parallel, though angles change:
$$H_{\text{general}} = \begin{bmatrix} 1 & a & b & 0 \\ c & 1 & d & 0 \\ e & f & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
* **Worked Example:** Shear vertex $(2, 4, 3)$ along $X$ proportional to $Y$ using $x' = x + 0.5y$ ($a = 0.5$):
  $$x' = 2 + 0.5(4) = 4 \implies P'(4, 4, 3)$$
* **Applications:** Perspective effects, stylized motion blur/streaks, slanted geometric modeling, and character animation (squash-and-stretch, sprint leans).
* *(Unified Example — Flight Simulator Airplane: moving start-to-end [Translation], enlarging for inspection [Scaling], banking/turning [Rotation], mirroring across water [Reflection], and slanting the fuselage [Shearing].)*

### 3.6 Composite 3D Transformations
Combines two or more sequential transformations into a single $4 \times 4$ composite matrix $C$ (e.g., rotating a teapot $45^\circ$ around Y then translating along X).

* **Why Composite Matrices Matter:**
  1. **Computational Efficiency:** For **10,000 trees** needing Scale, Rotate, and Translate, separate passes take $10,000 \times 3 = 30,000$ operations; one composite matrix cuts this to $10,000 \times 1 = 10,000$.
  2. **High Frame Rates & Reduced Memory:** Essential for 30–120 FPS in games/VR while storing only one matrix.
  3. **Preserves Transformation Order:** Matrix multiplication is non-commutative ($AB \ne BA$), so $\text{Scale} \rightarrow \text{Rotate} \rightarrow \text{Translate}$ differs from $\text{Translate} \rightarrow \text{Rotate} \rightarrow \text{Scale}$.
  4. **Hierarchical Modeling:** Enables connected joint chains (e.g., shoulder $\rightarrow$ arm $\rightarrow$ hand $\rightarrow$ fingers).
* **Worked Robot Arm Example:** Point $P = (2, 1, 3)$ undergoes: (1) Scale by $2$, (2) Rotate $90^\circ$ about Z-axis, (3) Translate by $(5, 2, 4)$. Pre-multiplying gives $C = T \times R \times S$:
  $$P(2, 1, 3) \xrightarrow{S} (4, 2, 6) \xrightarrow{R_z(90^\circ)} (-2, 4, 6) \xrightarrow{T} P'(3, 6, 10)$$
* **7 Real-Life Applications:**
  1. **Animation Movies** (*Toy Story*, *Frozen*, *Avatar*): Simultaneous character translation, rotation, posing, and facial scaling.
  2. **Video Games** (*Minecraft*, *PUBG*, *GTA V*): Vehicle translation, turning rotation, and distance scaling.
  3. **Robotics:** Multi-jointed arms propagating transforms from base through shoulder, elbow, wrist, and hand.
  4. **CAD:** Rotating, scaling, and assembling mechanical/architectural parts.
  5. **VR & AR:** Real-time virtual furniture placement updating as the user moves.
  6. **Medical Imaging:** Rotating, zooming, and shifting 3D CT/MRI scans.
  7. **Space Simulation:** Spacecraft orbital translation, attitude rotation, and display scaling.

---

## 4. Camera, Viewing Pipeline & Projections

### 4.1 Camera and Viewing Concepts
A **virtual camera** mathematically defines how a 3D world is projected onto a 2D screen using:
* **Camera Position (Eye):** Where the viewer is located in World Space.
* **Look-At Point (Target):** Where the camera is pointing (defines viewing direction).
* **Up Vector:** Defines camera roll/vertical orientation (typically $\langle 0, 1, 0 \rangle$).
* **Field of View (FOV):** Angular extent of the visible scene (wider FOV = wide-angle lens; narrower FOV = zoom).
* **Near & Far Clipping Planes:** Depth boundaries defining the visible **View Frustum** (objects closer than *Near* or farther than *Far* are clipped).

### 4.2 3D Viewing Pipeline
```mermaid
flowchart TD
    A["Modeling<br/>Coords"] -->|Model Matrix| B["World<br/>Coords"]
    B -->|View Matrix| C["Camera / Eye<br/>Coords"]
    C -->|Projection Matrix| D["Clip & NDC<br/>Coords"]
    D -->|Viewport Transform| E["2D Screen<br/>Coords"]
```
1. **Model Transformation:** Places local object vertices into World Space.
2. **View Transformation:** Repositions the world relative to the camera's coordinate frame.
3. **Projection Transformation:** Projects 3D camera coordinates onto a 2D view plane (Parallel or Perspective).
4. **Clipping & Perspective Division:** Clips geometry outside the view volume and converts to Normalized Device Coordinates ($[-1, 1]$).
5. **Viewport Mapping:** Maps NDC to actual 2D pixel coordinates on the display.
6. **Rasterization:** Converts geometric primitives into fragments associated with screen samples.
### 4.3 Parallel Projection
Projection lines (projectors) are **parallel** to each other (center of projection is at infinity). Preserves true relative dimensions and parallel lines—no foreshortening.
* **Orthographic Projection:** Projectors are **perpendicular** to the projection plane.
  * *Multiview:* Top, Front, and Side views (used in engineering blueprints).
  * *Axonometric (e.g., Isometric):* Shows multiple faces at once with equal foreshortening along axes.
* **Oblique Projection:** Projectors hit the projection plane at an **angle $\ne 90^\circ$** (e.g., *Cavalier* and *Cabinet* projections).

### 4.4 Perspective Projection
Projection lines **converge** at a single **Center of Projection (COP / Eye)**, mimicking human vision and real cameras.
* **Foreshortening:** Distant objects appear smaller than closer objects ($x_p = \frac{d \cdot x}{z}$, $y_p = \frac{d \cdot y}{z}$).
* **Vanishing Points:** Parallel lines not parallel to the view plane appear to converge at 1, 2, or 3 vanishing points.

| Feature                  | Parallel Projection                     | Perspective Projection                    |
| :----------------------- | :-------------------------------------- | :---------------------------------------- |
| **Projection Rays**      | Parallel to each other                  | Converge at a single Center of Projection |
| **Size with Distance**   | Constant (no foreshortening)            | Distant objects appear smaller            |
| **Realism**              | Low (technical/flat look)               | High (realistic, mimics human eye)        |
| **Measurement Accuracy** | Exact dimensions preserved              | Distorted by depth                        |
| **Applications**         | CAD, architecture, engineering drawings | Games, movies, VR, simulations            |

### 4.5 Viewport Mapping
Maps Normalized Device Coordinates $(x_{\text{ndc}}, y_{\text{ndc}}) \in [-1, 1]$ into 2D screen pixel coordinates $(x_s, y_s)$ for a viewport of width $W$, height $H$, and top-left/bottom-left origin $(x_0, y_0)$:
$$x_s = x_0 + \frac{(x_{\text{ndc}} + 1)}{2} \cdot W, \quad y_s = y_0 + \frac{(y_{\text{ndc}} + 1)}{2} \cdot H$$
*(Depth $z_{\text{ndc}}$ is simultaneously mapped to $[0, 1]$ for the Z-buffer.)*

---

## 5. 3D Object Representation & Modeling Techniques

**3D Modeling** creates a digital representation of an object's shape, size, and structure using **vertices**, **edges**, **faces**, and **polygon meshes**—allowing teams to visualize, rotate $360^\circ$, test designs digitally, and cut prototyping costs.

### 5.1 Polygon Meshes (Boundary Representation)
The most common 3D object representation in real-time graphics. Complex curved surfaces are approximated by a mesh of flat polygons (mostly **triangles** or **quads**).
* **Data Structures:** Stored using a **Vertex Table** (3D coordinates), **Edge Table** (pairs of vertex indices), and **Polygon/Face Table** (lists of vertices/edges forming each face).
* **Mesh Resolution:** Higher polygon counts yield smoother curves at the cost of higher memory and GPU workload.

### 5.2 5-Step 3D Modeling Workflow (Car Design Example)
1. **Concept Design:** Initial sketch/blueprint.
2. **Creating Geometry:** Building the wireframe/polygon base mesh and body structure.
3. **Adding Details:** Modeling headlights, wheels, grille, door handles, and interior components.
4. **Applying Materials & Textures:** Assigning metal, glass, chrome, or wood surfaces.
5. **Rendering:** Generating the final shaded visual with reflections and shadows.

### 5.3 Comparison of 3D Modeling Types
| Modeling Type           | Core Concept                                              | Key Advantages                                               | Limitations                                            | Common Applications                                           |
| :---------------------- | :-------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------- | :------------------------------------------------------------ |
| **Polygonal Modeling**  | Builds surfaces via `Vertex → Edge → Face → Polygon Mesh` | Flexible, easy to edit, broad software support               | Requires dense polygon counts for smooth curves        | Video games, animated characters, VR                          |
| **NURBS Modeling**      | Uses mathematical curves and splines for exact surfaces   | Very smooth surfaces, high precision with few control points | Difficult for intricate organic forms                  | Automotive bodies, aerospace wings, product design            |
| **Solid Modeling**      | Represents complete internal volume, mass, and structure  | High engineering accuracy; supports weight/stress simulation | Less suited for artistic shapes; specialized CAD tools | CAD/CAM, mechanical gears, robotics, manufacturing            |
| **Surface Modeling**    | Models only the outer skin without internal volume        | Captures complex, detailed exterior contours                 | Cannot compute volume or mass directly                 | Car exteriors, wind-tunnel aerodynamics, consumer electronics |
| **Procedural Modeling** | Generates geometry automatically via rules and algorithms | Rapidly creates vast, varied environments                    | Less manual control over fine details; requires coding | Open-world game landscapes, cities, forests, weather sims     |
| **Sculpting Modeling**  | Shapes high-resolution meshes like digital clay           | Natural artistic workflow for fine organic detail            | Demands powerful hardware; requires mesh optimization  | Monster/human faces, muscles, wrinkles, digital art           |
## 6. Hidden Surface Removal & Z-Buffer (Depth Buffer)

### 6.1 Hidden Surface Removal (Visible Surface Determination)
Determines which surfaces of 3D objects are visible to the camera and discards occluded (hidden) surfaces behind closer objects.
* **Object-Space Methods:** Compare geometric surfaces directly in 3D space (e.g., **Back-Face Culling** discards polygons facing away from the camera where $\vec{N} \cdot \vec{V} < 0$; **Painter's Algorithm** sorts and draws polygons from back to front).
* **Image-Space Methods:** Determine visibility **pixel-by-pixel** on the 2D screen (e.g., **Z-Buffer**).

### 6.2 Z-Buffer (Depth Buffer) Algorithm
An image-space method that uses two screen-sized buffers: a **Frame (Color) Buffer** and a **Depth (Z) Buffer** storing the closest depth value $z$ seen at each pixel $(x, y)$.

#### Algorithm Steps
1. Initialize every pixel in `FrameBuffer[x][y]` to the background color and `ZBuffer[x][y]` to $\infty$ (max depth, e.g., `1.0`).
2. For each polygon, rasterize it into pixels $(x, y)$ and compute each pixel's depth $z$.
3. **Depth Test:** If $z < \text{ZBuffer}[x][y]$ (the new pixel is closer to the camera):
   * Update `ZBuffer[x][y] = z`
   * Update `FrameBuffer[x][y] = pixel_color`
4. Otherwise, discard the pixel.

* **Advantages:** Simple, hardware-accelerated on all GPUs, handles arbitrary/intersecting polygons without pre-sorting.
* **Disadvantages:** Requires extra memory (VRAM) for the depth buffer; struggles with transparent objects (which still need back-to-front sorting) and **Z-fighting** (flickering when two surfaces share nearly identical depth).

---

## 7. Illumination Models & Shading

### 7.1 Illumination Models (Phong Reflection Model)
**Illumination Models** calculate the color/intensity of light reflected from a 3D surface point toward the viewer. The classic local **Phong Illumination Model** sums three components:
$$I = I_{\text{ambient}} + I_{\text{diffuse}} + I_{\text{specular}}$$

1. **Ambient Illumination:** Uniform, directionless background light approximating indirect bounced light so shadowed areas aren't pitch black:
   $$I_a = k_a \cdot L_a$$
   *(where $k_a$ is the surface's ambient reflection coefficient and $L_a$ is ambient light intensity).*
2. **Diffuse Reflection (Lambertian):** Rough/matte surfaces scatter light equally in all directions. Brightness depends on the angle between the surface normal $\hat{N}$ and light direction $\hat{L}$ (**Lambert's Cosine Law**):
   $$I_d = k_d \cdot L_d \cdot \max(0, \hat{N} \cdot \hat{L})$$
3. **Specular Reflection:** Shiny/glossy highlights where light reflects like a mirror toward the viewer direction $\hat{V}$ along reflection vector $\hat{R}$:
   $$I_s = k_s \cdot L_s \cdot \max(0, \hat{R} \cdot \hat{V})^n$$
   *(where $n$ is the **shininess exponent**—higher $n$ produces smaller, sharper highlights. Blinn-Phong uses the halfway vector $\hat{H}$ instead of $\hat{R}$ for faster computation).*

### 7.2 Shading Techniques
Shading determines *where* and *how often* the illumination equation is evaluated across a polygon face:

| Shading Type        | How It Works                                                                                                        | Visual Quality                                     | Speed / Cost                | Artifacts                                              |
| :------------------ | :------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------- | :-------------------------- | :----------------------------------------------------- |
| **Flat Shading**    | Computes lighting **once per polygon** using one face normal; fills entire face with a single solid color           | Low (faceted, blocky look)                         | Fastest                     | Sharp edges between adjacent polygons                  |
| **Gouraud Shading** | Computes lighting at **each vertex** using vertex normals, then **linearly interpolates colors** across the polygon | Medium (smooth color gradients)                    | Fast                        | Misses sharp specular highlights inside large polygons |
| **Phong Shading**   | **Interpolates surface normals** across the polygon and computes the full lighting equation **per pixel**           | High (smooth surfaces & crisp specular highlights) | Slower (GPU-standard today) | Minimal                                                |

---

## 8. Texture Mapping, UV Mapping & Materials

### 8.1 Texture Mapping
Wraps a 2D image (**texture map**, made of **texels**) onto the surface of a 3D polygon mesh to add fine visual detail (wood grain, brick, skin, fabric) without adding millions of extra polygons.

### 8.2 UV Mapping
The process of unwrapping a 3D mesh onto a flat 2D plane so each 3D vertex $(x, y, z)$ is assigned 2D texture coordinates **$(u, v)$** (typically in $[0, 1] \times [0, 1]$).
* **$U$** = horizontal texture axis, **$V$** = vertical texture axis (named $U, V$ to avoid confusion with 3D spatial $X, Y, Z$).
* During rasterization, $(u, v)$ coordinates are interpolated across each triangle to sample the corresponding texel color.

### 8.3 Materials and Surface Appearance
A **Material** defines how a surface interacts with light beyond just base color (commonly implemented via **PBR — Physically Based Rendering**):
* **Albedo / Diffuse Map:** Base color of the surface without lighting/shadows.
* **Roughness / Glossiness Map:** Controls micro-surface scattering (low roughness = mirror-like; high roughness = matte).
* **Metallic Map:** Distinguishes conductors (metals like chrome/gold) from dielectrics (plastic, wood).
* **Bump / Normal Map:** Perturbs surface normals per pixel to fake 3D bumps, scratches, and grooves without modifying geometry.
* **Opacity / Transparency & Refraction:** Controls light passing through glass, water, or foliage.

---

## 9. Rendering Techniques & The CGI Pipeline

**Rendering** converts mathematical 3D scene data (geometry, surface textures, lighting, and camera parameters) into a final 2D image or animation frame.

### 9.1 3D Modeling vs. Rendering
| Basis                 | 3D Modeling                                          | Rendering                                                 |
| :-------------------- | :--------------------------------------------------- | :-------------------------------------------------------- |
| **Definition**        | Creating a 3D digital object in graphics software    | Generating a final 2D image/animation from a 3D scene     |
| **Purpose**           | Define geometric shape and structure                 | Achieve photorealism and produce final visual output      |
| **Inputs**            | Vertices, edges, polygons, curves, mathematical data | 3D models, materials, textures, lighting, camera settings |
| **Output**            | Digital 3D model / polygon mesh                      | Realistic 2D image, video, or animation frame             |
| **Software Examples** | Blender, Maya, 3ds Max, AutoCAD, SolidWorks          | Blender Render, V-Ray, Arnold, Unreal Engine, RenderMan   |

### 9.2 Rasterization
Projects 3D triangles onto the 2D screen, converts them into discrete pixels (fragments), applies Z-buffer depth tests, and shades each pixel using local illumination and textures.
* **Strength:** Extremely fast; the core technique behind real-time 3D games.
* **Limitation:** Global effects (true mirrors, refractions, soft shadows, indirect light bounces) must be approximated via tricks (shadow maps, screen-space reflections).

### 9.3 Ray Tracing
Simulates the physics of light by shooting virtual rays from the camera through each screen pixel into the 3D scene, computing exact ray-object intersections and tracing secondary **shadow, reflection, and refraction rays**.
* **Rendering Walkthrough (Blender Car Example):**
  1. **Before Rendering (Wireframe Model):** Displays raw polygon/vertex mesh geometry and component placement.
  2. **The Rendering Process (Ray Tracing / Path Tracing Engine):** Evaluates red metallic paint, glass transparency and reflections, glossy metal highlights, under-car shadows, and sunlight with global illumination.
  3. **After Rendering (Realistic Output):** Produces the final photorealistic 2D image.

| Feature | Rasterization | Ray Tracing |
| :--- | :--- | :--- |
| **Approach** | Object-order (projects triangles onto pixels) | Image-order (traces light rays from pixels into scene) |
| **Speed** | Very Fast (60–240+ FPS) | Computationally Heavy (hardware RT cores help) |
| **Lighting & Reflections** | Approximated (local illumination + tricks) | Physically accurate (global illumination, true reflections/shadows) |
| **Primary Use** | Real-time games, VR, UI | Movies, VFX, architectural visualization, hybrid RT games |

### 9.4 Real-Time vs. Offline Rendering
* **Real-Time Rendering:** Renders frames instantaneously (typically 30–120+ FPS, $<16.6\text{ ms}$ per frame) for interactive feedback in **video games, VR, and simulators**—relying primarily on rasterization and hybrid hardware ray tracing.
* **Offline Rendering:** Takes seconds to hours per frame to compute complex lighting, reflections, and physics for **movies, animated films, and VFX**—relying primarily on ray/path tracing.

### 9.5 GPU-Based Rendering
Modern rendering offloads heavy parallel math from the CPU to the **GPU (Graphics Processing Unit)** via graphics APIs (OpenGL, DirectX, Vulkan, Metal):
* **Programmable Shaders:** Small GPU programs executed simultaneously across thousands of cores:
  * **Vertex Shader:** Transforms 3D vertex positions (Model-View-Projection) and passes normals/UVs.
  * **Fragment (Pixel) Shader:** Computes per-pixel lighting, textures, shadows, and final color.
* **Hardware Acceleration:** Dedicated VRAM, texture units, rasterizers, Z-buffer hardware, and RT (Ray Tracing) cores enable high-resolution real-time rendering.

### 9.6 The 4-Stage CGI Production Pipeline
1. **Modeling:** Building 3D characters, objects, and environments from geometric primitives and meshes.
2. **Texturing & Lighting:** Applying surface materials/colors and placing lights and shadows for atmosphere.
3. **Rendering:** Computing light interactions and converting the 3D scene into 2D frames.
4. **Compositing:** Integrating rendered CGI elements (e.g., a 3D mech robot) with live-action plates or backgrounds, matching color and contrast for the final shot.