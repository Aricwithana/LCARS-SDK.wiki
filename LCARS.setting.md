## Global Settings

These are general settings that handle adding/removing specific classes or other attributes for an element.  They are not attached to an elements prototype and such require the object to be passed.  Any global setting can be overridden on a per element/widget basis within that elements/widgets prototype.

All elements should come with the premade setter and getter:

`LCARS.active.elementID.set('settingName', value);`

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

`Sets:  DOM Class`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### colors

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### direction

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### disabled

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### fade

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### flex

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### flexc

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### hidden

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### href

`Sets:  DOM  Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### html

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### inputValue

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### label

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### name

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### group

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### noEvent

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### noTransition

`Sets:  DOM  Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### password

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### readOnly

`Sets:  DOM  Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### size

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### src

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### state

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### style

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### text

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

### toggle

`Sets:  DOM Attribute`<br>
`Pass-Set:  String`
`Pass-Remove:  null`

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



