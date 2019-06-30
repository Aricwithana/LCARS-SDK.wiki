## General Information

The LCARS SDK provides an assortment of ready to use, data-driven widgets or framing.  Widgets should be contained within their own namespace.  Using the same template from the LCARS.element.prototype simply change/add:

<pre><code>
//Check and Add Widget Group Namespace
if(!LCARS.element.sdk){LCARS.element.sdk = {};}
LCARS.element.sdk.solidLevelBar = function(oDef){...}
</code></pre>


### Solid Level Bar

The label and altLabel can display the value of the level bar when a default label value is set.

`{type:'solidLevelBar', namespace:'sdk', color:'bg-blue-4', level:15, label:'15'}`<Br>
`{level:number}`<Br>
`{version:'horizontal | vertical'}`<Br>
`{reverse:boolean}`

### Scroll Button

The label and altLabel can display the value of the level bar when a default label value is set.

`{type:'scrollButton', namespace:'sdk', color:'bg-blue-4', target:'#idOfScrollArea'}`<Br>
`{target:'#idOfScrollArea | .classOfScrollArea}`<Br>
`{version:'horizontal | vertical'}`<Br>
`{reverse:boolean}`

