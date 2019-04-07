## Accessible Name 

Screen readers speak or display in Braille the role and accessible name of HTML form controls and ARIA enabled widgets and it is the responsibility of the authors to define a unique accessible name that describes the purpose of each form control and widget within a web resource.  There are a number of different labeling techniques available to authors to define an accessible name.  The [Accessible Name and Description Computation Specification](https://www.w3.org/TR/accname/) provides a detailed description of how browsers compute the accessible name based on the author's labeling information.   

This section will describe the following labeling techniques and their priority in the the accessible name computation:

* Text Content
* `aria-label` attribute
* `aria-labelledby` attibute
* `title` attribute`
* `label` element
* `label` role


### Text Content

For aria widget roles that can have their accessible name defined from "content", like `checkbox`, `radio` and `link`, the descendant text content of the element is used to compute the accessible name.   The following `checkbox` role example demonstrates the use of the text content technique to provide a screen reader with the information to speak or display in Braille "I agree to terms of service". 

Example:
```
<div role="checkbox">I agree to terms of service</div>
```

The text content technique is very powerful and useful to an author, since it requires no additional markup than what the author would provide for the visible label for people who can see the page is the same is the same as the label being provided to users of screen readers and other assistive technology.

### `aria-label` attribute

For aria widget roles that can have their accessible name defined from "content", like `checkbox`, `radio` and `link`, the descendant text content of the element is used to compute the accessible name.   The following `checkbox` role example demonstrates the use of the text content technique to provide a screen reader with the information to speak or display in Braille "I agree to terms of service".

Example:
```
<div role="checkbox">I agree to terms of service</div>
```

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


