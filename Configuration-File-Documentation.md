### Configuration File Documentation
#### **Camera Section**

-   `aspectRatio`: The width-to-height ratio of the camera. Typically 16:9 (1.777).
-   `imageWidth`: The width of the image in pixels.
-   `fieldOfView`: The camera's field of view in degrees.
-   `position`: The x, y, z coordinates of the camera's position.
-   `pointOfView`: The x, y, z coordinates of the point the camera is looking at.
-   `cameraUpVector`: The vector defining the \"up\" direction for the camera.

#### **Renderer Section**

-   `ambientColor`, `diffuseColor`, `specularColor`: The color components for ambient, diffuse, and specular lighting in the scene.
-   `backgroundColor`: The background color of the scene.
-   `samplesPerPixel`: Number of samples per pixel for anti-aliasing.
-   `maxDepth`: The maximum recursion depth for rays (useful for reflections and refractions).
-   `mode`: The rendering mode, configured for multi-threading.

#### **Materials Section**

Each material is defined with a specific type and properties, such as color or refractive index. Materials are assigned to objects in the scene to define their appearance.

---

### Creating Shapes

#### **Plane**

-   `point`: Coordinates of a point on the plane.
-   `normal`: The normal vector to the plane.

#### **Sphere**

-   `x`, `y`, `z`: Coordinates of the sphere's center.
-   `radius`: The radius of the sphere.

#### **Limited Cylinder**

-   `base`: Coordinates of the cylinder's base point.
-   `radius`: The cylinder's radius.
-   `height`: The cylinder's height.

#### **Limited Cone**

-   `apex`: Coordinates of the cone's apex.
-   `radius`: The cone's base radius.
-   `height`: The cone's height.

#### **Quad**

-   `Q`: Coordinates of one corner of the quadrilateral.
-   `u`: Vector defining one edge from Q.
-   `v`: Vector defining the other edge from Q, perpendicular to u.

#### **Triangle**

-   `v0`, `v1`, `v2`: Coordinates of the three vertices of the triangle.

#### **Cylinder**

-   `base`: Coordinates of the cylinder's base point (infinite in one direction).
-   `radius`: The cylinder's radius.

#### **Cone**

-   `apex`: Coordinates of the cone's apex.
-   `angle`: Angle at the cone's base.

---

### Transformations

Transformations modify the position, orientation, and scale of objects, including translation, rotation, and scaling.

-   `type`: The type of transformation (Translation, Rotation, Scale).
-   `vector` or `angle`: Direction vector for translation or rotation, and angle for rotation.

---

### Group

-   `transformations`: Transformations applied to the group of objects.
-   `children`: Objects within the group, which can be geometric shapes or other groups.

---

### Lights

Defines the types of lights and their specific properties, such as position and color.

-   `type`: Type of light (Point, Spot, Directional).
-   `position`: Position of the light source.
-   `color`: Color of the light.

---

### Usage

To create an object in your scene:
1. Specify its shape, material, and transformations.
2. Adjust the camera and renderer settings as needed for the desired visual effects.
3. Use materials to control the object's appearance under various lighting conditions.