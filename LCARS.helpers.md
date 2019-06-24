## Toggle Groups

The LCARS SDK doesn't have checkboxes/radios and instead they are simply a class added to an element called 'toggle'.  Elements with  `data-toggleGroup / object.data.toggleGroup` set, only one element can be toggled at a time.  A single toggle with no group only toggles itself.

Under the LCARS.helpers the Toggle Groups are stored for easy reference.  **Do Not Modify**

`LCARS.helpers.toggleGroups:{toggleGroopName:{elementID:'elementID', elementID:'elementID'}}`

## Random Color

**Pass:**  Array of Color Name Strings<br>
**Return:** Random Color Name String

`LCARS.helpers.aRandColor(['bg-blue-1', 'bg-green-3', 'bg-white'])`<br>
`LCARS.helpers.aRandColor(aColors)`<br>
`Log: 'bg-green-3'`

## Random Color group

**Pass:**  Array of Color Name Strings<br>
**Return:** Array of Color Name Strings limited to 

`LCARS.helpers.aRandColorGroup(['bg-blue-1', 'bg-green-3', 'bg-white', 'bg-orange-3', 'bg-green-4'], 2)`<br>
`LCARS.helpers.aRandColorGroup(aColors, 2)`<br>
`Log: ['bg-green-3, 'bg-orange-3']`

