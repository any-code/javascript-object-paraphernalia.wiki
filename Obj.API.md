<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Obj</h1>
<section>
<header>
<h2>
Obj
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Obj"><span class="type-signature"></span>new Obj<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A bare minimum set of utilities for working with objects</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js#L16">lineno 16</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="apply"><span class="type-signature"></span>apply<span class="signature">(first, second)</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Mutates the first object by deeply applying the properties from the second object onto the properties of
the first object only if the properties already exist on the first object. This overwrites existing properties but
ignores new ones. If the desire isn't to mutate the first object, use clone(first).</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>first</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>The first and mutable object</p></td>
</tr>
<tr>
<td class="name"><code>second</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>The second object</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js#L58">lineno 58</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: obj.apply</em></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The first object with the second objects properties applied to it</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="clone"><span class="type-signature"></span>clone<span class="signature">(objectToClone)</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Perform a deep clone of two objects</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>objectToClone</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>the object to be cloned</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js#L26">lineno 26</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: obj.clone</em></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A clone of the objectToClone</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="is"><span class="type-signature"></span>is<span class="signature">(object, typeAssertion)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns true if the specified object is of type typeAssertion or it's constructor name is of the type
specified by the typeAssertion</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>object</code></td>
<td class="type">
<span class="param-type">*</span>
</td>
<td class="description last"><p>Any value with a prototype</p></td>
</tr>
<tr>
<td class="name"><code>typeAssertion</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>A string representing the name of the expected type</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js#L73">lineno 73</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: obj.is</em></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>True|False based on the truthiness of the typeAssertion</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="merge"><span class="type-signature"></span>merge<span class="signature">(first, second)</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Mutates the first object by deeply merging the properties of the second object into the first object,
overwriting the properties already set on the first specifically passing properties by reference. If the desire
isn't to mutate the first object, use clone(first).</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>first</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>the first and mutable object</p></td>
</tr>
<tr>
<td class="name"><code>second</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>the second object</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js">index.js</a>
<span>, </span>
<a href="https://github.com/any-code/javascript-object-paraphernalia/blob/master/index.js#L42">lineno 42</a>
</li>
</ul></dd>
<dt class="tag-tutorial">Tutorials:</dt>
<dd class="tag-tutorial">
<ul>
<li><em class="disabled">Tutorial: obj.merge</em></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The first object with the properties from the second object merged into the properties of the first</p>
</div>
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