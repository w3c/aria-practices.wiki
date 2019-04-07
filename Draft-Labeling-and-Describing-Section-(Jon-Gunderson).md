## Accessible Name 

Screen readers speak or display in Braille the role and accessible name of HTML form controls and ARIA enabled widgets and it is the responsibility of the authors to define a unique accessible name that describes the purpose of each form control and widget within a web resource.  There are a number of different labeling techniques available to authors to define an accessible.  The [Accessible Name and Description Computation Specification](https://www.w3.org/TR/accname/) provides a detailed description of how browsers compute the accessible name based on the author's labeling information.   

This section will describe the following labeling techniques and how their priority in the the accessible name computation:

* Text Content
* `aria-label` attribute
* `aria-labelledby` attibute
* `title` attribute`
* `label` element
* `label` role


### Text Content

For aria widget roles that can have their accessible name define from "content", like `checkbox`, `radio` and `link`, the descendant text content of the element with the widget role is used to compute the accessible name.   In the following example of a `checkbox` role, the accessible name read or displayed by the screen reader will be "I agree to terms of service". 

Example:
```
<div role="checkbox">I agree to terms of service</div>
```
### `aria-label` attribute

### `aria-labelledby` attribute

### `title` attribute

### `Label` Element (ARIA 1.2)

### `label` role (ARIA 1.2)

## Grouping Labels

### `fieldset/legend` elements

### `group` and `radiogroup` elements

### `legend` role

## Accessible Description

### `aria-describedby` attribute

### `title` attribute


