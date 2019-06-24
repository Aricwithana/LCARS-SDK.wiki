Pass either the ID of an element/widget instance or the object itself under `LCARS.active` to remove the item from memory. Before the object instance is deleted all of the attached delete functions of the element/widget will be triggered.  This allows for custom internal cleanup, reference removals, etc...to happen before the object is removed from memory.

`LCARS.delete('buttonSID0ewokltiq')`<br>
`LCARS.delete(LCARS.active.buttonSID0ewokltiq)`
