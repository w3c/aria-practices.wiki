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
* Mobile support
    * Special warning labels
    * Include additional controls (e.g. buttons or text input) to change value of ARIA slider in mobile apps
    * HTML example using "hidden" range control (e.g. current best practice)
* High contrast mode
    * Use of inline SVG images
    * Use of currentColor property
        * Rects and circles
        * Text
* SVG Issues
  * Place ARIA information on SVG elements or HTML elements
  * Using aria-hidden on SVG elements
* Default slider rendering
  * Use of borders for rail
  * Thumb solid color 
  * Size and shape of thumbs
* Focus styling
  * Focus border around thumb
  * Focus border around entire slider


