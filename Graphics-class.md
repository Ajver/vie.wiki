One of the most often used classes in VIE is Graphics. It helps rendering stuff on screen, but not really do this. All it do is keep Layer objects and creating glyphs that will be rendered by layers.

Anyway it's not really necessary to understand how it works, but how to use it.

**_Note that it's not necessary to create instance of that class. Engine do this automaticly, and that should be the only one Graphics object!_**

# Methods for rendering basic stuff

### drawTexture

```c++ 
drawTexture(
		vie::Texture textureToDraw, 
		glm::vec2 positionInWorld /* position of top-left corner */,
		vie::Color filterColor /* optional, default WHITE */
)
```
Each pixel of texture is multiplied by 'filterColor'. 

***

```c++ 
drawTexture(
		vie::Texture textureToDraw, 
		glm::vec2 positionInWorld /* position of top-left corner */, 
		glm::vec2 size, 
		vie::Color filterColor /* optional, default WHITE */
)
```
 That method elongates texture to 'size'.

***
```c++ 
drawTexture(
		vie::Texture textureToDraw, 
		glm::vec2 positionInWorld /* position of top-left corner */, 
		glm::vec2 size, 
		glm::vec2 uv, 
		vie::Color filterColor /* optional, default WHITE */
)
```

`uv` specify the UV rect with position (0, 0).

***
```c++ 
drawTexture(
		vie::Texture textureToDraw, 
		glm::vec2 positionInWorld /* position of top-left corner */, 
		glm::vec2 size, 
		glm::vec4 uvRect, 
		vie::Color filterColor /* optional, default WHITE */
)
```

`uvRect` specify the UV with position: `uvRect[0]`, `uvRect[1]` and size: `u = uvRect[2]`, `v = uvRect[3]`.

***

### fillRect

```c++ 
fillRect(
		glm::vec2 positionInWorld /* position of top-left corner */,
		glm::vec2 size
)
```
That method draws rectangle filled by color settet with setColor method.

***

### setColor

```c++ 
setColor(
		vie::Color color
)
```
That setter allows to set default color of shapes, that will be drawn after call setColor method. It means, it's possible to draw two different-color shapes in following way:
```c++
setColor(vie::COLOR::GREEN);
fillRect(pos1, size1);
setColor(vie::COLOR::RED);
fillRect(pos2, size2);
```

First rectangle will be drawn green, second red.

# More advanced methods 

### draw

```c++ 
draw(
		glm::vec4 destRect /* (position x, position y, width, height) */,
		glm::vec4 uvRect /* (position x, position y, u, v) */,
		GLuint textureID /* ID of GL_TEXTURE */,
		float depth /* depth of texture (greater = on top of other) */,
		vie::Color filterColor /* optional, default WHITE */
)
```

`draw()` is basic method for rendering texture on screen. destRect specify position in world of top-left corner and size of drawing texture. Each `drawTexture()` methods use `draw()`.

`textureID` may be taken from vie::Texture with `getID()` method.

