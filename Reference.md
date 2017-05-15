## Types

- [[Enums|Reference-(Enums)]]
- [[Slide|Reference-(Slide)]]



## Constructor

- `Splashentation()`  
Default constructor.  
Has no slides, drawables or input associations but can access shared resources.  
Window settings are set to default values: **video mode** of size 64x64, empty **name**, **style** of _sf::Style::None_ and SFML's default context settings.

- `Splashentation(sf::VideoMode, const std::string& name, unsigned int style, sf::ContextSettings);`  
Allows window settings to be passed directly into the constructor.  
Each settings has a default value (see default constructor above) so any trailing parameters can be omitted.

> Note that Splashentation's destructor waits for the playing thread to finish.
> This means that the presentation must end before it can be destroyed.
> Care must be taken to make sure that it will actually end as setting an infinite duration for a slide and no input and then attempting to destroy the Splashentation instance will cause it to wait forever;
> events are still processed however so closing the window using an operating system's standard close method is still possible.



## Window

- `void setupWindow(sf::VideoMode, const std::string& name, unsigned int style, sf::ContextSettings);`  
Changes the window settings to match the parameters.
The parameters all have a default value (see default constructor above) so any omitted parameters will be set to their default value(s).

- `sf::Vector2u getWindowSize() const;`  
Returns the size of the window in an [sf::Vector2u].



## Drawables

### Adding

- `void addDrawable(const std::string& id, drawableT& drawable);`  
Copies (or moves) **drawable** into Splashentation's storage of drawables and associates **id** with it.  
If **drawableT** is (or inherits) _[sf::Drawable]_, **drawable** is copied.  
However, if **drawableT** is _std::unique_ptr\<[sf::Drawable]\>_ (a unique pointer that holds an [sf::Drawable] or an object that inherits from that), the object is moved instead of copied.
This allows many drawables to be setup in advance and then just moved, for example.

### Manipulation

#### All

All drawable types have an associated z index (or depth value).
This can be altered in real-time by external controls.

- `void setDrawableZIndex(const std::string& id, int zIndex);`  
Sets the z index of the drawable associated with **id** to **zIndex**.
> This method includes an assert that confirms that id is not empty, which is an invalid ID.

#### Transformable

The four attributes available to an [sf:Transformable] object can be altered in real-time by external controls.
> If the drawable that is associated with the ID does not inherit from [sf::Transformable], the behaviour is undefined.

- `void setDrawableScale(const std::string& id, sf::Vector2f newScale)`  
Sets the scale [sf::Vector2f] of the drawable associated with **id** to **newScale**.

- `void setDrawablePosition(const std::string& id, sf::Vector2f newPosition)`  
Sets the position [sf::Vector2f] of the drawable associated with **id** to **newPosition**.

- `void setDrawableOrigin(const std::string& id, sf::Vector2f newOrigin)`  
Sets the origin [sf::Vector2f] of the drawable associated with **id** to **newOrigin**.

- `void setDrawableRotation(const std::string& id, float newRotation)`  
Sets the rotation of the drawable associated with **id** to **newRotation**.

#### Text

Text drawables can have their string altered in real-time by external controls.
> If the drawable that is associated with the ID is not an [sf::Text], the behaviour is undefined.

- `void setDrawableString(const std::string& id, const std::string& newString);`  
Sets the string of the [sf::Text] object associated with **id** to **newString**.



## Slides

Slides contain all of the information required to display a single slide in the presentation:
- background colour
- slide duration
- transition duration
- which drawables to show
- which keys control which actions
- which mouse buttons control which actions

See **Types** above for more information about the Slide type.

- `void addSlide(Slide&);`  
Adds the slide to Splashentation's storage of slides.
> If currently playing, this method does nothing.

- `void clearSlides();`  
Removes all slides in Splashentation's storage of slides.
> If currently playing, this method does nothing.



## Play Controls

- `void play();`  
Begin playback of the presentation from its beginning and the play state is set to PlayState::Playing.
> If currently playing - or if no slides exist - this method does nothing.

- `void next();`  
Instructs Splashentation to jump to the very next slide.
If the current slide is the final one, this method ends the presentation.
> Each slide starts with its _in_ transition so calling next starts the transition to the next slide.

- `void skip();`  
Instructs Splashentation to skip the entire presentation.
This stops the presentation and results in the play state becoming PlayState::Finished, as it would if it was allowed to finish normally.

- `void quit();`  
Instructs Splashentation to quit.
This stops the presentation immediately and result in the play state becoming PlayState::Quit, which should be interpreted as a user request to quit the program.
However, since this method is externally called, the calling program should already know this.



## Play Information

- `bool isPlaying() const;`  
Returns true if the presentation is currently playing (play state is PlayState::Playing), otherwise returns false.

- `PlayState getPlayState() const;`  
Returns the current play state.

- `sf::Time getSlideTime() const;`  
Returns an [sf::Time] representing the time passed since the start of the slide.
> This is from when the slide begins to be shown and includes the transition period.

- `unsigned int getCurrentSlideIndex() const;`  
Returns an unsigned integer that represents the index of the currently displaying slide.
> If slides are transitioning, this index represents the destination slide.



## Resources

