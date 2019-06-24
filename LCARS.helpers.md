## Toggle Groups

The LCARS SDK doesn't have checkboxes/radios and instead they are simply a class added to an element called 'toggle'.  Elements with  `data-toggleGroup / object.data.toggleGroup` set, only one element can be toggled at a time.  A single toggle with no group only toggles itself.

Under the LCARS.helpers the Toggle Groups are stored for easy reference.  **Do Not Modify**

`LCARS.helpers.toggleGroups:{group1:{elementID:'elementID', elementID:'elementID'}}`

## Random Color

**Pass:**  Array of Color Name Strings<br>
**Return:** Color Name String

`LCARS.helpers.aRandColor(['bg-blue-1', 'bg-green-3', 'bg-white'])`
`LCARS.helpers.aRandColor(aColors)`

