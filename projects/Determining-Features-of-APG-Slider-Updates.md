APG Focus Group Meeting

## Participants
* Carolyn MacLeod, IBM
* Patrick Lauke, Pacellio Group
* Jon Gunderson, U. of Illinois

## Date and Time
* Monday, 1 February 2021
* 10:00am Central Time (USA)

## Update Slider Examples
* [Color Viewer Slider](https://raw.githack.com/w3c/aria-practices/slider-color-viewer-mobile/examples/slider/slider-color-viewer-mobile.html)
* [Color Viewer Slider with mobile support example](https://raw.githack.com/w3c/aria-practices/slider-color-viewer-mobile/examples/slider/slider-color-viewer-mobile.html)
* [Preview slider thermostat example](https://raw.githack.com/w3c/aria-practices/update-slider-2/examples/slider/slider-thermostat.html)
* [Preview multi-thumb slider](https://raw.githack.com/w3c/aria-practices/update-multithumb-slider/examples/slider/slider-multithumb.html)
* [Preview multi-thumb slider with mobile support](https://raw.githack.com/w3c/aria-practices/update-multithumb-slider/examples/slider/slider-multithumb-mobile.html)

## Updated Slider Pull Requests and Discussion
* [Color Viewer Slider Example](https://github.com/w3c/aria-practices/pull/1472)
* [Color Viewer Slider Example with Mobile Support](https://github.com/w3c/aria-practices/pull/1721)
* [Updated thermostat slider example](https://github.com/w3c/aria-practices/pull/1706)
* [updated multi-thumb slider with and without support mobile devices](https://github.com/w3c/aria-practices/pull/1704)

## Slider Update Design Issues

### Touch support
* Special warning labels in examples
* Include touch issues in APG design pattern for slider and spin buttons
* Remove slider examples that include additional controls (e.g. buttons or text input) to change value of ARIA slider in mobile apps
* HTML example using range control with styling (e.g. current best practice)
  * Using the `aria-valuetext`
  * High contrast support using range
  * Option to use hidden `range` control

### High contrast mode
* Use of inline SVG images
* Use of currentColor property
* Rects and circles
* Text value is next to the thumb

### SVG Issues
* Leave ARIA on SVG elements 
* Using aria-hidden on remaining SVG elements
* Test with voice over macOS, iPadOS and iOS

### Default slider rendering
* Use of borders for rail
* Thumb solid color 
* Size and shape of thumbs

### Focus styling
* Focus border around thumb
* Focus border around entire slider

### Use Pointer Events
* [Pointer Events Specification](https://www.w3.org/TR/pointerevents2/)
* Support sighted touch interaction
* Based on mouse events (extension)
* Changing the event names (change event name from 'mouse' to 'pointer' )
* Need to tell browser `touch-action` in CSS to ignore pointer events
* [Example using pointer events](https://codepen.io/patrickhlauke/pen/MMgBjZ)
* [Implementation information](https://caniuse.com/pointer-events)

