## Description

Slide is a simple class that holds all public members with a couple of methods and constructors to help write slightly neater code.



## Members

- **color**  
_(sf::Color)_  
Solid background colour of the slide.

- **duration**  
_(sf::Time)_  
Length of time that the slide is shown (after the transition has completed).

- **transition**  
_(sf::Time)_  
Duration of transition.
This is for the _in_ transition for the slide.

- **ids**  
_(std::vector\<std::string\>)_  
Each string is an ID of the drawable that should be displayed on this slide.

- **keys**  
_(std::unordered_map\<sf::Keyboard::Key,Splashentation::ControlAction\>)_  
Each key in this map has an associated ControlAction.
These keys are the keys that control the actions for this slide.
Each key is unique but multiple keys can be associated with the same ControlAction.

- **mouseButtons**  
_(std::unordered_map\<Splashentation::ControlAction,sf::Keyboard::Key\>)_  
Each ControlAction in this map can be associated with one or many mouse buttons.
The ControlAction is unique as this map stores _all_ the buttons that are associated with this action.
The mouse buttons, however, can be associated with multiple actions although the result of this may be unpredictable.



## Constructors

- `Slide()`  
Default constructor.  
Defaults **color** to black, **duration** to five seconds and **transition** to two seconds.
**ids**, **keys** and **mouseButtons** are left empty.

- `Slide(Slide&)`  
Copy constructor.  
Copies all members from slide to slide.



## Methods

- `void add(const std::string& id);`  
Adds the passed string to the vector of ID strings, **ids**, using emplace_back.

- `void clear();`  
Clears the vector of ID strings, **ids**.
