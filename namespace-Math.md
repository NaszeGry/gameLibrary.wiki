* **float dist(sf::Vector2f a, sf::Vector2f b)** - returns distance between two points
* **sf::Vector2f normDist(sf::Vector2f a, sf::Vector2f b)** - returns normalized vector
* **float getAngle(sf::Vector2f a, sf::Vector2f b)** - returns angle between two points (-180 to 180)
* **sf::Vector2f diff(sf::Vector2f a, sf::Vector2f b)** - returns difference between points
* **sf::Vector2f v2fAbs(sf::Vector2f a)** - returns vector with only positive numbers
* **int random(int a, int b)** - returns random value between a and b
* **sf::Vector2f randomVec(int xmin, int xmax, int ymin, int ymax)** - returns random vector (x between xmin and xmax, same with y value)
* **sf::Vector2f v2fZero()** - returns vector (0.f,0.f)
* **sf::Vector2f avgV2f(sf::Vector2f first, sf::Vector2f second)** - returns average of two vectors
* **sf::Color avgColor(sf::Color a, sf::Color b)** - returns average of two colors
* **sf::Color hexToRGB(std::string hex)** - converts hex color to RGB - for example "FF0000" and converts it to (255,0,0)
* **class Clock**  
Clock() - constructor  
~Clock() - destructor  
void Update() - updates clock  
float deltaTime - time between two updates  