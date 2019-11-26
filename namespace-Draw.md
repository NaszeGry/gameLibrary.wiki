* class SpriteAnimator  
`SpriteAnimator(sf::Sprite* sprite, float AnimInterval, sf::Vector2i frameSize, int anim)`  
`sprite` - sprite to animate  
`float AnimInterval` - time between changes  
`sf::Vector2i frameSize` - size of one frame  
`int anim` - animation (y value)

***
`void changeAnim(int anim)`  
changes animation (y)

***
`void setMaxAnim(int maxAnim)`  
sets maximum animation (x)

***
`void Update(float deltaTime)`  
updates animation  
* enum class GradientType  
`LeftToRight = 0,`
`TopToBottom = 1,`
`TopLeftToBottomRight = 2,`
`TopRightToBottomLeft = 3,`
`TopLeft = 4,`
`TopRight = 5,`
`BottomLeft = 6,`
`BottomRight = 7`  
* `class GradientRect` - gradient rectangle  
`GradientRect(sf::FloatRect pas, GradientType type, sf::Color colorA, sf::Color colorB)`  
pas - position and size  
type - type of gradient  
colorA - first color  
colorB - second color  

***
`void Draw(sf::RenderTarget* target)` - draws rect to the target  
`sf::VertexArray* getArray()` - gives pointer to vertexarray  

* `class Line` - line  
`Line(sf::Vector2f a, sf::Vector2f b, sf::Color color)`  
a - first point  
b - second point  
color - color of the line  

***

`void Draw(sf::RenderTarget* target)`  - draws line to the target  
`sf::VertexArray* getArray()` - gives pointer to vertexarray  

* `class Point` - point 
`Point(sf::Vector2f position, float size, sf::Color color)`  
position - position of the point  
size - size of the point  
color - color of the point  

***
`void Draw(sf::RenderTarget* target)` - draws the point to the target  
`sf::CircleShape* getShape()` - gives pointer of the circleshape (point)  