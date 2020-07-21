<header class="masthead">

<div class="container">

# APG Coding standards

Standards for developing contributiong HTML, CSS, and JavaScript to W3 WAI-ARIA APG.

</div>

</header>

<div class="heading" id="toc">

## Table of contents

</div>

<div class="section toc">

<div class="col">

#### [HTML](#html)

*   [Syntax](#html-syntax)
*   [HTML5 doctype](#html-doctype)
*   [Language attribute](#html-lang)
*   [Character encoding](#html-encoding)
*   [CSS and JavaScript includes](#html-style-script)
*   [Practicality over purity](#html-practicality)
*   [Boolean attributes](#html-boolean-attributes)
*   [Reducing markup](#html-reducing-markup)
*   [JavaScript generated markup](#html-javascript)

</div>

<div class="col">

#### [CSS](#css)

*   [CSS syntax](#css-syntax)
*   [Declaration order](#css-declaration-order)
*   [Don't use @import](#css-import)
*   [Media query placement](#css-media-queries)
*   [Prefixed properties](#css-prefixed-properties)
*   [Shorthand notation](#css-shorthand)
*   [Comments](#css-comments)
*   [Classes](#css-classes)

</div>

<div class="col">

#### [JavaScript](#javascript)

*   [JavaScript syntax](#javascript-syntax)
*   [Brace style](#javascript-brace)
*   [Variables](#javascript-variables)

</div>

</div>

<div class="section" id="introduction">

<div class="col">

## Introduction

These standards are provided as a guide to contributing to W3 WAI-ARIA APG

They are based on [Code Guide](http://codeguide.co/) by [@mdo](https://github.com/mdo/code-guide).

</div>

</div>

<div class="section" id="golden-rule">

<div class="col">

## Principles

The following priorities have been used to determine these standards:

1.  Readability / understandability
2.  Familiarity
3.  Ease of maintenance
4.  Ease of contribution
5.  Performance

### Browser support

*   Latest version of Google Chrome
*   Latest version of Mozilla Firefox

</div>

</div>

<div class="heading" id="html">

## HTML

</div>

<div class="section" id="html-syntax">

<div class="col">

### Syntax

*   Use soft tabs with two spaces—they're the only way to guarantee code renders the same in any environment.
*   Nested elements should be indented once (two spaces).
*   Always use double quotes, never single quotes, on attributes.
*   Don't include a trailing slash in self-closing elements—the [HTML5 spec](http://dev.w3.org/html5/spec-author-view/syntax.html#syntax-start-tag) says they're optional.
*   Don’t omit optional closing tags (e.g. `</li>` or `</body>`).

</div>

<div class="col">

<figure class="highlight">

    <!DOCTYPE html>
    <html>
      <head>
        <title>Page title</title>
      </head>
      <body>
        <img src="images/company-logo.png" alt="Company">
        <h1 class="hello-world">Hello, world!</h1>
      </body>
    </html>

</figure>

</div>

</div>

<div class="section" id="html-doctype">

<div class="col">

### HTML5 doctype

Enforce standards mode and more consistent rendering in every browser possible with this simple doctype at the beginning of every HTML page.

</div>

<div class="col">

<figure class="highlight">

    <!DOCTYPE html>
    <html>
      <head>
      </head>
    </html>

</figure>

</div>

</div>

<div class="section" id="html-lang">

<div class="col">

### Language attribute

From the HTML5 spec:

> Authors are encouraged to specify a lang attribute on the root html element, giving the document's language. This aids speech synthesis tools to determine what pronunciations to use, translation tools to determine what rules to use, and so forth.

Read more about the `lang` attribute [in the spec](http://www.w3.org/html/wg/drafts/html/master/semantics.html#the-html-element).

Head to Sitepoint for a [list of language codes](http://reference.sitepoint.com/html/lang-codes).

</div>

<div class="col">

<figure class="highlight">

    <html lang="en-us">
      <!-- ... -->
    </html>

</figure>

</div>

</div>

<div class="section" id="html-encoding">

<div class="col">

### Character encoding

Quickly and easily ensure proper rendering of your content by declaring an explicit character encoding. When doing so, you may avoid using character entities in your HTML, provided their encoding matches that of the document (generally UTF-8).

</div>

<div class="col">

<figure class="highlight">

    <head>
      <meta charset="UTF-8">
    </head>

</figure>

</div>

</div>

<div class="section" id="html-style-script">

<div class="col">

### CSS and JavaScript includes

Per HTML5 spec, typically there is no need to specify a `type` when including CSS and JavaScript files as `text/css` and `text/javascript` are their respective defaults.

#### HTML5 spec links

*   [Using link](http://www.w3.org/TR/2011/WD-html5-20110525/semantics.html#the-link-element)
*   [Using style](http://www.w3.org/TR/2011/WD-html5-20110525/semantics.html#the-style-element)
*   [Using script](http://www.w3.org/TR/2011/WD-html5-20110525/scripting-1.html#the-script-element)

</div>

<div class="col">

<figure class="highlight">

    <!-- External CSS -->
    <link rel="stylesheet" href="code-guide.css">

    <!-- In-document CSS -->
    <style>
      /* ... */
    </style>

    <!-- JavaScript -->
    <script src="code-guide.js"></script>

</figure>

</div>

</div>

<div class="section" id="html-practicality">

<div class="col">

### Practicality over purity

Strive to maintain HTML standards and semantics, but not at the expense of practicality. Use the least amount of markup with the fewest intricacies whenever possible.

</div>

</div>

<div class="section" id="html-boolean-attributes">

<div class="col">

### Boolean attributes

A boolean attribute is one that needs no declared value. XHTML required you to declare a value, but HTML5 has no such requirement.

For further reading, consult the [WhatWG section on boolean attributes](http://www.whatwg.org/specs/web-apps/current-work/multipage/common-microsyntaxes.html#boolean-attributes):

> The presence of a boolean attribute on an element represents the true value, and the absence of the attribute represents the false value.

If you _must_ include the attribute's value, and **you don't need to**, follow this WhatWG guideline:

> If the attribute is present, its value must either be the empty string or [...] the attribute's canonical name, with no leading or trailing whitespace.

**In short, don't add a value.**

</div>

<div class="col">

<figure class="highlight">

    <input type="text" disabled>

    <input type="checkbox" value="1" checked>

    <select>
      <option value="1" selected>1</option>
    </select>

</figure>

</div>

</div>

<div class="section" id="html-reducing-markup">

<div class="col">

### Reducing markup

Whenever possible, avoid superfluous parent elements when writing HTML. Many times this requires iteration and refactoring, but produces less HTML. Take the following example:

</div>

<div class="col">

<figure class="highlight">

    <!-- Not so great -->
    <span class="avatar">
      <img src="...">
    </span>

    <!-- Better -->
    <img class="avatar" src="...">

</figure>

</div>

</div>

<div class="section" id="html-javascript">

<div class="col">

### JavaScript generated markup

Writing markup in a JavaScript file makes the content harder to find, harder to edit, and less performant. Avoid it whenever possible.

</div>

</div>

<div class="heading" id="css">

## CSS

</div>

<div class="section" id="css-syntax">

<div class="col">

### Syntax

*   Use soft tabs with two spaces—they're the only way to guarantee code renders the same in any environment.
*   When grouping selectors, keep individual selectors to a single line.
*   Include one space before the opening brace of declaration blocks for legibility.
*   Place closing braces of declaration blocks on a new line.
*   Include one space after `:` for each declaration.
*   Each declaration should appear on its own line for more accurate error reporting.
*   End all declarations with a semi-colon. The last declaration's is optional, but your code is more error prone without it.
*   Comma-separated property values should include a space after each comma (e.g., `box-shadow`).
*   Don't include spaces after commas _within_ `rgb()`, `rgba()`, `hsl()`, `hsla()`, or `rect()` values. This helps differentiate multiple color values (comma, no space) from multiple property values (comma with space).
*   Do prefix property values or color parameters with a leading zero (e.g., `0.5` instead of `.5` and `-0.5px` instead of `-.5px`).
*   Lowercase all hex values, e.g., `#fff`. Lowercase letters are much easier to discern when scanning a document as they tend to have more unique shapes.
*   Use shorthand hex values where available, e.g., `#fff` instead of `#ffffff`.
*   Quote attribute values in selectors, e.g., `input[type="text"]`. [They’re only optional in some cases](http://mathiasbynens.be/notes/unquoted-attribute-values#css), and it’s a good practice for consistency.
*   Avoid specifying units for zero values, e.g., `margin: 0;` instead of `margin: 0px;`.

Questions on the terms used here? See the [syntax section of the Cascading Style Sheets article](http://en.wikipedia.org/wiki/Cascading_Style_Sheets#Syntax) on Wikipedia.

</div>

<div class="col">

<figure class="highlight">

    /* Bad CSS */
    .selector, .selector-secondary, .selector[type=text] {
      padding:15px;
      margin:0px 0px 15px;
      background-color:rgba(0, 0, 0, .5);
      box-shadow:0px 1px 2px #CCC,inset 0 1px 0 #FFFFFF
    }

    /* Good CSS */
    .selector,
    .selector-secondary,
    .selector[type="text"] {
      padding: 15px;
      margin-bottom: 15px;
      background-color: rgba(0,0,0,0.5);
      box-shadow: 0 1px 2px #ccc, inset 0 1px 0 #fff;
    }

</figure>

</div>

</div>

<div class="section" id="css-declaration-order">

<div class="col">

### Declaration order

Related property declarations should be grouped together following the order:

1.  Positioning
2.  Box model
3.  Typographic
4.  Visual

Positioning comes first because it can remove an element from the normal flow of the document and override box model related styles. The box model comes next as it dictates a component's dimensions and placement.

Everything else takes place _inside_ the component or without impacting the previous two sections, and thus they come last.

For a complete list of properties and their order, please see [Recess](http://twitter.github.com/recess).

</div>

<div class="col">

<figure class="highlight">

    .declaration-order {
      /* Positioning */
      position: absolute;
      top: 0;
      right: 0;
      bottom: 0;
      left: 0;
      z-index: 100;

      /* Box-model */
      display: block;
      float: right;
      width: 100px;
      height: 100px;

      /* Typography */
      font: normal 13px "Helvetica Neue", sans-serif;
      line-height: 1.5;
      color: #333;
      text-align: center;

      /* Visual */
      background-color: #f5f5f5;
      border: 1px solid #e5e5e5;
      border-radius: 3px;

      /* Misc */
      opacity: 1;
    }

</figure>

</div>

</div>

<div class="section" id="css-import">

<div class="col">

### Don't use `@import`

Compared to `<link>`s, `@import` is slower, adds extra page requests, and can cause other unforeseen problems. Avoid them and instead opt for an alternate approach:

*   Use multiple `<link>` elements
*   Compile your CSS with a preprocessor like Sass or Less into a single file
*   Concatenate your CSS files with features provided in Rails, Jekyll, and other environments

For more information, [read this article by Steve Souders](http://www.stevesouders.com/blog/2009/04/09/dont-use-import/).

</div>

<div class="col">

<figure class="highlight">

    <!-- Use link elements -->
    <link rel="stylesheet" href="core.css">

    <!-- Avoid @imports -->
    <style>
      @import url("more.css");
    </style>

</figure>

</div>

</div>

<div class="section" id="css-media-queries">

<div class="col">

### Media query placement

Place media queries as close to their relevant rule sets whenever possible. Don't bundle them all in a separate stylesheet or at the end of the document. Doing so only makes it easier for folks to miss them in the future. Here's a typical setup.

</div>

<div class="col">

<figure class="highlight">

    .element { ... }
    .element-avatar { ... }
    .element-selected { ... }

    @media (min-width: 480px) {
      .element { ...}
      .element-avatar { ... }
      .element-selected { ... }
    }

</figure>

</div>

</div>

<div class="section" id="css-prefixed-properties">

<div class="col">

### Prefixed properties

When using vendor prefixed properties, indent each property such that the declaration's value lines up vertically for easy multi-line editing.

In Textmate, use **Text → Edit Each Line in Selection** (⌃⌘A). In Sublime Text 2, use **Selection → Add Previous Line** (⌃⇧↑) and **Selection → Add Next Line** (⌃⇧↓).

</div>

<div class="col">

<figure class="highlight">

    /* Prefixed properties */
    .selector {
      -webkit-box-shadow: 0 1px 2px rgba(0,0,0,.15);
              box-shadow: 0 1px 2px rgba(0,0,0,.15);
    }

</figure>

</div>

</div>

<div class="section" id="css-shorthand">

<div class="col">

### Shorthand notation

Strive to limit use of shorthand declarations to instances where you must explicitly set all the available values. Common overused shorthand properties include:

*   `padding`
*   `margin`
*   `font`
*   `background`
*   `border`
*   `border-radius`

Often times we don't need to set all the values a shorthand property represents. For example, HTML headings only set top and bottom margin, so when necessary, only override those two values. Excessive use of shorthand properties often leads to sloppier code with unnecessary overrides and unintended side effects.

The Mozilla Developer Network has a great article on [shorthand properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties) for those unfamiliar with notation and behavior.

</div>

<div class="col">

<figure class="highlight">

    /* Bad example */
    .element {
      margin: 0 0 10px;
      background: red;
      background: url("image.jpg");
      border-radius: 3px 3px 0 0;
    }

    /* Good example */
    .element {
      margin-bottom: 10px;
      background-color: red;
      background-image: url("image.jpg");
      border-top-left-radius: 3px;
      border-top-right-radius: 3px;
    }

</figure>

</div>

</div>

<div class="section" id="css-comments">

<div class="col">

### Comments

Code is written and maintained by people. Ensure your code is descriptive, well commented, and approachable by others. Great code comments convey context or purpose. Do not simply reiterate a component or class name.

Be sure to write in complete sentences for larger comments and succinct phrases for general notes.

</div>

<div class="col">

<figure class="highlight">

    /* Bad example */
    /* Modal header */
    .modal-header {
      ...
    }

    /* Good example */
    /* Wrapping element for .modal-title and .modal-close */
    .modal-header {
      ...
    }

</figure>

</div>

</div>

<div class="section" id="css-classes">

<div class="col">

### Class names

*   Keep classes lowercase and use dashes (not underscores or camelCase). Dashes serve as natural breaks in related class (e.g., `.btn` and `.btn-danger`).
*   Avoid excessive and arbitrary shorthand notation. `.btn` is useful for _button_, but `.s` doesn't mean anything.
*   Keep classes as short and succinct as possible.
*   Use meaningful names; use structural or purposeful names over presentational.
*   Prefix classes based on the closest parent or base class.
*   Use `.js-*` classes to denote behavior (as opposed to style), but keep these classes out of your CSS.

It's also useful to apply many of these same rules when creating Sass and Less variable names.

</div>

<div class="col">

<figure class="highlight">

    /* Bad example */
    .t { ... }
    .red { ... }
    .header { ... }

    /* Good example */
    .tweet { ... }
    .important { ... }
    .tweet-header { ... }

</figure>

</div>

</div>

<div class="heading" id="javascript">

## JavaScript

</div>

<div class="section" id="javascript-syntax">

<div class="col">

### Basic Pattern 

</div>

<div class="col">

<figure class="highlight">

/*
*   This content is licensed according to the W3C Software License at
*   https://www.w3.org/Consortium/Legal/2015/copyright-software-and-document
*
*   File:   menubar-navigation.js
*
*   Desc:   Creates a menubar of hierarchical set of links
*/

'use strict';

var MenubarNavigation = function (domNode) {

  this.domNode = domNode;


  this.popups = [];
  this.menuitemGroups = {};
  this.menuOrientation = {};
  this.isPopup = {};
  this.isPopout = {};
  this.openPopups = false;

  this.firstChars = {}; // see Menubar init method
  this.firstMenuitem = {}; // see Menubar init method
  this.lastMenuitem = {}; // see Menubar init method

  this.initMenu(domNode, 0);

  domNode.addEventListener('focusin', this.handleMenubarFocusin.bind(this));
  domNode.addEventListener('focusout', this.handleMenubarFocusout.bind(this));

  window.addEventListener('mousedown', this.handleBackgroundMousedown.bind(this), true);
};

MenubarNavigation.prototype.getMenuitems = function(domNode, depth) {
  var nodes = [];

  var initMenu = this.initMenu.bind(this);
  var menuitemGroups = this.menuitemGroups;
  var popups = this.popups;

  function findMenuitems(node) {
    var role, flag;

    while (node) {
      flag = true;
      role = node.getAttribute('role');

      if (role) {
        role = role.trim().toLowerCase();
      }

      switch (role) {
        case 'menu':
          node.tabIndex = -1;
          initMenu(node, depth + 1);
          flag = false;
          break;

        case 'menuitem':
          if (node.getAttribute('aria-haspopup') === 'true') {
            popups.push(node);
          }
          nodes.push(node);
          break;

        default:
          break;
      }

      if (flag && node.firstElementChild && node.firstElementChild.tagName !== 'svg') {
        findMenuitems(node.firstElementChild);
      }

      node = node.nextElementSibling;
    }
  }

  findMenuitems(domNode.firstElementChild);

  return nodes;
};

MenubarNavigation.prototype.initMenu = function (menu, depth) {
  var menuitems, menuitem, role, nextElement;

  var menuId = this.getMenuId(menu);

  menuitems = this.getMenuitems(menu, depth);
  this.menuOrientation[menuId] = this.getMenuOrientation(menu);

  this.isPopup[menuId]  = (menu.getAttribute('role') === 'menu') && (depth === 1);
  this.isPopout[menuId] = (menu.getAttribute('role') === 'menu') && (depth > 1);

  this.menuitemGroups[menuId] = [];
  this.firstChars[menuId] = [];
  this.firstMenuitem[menuId] = null;
  this.lastMenuitem[menuId] = null;

  for(var i = 0; i < menuitems.length; i++) {
    menuitem = menuitems[i];
    role = menuitem.getAttribute('role');

    if (role.indexOf('menuitem') < 0) {
      continue;
    }

    menuitem.tabIndex = -1;
    this.menuitemGroups[menuId].push(menuitem);
    this.firstChars[menuId].push(menuitem.textContent.trim().toLowerCase()[0]);

    menuitem.addEventListener('keydown', this.handleKeydown.bind(this));
    menuitem.addEventListener('click', this.handleMenuitemClick.bind(this));

    menuitem.addEventListener('mouseover', this.handleMenuitemMouseover.bind(this));

    if( !this.firstMenuitem[menuId]) {
      if (this.hasPopup(menuitem)) {
        menuitem.tabIndex = 0;
      }
      this.firstMenuitem[menuId] = menuitem;
    }
    this.lastMenuitem[menuId] = menuitem;

  }
};

MenubarNavigation.prototype.setFocusToMenuitem = function (menuId, newMenuitem) {

  this.closePopupAll(newMenuitem);

  if (this.menuitemGroups[menuId]) {
    this.menuitemGroups[menuId].forEach(function(item) {
      if (item === newMenuitem) {
        item.tabIndex = 0;
        newMenuitem.focus();
      }
      else {
        item.tabIndex = -1;
      }
    });
  }
};

MenubarNavigation.prototype.setFocusToFirstMenuitem = function (menuId,  currentMenuitem) {
  this.setFocusToMenuitem(menuId, this.firstMenuitem[menuId]);
};

MenubarNavigation.prototype.setFocusToLastMenuitem = function (menuId,  currentMenuitem) {
  this.setFocusToMenuitem(menuId, this.lastMenuitem[menuId]);
};

MenubarNavigation.prototype.setFocusToPreviousMenuitem = function (menuId, currentMenuitem) {
  var newMenuitem, index;

  if (currentMenuitem === this.firstMenuitem[menuId]) {
    newMenuitem = this.lastMenuitem[menuId];
  }
  else {
    index = this.menuitemGroups[menuId].indexOf(currentMenuitem);
    newMenuitem = this.menuitemGroups[menuId][ index - 1 ];
  }

  this.setFocusToMenuitem(menuId, newMenuitem);

  return newMenuitem;
};

MenubarNavigation.prototype.setFocusToNextMenuitem = function (menuId, currentMenuitem) {
  var newMenuitem, index;

  if (currentMenuitem === this.lastMenuitem[menuId]) {
    newMenuitem = this.firstMenuitem[menuId];
  }
  else {
    index = this.menuitemGroups[menuId].indexOf(currentMenuitem);
    newMenuitem = this.menuitemGroups[menuId][ index + 1 ];
  }
  this.setFocusToMenuitem(menuId, newMenuitem);

  return newMenuitem;
};

MenubarNavigation.prototype.setFocusByFirstCharacter = function (menuId, currentMenuitem, char) {
  var start, index;

  char = char.toLowerCase();

  // Get start index for search based on position of currentItem
  start = this.menuitemGroups[menuId].indexOf(currentMenuitem) + 1;
  if (start >=  this.menuitemGroups[menuId].length) {
    start = 0;
  }

  // Check remaining slots in the menu
  index = this.getIndexFirstChars(menuId, start, char);

  // If not found in remaining slots, check from beginning
  if (index === -1) {
    index = this.getIndexFirstChars(menuId, 0, char);
  }

  // If match was found...
  if (index > -1) {
    this.setFocusToMenuitem(menuId, this.menuitemGroups[menuId][index]);
  }
};

// Utitlities

MenubarNavigation.prototype.getIndexFirstChars = function (menuId, startIndex, char) {
  for (var i = startIndex; i < this.firstChars[menuId].length; i++) {
    if (char === this.firstChars[menuId][i]) {
      return i;
    }
  }
  return -1;
};

MenubarNavigation.prototype.isPrintableCharacter = function(str) {
    return str.length === 1 && str.match(/\S/);
};

MenubarNavigation.prototype.getIdFromAriaLabel = function(node) {
  var id = node.getAttribute('aria-label')
  if (id) {
    id = id.trim().toLowerCase().replace(' ', '-').replace('/', '-');
  }
  return id;
};


MenubarNavigation.prototype.getMenuOrientation = function(node) {

  var orientation = node.getAttribute('aria-orientation');

  if (!orientation) {
    var role = node.getAttribute('role');

    switch (role) {
      case 'menubar':
        orientation = 'horizontal';
        break;

      case 'menu':
        orientation = 'vertical';
        break;

      default:
        break;
    }
  }

  return orientation;
};

MenubarNavigation.prototype.getMenuId = function(node) {

  var id = false;
  var role = node.getAttribute('role');

  while (node && (role !== 'menu') && (role !== 'menubar')) {
    node = node.parentNode;
    if (node) {
      role = node.getAttribute('role');
    }
  }

  if (node) {
    id = role + '-' + this.getIdFromAriaLabel(node);
  }

  return id;
};

MenubarNavigation.prototype.getMenu = function(menuitem) {

  var id = false;
  var menu = menuitem;
  var role = menuitem.getAttribute('role');

  while (menu && (role !== 'menu') && (role !== 'menubar')) {
    menu = menu.parentNode
    if (menu) {
      role = menu.getAttribute('role');
    }
  }

  return menu;
};

// Popup menu methods

MenubarNavigation.prototype.isAnyPopupOpen = function () {
  for (var i = 0; i < this.popups.length; i++) {
    if (this.popups[i].getAttribute('aria-expanded') === 'true') {
      return true;
    }
  }
  return false;
};

MenubarNavigation.prototype.openPopup = function (menuId, menuitem) {

  // set aria-expanded attribute
  var popupMenu = menuitem.nextElementSibling;

  var rect = menuitem.getBoundingClientRect();

  // Set CSS properties
  if (this.isPopup[menuId]) {
    popupMenu.parentNode.style.position = 'relative';
    popupMenu.style.display = 'block';
    popupMenu.style.position = 'absolute';
    popupMenu.style.left = (rect.width + 6) + 'px';
    popupMenu.style.top = '0px';
    popupMenu.style.zIndex = 100;
  }
  else {
    popupMenu.style.display = 'block';
    popupMenu.style.position = 'absolute';
    popupMenu.style.left = '0px';
    popupMenu.style.top = (rect.height + 8)+ 'px';
    popupMenu.style.zIndex = 100;
  }

  menuitem.setAttribute('aria-expanded', 'true');

  return this.getMenuId(popupMenu);

};

MenubarNavigation.prototype.closePopout = function (menuitem) {
  var menu,
      menuId = this.getMenuId(menuitem),
      cmi = menuitem;

  while (this.isPopup[menuId] || this.isPopout[menuId]) {
    menu = this.getMenu(cmi);
    cmi = menu.previousElementSibling;
    menuId = this.getMenuId(cmi);
    cmi.setAttribute('aria-expanded', 'false');
    menu.style.display = 'none';
  }
  cmi.focus();
  return cmi;
};

MenubarNavigation.prototype.closePopup = function (menuitem) {
  var menu,
      menuId = this.getMenuId(menuitem),
      cmi = menuitem;

  if (this.isMenubar(menuId)) {
    if (this.isOpen(menuitem)) {
      menuitem.setAttribute('aria-expanded', 'false');
      menuitem.nextElementSibling.style.display = 'none';
    }
  }
  else {
    menu = this.getMenu(menuitem);
    cmi = menu.previousElementSibling;
    cmi.setAttribute('aria-expanded', 'false');
    cmi.focus();
    menu.style.display = 'none';
  }

  return cmi;
};

MenubarNavigation.prototype.doesNotContain = function (popup, menuitem) {
  if (menuitem) {
    return !popup.nextElementSibling.contains(menuitem);
  }
  return true;
};

MenubarNavigation.prototype.closePopupAll = function (menuitem) {
  if (typeof menuitem !== 'object') {
    menuitem = false;
  }
  for (var i = 0; i < this.popups.length; i++) {
    var popup = this.popups[i];
    if (this.doesNotContain(popup, menuitem) && this.isOpen(popup)) {
      var cmi = popup.nextElementSibling;
      if (cmi) {
        popup.setAttribute('aria-expanded', 'false');
        cmi.style.display = 'none';
      }
    }
  }
};

MenubarNavigation.prototype.hasPopup = function (menuitem) {
  return menuitem.getAttribute('aria-haspopup') === 'true';
};

MenubarNavigation.prototype.isOpen = function (menuitem) {
  return menuitem.getAttribute('aria-expanded') === 'true';
};

MenubarNavigation.prototype.isMenubar = function (menuId) {
  return !this.isPopup[menuId] && !this.isPopout[menuId];
};

MenubarNavigation.prototype.isMenuHorizontal = function (menuitem) {
  return this.menuOrientation[menuitem] === 'horizontal';
};

MenubarNavigation.prototype.hasFocus = function () {
  return this.domNode.classList.contains('focus');
};

// Menu event handlers

MenubarNavigation.prototype.handleMenubarFocusin = function (event) {
  // if the menubar or any of its menus has focus, add styling hook for hover
  this.domNode.classList.add('focus');
};

MenubarNavigation.prototype.handleMenubarFocusout = function (event) {
  // remove styling hook for hover on menubar item
  this.domNode.classList.remove('focus');
};

MenubarNavigation.prototype.handleKeydown = function (event) {
  var tgt = event.currentTarget,
    key = event.key,
    flag = false,
    menuId = this.getMenuId(tgt),
    id,
    popupMenuId,
    mi,
    role,
    option,
    value;

  var isAnyPopupOpen = this.isAnyPopupOpen();

  switch (key) {
    case ' ':
    case 'Enter':
     if (this.hasPopup(tgt)) {
        this.openPopups = true;
        popupMenuId = this.openPopup(menuId, tgt);
        this.setFocusToFirstMenuitem(popupMenuId);
      }
      else {
        if (tgt.href !== '#') {
          this.closePopupAll();
          window.location.href=tgt.href;
        }
      }
      flag = true;
     break;

    case 'Esc':
    case 'Escape':
        this.openPopups = false;
        this.closePopup(tgt);
        flag = true;
      break;

    case 'Up':
    case 'ArrowUp':
      if (this.isMenuHorizontal(menuId)) {
        if (this.hasPopup(tgt)) {
          this.openPopups = true;
          popupMenuId = this.openPopup(menuId, tgt);
          this.setFocusToLastMenuitem(popupMenuId);
        }
      }
      else {
        this.setFocusToPreviousMenuitem(menuId, tgt);
      }
      flag = true;
      break;

    case 'ArrowDown':
    case 'Down':
      if (this.isMenuHorizontal(menuId)) {
        if (this.hasPopup(tgt)) {
          this.openPopups = true;
          popupMenuId = this.openPopup(menuId, tgt);
          this.setFocusToFirstMenuitem(popupMenuId);
        }
      }
      else {
        this.setFocusToNextMenuitem(menuId, tgt);
      }
      flag = true;
      break;

    case 'Left':
    case 'ArrowLeft':
      if (this.isMenuHorizontal(menuId)) {
        mi = this.setFocusToPreviousMenuitem(menuId, tgt);
        if (isAnyPopupOpen) {
          this.openPopup(menuId, mi);
        }
      }
      else {
        if (this.isPopout[menuId]) {
          mi = this.closePopup(tgt);
          id = this.getMenuId(mi);
          mi = this.setFocusToMenuitem(id, mi);
        }
        else {
          mi = this.closePopup(tgt);
          id = this.getMenuId(mi);
          mi = this.setFocusToPreviousMenuitem(id, mi);
          this.openPopup(id, mi);
        }
      }
      flag = true;
      break;

    case 'Right':
    case 'ArrowRight':
      if (this.isMenuHorizontal(menuId)) {
        mi = this.setFocusToNextMenuitem(menuId, tgt);
        if (isAnyPopupOpen) {
          this.openPopup(menuId, mi);
        }
      }
      else {
        if (this.hasPopup(tgt)) {
          popupMenuId = this.openPopup(menuId, tgt);
          this.setFocusToFirstMenuitem(popupMenuId);
        }
        else {
          mi = this.closePopout(tgt);
          id = this.getMenuId(mi);
          mi = this.setFocusToNextMenuitem(id, mi);
          this.openPopup(id, mi);
        }
      }
      flag = true;
      break;

    case 'Home':
    case 'PageUp':
      this.setFocusToFirstMenuitem(menuId, tgt);
      flag = true;
      break;

    case 'End':
    case 'PageDown':
      this.setFocusToLastMenuitem(menuId, tgt);
      flag = true;
      break;

    case 'Tab':
      this.openPopups = false;
      this.closePopup(tgt);
      break;

    default:
      if (this.isPrintableCharacter(key)) {
        this.setFocusByFirstCharacter(menuId, tgt, key);
        flag = true;
      }
      break;
  }

  if (flag) {
    event.stopPropagation();
    event.preventDefault();
  }
};

MenubarNavigation.prototype.handleMenuitemClick = function (event) {
  var tgt = event.currentTarget;
  var menuId = this.getMenuId(tgt);

  if (this.hasPopup(tgt)) {
    if (this.isOpen(tgt)) {
      this.closePopup(tgt);
    }
    else {
      this.closePopupAll(tgt);
      this.openPopup(menuId, tgt);
    }
    event.stopPropagation();
    event.preventDefault();
  }
};

MenubarNavigation.prototype.handleMenuitemMouseover = function (event) {
  var tgt = event.currentTarget;
  var menuId = this.getMenuId(tgt);

  if (this.hasFocus()) {
    this.setFocusToMenuitem(menuId, tgt);
  }

  if (this.isAnyPopupOpen() || this.hasFocus()) {
    this.closePopupAll(tgt);
    if (this.hasPopup(tgt)) {
      this.openPopup(menuId, tgt);
    }
  }
};

MenubarNavigation.prototype.handleBackgroundMousedown = function (event) {
  if (!this.domNode.contains(event.target)) {
    this.closePopupAll();
  }
};

// Initialize menubar editor

window.addEventListener('load', function () {
  var menubarNavs = document.querySelectorAll('.menubar-navigation');
  for(var i=0; i < menubarNavs.length; i++) {
    var menubarNav = new MenubarNavigation(menubarNavs[i]);
  }
});




</figure>

</div>

</div>



### Syntax

*   Use soft tabs with two spaces—they're the only way to guarantee code renders the same in any environment.
*   Do not rely on semi-colon insertion. They may be optional in many places, but your code is more error prone without it.
*   Add one space between function keyword and opening parentheses – this helps to distinguish between a function call (which have no space) and a function declaration / expression.
*   Add commas to the end of the line in lists and object literals, not at the beginning.

</div>

<div class="col">

<figure class="highlight">

    /* Good example */
    function () {
      var foo,
          bar,
          baz = {
            one: 1,
            two: 2
          };
    }

    /* Bad example */
    function (){
      var foo
        , bar
        , baz =
          { one: 1
          , two: 2
        }
    }

</figure>

</div>

</div>

<div class="section" id="javascript-brace">

<div class="col">

### Brace style

Use K&R 1TBS variant positioning of braces, except for not using a cuddled else (similar to Stroustrup style)

*   Place opening brace is on the same line as the function or control statement.
*   Include one space before the opening brace of blocks for legibility.
*   Place closing braces of blocks on a new line.

</div>

<div class="col">

<figure class="highlight">

    /* Good example */
    function () {
    }

    if (foo) {
      bar();
    }
    else {
      baz();
    }

    while (foo) {
      bar()
    }

    /* Bad example */
    function ()
    {
    }

    function (){
    }

    if (foo) bar();

    if (foo) {
      bar();
    } else {
      baz();
    }

    while (foo)
      bar();

</figure>

</div>

</div>

<div class="section" id="javascript-variables">

<div class="col">

### Variables

*   Variables must be defined, but not neccesarily assigned at the top of the function.
*   Either combined or separate var statements are acceptable

</div>

<div class="col">

<figure class="highlight">

    /* Good example */
    function () {
      var foo = 'foo',
          bar 'bar',
          baz;
      var quz;
    }

    /* Bad example */
    function () {
      var foo = 'foo';

      if (foo === 'foo') {
        var bar = 'bar';
      }
      else {
        var bar = 'baz';
      }
    }

</figure>

</div>

</div>

<div class="section" id="css-editor-prefs">

<div class="col">

### Editor preferences

Set your editor to the following settings to avoid common code inconsistencies and dirty diffs:

*   Use soft-tabs set to two spaces.
*   Trim trailing white space on save.
*   Set encoding to UTF-8.
*   Add new line at end of files.

Consider documenting and applying these preferences to your project's `.editorconfig` file. For an example, see [the one in Bootstrap](https://github.com/twbs/bootstrap/blob/master/.editorconfig). Learn more [about EditorConfig](http://editorconfig.org).

</div>

</div>

<footer class="footer">

<3

Heavily inspired by [Idiomatic CSS](https://github.com/necolas/idiomatic-css) and the [GitHub Styleguide](http://github.com/styleguide). Made with all the love in the world by [@mdo](https://twitter.com/mdo).

Open sourced under MIT. Copyright 2016 [@mdo](https://twitter.com/mdo).

</footer>
