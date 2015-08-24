<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Global</h1>
<section>
<header>
<h2>
</h2>
</header>
<article>
<div class="container-overview">
<dl class="details">
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="combineObjects"><span class="type-signature">&lt;private> </span>combineObjects<span class="signature">(first, second, <span class="optional">allowNew</span>, <span class="optional">allowReferences</span>)</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Combines second object with first object adhering th the flagged rules:</p>
<p>Flags:
allowNew (true|false) -
with: any property from the second object will be merged into the first object.
without: only properties that already exist on the first object will be updated to contain the values of the same
properties on the second object.</p>
<p> allowReferences (true|false) -
with: any property from the second object that is an object will be referenced on the first object.
without: any property from the second object that is an object will be a new unique object on the first object.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>first</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>The first and mutable object to be combined</p></td>
</tr>
<tr>
<td class="name"><code>second</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>The second object to be combined</p></td>
</tr>
<tr>
<td class="name"><code>allowNew</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Are new properties allowed to be created on first</p></td>
</tr>
<tr>
<td class="name"><code>allowReferences</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Are the properties combined onto first references or clones of the second properties</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js#L107">lineno 107</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>