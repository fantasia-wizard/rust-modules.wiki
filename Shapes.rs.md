# Shapes.rs
## Structs
fmt::Display is implemented for all structures.
* Vec2
* Rectangle
## Additional methods
* exit()<br>
Exits the program neatly, a good alternative to std::process::exit()
## Vec2
Point in 2D space.  Used to define bounds of a rectangle or create a line along an axis.<br>
### Methods
* intersects(target: Vec2) -> bool<br>
checks if this Vec2 intersects the target Vec2.
### Usage
Vec2(i32, i32)
## Rectangle
Rectangle in 2D space.
### Methods
* area()<br>
Returns the area of the rectangle.
* overlaps(target: Rectangle)<br>
Checks if this rectangle overlaps the target rectangle.
* display()<br>
Displays this rectangle to the standard output.
### Properties
* name: String (lifetime)<br>
Lifetime variable, affects nothing
* top_left: Vec2<br>
Top left point of rectangle
* bottom_right: Vec2<br>
Bottom right point of rectangle
### Usage<br>
Rectangle{ name: "Rectangle", top_left: Vec2, bottom_right: Vec2 }<br>