Resources are stored by Splashentation and are shared amongst all instances of Splashentation.
All resources have an associated ID that uniquely identifies that resource.

The types of possible resources are [sf::Font] and [sf::Texture].

- `void clearAllResources();`  
Clears all resources, including fonts and textures.
> This clears the shared resourses stored by Splashentation so care should be taken not to clear resources used by another instance.

### Font

- `void addFont(const std::string& id, sf::Font& font);`  
Copies the passed font and stores it in Splashentation and associates it with the string ID.
> If currently playing, this method does nothing.

- `bool loadFont(const std::string& id, const std::string& filename);`  
Creates a new font in Splashentation and associates it with the string ID.
It then attempts to load the font from **filename**; the result of this is returned by this method.

- `void removeFont(const std::string& id);`  
Removes the font associated with the passed string ID, if it exists.
> If currently playing, this method does nothing.

- `sf::Font* getFont(const std::string& id) const;`  
Returns a pointer to the font associated with the passed string ID, if it exists. Otherwise returns **nullptr**.
> If currently playing, this method always returns **nullptr**.

### Texture

- `void addTexture(const std::string& id, sf::Texture& texture);`  
Copies the passed texture and stores it in Splashentation and associates it with the string ID.
> If currently playing, this method does nothing.

- `bool loadTexture(const std::string& id, const std::string& filename);`  
Creates a new texture in Splashentation and associates it with the string ID.
It then attempts to load the texture from **filename**; the result of this is returned by this method.

- `void removeTexture(const std::string& id);`  
Removes the texture associated with the passed string ID, if it exists.
> If currently playing, this method does nothing.

- `sf::Texture* getTexture(const std::string& id) const;`  
Returns a pointer to the texture associated with the passed string ID, if it exists. Otherwise returns **nullptr**.
> If currently playing, this method always returns **nullptr**.



## Input

Input for Splashentation's window is automatically handled by Splashentation.
This includes the standard close window event, any key presses and any mouse button presses; the keys and mouse buttons can have an associated _control action_ associated with them.

Input associations can be set up globally (for all slides) or for an individual slide.

### Global

#### Keys

- `void addGlobalControlAction(ControlAction, sf::Keyboard::Key);`  
Adds a key to the global map of keys and associates the control action with it.
> Multiple keys can be assigned the same control action.  
> If currently playing, this method does nothing.

- `void removeGlobalControlAction(sf::Keyboard::Key);`  
Removes the key from the global map of keys, if it exists in the map.
> If currently playing, this method does nothing.

- `ControlAction getGlobalControlAction(sf::Keyboard::Key) const;`  
Returns the ControlAction that has been assigned to the specified key in the global map of keys.
If no ControlAction has been assigned to that key, ControlAction::None is returned.
> If currently playing, this method _always_ returns ControlAction::None.

#### Mouse Buttons

- `void setGlobalMouseButtons(ControlAction, MouseButtons);`  
Assigns all of the mouse buttons specified by the **MouseButtons** enum to the ControlAction.
> If currently playing, this method does nothing.

- `MouseButtons getGlobalMouseButtons(ControlAction) const;`  
Returns a **MouseButtons** enum representing all of the mouse buttons that have been assigned to the ControlAction.
If no buttons have been assigned to this ControlAction, this method returns ControlAction::None.
> If currently playing, this method _always_ returns ControlAction::None.

### Slide

The slide index is an unsigned integer that represents the index of the slide stored, starting from zero.

> If the slide index is invalid, the behaviour is undefined.

#### Keys

- `void addSlideControlAction(unsigned int slideIndex, ControlAction, sf::Keyboard::Key);`  
Adds a key to the map of keys in the slide specified by **slideIndex** and associates the control action with it.
> Multiple keys can be assigned the same control action.  
> If currently playing, this method does nothing.

- `void removeSlideControlAction(unsigned int slideIndex, sf::Keyboard::Key);`  
Removes the key from the map of keys in the slide specified by **slideIndex**, if it exists in the map.
> If currently playing, this method does nothing.

- `ControlAction getSlideControlAction(unsigned int slideIndex, sf::Keyboard::Key) const;`  
Returns the ControlAction that has been assigned to the specified key in the map of keys in the slide specified by **slideIndex**.
If no ControlAction has been assigned to that key, ControlAction::None is returned.
> If currently playing, this method _always_ returns ControlAction::None.

#### Mouse Buttons

- `void setSlideMouseButtons(unsigned int slideIndex, ControlAction, MouseButtons);`  
Assigns all of the mouse buttons specified by the **MouseButtons** enum to the map of control actions in the slide specified by **slideIndex**.
> If currently playing, this method does nothing.

- `MouseButtons getSlideMouseButtons(unsigned int slideIndex, ControlAction) const;`  
Returns a **MouseButtons** enum representing all of the mouse buttons that have been assigned to the map of control actions in the slide specified by **slideIndex**.
If no buttons have been assigned to this ControlAction, this method returns ControlAction::None.
> If currently playing, this method _always_ returns ControlAction::None.







[sf::Font]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Font.php
[sf::Texture]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Texture.php
[sf::Vector2u]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Vector2.php
[sf::Vector2f]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Vector2.php
[sf::Drawable]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Drawable.php
[sf::Transformable]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Transformable.php
[sf::Text]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Text.php
