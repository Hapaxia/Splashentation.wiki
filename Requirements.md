## Building

Splashentation can be built as a library and then linked into your projects as required or the source code can be included and built with your project.



## External Dependencies

Splashentation requires the use of [SFML], a free-to-use cross-platform multimedia library with window control.

If built as a library, [SFML] needs to be linked when building the library and also in the project that uses it (as its objects are [SFML drawable][SFMLDrawable] objects) otherwise [SFML] just needs to be linked in the project that includes Splashentation's source.



[SFML]: https://sfml-dev.org
[SFMLDrawable]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Drawable.php
