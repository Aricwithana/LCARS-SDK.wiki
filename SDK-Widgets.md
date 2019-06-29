## General Information

The LCARS SDK provides an assortment of ready to use, data-driven widgets or framing.  Widgets should be contained within their own namespace.  Using the same template from the LCARS.element.prototype simply change/add:

<pre><code>
//Check and Add Widget Group Namespace
if(!LCARS.element.sdk){LCARS.element.sdk = {};}
LCARS.element.sdk.solidLevelBar = function(oDef){...}
</code></pre>

Then when creating the widgets definition simply add the secondary setting 'namespace' to it.

`{type:'solidLevelBar', namespace:'sdk', color:'bg-blue-4', level:15, label:'15'}`

### Solid Level Bar

{version:'horizontal | vertical'}
{reverse:boolean}