`depth` value specify order of texture rendering (after `render()` method glyphs are sorted, if it's selected in Layer). 

***

### drawRect

```c++
drawRect(
		glm::vec2 position /* top-left corner */,
		glm::vec2 size,
		float weight /* optional, default 2.0f */
)
```

`drawRect` method draws rectangle by filling 4 rects, one for each edge.

`weight` means size of edge. Bigger weight will NOT increase destination rectangle size, but decrease space inside rect.

Color of rect may be set by `setColor()`.

***

### fillTriangle

```c++
fillTriangle(
		glm::vec2 positionA,
		glm::vec2 positionB,
		glm::vec2 positionC
)
```

Those three vectors are positions in world of three vertices in triangle.

Color of triangle may be set by `setColor()`.

***

### drawTriangle

```c++
drawTriangle(
		glm::vec2 positionA,
		glm::vec2 positionB,
		glm::vec2 positionC,
		float weight /* optional, default 2.0f */
)
```

Those three vectors are positions in world of three vertices in triangle.

`weight` sets size of edges. 

Color of triangle's edges may be set by `setColor()`.

***

### fillQuadrangle

```c++
fillQuadrangle(
		glm::vec2 positionA,
		glm::vec2 positionB,
		glm::vec2 positionC,
		glm::vec2 positionD
)
```

Color of quadrangle may be set by `setColor()`.

***

### drawTriangle

```c++
drawQuadrangle(
		glm::vec2 positionA,
		glm::vec2 positionB,
		glm::vec2 positionC,
		glm::vec2 positionD,
		float weight /* optional, default 2.0f */
)
```

Color of quadrangle's edges may be set by `setColor()`.

***

### drawLine

```c++
drawLine(
		glm::vec2 positionA,
		glm::vec2 positionB,
		float weight /* optional, default 2.0f */
)
```

That function draws line from point A to B. Width of line is set by `weight` value.

Color of line may be set by `setColor()`.

***

### fillPolygon

```c++
fillPolygon(
		std::vector<glm::vec2> polygon
)
```

`fillPolygon()` method allows to fill any collection of points connected to triangles.

Color of polygon may be set by `setColor()`.

***

### drawPolygon

```c++
drawPolygon(
		std::vector<glm::vec2> polygon,
		float weight /* optional, default 2.0f */
)
```

`weight` specify size of lines, that makes polygon.

`drawPolygon()` method allows to draw any collection of connected points. Points are connected in order of `std::vector`.

Color of polygon's edges may be set by `setColor()`.

***

### fillOval

```c++
fillOval(
		glm::vec2 positionOfCenter,
		glm::vec2 size /* radius x, radius y */
)
```

Filling oval is basicly filling a polygon with lots of vertices. It's not very efficient, but it may be optimized by decreasing number of vertices (it will decrease quality of oval, which going to look like, i.e. pentagon, or hexagon). For change quality of ovals use method `setOvalPrecision()`. Default precision, seted by `Graphics class` constructor is `1.0f`.

Color of oval may be set by `setColor()`.

***

### drawOval

```c++
drawOval(
		glm::vec2 positionOfCenter,
		glm::vec2 size /* radius x, radius y */,
		float weight /* optional, default 2.0f */
)
```

Drawing oval is the same thing as drawing polygon. The same precision like in `fillOval` method

Color of oval's edge may be set by `setColor()`.

***

### setOvalPrecision

```c++
setOvalPrecision(
		float precision
)
```

Default precision, seted by Graphics constructor is `1.0f`. precision = 2.0f means two times more vertices will make each oval. Precision may be decreased, for decrease number of verices, that makes ovals.

***

### getOvalPrecision

```c++
float getOvalPrecision() const
```

That method returns oval precision setted for this `Graphics` object.

***

### drawString

```c++
drawString(
		std::string str /* string to render */,
		glm::vec2 position /* Position of top of the string */,
		vie::TextJustification just /* optional, default LEFT */
)
```

`position` is point, where string starts to render. In case of justification, point means top-left, top-center or top-right of text. 

Posible values of `TextJustification`:
`LEFT`
`CENTER`
`RIGHT`

drawString by default will not work. It's important to set font firstly (i.e. in `onCreate()` method of Engine). If font is not setted, `drawString()` will throw exception.

Color of text may be set by `setColor()`.

***

### setFont

```c++
setFont(
		vie::SpriteFont* font
)
```

***

### getFont

```c++
vie::SpriteFont* getFont() const
```

That method returns pointer to font setted for this `Graphics` object.

***

***

# Coming soon...

- setTranslate
- setScale
- setRotate
- translate
- scaleUp
- scaleDown
- rotate
- render
- getTranslate
- getScale
- getRotate
- getDefaultColor
- getVBO
- getVAO
- getNextTextureDepth
- transformPoint
- setBackgroundColor
- init
- appendLayer
- createLayer
- switchLayer
- removeLayer
- Graphics constructor