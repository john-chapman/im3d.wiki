## Primitive Rendering

Im3d supports rendering the following primitive types:

- points
- lines
- line strips
- line loops
- triangles 
- triangle strips

Rendering generally follows the pattern of OpenGL immediate mode. Vertices are added to a primitive between calls to `Begin*()` and `End()` functions, as follows:

```C++
Im3d::BeginPoints();            // start primitive
	Im3d::Vertex(x, y, z);  // declare vertices
Im3d::End();                    // end current primitive
```

The application must make a valid number of calls to `Vertex()` between `Begin*()` and `End()` for the specified primitive type. For example, lines require at least 2 vertices, and the total number of vertices must be a multiple of 2. Triangles require at least 3 vertices, and the total number must be a multiple of 3.

_Note that there are several overloads of `Vertex()`, see [im3d.h](https://github.com/john-chapman/im3d/blob/master/im3d.h) for details._

### Matrix Stack
As with OpenGL immediate mode, Im3d supports a matrix stack. All incoming vertices are multiplied by the top of the matrix stack:

```C++
Im3d::PushMatrix(worldMatrix);
	Im3d::BeginPoints();
		Im3d::Vertex(x, y, z);
	Im3d::End();
Im3d::PopMatrix();
```

_Note that there is no concept of a view/projection matrix. In fact, because of the requirement for VR support, it is expected that applications will only specify vertices in world space and perform the view-projection transform at draw time (usually in the shader)._


### Draw State

Draw state controls most aspects of primitive rendering. Each draw state has its own stack:

```C++
Im3d::PushColor(Im3d::Color(1.0f, 0.0f, 0.0f, 1.0f)); // RGBA color
Im3d::PushSize(4.0f); // radius/thickness for points/lines (pixels)
	Im3d::BeginPoints();
		Im3d::Vertex(x, y, z);
	Im3d::End();
Im3d::PopSize();
Im3d::PopColor();
```

Because vertex color/size properties may vary frequently, overloads of the `Vertex()` function allow setting the draw state directly:

```C++
Im3d::BeginPoints();
	Im3d::Vertex(
		x, y, z,        // position
		4.0f            // size
		Im3d::Color_Red // color
		);
Im3d::EndPoints();
```

In this case the stack is unaffected. 

### Alpha

The alpha draw state multiplies color draw state's alpha.

```C++
Im3d::BeginPoints();
	Im3d::SetColor(Im3d::Color_Red);
	Im3d::Vertex(x, y, z); // draw a red point
	Im3d::SetAlpha(0.1f);  // modify alpha draw state
	Im3d::Vertex(x, y, z); // draw a red point with alpha = 0.1
Im3d::EndPoints();
```

### Sorting

Sorting is a per-primitive draw state; it cannot be changed between calls to `Begin*()`/`End()`. When sorting is enabled, primitives are sorted back-to-front before being sent to the application for rendering. Sorting is performed relative to `AppData::m_viewOrigin` (specified by the application).

When sorting is disabled, triangles are drawn first followed by lines and then points. Within each primitive type the order is determined by the order in which the application called the associated `Begin*()` function.

_Note that sorting is potentially a performance bottleneck._

## High Order Shapes

Im3d provides a number of helpers for drawing high order shapes - quads, circles, boxes, spheres, etc. These have the form `Draw*()` for wireframe shapes, and `Draw*Filled()` for solid shapes.

Some shape functions have a `_detail` argument which controls the level of detail, e.g. the subdivision of circles/spheres. If this argument is set to -1 Im3d will select a level of detail based on the distance to `AppData::m_viewOrigin`.
