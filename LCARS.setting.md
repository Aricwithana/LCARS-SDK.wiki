## Global Settings

These are general settings that handle adding/removing specific classes or other attributes for an element.  They are not attached to an elements prototype and such require the object to be passed.  Any global setting can be overridden on a per element/widget basis within that elements/widgets prototype.

All elements should come with the premade setter and getter:

`LCARS.active.elementID.set('settingName', value);`
`LCARS.active.elementID.get('settingName');`

### altLabel

`Sets:  DOM Attribute | data-altLabel="value"`<br>
`Pass:  String`

### attr

`Sets:  DOM Attributes`<br>
`Pass-Set:  object | {'attrName':'attrValue', 'attrName2':'attrValue2'}`<br>
`Pass-Remove:  object | {'attrName':null}`

### class

`Sets:  DOM Class`<br>
`Pass-Set:  object | {'className':true, 'className2':true}`<br>
`Pass-Remove:  object | {'className2':false}`

### children

This setting does not set anything but instead creates the child elements of this element.  The setting is recursive so it will continue to loop until there are no more children to create.

`Pass:  Array of Objects | [{type:'button'}, {type:'button'}, {type:'row', children:[{...}]}]`

### color

For the `text || title` elements there is a built in replace to swap the standard 'bg-' prefix for 'text-'.

`Sets:  DOM Class`<br>
`Pass-Set:  String | 'bg-blue-3' || 'text-red-2'`<br>
`Pass-Remove:  null`

### colors

This setting is generally used to quickly assign color values to child elements within a parent.  Each direct child of the parent, in order, matching indexes to the passed array of color strings.

**Loops through and calls the `color` setting** 

`Sets:  DOM Classes`<br>
`Pass-Set:  Array | ['bg-blue-3', 'bg-green-1', 'bg-blue-5']`<br>
`Pass-Remove:  ['bg-blue-3', null, 'bg-blue-5']`

### direction

`Sets:  DOM Class`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### disabled

`Sets:  CSS Class - .disabled`<br>
`Pass:  Boolean`

### fade

`Sets:  CSS Class - .fade`<br>
`Pass:  Boolean`

### flex

`Sets:  CSS Class | .flex-v || .flex-h`<br>
`Pass-Set:  String | v || h`<br>
`Pass-Remove:  null`

### flexc

`Sets:  CSS Class | .flex-c-v|| .flex-c-h`<br>
`Pass-Set:  String | v || h`<br>
`Pass-Remove:  null`

### hidden

`Sets:  CSS Class | .hidden`<br>
`Pass:  Boolean`

### href

`Sets:  DOM  Attribute`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### html

Empties the element and appends the passed html string.  HTML created this way is not tracked or maintained within the LCARS framework.  Best used for dynamic content areas continually updated with raw html.

`Sets:  Creates DOM Objects`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### inputValue

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### label

`Sets:  DOM Attribute | data-altLabel="value"`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### name

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### group

`Sets:  DOM Attribute | data-group="value"`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### noEvent

`Sets:  CSS Class | .no-event`<br>
`Pass:  Boolean`

### noTransition

`Sets:  CSS Class | .no-transition`<br>
`Pass:  Boolean`

### password

Turns an Text Input into a Password Input

`Sets:  DOM Attribute`<br>
`Pass:  Boolean`

### readOnly

Makes an input Read Only

`Sets:  DOM Attribute`<br>
`Pass:  Boolean`

### size

`Sets:  DOM Class`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### src

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### state

`Sets:  DOM Class`<br>
`Pass-Set:  String`<br>
`Pass-Remove:  null`

### style

`Sets:  Inline CSS`<br>
`Pass-Set:  object | {'style-name':'value', 'max-height':'190px'}`<br>
`Pass-Remove:  object | {'style-name':false}`

### text

`Sets:  DOM Content`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### toggle

Allows an element to have a toggle state.  Visual representation is project independent.  Toggle state will only toggle if a mouse/touch event is attached to the element.  For 'eyecandy' switches simply attach an empty function to the click event.

**Events That Accept Toggle Action:**

* click
* mouseup
* tapend 
* tap 
* singletap 
* doubletap 
* taphold 
* swipe
* swipeup
* swiperight
* swipedown
* swipeleft
* swipeend
* tap2
* taphold2

`Sets:  CSS Class | .toggle`<br>
`Pass:  Boolean`

### toggleCheck

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### toggleGroup

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### version

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### arrive

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### leave

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### event

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### receiver

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### delete

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`



