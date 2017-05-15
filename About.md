## Introduction

Splashentation is - at its heart - a slideshow presentation.

It is shown in its own window, which has its events processed automatically by Splashentation.

The presentation "plays" from a separate thread so it can run parallel to your main program.

It is designed for slideshow "loading/splash screens" so that the main program resources and preparations can be performed during the presentation.
However, it is more flexible than just that, allowing multiple drawable objects as well as the ability to modify them in real-time from your normal thread.



## Play State

The play state is an enum that represents the current state of the presentation.

It is information only (it can't be set directly) and can be one of the following:
- Ready (not played yet)
- Playing (currently playing)
- Finished (ended legally)
- Quit

Ended legally, in this case, means either the presentation was completed by reaching its end or it was skipped.

Quit is identical to skip in every way other than this play state is set differently.
If the play state is Quit, your program should presume that the user has requested to quit the program.



## Drawables

Drawables - or drawable objects - are the individual visuals that are shown in the presentation.

Adding drawables to Splashentation consists of copying (or moving) an existing [SFML] drawable object.

Each drawable can be assigned a "z index" or "depth".
This allows the order in which the drawables are drawn to be specified; they are sorted by z index - higher numbers are drawn later.

These added drawables can then be added to one or many slides (see below).



## Slides

If you consider Splashentation to be _just_ a slideshow, the concept of slides should be extremely easy to understand:
each slide is a single display of the window that shows for a set duration before showing the next slide.

Each slide's duration is set individually, allowing differing durations throughout the presentation.
The duration can even be set to "forever", which means that presentation will not progress automatically to the next slide based on time.

When a slide's duration has been reached (or the current slide has ended some other way), the next slide appears using a fade transition.
The transition duration can be set per slide and is set for the slide that appears, not the one that has ended i.e. it is the "in" transition duration.
To remove the transition, you can set the transition duration to zero.

A slide consists of multiple drawables.
When a slide is shown, all drawables that have been added to the slide are shown ordered by their z index (see Drawables above).

Slides also have their own single-colour background that is always behind all of the drawables.

Slides can also have their own separate input controls that override the global input (see Input below).



## Actions

Splashentation has a small number of actions that can be performed manually by your program or as the result of Splashentation input:
- quit (stops presentation)
- skip (skips entire presentation)
- next (continues with next slide immediately)

Quit and Skip both end the presentation immediately.
However, the resulting play state is different; quit sets the play state to Quit, skip sets it to Finished (same as when it completes 'naturally').



## Input

Splashentation automatically processes its own input.
However, the actions resulting from the inputs can be customised.

The types of input that affect Splashentation are:
- standard window close event
- key presses
- mouse button presses

Each input can be assigned to an action (see Actions above).
> Note that all inputs (other than the standard window close event) are ignored during slide transitions.

Splashentation can have both global input (input that applies throughout the presentation) and/or per-slide input (input that only applies during that slide).
The slides' local input always overrides any matching global input.
> Note that global input cannot be _removed_ per slide.

The standard window close event _always_ ends the presentation immediately.
Your program should then treat the fact that the play state is set to Quit as if the user has requested to quit your program.

Each key is assigned separately. Multiple keys can be assigned to the same action.

Mouse buttons are assigned slightly differently.
Each action can be assigned mouse buttons.
Multiple mouse buttons can be specified at once using the Mouse Buttons enum and orring together the buttons' values.



## IDs

IDs in Splashentation are strings that uniquely identify a drawable or resource.

When resources or drawables are added, they are assigned an ID that is then used to identify it later when required.



## Manipulation

The drawables in the presentation can manipulated, even during playback.

Manipulations are performed by specifying (using its ID) which drawable to manipulate and giving it a new value for its attribute.

Currently, the attributes available are the four standard [SFML Transformable][SFMLTransformable] values and the string of an [SFML Text][SFMLText]

> Care _must_ be taken to use the correct attribute with the correct drawable (the drawable must have that attribute) otherwise the behaviour is undefined.



## Resources

Splashentation stores its own resources for use in its presentation.
This means that any resource needed for the presentation must be stored inside Splashentation itself.

Although multiple Splashentation objects are possible, resources are shared amongst them.



## License

Released under the zlib license (see [LICENSE.txt](https://github.com/Hapaxia/Splashentation/blob/master/LICENSE.txt) for details).



[SFML]: https://sfml-dev.org
[SFMLTransformable]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Transformable.php
[SFMLText]: https://www.sfml-dev.org/documentation/2.4.2/classsf_1_1Text.php
