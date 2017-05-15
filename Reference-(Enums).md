## PlayState <sub>(enum class)</sub>

Represents the current state of play of the Splashentation object.

- **Ready**  
Default state.
Means the presentation is ready to play and has not yet been played.

- **Playing**  
Currently playing the presentation.

- **Finished**  
Presentation has ended.
That is, it reached its end by completing its entire sequence or it was skipped.

- **Quit**  
Presentation was quit.
This means that the presentation has ended and should be interpreted as if the user requested to close the progam.



## ControlAction <sub>(enum class)</sub>

Represents the actions that can be initiated by controls (key presses or mouse button presses).

- **None**  
No action.
This can be returned from Splashentation when querying a control that has not been assigned to an action.

- **Next**  
Immediately jumps to the next slide.
The transition is still performed.

- **Skip**  
Skips to the end of the presentation.
This stops Splashentation and sets its play state to Finished.

- **Quit**  
Stops Splashentation and sets its play state to Quit.
This should be interpreted as if the user has requested to close the program.



## MouseButtons <sub>(enum)</sub>

Represents the mouse buttons that can initiate an action.
This is an enum with values that are powers of two so they can be "orred" together (e.g. **MouseButtons::Left | MouseButtons::Right** means both left and right mouse buttons).

- **None**  
No mouse buttons.
Integer value of zero.

- **Left**  
The left mouse button.
Integer value of one.

- **Right**  
The right mouse button.
Integer value of two.

- **Middle**  
The middle mouse button.
Integer value of four.
