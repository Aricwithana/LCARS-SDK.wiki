<div class="description">
<p><strong>Return:</strong>  Active Prototype Instance of the created object.</p>

</div>

<pre class="code hidden">
//Basic Usage
var element = LCARS.create({type:'button', color:'bg-blue-1', label:'Button'});

//Append To Body
$('body').append( LCARS.create({type:'button', color:'bg-blue-1', label:'Button'}).dom );

//Create From Array - Returns Array of Active Prototype Instances
var aElements = LCARS.create([{type:'button', color:'bg-blue-1', label:'Button'}, {type:'button', color:'bg-blue-1', label:'Button'}]);
</pre>