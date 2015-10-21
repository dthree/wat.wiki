# [lodash](https://lodash.com/) <span>v<select onchange="location.href=this.selectedIndex?('https://github.com/lodash/lodash/blob/'+this.options[this.selectedIndex].value+'/doc/README.md'):'/docs'"><option value="3.10.1" selected="">3.10.1</option><option value="2.4.1">2.4.1</option><option value="1.3.1">1.3.1</option></select></span>

<div class="toc-container">

<div>

## `Array`

*   [`_.<span class="me1">chunk</span>`](#chunk)
*   [`_.<span class="me1">compact</span>`](#compact)
*   [`_.<span class="me1">difference</span>`](#difference)
*   [`_.<span class="me1">drop</span>`](#drop)
*   [`_.<span class="me1">dropRight</span>`](#dropRight)
*   [`_.<span class="me1">dropRightWhile</span>`](#dropRightWhile)
*   [`_.<span class="me1">dropWhile</span>`](#dropWhile)
*   [`_.<span class="me1">fill</span>`](#fill)
*   [`_.<span class="me1">findIndex</span>`](#findIndex)
*   [`_.<span class="me1">findLastIndex</span>`](#findLastIndex)
*   [`_.<span class="me1">first</span>`](#first)
*   [`_.<span class="me1">flatten</span>`](#flatten)
*   [`_.<span class="me1">flattenDeep</span>`](#flattenDeep)
*   [`_.<span class="me1">head</span>` → `first`](#first)
*   [`_.<span class="me1">indexOf</span>`](#indexOf)
*   [`_.<span class="me1">initial</span>`](#initial)
*   [`_.<span class="me1">intersection</span>`](#intersection)
*   [`_.<span class="me1">last</span>`](#last)
*   [`_.<span class="me1">lastIndexOf</span>`](#lastIndexOf)
*   [`_.<span class="me1">object</span>` → `zipObject`](#zipObject)
*   [`_.<span class="me1">pull</span>`](#pull)
*   [`_.<span class="me1">pullAt</span>`](#pullAt)
*   [`_.<span class="me1">remove</span>`](#remove)
*   [`_.<span class="me1">rest</span>`](#rest)
*   [`_.<span class="me1">slice</span>`](#slice)
*   [`_.<span class="me1">sortedIndex</span>`](#sortedIndex)
*   [`_.<span class="me1">sortedLastIndex</span>`](#sortedLastIndex)
*   [`_.<span class="me1">tail</span>` → `rest`](#rest)
*   [`_.<span class="me1">take</span>`](#take)
*   [`_.<span class="me1">takeRight</span>`](#takeRight)
*   [`_.<span class="me1">takeRightWhile</span>`](#takeRightWhile)
*   [`_.<span class="me1">takeWhile</span>`](#takeWhile)
*   [`_.<span class="me1">union</span>`](#union)
*   [`_.<span class="me1">uniq</span>`](#uniq)
*   [`_.<span class="me1">unique</span>` → `uniq`](#uniq)
*   [`_.<span class="me1">unzip</span>`](#unzip)
*   [`_.<span class="me1">unzipWith</span>`](#unzipWith)
*   [`_.<span class="me1">without</span>`](#without)
*   [`_.<span class="me1">xor</span>`](#xor)
*   [`_.<span class="me1">zip</span>`](#zip)
*   [`_.<span class="me1">zipObject</span>`](#zipObject)
*   [`_.<span class="me1">zipWith</span>`](#zipWith)

</div>

<div>

## `Chain`

*   [`_`](#_)
*   [`_.<span class="me1">chain</span>`](#chain)
*   [`_.<span class="me1">tap</span>`](#tap)
*   [`_.<span class="me1">thru</span>`](#thru)
*   [`_.<span class="me1">prototype</span>.<span class="me1">chain</span>`](#prototype-chain)
*   [`_.<span class="me1">prototype</span>.<span class="me1">commit</span>`](#prototype-commit)
*   [`_.<span class="me1">prototype</span>.<span class="me1">concat</span>`](#prototype-concat)
*   [`_.<span class="me1">prototype</span>.<span class="me1">plant</span>`](#prototype-plant)
*   [`_.<span class="me1">prototype</span>.<span class="me1">reverse</span>`](#prototype-reverse)
*   [`_.<span class="me1">prototype</span>.<span class="me1">run</span>` → `value`](#prototype-value)
*   [`_.<span class="me1">prototype</span>.<span class="me1">toJSON</span>` → `value`](#prototype-value)
*   [`_.<span class="me1">prototype</span>.<span class="me1">toString</span>`](#prototype-toString)
*   [`_.<span class="me1">prototype</span>.<span class="me1">value</span>`](#prototype-value)
*   [`_.<span class="me1">prototype</span>.<span class="me1">valueOf</span>` → `value`](#prototype-value)

</div>

<div>

## `Collection`

*   [`_.<span class="me1">all</span>` → `every`](#every)
*   [`_.<span class="me1">any</span>` → `some`](#some)
*   [`_.<span class="me1">at</span>`](#at)
*   [`_.<span class="me1">collect</span>` → `map`](#map)
*   [`_.<span class="me1">contains</span>` → `includes`](#includes)
*   [`_.<span class="me1">countBy</span>`](#countBy)
*   [`_.<span class="me1">detect</span>` → `find`](#find)
*   [`_.<span class="me1">each</span>` → `forEach`](#forEach)
*   [`_.<span class="me1">eachRight</span>` → `forEachRight`](#forEachRight)
*   [`_.<span class="me1">every</span>`](#every)
*   [`_.<span class="me1">filter</span>`](#filter)
*   [`_.<span class="me1">find</span>`](#find)
*   [`_.<span class="me1">findLast</span>`](#findLast)
*   [`_.<span class="me1">findWhere</span>`](#findWhere)
*   [`_.<span class="me1">foldl</span>` → `reduce`](#reduce)
*   [`_.<span class="me1">foldr</span>` → `reduceRight`](#reduceRight)
*   [`_.<span class="me1">forEach</span>`](#forEach)
*   [`_.<span class="me1">forEachRight</span>`](#forEachRight)
*   [`_.<span class="me1">groupBy</span>`](#groupBy)
*   [`_.<span class="me1">include</span>` → `includes`](#includes)
*   [`_.<span class="me1">includes</span>`](#includes)
*   [`_.<span class="me1">indexBy</span>`](#indexBy)
*   [`_.<span class="me1">inject</span>` → `reduce`](#reduce)
*   [`_.<span class="me1">invoke</span>`](#invoke)
*   [`_.<span class="me1">map</span>`](#map)
*   [`_.<span class="me1">partition</span>`](#partition)
*   [`_.<span class="me1">pluck</span>`](#pluck)
*   [`_.<span class="me1">reduce</span>`](#reduce)
*   [`_.<span class="me1">reduceRight</span>`](#reduceRight)
*   [`_.<span class="me1">reject</span>`](#reject)
*   [`_.<span class="me1">sample</span>`](#sample)
*   [`_.<span class="me1">select</span>` → `filter`](#filter)
*   [`_.<span class="me1">shuffle</span>`](#shuffle)
*   [`_.<span class="me1">size</span>`](#size)
*   [`_.<span class="me1">some</span>`](#some)
*   [`_.<span class="me1">sortBy</span>`](#sortBy)
*   [`_.<span class="me1">sortByAll</span>`](#sortByAll)
*   [`_.<span class="me1">sortByOrder</span>`](#sortByOrder)
*   [`_.<span class="me1">where</span>`](#where)

</div>

<div>

## `Date`

*   [`_.<span class="me1">now</span>`](#now)

</div>

<div>

## `<span class="kw2">Function</span>`

*   [`_.<span class="me1">after</span>`](#after)
*   [`_.<span class="me1">ary</span>`](#ary)
*   [`_.<span class="me1">backflow</span>` → `flowRight`](#flowRight)
*   [`_.<span class="me1">before</span>`](#before)
*   [`_.<span class="me1">bind</span>`](#bind)
*   [`_.<span class="me1">bindAll</span>`](#bindAll)
*   [`_.<span class="me1">bindKey</span>`](#bindKey)
*   [`_.<span class="me1">compose</span>` → `flowRight`](#flowRight)
*   [`_.<span class="me1">curry</span>`](#curry)
*   [`_.<span class="me1">curryRight</span>`](#curryRight)
*   [`_.<span class="me1">debounce</span>`](#debounce)
*   [`_.<span class="me1">defer</span>`](#defer)
*   [`_.<span class="me1">delay</span>`](#delay)
*   [`_.<span class="me1">flow</span>`](#flow)
*   [`_.<span class="me1">flowRight</span>`](#flowRight)
*   [`_.<span class="me1">memoize</span>`](#memoize)
*   [`_.<span class="me1">modArgs</span>`](#modArgs)
*   [`_.<span class="me1">negate</span>`](#negate)
*   [`_.<span class="me1">once</span>`](#once)
*   [`_.<span class="me1">partial</span>`](#partial)
*   [`_.<span class="me1">partialRight</span>`](#partialRight)
*   [`_.<span class="me1">rearg</span>`](#rearg)
*   [`_.<span class="me1">restParam</span>`](#restParam)
*   [`_.<span class="me1">spread</span>`](#spread)
*   [`_.<span class="me1">throttle</span>`](#throttle)
*   [`_.<span class="me1">wrap</span>`](#wrap)

</div>

<div>

## `Lang`

*   [`_.<span class="me1">clone</span>`](#clone)
*   [`_.<span class="me1">cloneDeep</span>`](#cloneDeep)
*   [`_.<span class="me1">eq</span>` → `isEqual`](#isEqual)
*   [`_.<span class="me1">gt</span>`](#gt)
*   [`_.<span class="me1">gte</span>`](#gte)
*   [`_.<span class="me1">isArguments</span>`](#isArguments)
*   [`_.<span class="me1">isArray</span>`](#isArray)
*   [`_.<span class="me1">isBoolean</span>`](#isBoolean)
*   [`_.<span class="me1">isDate</span>`](#isDate)
*   [`_.<span class="me1">isElement</span>`](#isElement)
*   [`_.<span class="me1">isEmpty</span>`](#isEmpty)
*   [`_.<span class="me1">isEqual</span>`](#isEqual)
*   [`_.<span class="me1">isError</span>`](#isError)
*   [`_.<span class="me1">isFinite</span>`](#isFinite)
*   [`_.<span class="me1">isFunction</span>`](#isFunction)
*   [`_.<span class="me1">isMatch</span>`](#isMatch)
*   [`_.<span class="me1">isNaN</span>`](#isNaN)
*   [`_.<span class="me1">isNative</span>`](#isNative)
*   [`_.<span class="me1">isNull</span>`](#isNull)
*   [`_.<span class="me1">isNumber</span>`](#isNumber)
*   [`_.<span class="me1">isObject</span>`](#isObject)
*   [`_.<span class="me1">isPlainObject</span>`](#isPlainObject)
*   [`_.<span class="me1">isRegExp</span>`](#isRegExp)
*   [`_.<span class="me1">isString</span>`](#isString)
*   [`_.<span class="me1">isTypedArray</span>`](#isTypedArray)
*   [`_.<span class="me1">isUndefined</span>`](#isUndefined)
*   [`_.<span class="me1">lt</span>`](#lt)
*   [`_.<span class="me1">lte</span>`](#lte)
*   [`_.<span class="me1">toArray</span>`](#toArray)
*   [`_.<span class="me1">toPlainObject</span>`](#toPlainObject)

</div>

<div>

## `Math`

*   [`_.<span class="me1">add</span>`](#add)
*   [`_.<span class="me1">ceil</span>`](#ceil)
*   [`_.<span class="me1">floor</span>`](#floor)
*   [`_.<span class="me1">max</span>`](#max)
*   [`_.<span class="me1">min</span>`](#min)
*   [`_.<span class="me1">round</span>`](#round)
*   [`_.<span class="me1">sum</span>`](#sum)

</div>

<div>

## `Number`

*   [`_.<span class="me1">inRange</span>`](#inRange)
*   [`_.<span class="me1">random</span>`](#random)

</div>

<div>

## `Object`

*   [`_.<span class="me1">assign</span>`](#assign)
*   [`_.<span class="me1">create</span>`](#create)
*   [`_.<span class="me1">defaults</span>`](#defaults)
*   [`_.<span class="me1">defaultsDeep</span>`](#defaultsDeep)
*   [`_.<span class="me1">extend</span>` → `assign`](#assign)
*   [`_.<span class="me1">findKey</span>`](#findKey)
*   [`_.<span class="me1">findLastKey</span>`](#findLastKey)
*   [`_.<span class="me1">forIn</span>`](#forIn)
*   [`_.<span class="me1">forInRight</span>`](#forInRight)
*   [`_.<span class="me1">forOwn</span>`](#forOwn)
*   [`_.<span class="me1">forOwnRight</span>`](#forOwnRight)
*   [`_.<span class="me1">functions</span>`](#functions)
*   [`_.<span class="me1">get</span>`](#get)
*   [`_.<span class="me1">has</span>`](#has)
*   [`_.<span class="me1">invert</span>`](#invert)
*   [`_.<span class="me1">keys</span>`](#keys)
*   [`_.<span class="me1">keysIn</span>`](#keysIn)
*   [`_.<span class="me1">mapKeys</span>`](#mapKeys)
*   [`_.<span class="me1">mapValues</span>`](#mapValues)
*   [`_.<span class="me1">merge</span>`](#merge)
*   [`_.<span class="me1">methods</span>` → `functions`](#functions)
*   [`_.<span class="me1">omit</span>`](#omit)
*   [`_.<span class="me1">pairs</span>`](#pairs)
*   [`_.<span class="me1">pick</span>`](#pick)
*   [`_.<span class="me1">result</span>`](#result)
*   [`_.<span class="me1">set</span>`](#set)
*   [`_.<span class="me1">transform</span>`](#transform)
*   [`_.<span class="me1">values</span>`](#values)
*   [`_.<span class="me1">valuesIn</span>`](#valuesIn)

</div>

<div>

## `String`

*   [`_.<span class="me1">camelCase</span>`](#camelCase)
*   [`_.<span class="me1">capitalize</span>`](#capitalize)
*   [`_.<span class="me1">deburr</span>`](#deburr)
*   [`_.<span class="me1">endsWith</span>`](#endsWith)
*   [`_.<span class="me1">escape</span>`](#escape)
*   [`_.<span class="me1">escapeRegExp</span>`](#escapeRegExp)
*   [`_.<span class="me1">kebabCase</span>`](#kebabCase)
*   [`_.<span class="me1">pad</span>`](#pad)
*   [`_.<span class="me1">padLeft</span>`](#padLeft)
*   [`_.<span class="me1">padRight</span>`](#padRight)
*   [`_.<span class="me1">parseInt</span>`](#parseInt)
*   [`_.<span class="me1">repeat</span>`](#repeat)
*   [`_.<span class="me1">snakeCase</span>`](#snakeCase)
*   [`_.<span class="me1">startCase</span>`](#startCase)
*   [`_.<span class="me1">startsWith</span>`](#startsWith)
*   [`_.<span class="me1">template</span>`](#template)
*   [`_.<span class="me1">trim</span>`](#trim)
*   [`_.<span class="me1">trimLeft</span>`](#trimLeft)
*   [`_.<span class="me1">trimRight</span>`](#trimRight)
*   [`_.<span class="me1">trunc</span>`](#trunc)
*   [`_.<span class="me1">unescape</span>`](#unescape)
*   [`_.<span class="me1">words</span>`](#words)

</div>

<div>

## `Utility`

*   [`_.<span class="me1">attempt</span>`](#attempt)
*   [`_.<span class="me1">callback</span>`](#callback)
*   [`_.<span class="me1">constant</span>`](#constant)
*   [`_.<span class="me1">identity</span>`](#identity)
*   [`_.<span class="me1">iteratee</span>` → `callback`](#callback)
*   [`_.<span class="me1">matches</span>`](#matches)
*   [`_.<span class="me1">matchesProperty</span>`](#matchesProperty)
*   [`_.<span class="me1">method</span>`](#method)
*   [`_.<span class="me1">methodOf</span>`](#methodOf)
*   [`_.<span class="me1">mixin</span>`](#mixin)
*   [`_.<span class="me1">noConflict</span>`](#noConflict)
*   [`_.<span class="me1">noop</span>`](#noop)
*   [`_.<span class="me1">property</span>`](#property)
*   [`_.<span class="me1">propertyOf</span>`](#propertyOf)
*   [`_.<span class="me1">range</span>`](#range)
*   [`_.<span class="me1">runInContext</span>`](#runInContext)
*   [`_.<span class="me1">times</span>`](#times)
*   [`_.<span class="me1">uniqueId</span>`](#uniqueId)

</div>

<div>

## `Methods`

*   [`_.<span class="me1">templateSettings</span>.<span class="me1">imports</span>._`](#templateSettings-imports-_)

</div>

<div>

## `Properties`

*   [`_.<span class="me1">VERSION</span>`](#VERSION)
*   [`_.<span class="me1">support</span>`](#support)
*   [`_.<span class="me1">support</span>.<span class="me1">enumErrorProps</span>`](#support-enumErrorProps)
*   [`_.<span class="me1">support</span>.<span class="me1">enumPrototypes</span>`](#support-enumPrototypes)
*   [`_.<span class="me1">support</span>.<span class="me1">nonEnumShadows</span>`](#support-nonEnumShadows)
*   [`_.<span class="me1">support</span>.<span class="me1">ownLast</span>`](#support-ownLast)
*   [`_.<span class="me1">support</span>.<span class="me1">spliceObjects</span>`](#support-spliceObjects)
*   [`_.<span class="me1">support</span>.<span class="me1">unindexedChars</span>`](#support-unindexedChars)
*   [`_.<span class="me1">templateSettings</span>`](#templateSettings)
*   [`_.<span class="me1">templateSettings</span>.<span class="me1">escape</span>`](#templateSettings-escape)
*   [`_.<span class="me1">templateSettings</span>.<span class="me1">evaluate</span>`](#templateSettings-evaluate)
*   [`_.<span class="me1">templateSettings</span>.<span class="me1">imports</span>`](#templateSettings-imports)
*   [`_.<span class="me1">templateSettings</span>.<span class="me1">interpolate</span>`](#templateSettings-interpolate)
*   [`_.<span class="me1">templateSettings</span>.<span class="me1">variable</span>`](#templateSettings-variable)

</div>

</div>

<div class="doc-container">

<div>

## `“Array” Methods`

<div>

### <a id="chunk"></a>`_.<span class="me1">chunk</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>size<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#chunk) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4624 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.chunk "See the npm package")

Creates an array of elements split into groups the length of `size`. If `collection` can’t be split evenly, the final chunk will be the remaining elements.

#### Arguments

1.  `array` _(Array)_: The array to process.
2.  `<span class="br0">[</span>size<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The length of each chunk.

#### Returns

_(Array)_: Returns the new array containing chunks.

#### Example

```
_.chunk(['a', 'b', 'c', 'd'], 2);// → [['a', 'b'], ['c', 'd']]_.chunk(['a', 'b', 'c', 'd'], 3);// → [['a', 'b', 'c'], ['d']]
```

* * *

</div>

<div>

### <a id="compact"></a>`_.<span class="me1">compact</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#compact) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4655 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.compact "See the npm package")

Creates an array with all falsey values removed. The values `<span class="kw2">false</span>`, `<span class="kw2">null</span>`, `0`, `<span class="st0">""</span>`, `undefined`, and `NaN` are falsey.

#### Arguments

1.  `array` _(Array)_: The array to compact.

#### Returns

_(Array)_: Returns the new array of filtered values.

#### Example

```
_.compact([0, 1, false, 2, '', 3]);// → [1, 2, 3]
```

* * *

</div>

<div>

### <a id="difference"></a>`_.<span class="me1">difference</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>values<span class="br0">]</span><span class="br0">)</span>`

[#](#difference) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4686 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.difference "See the npm package")

Creates an array of unique `array` values not included in the other provided arrays using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons.

#### Arguments

1.  `array` _(Array)_: The array to inspect.
2.  `<span class="br0">[</span>values<span class="br0">]</span>` _(…Array)_: The arrays of values to exclude.

#### Returns

_(Array)_: Returns the new array of filtered values.

#### Example

```
_.difference([1, 2, 3], [4, 2]);// → [1, 3]
```

* * *

</div>

<div>

### <a id="drop"></a>`_.<span class="me1">drop</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#drop) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4716 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.drop "See the npm package")

Creates a slice of `array` with `n` elements dropped from the beginning.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The number of elements to drop.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.drop([1, 2, 3]);// → [2, 3]_.drop([1, 2, 3], 2);// → [3]_.drop([1, 2, 3], 5);// → []_.drop([1, 2, 3], 0);// → [1, 2, 3]
```

* * *

</div>

<div>

### <a id="dropRight"></a>`_.<span class="me1">dropRight</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#dropRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4751 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.dropright "See the npm package")

Creates a slice of `array` with `n` elements dropped from the end.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The number of elements to drop.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.dropRight([1, 2, 3]);// → [1, 2]_.dropRight([1, 2, 3], 2);// → [1]_.dropRight([1, 2, 3], 5);// → []_.dropRight([1, 2, 3], 0);// → [1, 2, 3]
```

* * *

</div>

<div>

### <a id="dropRightWhile"></a>`_.<span class="me1">dropRightWhile</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#dropRightWhile) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4812 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.droprightwhile "See the npm package")

Creates a slice of `array` excluding elements dropped from the end. Elements are dropped until `predicate` returns falsey. The predicate is bound to `thisArg` and invoked with three arguments: (value, index, array).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that match the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.dropRightWhile([1, 2, 3], function(n) {  return n > 1;});// → [1]var users = [  { 'user': 'barney',  'active': true },  { 'user': 'fred',    'active': false },  { 'user': 'pebbles', 'active': false }];// using the `_.matches` callback shorthand_.pluck(_.dropRightWhile(users, { 'user': 'pebbles', 'active': false }), 'user');// → ['barney', 'fred']// using the `_.matchesProperty` callback shorthand_.pluck(_.dropRightWhile(users, 'active', false), 'user');// → ['barney']// using the `_.property` callback shorthand_.pluck(_.dropRightWhile(users, 'active'), 'user');// → ['barney', 'fred', 'pebbles']
```

* * *

</div>

<div>

### <a id="dropWhile"></a>`_.<span class="me1">dropWhile</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#dropWhile) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4867 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.dropwhile "See the npm package")

Creates a slice of `array` excluding elements dropped from the beginning. Elements are dropped until `predicate` returns falsey. The predicate is bound to `thisArg` and invoked with three arguments: (value, index, array).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.dropWhile([1, 2, 3], function(n) {  return n < 3;});// → [3]var users = [  { 'user': 'barney',  'active': false },  { 'user': 'fred',    'active': false },  { 'user': 'pebbles', 'active': true }];// using the `_.matches` callback shorthand_.pluck(_.dropWhile(users, { 'user': 'barney', 'active': false }), 'user');// → ['fred', 'pebbles']// using the `_.matchesProperty` callback shorthand_.pluck(_.dropWhile(users, 'active', false), 'user');// → ['pebbles']// using the `_.property` callback shorthand_.pluck(_.dropWhile(users, 'active'), 'user');// → ['barney', 'fred', 'pebbles']
```

* * *

</div>

<div>

### <a id="fill"></a>`_.<span class="me1">fill</span><span class="br0">(</span>array<span class="sy0">,</span> value<span class="sy0">,</span> <span class="br0">[</span>start<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>end<span class="sy0">=</span>array.<span class="me1">length</span><span class="br0">]</span><span class="br0">)</span>`

[#](#fill) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4901 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.fill "See the npm package")

Fills elements of `array` with `value` from `start` up to, but not including, `end`.

**Note:** This method mutates `array`.

#### Arguments

1.  `array` _(Array)_: The array to fill.
2.  `value` _(*)_: The value to fill `array` with.
3.  `<span class="br0">[</span>start<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The start position.
4.  `<span class="br0">[</span>end<span class="sy0">=</span>array.<span class="me1">length</span><span class="br0">]</span>` _(number)_: The end position.

#### Returns

_(Array)_: Returns `array`.

#### Example

```
var array = [1, 2, 3];_.fill(array, 'a');console.log(array);// → ['a', 'a', 'a']_.fill(Array(3), 2);// → [2, 2, 2]_.fill([4, 6, 8], '*', 1, 2);// → [4, '*', 8]
```

* * *

</div>

<div>

### <a id="findIndex"></a>`_.<span class="me1">findIndex</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#findIndex) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L4961 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.findindex "See the npm package")

This method is like [`_.<span class="me1">find</span>`](#find) except that it returns the index of the first element `predicate` returns truthy for instead of the element itself.

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The array to search.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(number)_: Returns the index of the found element, else `<span class="sy0">-</span><span class="nu0">1</span>`.

#### Example

```
var users = [  { 'user': 'barney',  'active': false },  { 'user': 'fred',    'active': false },  { 'user': 'pebbles', 'active': true }];_.findIndex(users, function(chr) {  return chr.user == 'barney';});// → 0// using the `_.matches` callback shorthand_.findIndex(users, { 'user': 'fred', 'active': false });// → 1// using the `_.matchesProperty` callback shorthand_.findIndex(users, 'active', false);// → 0// using the `_.property` callback shorthand_.findIndex(users, 'active');// → 2
```

* * *

</div>

<div>

### <a id="findLastIndex"></a>`_.<span class="me1">findLastIndex</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#findLastIndex) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5011 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.findlastindex "See the npm package")

This method is like [`_.<span class="me1">findIndex</span>`](#findIndex) except that it iterates over elements of `collection` from right to left.

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The array to search.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(number)_: Returns the index of the found element, else `<span class="sy0">-</span><span class="nu0">1</span>`.

#### Example

```
var users = [  { 'user': 'barney',  'active': true },  { 'user': 'fred',    'active': false },  { 'user': 'pebbles', 'active': false }];_.findLastIndex(users, function(chr) {  return chr.user == 'pebbles';});// → 2// using the `_.matches` callback shorthand_.findLastIndex(users, { 'user': 'barney', 'active': true });// → 0// using the `_.matchesProperty` callback shorthand_.findLastIndex(users, 'active', false);// → 2// using the `_.property` callback shorthand_.findLastIndex(users, 'active');// → 0
```

* * *

</div>

<div>

### <a id="first"></a>`_.<span class="me1">first</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#first) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5030 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.first "See the npm package")

Gets the first element of `array`.

#### Aliases

__.head_

#### Arguments

1.  `array` _(Array)_: The array to query.

#### Returns

_(*)_: Returns the first element of `array`.

#### Example

```
_.first([1, 2, 3]);// → 1_.first([]);// → undefined
```

* * *

</div>

<div>

### <a id="flatten"></a>`_.<span class="me1">flatten</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>isDeep<span class="br0">]</span><span class="br0">)</span>`

[#](#flatten) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5054 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.flatten "See the npm package")

Flattens a nested array. If `isDeep` is `<span class="kw2">true</span>` the array is recursively flattened, otherwise it’s only flattened a single level.

#### Arguments

1.  `array` _(Array)_: The array to flatten.
2.  `<span class="br0">[</span>isDeep<span class="br0">]</span>` _(boolean)_: Specify a deep flatten.

#### Returns

_(Array)_: Returns the new flattened array.

#### Example

```
_.flatten([1, [2, 3, [4]]]);// → [1, 2, 3, [4]]// using `isDeep`_.flatten([1, [2, 3, [4]]], true);// → [1, 2, 3, 4]
```

* * *

</div>

<div>

### <a id="flattenDeep"></a>`_.<span class="me1">flattenDeep</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#flattenDeep) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5075 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.flattendeep "See the npm package")

Recursively flattens a nested array.

#### Arguments

1.  `array` _(Array)_: The array to recursively flatten.

#### Returns

_(Array)_: Returns the new flattened array.

#### Example

```
_.flattenDeep([1, [2, 3, [4]]]);// → [1, 2, 3, 4]
```

* * *

</div>

<div>

### <a id="indexOf"></a>`_.<span class="me1">indexOf</span><span class="br0">(</span>array<span class="sy0">,</span> value<span class="sy0">,</span> <span class="br0">[</span>fromIndex<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="br0">)</span>`

[#](#indexOf) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5108 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.indexof "See the npm package")

Gets the index at which the first occurrence of `value` is found in `array` using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons. If `fromIndex` is negative, it’s used as the offset from the end of `array`. If `array` is sorted providing `<span class="kw2">true</span>` for `fromIndex` performs a faster binary search.

#### Arguments

1.  `array` _(Array)_: The array to search.
2.  `value` _(*)_: The value to search for.
3.  `<span class="br0">[</span>fromIndex<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(boolean|number)_: The index to search from or `<span class="kw2">true</span>` to perform a binary search on a sorted array.

#### Returns

_(number)_: Returns the index of the matched value, else `<span class="sy0">-</span><span class="nu0">1</span>`.

#### Example

```
_.indexOf([1, 2, 1, 2], 2);// → 1// using `fromIndex`_.indexOf([1, 2, 1, 2], 2, 2);// → 3// performing a binary search_.indexOf([1, 1, 2, 2], 2, true);// → 2
```

* * *

</div>

<div>

### <a id="initial"></a>`_.<span class="me1">initial</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#initial) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5139 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.initial "See the npm package")

Gets all but the last element of `array`.

#### Arguments

1.  `array` _(Array)_: The array to query.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.initial([1, 2, 3]);// → [1, 2]
```

* * *

</div>

<div>

### <a id="intersection"></a>`_.<span class="me1">intersection</span><span class="br0">(</span><span class="br0">[</span>arrays<span class="br0">]</span><span class="br0">)</span>`

[#](#intersection) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5157 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.intersection "See the npm package")

Creates an array of unique values that are included in all of the provided arrays using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons.

#### Arguments

1.  `<span class="br0">[</span>arrays<span class="br0">]</span>` _(…Array)_: The arrays to inspect.

#### Returns

_(Array)_: Returns the new array of shared values.

#### Example

```
_.intersection([1, 2], [4, 2], [2, 1]);// → [2]
```

* * *

</div>

<div>

### <a id="last"></a>`_.<span class="me1">last</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#last) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5207 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.last "See the npm package")

Gets the last element of `array`.

#### Arguments

1.  `array` _(Array)_: The array to query.

#### Returns

_(*)_: Returns the last element of `array`.

#### Example

```
_.last([1, 2, 3]);// → 3
```

* * *

</div>

<div>

### <a id="lastIndexOf"></a>`_.<span class="me1">lastIndexOf</span><span class="br0">(</span>array<span class="sy0">,</span> value<span class="sy0">,</span> <span class="br0">[</span>fromIndex<span class="sy0">=</span>array.<span class="me1">length</span><span class="sy0">-</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#lastIndexOf) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5237 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.lastindexof "See the npm package")

This method is like [`_.<span class="me1">indexOf</span>`](#indexOf) except that it iterates over elements of `array` from right to left.

#### Arguments

1.  `array` _(Array)_: The array to search.
2.  `value` _(*)_: The value to search for.
3.  `<span class="br0">[</span>fromIndex<span class="sy0">=</span>array.<span class="me1">length</span><span class="sy0">-</span><span class="nu0">1</span><span class="br0">]</span>` _(boolean|number)_: The index to search from or `<span class="kw2">true</span>` to perform a binary search on a sorted array.

#### Returns

_(number)_: Returns the index of the matched value, else `<span class="sy0">-</span><span class="nu0">1</span>`.

#### Example

```
_.lastIndexOf([1, 2, 1, 2], 2);// → 3// using `fromIndex`_.lastIndexOf([1, 2, 1, 2], 2, 2);// → 1// performing a binary search_.lastIndexOf([1, 1, 2, 2], 2, true);// → 3
```

* * *

</div>

<div>

### <a id="pull"></a>`_.<span class="me1">pull</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>values<span class="br0">]</span><span class="br0">)</span>`

[#](#pull) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5285 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.pull "See the npm package")

Removes all provided values from `array` using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons.

**Note:** Unlike [`_.<span class="me1">without</span>`](#without), this method mutates `array`.

#### Arguments

1.  `array` _(Array)_: The array to modify.
2.  `<span class="br0">[</span>values<span class="br0">]</span>` _(…*)_: The values to remove.

#### Returns

_(Array)_: Returns `array`.

#### Example

```
var array = [1, 2, 3, 1, 2, 3];_.pull(array, 2, 3);console.log(array);// → [1, 1]
```

* * *

</div>

<div>

### <a id="pullAt"></a>`_.<span class="me1">pullAt</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>indexes<span class="br0">]</span><span class="br0">)</span>`

[#](#pullAt) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5332 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.pullat "See the npm package")

Removes elements from `array` corresponding to the given indexes and returns an array of the removed elements. Indexes may be specified as an array of indexes or as individual arguments.

**Note:** Unlike [`_.<span class="me1">at</span>`](#at), this method mutates `array`.

#### Arguments

1.  `array` _(Array)_: The array to modify.
2.  `<span class="br0">[</span>indexes<span class="br0">]</span>` _(…(number|number[])_: The indexes of elements to remove, specified as individual indexes or arrays of indexes.

#### Returns

_(Array)_: Returns the new array of removed elements.

#### Example

```
var array = [5, 10, 15, 20];var evens = _.pullAt(array, 1, 3);console.log(array);// → [5, 15]console.log(evens);// → [10, 20]
```

* * *

</div>

<div>

### <a id="remove"></a>`_.<span class="me1">remove</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#remove) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5379 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.remove "See the npm package")

Removes all elements from `array` that `predicate` returns truthy for and returns an array of the removed elements. The predicate is bound to `thisArg` and invoked with three arguments: (value, index, array).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

**Note:** Unlike [`_.<span class="me1">filter</span>`](#filter), this method mutates `array`.

#### Arguments

1.  `array` _(Array)_: The array to modify.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the new array of removed elements.

#### Example

```
var array = [1, 2, 3, 4];var evens = _.remove(array, function(n) {  return n % 2 == 0;});console.log(array);// → [1, 3]console.log(evens);// → [2, 4]
```

* * *

</div>

<div>

### <a id="rest"></a>`_.<span class="me1">rest</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#rest) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5414 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.rest "See the npm package")

Gets all but the first element of `array`.

#### Aliases

__.tail_

#### Arguments

1.  `array` _(Array)_: The array to query.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.rest([1, 2, 3]);// → [2, 3]
```

* * *

</div>

<div>

### <a id="slice"></a>`_.<span class="me1">slice</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>start<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>end<span class="sy0">=</span>array.<span class="me1">length</span><span class="br0">]</span><span class="br0">)</span>`

[#](#slice) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5432 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.slice "See the npm package")

Creates a slice of `array` from `start` up to, but not including, `end`.

**Note:** This method is used instead of `Array#<span class="me1">slice</span>` to support node lists in IE < 9 and to ensure dense arrays are returned.

#### Arguments

1.  `array` _(Array)_: The array to slice.
2.  `<span class="br0">[</span>start<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The start position.
3.  `<span class="br0">[</span>end<span class="sy0">=</span>array.<span class="me1">length</span><span class="br0">]</span>` _(number)_: The end position.

#### Returns

_(Array)_: Returns the slice of `array`.

* * *

</div>

<div>

### <a id="sortedIndex"></a>`_.<span class="me1">sortedIndex</span><span class="br0">(</span>array<span class="sy0">,</span> value<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#sortedIndex) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5492 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sortedindex "See the npm package")

Uses a binary search to determine the lowest index at which `value` should be inserted into `array` in order to maintain its sort order. If an iteratee function is provided it’s invoked for `value` and each element of `array` to compute their sort ranking. The iteratee is bound to `thisArg` and invoked with one argument; (value).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The sorted array to inspect.
2.  `value` _(*)_: The value to evaluate.
3.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(number)_: Returns the index at which `value` should be inserted into `array`.

#### Example

```
_.sortedIndex([30, 50], 40);// → 1_.sortedIndex([4, 4, 5, 5], 5);// → 2var dict = { 'data': { 'thirty': 30, 'forty': 40, 'fifty': 50 } };// using an iteratee function_.sortedIndex(['thirty', 'fifty'], 'forty', function(word) {  return this.data[word];}, dict);// → 1// using the `_.property` callback shorthand_.sortedIndex([{ 'x': 30 }, { 'x': 50 }], { 'x': 40 }, 'x');// → 1
```

* * *

</div>

<div>

### <a id="sortedLastIndex"></a>`_.<span class="me1">sortedLastIndex</span><span class="br0">(</span>array<span class="sy0">,</span> value<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#sortedLastIndex) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5514 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sortedlastindex "See the npm package")

This method is like [`_.<span class="me1">sortedIndex</span>`](#sortedIndex) except that it returns the highest index at which `value` should be inserted into `array` in order to maintain its sort order.

#### Arguments

1.  `array` _(Array)_: The sorted array to inspect.
2.  `value` _(*)_: The value to evaluate.
3.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(number)_: Returns the index at which `value` should be inserted into `array`.

#### Example

```
_.sortedLastIndex([4, 4, 5, 5], 5);// → 4
```

* * *

</div>

<div>

### <a id="take"></a>`_.<span class="me1">take</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#take) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5540 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.take "See the npm package")

Creates a slice of `array` with `n` elements taken from the beginning.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The number of elements to take.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.take([1, 2, 3]);// → [1]_.take([1, 2, 3], 2);// → [1, 2]_.take([1, 2, 3], 5);// → [1, 2, 3]_.take([1, 2, 3], 0);// → []
```

* * *

</div>

<div>

### <a id="takeRight"></a>`_.<span class="me1">takeRight</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#takeRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5575 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.takeright "See the npm package")

Creates a slice of `array` with `n` elements taken from the end.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The number of elements to take.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.takeRight([1, 2, 3]);// → [3]_.takeRight([1, 2, 3], 2);// → [2, 3]_.takeRight([1, 2, 3], 5);// → [1, 2, 3]_.takeRight([1, 2, 3], 0);// → []
```

* * *

</div>

<div>

### <a id="takeRightWhile"></a>`_.<span class="me1">takeRightWhile</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#takeRightWhile) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5636 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.takerightwhile "See the npm package")

Creates a slice of `array` with elements taken from the end. Elements are taken until `predicate` returns falsey. The predicate is bound to `thisArg` and invoked with three arguments: (value, index, array).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.takeRightWhile([1, 2, 3], function(n) {  return n > 1;});// → [2, 3]var users = [  { 'user': 'barney',  'active': true },  { 'user': 'fred',    'active': false },  { 'user': 'pebbles', 'active': false }];// using the `_.matches` callback shorthand_.pluck(_.takeRightWhile(users, { 'user': 'pebbles', 'active': false }), 'user');// → ['pebbles']// using the `_.matchesProperty` callback shorthand_.pluck(_.takeRightWhile(users, 'active', false), 'user');// → ['fred', 'pebbles']// using the `_.property` callback shorthand_.pluck(_.takeRightWhile(users, 'active'), 'user');// → []
```

* * *

</div>

<div>

### <a id="takeWhile"></a>`_.<span class="me1">takeWhile</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#takeWhile) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5691 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.takewhile "See the npm package")

Creates a slice of `array` with elements taken from the beginning. Elements are taken until `predicate` returns falsey. The predicate is bound to `thisArg` and invoked with three arguments: (value, index, array).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `array` _(Array)_: The array to query.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the slice of `array`.

#### Example

```
_.takeWhile([1, 2, 3], function(n) {  return n < 3;});// → [1, 2]var users = [  { 'user': 'barney',  'active': false },  { 'user': 'fred',    'active': false},  { 'user': 'pebbles', 'active': true }];// using the `_.matches` callback shorthand_.pluck(_.takeWhile(users, { 'user': 'barney', 'active': false }), 'user');// → ['barney']// using the `_.matchesProperty` callback shorthand_.pluck(_.takeWhile(users, 'active', false), 'user');// → ['barney', 'fred']// using the `_.property` callback shorthand_.pluck(_.takeWhile(users, 'active'), 'user');// → []
```

* * *

</div>

<div>

### <a id="union"></a>`_.<span class="me1">union</span><span class="br0">(</span><span class="br0">[</span>arrays<span class="br0">]</span><span class="br0">)</span>`

[#](#union) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5712 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.union "See the npm package")

Creates an array of unique values, in order, from all of the provided arrays using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons.

#### Arguments

1.  `<span class="br0">[</span>arrays<span class="br0">]</span>` _(…Array)_: The arrays to inspect.

#### Returns

_(Array)_: Returns the new array of combined values.

#### Example

```
_.union([1, 2], [4, 2], [2, 1]);// → [1, 2, 4]
```

* * *

</div>

<div>

### <a id="uniq"></a>`_.<span class="me1">uniq</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>isSorted<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#uniq) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5765 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.uniq "See the npm package")

Creates a duplicate-free version of an array, using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons, in which only the first occurence of each element is kept. Providing `<span class="kw2">true</span>` for `isSorted` performs a faster search algorithm for sorted arrays. If an iteratee function is provided it’s invoked for each element in the array to generate the criterion by which uniqueness is computed. The `iteratee` is bound to `thisArg` and invoked with three arguments: (value, index, array).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Aliases

__.unique_

#### Arguments

1.  `array` _(Array)_: The array to inspect.
2.  `<span class="br0">[</span>isSorted<span class="br0">]</span>` _(boolean)_: Specify the array is sorted.
3.  `<span class="br0">[</span>iteratee<span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array)_: Returns the new duplicate-value-free array.

#### Example

```
_.uniq([2, 1, 2]);// → [2, 1]// using `isSorted`_.uniq([1, 1, 2], true);// → [1, 2]// using an iteratee function_.uniq([1, 2.5, 1.5, 2], function(n) {  return this.floor(n);}, Math);// → [1, 2.5]// using the `_.property` callback shorthand_.uniq([{ 'x': 1 }, { 'x': 2 }, { 'x': 1 }], 'x');// → [{ 'x': 1 }, { 'x': 2 }]
```

* * *

</div>

<div>

### <a id="unzip"></a>`_.<span class="me1">unzip</span><span class="br0">(</span>array<span class="br0">)</span>`

[#](#unzip) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5802 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.unzip "See the npm package")

This method is like [`_.<span class="me1">zip</span>`](#zip) except that it accepts an array of grouped elements and creates an array regrouping the elements to their pre-zip configuration.

#### Arguments

1.  `array` _(Array)_: The array of grouped elements to process.

#### Returns

_(Array)_: Returns the new array of regrouped elements.

#### Example

```
var zipped = _.zip(['fred', 'barney'], [30, 40], [true, false]);// → [['fred', 30, true], ['barney', 40, false]]_.unzip(zipped);// → [['fred', 'barney'], [30, 40], [true, false]]
```

* * *

</div>

<div>

### <a id="unzipWith"></a>`_.<span class="me1">unzipWith</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#unzipWith) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5842 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.unzipwith "See the npm package")

This method is like [`_.<span class="me1">unzip</span>`](#unzip) except that it accepts an iteratee to specify how regrouped values should be combined. The `iteratee` is bound to `thisArg` and invoked with four arguments: (accumulator, value, index, group).

#### Arguments

1.  `array` _(Array)_: The array of grouped elements to process.
2.  `<span class="br0">[</span>iteratee<span class="br0">]</span>` _(Function)_: The function to combine regrouped values.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array)_: Returns the new array of regrouped elements.

#### Example

```
var zipped = _.zip([1, 2], [10, 20], [100, 200]);// → [[1, 10, 100], [2, 20, 200]]_.unzipWith(zipped, _.add);// → [3, 30, 300]
```

* * *

</div>

<div>

### <a id="without"></a>`_.<span class="me1">without</span><span class="br0">(</span>array<span class="sy0">,</span> <span class="br0">[</span>values<span class="br0">]</span><span class="br0">)</span>`

[#](#without) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5873 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.without "See the npm package")

Creates an array excluding all provided values using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons.

#### Arguments

1.  `array` _(Array)_: The array to filter.
2.  `<span class="br0">[</span>values<span class="br0">]</span>` _(…*)_: The values to exclude.

#### Returns

_(Array)_: Returns the new array of filtered values.

#### Example

```
_.without([1, 2, 1, 3], 1, 2);// → [3]
```

* * *

</div>

<div>

### <a id="xor"></a>`_.<span class="me1">xor</span><span class="br0">(</span><span class="br0">[</span>arrays<span class="br0">]</span><span class="br0">)</span>`

[#](#xor) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5893 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.xor "See the npm package")

Creates an array of unique values that is the [symmetric difference](https://en.wikipedia.org/wiki/Symmetric_difference) of the provided arrays.

#### Arguments

1.  `<span class="br0">[</span>arrays<span class="br0">]</span>` _(…Array)_: The arrays to inspect.

#### Returns

_(Array)_: Returns the new array of values.

#### Example

```
_.xor([1, 2], [4, 2]);// → [1, 4]
```

* * *

</div>

<div>

### <a id="zip"></a>`_.<span class="me1">zip</span><span class="br0">(</span><span class="br0">[</span>arrays<span class="br0">]</span><span class="br0">)</span>`

[#](#zip) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5923 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.zip "See the npm package")

Creates an array of grouped elements, the first of which contains the first elements of the given arrays, the second of which contains the second elements of the given arrays, and so on.

#### Arguments

1.  `<span class="br0">[</span>arrays<span class="br0">]</span>` _(…Array)_: The arrays to process.

#### Returns

_(Array)_: Returns the new array of grouped elements.

#### Example

```
_.zip(['fred', 'barney'], [30, 40], [true, false]);// → [['fred', 30, true], ['barney', 40, false]]
```

* * *

</div>

<div>

### <a id="zipObject"></a>`_.<span class="me1">zipObject</span><span class="br0">(</span>props<span class="sy0">,</span> <span class="br0">[</span>values<span class="sy0">=</span><span class="br0">[</span><span class="br0">]</span><span class="br0">]</span><span class="br0">)</span>`

[#](#zipObject) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5946 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.zipobject "See the npm package")

The inverse of [`_.<span class="me1">pairs</span>`](#pairs); this method returns an object composed from arrays of property names and values. Provide either a single two dimensional array, e.g. `<span class="br0">[</span><span class="br0">[</span>key1<span class="sy0">,</span> value1<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>key2<span class="sy0">,</span> value2<span class="br0">]</span><span class="br0">]</span>` or two arrays, one of property names and one of corresponding values.

#### Aliases

__.object_

#### Arguments

1.  `props` _(Array)_: The property names.
2.  `<span class="br0">[</span>values<span class="sy0">=</span><span class="br0">[</span><span class="br0">]</span><span class="br0">]</span>` _(Array)_: The property values.

#### Returns

_(Object)_: Returns the new object.

#### Example

```
_.zipObject([['fred', 30], ['barney', 40]]);// → { 'fred': 30, 'barney': 40 }_.zipObject(['fred', 'barney'], [30, 40]);// → { 'fred': 30, 'barney': 40 }
```

* * *

</div>

<div>

### <a id="zipWith"></a>`_.<span class="me1">zipWith</span><span class="br0">(</span><span class="br0">[</span>arrays<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#zipWith) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L5982 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.zipwith "See the npm package")

This method is like [`_.<span class="me1">zip</span>`](#zip) except that it accepts an iteratee to specify how grouped values should be combined. The `iteratee` is bound to `thisArg` and invoked with four arguments: (accumulator, value, index, group).

#### Arguments

1.  `<span class="br0">[</span>arrays<span class="br0">]</span>` _(…Array)_: The arrays to process.
2.  `<span class="br0">[</span>iteratee<span class="br0">]</span>` _(Function)_: The function to combine grouped values.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array)_: Returns the new array of grouped elements.

#### Example

```
_.zipWith([1, 2], [10, 20], [100, 200], _.add);// → [111, 222]
```

* * *

</div>

</div>

<div>

## `“Chain” Methods`

<div>

### <a id="_"></a>`_<span class="br0">(</span>value<span class="br0">)</span>`

[#](#_) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L944 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Creates a `lodash` object which wraps `value` to enable implicit chaining. Methods that operate on and return arrays, collections, and functions can be chained together. Methods that retrieve a single value or may return a primitive value will automatically end the chain returning the unwrapped value. Explicit chaining may be enabled using [`_.<span class="me1">chain</span>`](#chain). The execution of chained methods is lazy, that is, execution is deferred until `_#<span class="me1">value</span>` is implicitly or explicitly called.

Lazy evaluation allows several methods to support shortcut fusion. Shortcut fusion is an optimization strategy which merge iteratee calls; this can help to avoid the creation of intermediate data structures and greatly reduce the number of iteratee executions.

Chaining is supported in custom builds as long as the `_#<span class="me1">value</span>` method is directly or indirectly included in the build.

In addition to lodash methods, wrappers have `Array` and `String` methods.

The wrapper `Array` methods are:
`concat`, `join`, `pop`, `push`, `reverse`, `shift`, `slice`, `sort`, `splice`, and `unshift`

The wrapper `String` methods are:
`replace` and `split`

The wrapper methods that support shortcut fusion are:
`compact`, `drop`, `dropRight`, `dropRightWhile`, `dropWhile`, `filter`, `first`, `initial`, `last`, `map`, `pluck`, `reject`, `rest`, `reverse`, `slice`, `take`, `takeRight`, `takeRightWhile`, `takeWhile`, `toArray`, and `where`

The chainable wrapper methods are:
`after`, `ary`, `assign`, `at`, `before`, `bind`, `bindAll`, `bindKey`, `callback`, `chain`, `chunk`, `commit`, `compact`, `concat`, `constant`, `countBy`, `create`, `curry`, `debounce`, `defaults`, `defaultsDeep`, `defer`, `delay`, `difference`, `drop`, `dropRight`, `dropRightWhile`, `dropWhile`, `fill`, `filter`, `flatten`, `flattenDeep`, `flow`, `flowRight`, `forEach`, `forEachRight`, `forIn`, `forInRight`, `forOwn`, `forOwnRight`, `functions`, `groupBy`, `indexBy`, `initial`, `intersection`, `invert`, `invoke`, `keys`, `keysIn`, `map`, `mapKeys`, `mapValues`, `matches`, `matchesProperty`, `memoize`, `merge`, `method`, `methodOf`, `mixin`, `modArgs`, `negate`, `omit`, `once`, `pairs`, `partial`, `partialRight`, `partition`, `pick`, `plant`, `pluck`, `property`, `propertyOf`, `pull`, `pullAt`, `push`, `range`, `rearg`, `reject`, `remove`, `rest`, `restParam`, `reverse`, `set`, `shuffle`, `slice`, `sort`, `sortBy`, `sortByAll`, `sortByOrder`, `splice`, `spread`, `take`, `takeRight`, `takeRightWhile`, `takeWhile`, `tap`, `throttle`, `thru`, `times`, `toArray`, `toPlainObject`, `transform`, `union`, `uniq`, `unshift`, `unzip`, `unzipWith`, `values`, `valuesIn`, `where`, `without`, `wrap`, `xor`, `zip`, `zipObject`, `zipWith`

The wrapper methods that are **not** chainable by default are:
`add`, `attempt`, `camelCase`, `capitalize`, `ceil`, `clone`, `cloneDeep`, `deburr`, `endsWith`, `escape`, `escapeRegExp`, `every`, `find`, `findIndex`, `findKey`, `findLast`, `findLastIndex`, `findLastKey`, `findWhere`, `first`, `floor`, `get`, `gt`, `gte`, `has`, `identity`, `includes`, `indexOf`, `inRange`, `isArguments`, `isArray`, `isBoolean`, `isDate`, `isElement`, `isEmpty`, `isEqual`, `isError`, `isFinite` `isFunction`, `isMatch`, `isNative`, `isNaN`, `isNull`, `isNumber`, `isObject`, `isPlainObject`, `isRegExp`, `isString`, `isUndefined`, `isTypedArray`, `join`, `kebabCase`, `last`, `lastIndexOf`, `lt`, `lte`, `max`, `min`, `noConflict`, `noop`, `now`, `pad`, `padLeft`, `padRight`, `parseInt`, `pop`, `random`, `reduce`, `reduceRight`, `repeat`, `result`, `round`, `runInContext`, `shift`, `size`, `snakeCase`, `some`, `sortedIndex`, `sortedLastIndex`, `startCase`, `startsWith`, `sum`, `template`, `trim`, `trimLeft`, `trimRight`, `trunc`, `unescape`, `uniqueId`, `value`, and `words`

The wrapper method `sample` will return a wrapped value when `n` is provided, otherwise an unwrapped value is returned.

#### Arguments

1.  `value` _(*)_: The value to wrap in a `lodash` instance.

#### Returns

_(Object)_: Returns the new `lodash` wrapper instance.

#### Example

```
var wrapped = _([1, 2, 3]);// returns an unwrapped valuewrapped.reduce(function(total, n) {  return total + n;});// → 6// returns a wrapped valuevar squares = wrapped.map(function(n) {  return n * n;});_.isArray(squares);// → false_.isArray(squares.value());// → true
```

* * *

</div>

<div>

### <a id="chain"></a>`_.<span class="me1">chain</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#chain) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6025 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Creates a `lodash` object that wraps `value` with explicit method chaining enabled.

#### Arguments

1.  `value` _(*)_: The value to wrap.

#### Returns

_(Object)_: Returns the new `lodash` wrapper instance.

#### Example

```
var users = [  { 'user': 'barney',  'age': 36 },  { 'user': 'fred',    'age': 40 },  { 'user': 'pebbles', 'age': 1 }];var youngest = _.chain(users)  .sortBy('age')  .map(function(chr) {    return chr.user + ' is ' + chr.age;  })  .first()  .value();// → 'pebbles is 1'
```

* * *

</div>

<div>

### <a id="tap"></a>`_.<span class="me1">tap</span><span class="br0">(</span>value<span class="sy0">,</span> interceptor<span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#tap) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6054 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

This method invokes `interceptor` and returns `value`. The interceptor is bound to `thisArg` and invoked with one argument; (value). The purpose of this method is to "tap into" a method chain in order to perform operations on intermediate results within the chain.

#### Arguments

1.  `value` _(*)_: The value to provide to `interceptor`.
2.  `interceptor` _(Function)_: The function to invoke.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `interceptor`.

#### Returns

_(*)_: Returns `value`.

#### Example

```
_([1, 2, 3]) .tap(function(array) {   array.pop(); }) .reverse() .value();// → [2, 1]
```

* * *

</div>

<div>

### <a id="thru"></a>`_.<span class="me1">thru</span><span class="br0">(</span>value<span class="sy0">,</span> interceptor<span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#thru) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6080 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

This method is like [`_.<span class="me1">tap</span>`](#tap) except that it returns the result of `interceptor`.

#### Arguments

1.  `value` _(*)_: The value to provide to `interceptor`.
2.  `interceptor` _(Function)_: The function to invoke.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `interceptor`.

#### Returns

_(*)_: Returns the result of `interceptor`.

#### Example

```
_('  abc  ') .chain() .trim() .thru(function(value) {   return [value]; }) .value();// → ['abc']
```

* * *

</div>

<div>

### <a id="prototype-chain"></a>`_.<span class="me1">prototype</span>.<span class="me1">chain</span><span class="br0">(</span><span class="br0">)</span>`

[#](#prototype-chain) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6109 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Enables explicit method chaining on the wrapper object.

#### Returns

_(Object)_: Returns the new `lodash` wrapper instance.

#### Example

```
var users = [  { 'user': 'barney', 'age': 36 },  { 'user': 'fred',   'age': 40 }];// without explicit chaining_(users).first();// → { 'user': 'barney', 'age': 36 }// with explicit chaining_(users).chain()  .first()  .pick('user')  .value();// → { 'user': 'barney' }
```

* * *

</div>

<div>

### <a id="prototype-commit"></a>`_.<span class="me1">prototype</span>.<span class="me1">commit</span><span class="br0">(</span><span class="br0">)</span>`

[#](#prototype-commit) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6138 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Executes the chained sequence and returns the wrapped result.

#### Returns

_(Object)_: Returns the new `lodash` wrapper instance.

#### Example

```
var array = [1, 2];var wrapped = _(array).push(3);console.log(array);// → [1, 2]wrapped = wrapped.commit();console.log(array);// → [1, 2, 3]wrapped.last();// → 3console.log(array);// → [1, 2, 3]
```

* * *

</div>

<div>

### <a id="prototype-concat"></a>`_.<span class="me1">prototype</span>.<span class="me1">concat</span><span class="br0">(</span><span class="br0">[</span>values<span class="br0">]</span><span class="br0">)</span>`

[#](#prototype-concat) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6162 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Creates a new array joining a wrapped array with any additional arrays and/or values.

#### Arguments

1.  `<span class="br0">[</span>values<span class="br0">]</span>` _(…*)_: The values to concatenate.

#### Returns

_(Array)_: Returns the new concatenated array.

#### Example

```
var array = [1];var wrapped = _(array).concat(2, [3], [[4]]);console.log(wrapped.value());// → [1, 2, 3, [4]]console.log(array);// → [1]
```

* * *

</div>

<div>

### <a id="prototype-plant"></a>`_.<span class="me1">prototype</span>.<span class="me1">plant</span><span class="br0">(</span><span class="br0">)</span>`

[#](#prototype-plant) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6192 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Creates a clone of the chained sequence planting `value` as the wrapped value.

#### Returns

_(Object)_: Returns the new `lodash` wrapper instance.

#### Example

```
var array = [1, 2];var wrapped = _(array).map(function(value) {  return Math.pow(value, 2);});var other = [3, 4];var otherWrapped = wrapped.plant(other);otherWrapped.value();// → [9, 16]wrapped.value();// → [1, 4]
```

* * *

</div>

<div>

### <a id="prototype-reverse"></a>`_.<span class="me1">prototype</span>.<span class="me1">reverse</span><span class="br0">(</span><span class="br0">)</span>`

[#](#prototype-reverse) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6230 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Reverses the wrapped array so the first element becomes the last, the second element becomes the second to last, and so on.

**Note:** This method mutates the wrapped array.

#### Returns

_(Object)_: Returns the new reversed `lodash` wrapper instance.

#### Example

```
var array = [1, 2, 3];_(array).reverse().value()// → [3, 2, 1]console.log(array);// → [3, 2, 1]
```

* * *

</div>

<div>

### <a id="prototype-toString"></a>`_.<span class="me1">prototype</span>.<span class="me1">toString</span><span class="br0">(</span><span class="br0">)</span>`

[#](#prototype-toString) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6260 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Produces the result of coercing the unwrapped value to a string.

#### Returns

_(string)_: Returns the coerced string value.

#### Example

```
_([1, 2, 3]).toString();// → '1,2,3'
```

* * *

</div>

<div>

### <a id="prototype-value"></a>`_.<span class="me1">prototype</span>.<span class="me1">value</span><span class="br0">(</span><span class="br0">)</span>`

[#](#prototype-value) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6277 "View in source") [Ⓣ](#docs "Jump back to the TOC.")

Executes the chained sequence to extract the unwrapped value.

#### Aliases

__.prototype.run, _.prototype.toJSON, _.prototype.valueOf_

#### Returns

_(*)_: Returns the resolved unwrapped value.

#### Example

```
_([1, 2, 3]).value();// → [1, 2, 3]
```

* * *

</div>

</div>

<div>

## `“Collection” Methods`

<div>

### <a id="at"></a>`_.<span class="me1">at</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>props<span class="br0">]</span><span class="br0">)</span>`

[#](#at) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6303 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.at "See the npm package")

Creates an array of elements corresponding to the given keys, or indexes, of `collection`. Keys may be specified as individual arguments or as arrays of keys.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>props<span class="br0">]</span>` _(…(number|number[]|string|string[])_: The property names or indexes of elements to pick, specified individually or in arrays.

#### Returns

_(Array)_: Returns the new array of picked elements.

#### Example

```
_.at(['a', 'b', 'c'], [0, 2]);// → ['a', 'c']_.at(['barney', 'fred', 'pebbles'], 0, 2);// → ['barney', 'pebbles']
```

* * *

</div>

<div>

### <a id="countBy"></a>`_.<span class="me1">countBy</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#countBy) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6351 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.countby "See the npm package")

Creates an object composed of keys generated from the results of running each element of `collection` through `iteratee`. The corresponding value of each key is the number of times the key was returned by `iteratee`. The `iteratee` is bound to `thisArg` and invoked with three arguments:
(value, index|key, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns the composed aggregate object.

#### Example

```
_.countBy([4.3, 6.1, 6.4], function(n) {  return Math.floor(n);});// → { '4': 1, '6': 2 }_.countBy([4.3, 6.1, 6.4], function(n) {  return this.floor(n);}, Math);// → { '4': 1, '6': 2 }_.countBy(['one', 'two', 'three'], 'length');// → { '3': 2, '5': 1 }
```

* * *

</div>

<div>

### <a id="every"></a>`_.<span class="me1">every</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#every) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6403 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.every "See the npm package")

Checks if `predicate` returns truthy for **all** elements of `collection`. The predicate is bound to `thisArg` and invoked with three arguments:
(value, index|key, collection).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Aliases

__.all_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if all elements pass the predicate check, else `<span class="kw2">false</span>`.

#### Example

```
_.every([true, 1, null, 'yes'], Boolean);// → falsevar users = [  { 'user': 'barney', 'active': false },  { 'user': 'fred',   'active': false }];// using the `_.matches` callback shorthand_.every(users, { 'user': 'barney', 'active': false });// → false// using the `_.matchesProperty` callback shorthand_.every(users, 'active', false);// → true// using the `_.property` callback shorthand_.every(users, 'active');// → false
```

* * *

</div>

<div>

### <a id="filter"></a>`_.<span class="me1">filter</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#filter) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6463 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.filter "See the npm package")

Iterates over elements of `collection`, returning an array of all elements `predicate` returns truthy for. The predicate is bound to `thisArg` and invoked with three arguments: (value, index|key, collection).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Aliases

__.select_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the new filtered array.

#### Example

```
_.filter([4, 5, 6], function(n) {  return n % 2 == 0;});// → [4, 6]var users = [  { 'user': 'barney', 'age': 36, 'active': true },  { 'user': 'fred',   'age': 40, 'active': false }];// using the `_.matches` callback shorthand_.pluck(_.filter(users, { 'age': 36, 'active': true }), 'user');// → ['barney']// using the `_.matchesProperty` callback shorthand_.pluck(_.filter(users, 'active', false), 'user');// → ['fred']// using the `_.property` callback shorthand_.pluck(_.filter(users, 'active'), 'user');// → ['barney']
```

* * *

</div>

<div>

### <a id="find"></a>`_.<span class="me1">find</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#find) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6519 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.find "See the npm package")

Iterates over elements of `collection`, returning the first element `predicate` returns truthy for. The predicate is bound to `thisArg` and invoked with three arguments: (value, index|key, collection).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Aliases

__.detect_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to search.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(*)_: Returns the matched element, else `undefined`.

#### Example

```
var users = [  { 'user': 'barney',  'age': 36, 'active': true },  { 'user': 'fred',    'age': 40, 'active': false },  { 'user': 'pebbles', 'age': 1,  'active': true }];_.result(_.find(users, function(chr) {  return chr.age < 40;}), 'user');// → 'barney'// using the `_.matches` callback shorthand_.result(_.find(users, { 'age': 1, 'active': true }), 'user');// → 'pebbles'// using the `_.matchesProperty` callback shorthand_.result(_.find(users, 'active', false), 'user');// → 'fred'// using the `_.property` callback shorthand_.result(_.find(users, 'active'), 'user');// → 'barney'
```

* * *

</div>

<div>

### <a id="findLast"></a>`_.<span class="me1">findLast</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#findLast) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6540 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.findlast "See the npm package")

This method is like [`_.<span class="me1">find</span>`](#find) except that it iterates over elements of `collection` from right to left.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to search.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(*)_: Returns the matched element, else `undefined`.

#### Example

```
_.findLast([1, 2, 3, 4], function(n) {  return n % 2 == 1;});// → 3
```

* * *

</div>

<div>

### <a id="findWhere"></a>`_.<span class="me1">findWhere</span><span class="br0">(</span>collection<span class="sy0">,</span> source<span class="br0">)</span>`

[#](#findWhere) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6571 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.findwhere "See the npm package")

Performs a deep comparison between each element in `collection` and the source object, returning the first element that has equivalent property values.

**Note:** This method supports comparing arrays, booleans, `Date` objects, numbers, `Object` objects, regexes, and strings. Objects are compared by their own, not inherited, enumerable properties. For comparing a single own or inherited property value see [`_.<span class="me1">matchesProperty</span>`](#matchesProperty).

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to search.
2.  `source` _(Object)_: The object of property values to match.

#### Returns

_(*)_: Returns the matched element, else `undefined`.

#### Example

```
var users = [  { 'user': 'barney', 'age': 36, 'active': true },  { 'user': 'fred',   'age': 40, 'active': false }];_.result(_.findWhere(users, { 'age': 36, 'active': true }), 'user');// → 'barney'_.result(_.findWhere(users, { 'age': 40, 'active': false }), 'user');// → 'fred'
```

* * *

</div>

<div>

### <a id="forEach"></a>`_.<span class="me1">forEach</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#forEach) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6605 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.foreach "See the npm package")

Iterates over elements of `collection` invoking `iteratee` for each element. The `iteratee` is bound to `thisArg` and invoked with three arguments:
(value, index|key, collection). Iteratee functions may exit iteration early by explicitly returning `<span class="kw2">false</span>`.

**Note:** As with other "Collections" methods, objects with a "length" property are iterated like arrays. To avoid this behavior [`_.<span class="me1">forIn</span>`](#forIn) or [`_.<span class="me1">forOwn</span>`](#forOwn) may be used for object iteration.

#### Aliases

__.each_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array|Object|string)_: Returns `collection`.

#### Example

```
_([1, 2]).forEach(function(n) {  console.log(n);}).value();// → logs each value from left to right and returns the array_.forEach({ 'a': 1, 'b': 2 }, function(n, key) {  console.log(n, key);});// → logs each value-key pair and returns the object (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="forEachRight"></a>`_.<span class="me1">forEachRight</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#forEachRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6626 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.foreachright "See the npm package")

This method is like [`_.<span class="me1">forEach</span>`](#forEach) except that it iterates over elements of `collection` from right to left.

#### Aliases

__.eachRight_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array|Object|string)_: Returns `collection`.

#### Example

```
_([1, 2]).forEachRight(function(n) {  console.log(n);}).value();// → logs each value from right to left and returns the array
```

* * *

</div>

<div>

### <a id="groupBy"></a>`_.<span class="me1">groupBy</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#groupBy) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6670 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.groupby "See the npm package")

Creates an object composed of keys generated from the results of running each element of `collection` through `iteratee`. The corresponding value of each key is an array of the elements responsible for generating the key. The `iteratee` is bound to `thisArg` and invoked with three arguments:
(value, index|key, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns the composed aggregate object.

#### Example

```
_.groupBy([4.2, 6.1, 6.4], function(n) {  return Math.floor(n);});// → { '4': [4.2], '6': [6.1, 6.4] }_.groupBy([4.2, 6.1, 6.4], function(n) {  return this.floor(n);}, Math);// → { '4': [4.2], '6': [6.1, 6.4] }// using the `_.property` callback shorthand_.groupBy(['one', 'two', 'three'], 'length');// → { '3': ['one', 'two'], '5': ['three'] }
```

* * *

</div>

<div>

### <a id="includes"></a>`_.<span class="me1">includes</span><span class="br0">(</span>collection<span class="sy0">,</span> target<span class="sy0">,</span> <span class="br0">[</span>fromIndex<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="br0">)</span>`

[#](#includes) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6707 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.includes "See the npm package")

Checks if `target` is in `collection` using [`SameValueZero`](http://ecma-international.org/ecma-262/6.0/#sec-samevaluezero) for equality comparisons. If `fromIndex` is negative, it’s used as the offset from the end of `collection`.

#### Aliases

__.contains, _.include_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to search.
2.  `target` _(*)_: The value to search for.
3.  `<span class="br0">[</span>fromIndex<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The index to search from.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if a matching element is found, else `<span class="kw2">false</span>`.

#### Example

```
_.includes([1, 2, 3], 1);// → true_.includes([1, 2, 3], 1, 2);// → false_.includes({ 'user': 'fred', 'age': 40 }, 'fred');// → true_.includes('pebbles', 'eb');// → true
```

* * *

</div>

<div>

### <a id="indexBy"></a>`_.<span class="me1">indexBy</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#indexBy) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6769 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.indexby "See the npm package")

Creates an object composed of keys generated from the results of running each element of `collection` through `iteratee`. The corresponding value of each key is the last element responsible for generating the key. The iteratee function is bound to `thisArg` and invoked with three arguments:
(value, index|key, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns the composed aggregate object.

#### Example

```
var keyData = [  { 'dir': 'left', 'code': 97 },  { 'dir': 'right', 'code': 100 }];_.indexBy(keyData, 'dir');// → { 'left': { 'dir': 'left', 'code': 97 }, 'right': { 'dir': 'right', 'code': 100 } }_.indexBy(keyData, function(object) {  return String.fromCharCode(object.code);});// → { 'a': { 'dir': 'left', 'code': 97 }, 'd': { 'dir': 'right', 'code': 100 } }_.indexBy(keyData, function(object) {  return this.fromCharCode(object.code);}, String);// → { 'a': { 'dir': 'left', 'code': 97 }, 'd': { 'dir': 'right', 'code': 100 } }
```

* * *

</div>

<div>

### <a id="invoke"></a>`_.<span class="me1">invoke</span><span class="br0">(</span>collection<span class="sy0">,</span> path<span class="sy0">,</span> <span class="br0">[</span>args<span class="br0">]</span><span class="br0">)</span>`

[#](#invoke) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6795 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.invoke "See the npm package")

Invokes the method at `path` of each element in `collection`, returning an array of the results of each invoked method. Any additional arguments are provided to each invoked method. If `methodName` is a function it’s invoked for, and `<span class="kw1">this</span>` bound to, each element in `collection`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `path` _(Array|Function|string)_: The path of the method to invoke or the function invoked per iteration.
3.  `<span class="br0">[</span>args<span class="br0">]</span>` _(…*)_: The arguments to invoke the method with.

#### Returns

_(Array)_: Returns the array of results.

#### Example

```
_.invoke([[5, 1, 7], [3, 2, 1]], 'sort');// → [[1, 5, 7], [1, 2, 3]]_.invoke([123, 456], String.prototype.split, '');// → [['1', '2', '3'], ['4', '5', '6']]
```

* * *

</div>

<div>

### <a id="map"></a>`_.<span class="me1">map</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#map) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6864 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.map "See the npm package")

Creates an array of values by running each element in `collection` through `iteratee`. The `iteratee` is bound to `thisArg` and invoked with three arguments: (value, index|key, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

Many lodash methods are guarded to work as iteratees for methods like [`_.<span class="me1">every</span>`](#every), [`_.<span class="me1">filter</span>`](#filter), [`_.<span class="me1">map</span>`](#map), [`_.<span class="me1">mapValues</span>`](#mapValues), [`_.<span class="me1">reject</span>`](#reject), and [`_.<span class="me1">some</span>`](#some).

The guarded methods are:
`ary`, `callback`, `chunk`, `clone`, `create`, `curry`, `curryRight`, `drop`, `dropRight`, `every`, `fill`, `flatten`, `invert`, `max`, `min`, `parseInt`, `slice`, `sortBy`, `take`, `takeRight`, `template`, `trim`, `trimLeft`, `trimRight`, `trunc`, `random`, `range`, `sample`, `some`, `sum`, `uniq`, and `words`

#### Aliases

__.collect_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array)_: Returns the new mapped array.

#### Example

```
function timesThree(n) {  return n * 3;}_.map([1, 2], timesThree);// → [3, 6]_.map({ 'a': 1, 'b': 2 }, timesThree);// → [3, 6] (iteration order is not guaranteed)var users = [  { 'user': 'barney' },  { 'user': 'fred' }];// using the `_.property` callback shorthand_.map(users, 'user');// → ['barney', 'fred']
```

* * *

</div>

<div>

### <a id="partition"></a>`_.<span class="me1">partition</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#partition) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6929 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.partition "See the npm package")

Creates an array of elements split into two groups, the first of which contains elements `predicate` returns truthy for, while the second of which contains elements `predicate` returns falsey for. The predicate is bound to `thisArg` and invoked with three arguments: (value, index|key, collection).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the array of grouped elements.

#### Example

```
_.partition([1, 2, 3], function(n) {  return n % 2;});// → [[1, 3], [2]]_.partition([1.2, 2.3, 3.4], function(n) {  return this.floor(n) % 2;}, Math);// → [[1.2, 3.4], [2.3]]var users = [  { 'user': 'barney',  'age': 36, 'active': false },  { 'user': 'fred',    'age': 40, 'active': true },  { 'user': 'pebbles', 'age': 1,  'active': false }];var mapper = function(array) {  return _.pluck(array, 'user');};// using the `_.matches` callback shorthand_.map(_.partition(users, { 'age': 1, 'active': false }), mapper);// → [['pebbles'], ['barney', 'fred']]// using the `_.matchesProperty` callback shorthand_.map(_.partition(users, 'active', false), mapper);// → [['barney', 'pebbles'], ['fred']]// using the `_.property` callback shorthand_.map(_.partition(users, 'active'), mapper);// → [['fred'], ['barney', 'pebbles']]
```

* * *

</div>

<div>

### <a id="pluck"></a>`_.<span class="me1">pluck</span><span class="br0">(</span>collection<span class="sy0">,</span> path<span class="br0">)</span>`

[#](#pluck) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6956 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.pluck "See the npm package")

Gets the property value of `path` from all elements in `collection`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `path` _(Array|string)_: The path of the property to pluck.

#### Returns

_(Array)_: Returns the property values.

#### Example

```
var users = [  { 'user': 'barney', 'age': 36 },  { 'user': 'fred',   'age': 40 }];_.pluck(users, 'user');// → ['barney', 'fred']var userIndex = _.indexBy(users, 'user');_.pluck(userIndex, 'age');// → [36, 40] (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="reduce"></a>`_.<span class="me1">reduce</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>accumulator<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#reduce) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L6997 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.reduce "See the npm package")

Reduces `collection` to a value which is the accumulated result of running each element in `collection` through `iteratee`, where each successive invocation is supplied the return value of the previous. If `accumulator` is not provided the first element of `collection` is used as the initial value. The `iteratee` is bound to `thisArg` and invoked with four arguments:
(accumulator, value, index|key, collection).

Many lodash methods are guarded to work as iteratees for methods like [`_.<span class="me1">reduce</span>`](#reduce), [`_.<span class="me1">reduceRight</span>`](#reduceRight), and [`_.<span class="me1">transform</span>`](#transform).

The guarded methods are:
`assign`, `defaults`, `defaultsDeep`, `includes`, `merge`, `sortByAll`, and `sortByOrder`

#### Aliases

__.foldl, _.inject_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>accumulator<span class="br0">]</span>` _(*)_: The initial value.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(*)_: Returns the accumulated value.

#### Example

```
_.reduce([1, 2], function(total, n) {  return total + n;});// → 3_.reduce({ 'a': 1, 'b': 2 }, function(result, n, key) {  result[key] = n * 3;  return result;}, {});// → { 'a': 3, 'b': 6 } (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="reduceRight"></a>`_.<span class="me1">reduceRight</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>accumulator<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#reduceRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7021 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.reduceright "See the npm package")

This method is like [`_.<span class="me1">reduce</span>`](#reduce) except that it iterates over elements of `collection` from right to left.

#### Aliases

__.foldr_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>accumulator<span class="br0">]</span>` _(*)_: The initial value.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(*)_: Returns the accumulated value.

#### Example

```
var array = [[0, 1], [2, 3], [4, 5]];_.reduceRight(array, function(flattened, other) {  return flattened.concat(other);}, []);// → [4, 5, 2, 3, 0, 1]
```

* * *

</div>

<div>

### <a id="reject"></a>`_.<span class="me1">reject</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#reject) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7059 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.reject "See the npm package")

The opposite of [`_.<span class="me1">filter</span>`](#filter); this method returns the elements of `collection` that `predicate` does **not** return truthy for.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Array)_: Returns the new filtered array.

#### Example

```
_.reject([1, 2, 3, 4], function(n) {  return n % 2 == 0;});// → [1, 3]var users = [  { 'user': 'barney', 'age': 36, 'active': false },  { 'user': 'fred',   'age': 40, 'active': true }];// using the `_.matches` callback shorthand_.pluck(_.reject(users, { 'age': 40, 'active': true }), 'user');// → ['barney']// using the `_.matchesProperty` callback shorthand_.pluck(_.reject(users, 'active', false), 'user');// → ['fred']// using the `_.property` callback shorthand_.pluck(_.reject(users, 'active'), 'user');// → ['barney']
```

* * *

</div>

<div>

### <a id="sample"></a>`_.<span class="me1">sample</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>n<span class="br0">]</span><span class="br0">)</span>`

[#](#sample) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7085 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sample "See the npm package")

Gets a random element or `n` random elements from a collection.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to sample.
2.  `<span class="br0">[</span>n<span class="br0">]</span>` _(number)_: The number of elements to sample.

#### Returns

_(*)_: Returns the random sample(s).

#### Example

```
_.sample([1, 2, 3, 4]);// → 2_.sample([1, 2, 3, 4], 2);// → [3, 1]
```

* * *

</div>

<div>

### <a id="shuffle"></a>`_.<span class="me1">shuffle</span><span class="br0">(</span>collection<span class="br0">)</span>`

[#](#shuffle) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7122 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.shuffle "See the npm package")

Creates an array of shuffled values, using a version of the [Fisher-Yates shuffle](https://en.wikipedia.org/wiki/Fisher-Yates_shuffle).

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to shuffle.

#### Returns

_(Array)_: Returns the new shuffled array.

#### Example

```
_.shuffle([1, 2, 3, 4]);// → [4, 1, 3, 2]
```

* * *

</div>

<div>

### <a id="size"></a>`_.<span class="me1">size</span><span class="br0">(</span>collection<span class="br0">)</span>`

[#](#size) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7146 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.size "See the npm package")

Gets the size of `collection` by returning its length for array-like values or the number of own enumerable properties for objects.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to inspect.

#### Returns

_(number)_: Returns the size of `collection`.

#### Example

```
_.size([1, 2, 3]);// → 3_.size({ 'a': 1, 'b': 2 });// → 2_.size('pebbles');// → 7
```

* * *

</div>

<div>

### <a id="some"></a>`_.<span class="me1">some</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#some) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7200 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.some "See the npm package")

Checks if `predicate` returns truthy for **any** element of `collection`. The function returns as soon as it finds a passing value and does not iterate over the entire collection. The predicate is bound to `thisArg` and invoked with three arguments: (value, index|key, collection).

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Aliases

__.any_

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if any element passes the predicate check, else `<span class="kw2">false</span>`.

#### Example

```
_.some([null, 0, 'yes', false], Boolean);// → truevar users = [  { 'user': 'barney', 'active': true },  { 'user': 'fred',   'active': false }];// using the `_.matches` callback shorthand_.some(users, { 'user': 'barney', 'active': false });// → false// using the `_.matchesProperty` callback shorthand_.some(users, 'active', false);// → true// using the `_.property` callback shorthand_.some(users, 'active');// → true
```

* * *

</div>

<div>

### <a id="sortBy"></a>`_.<span class="me1">sortBy</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#sortBy) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7259 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sortby "See the npm package")

Creates an array of elements, sorted in ascending order by the results of running each element in a collection through `iteratee`. This method performs a stable sort, that is, it preserves the original sort order of equal elements. The `iteratee` is bound to `thisArg` and invoked with three arguments:
(value, index|key, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Array)_: Returns the new sorted array.

#### Example

```
_.sortBy([1, 2, 3], function(n) {  return Math.sin(n);});// → [3, 1, 2]_.sortBy([1, 2, 3], function(n) {  return this.sin(n);}, Math);// → [3, 1, 2]var users = [  { 'user': 'fred' },  { 'user': 'pebbles' },  { 'user': 'barney' }];// using the `_.property` callback shorthand_.pluck(_.sortBy(users, 'user'), 'user');// → ['barney', 'fred', 'pebbles']
```

* * *

</div>

<div>

### <a id="sortByAll"></a>`_.<span class="me1">sortByAll</span><span class="br0">(</span>collection<span class="sy0">,</span> iteratees<span class="br0">)</span>`

[#](#sortByAll) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7310 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sortbyall "See the npm package")

This method is like [`_.<span class="me1">sortBy</span>`](#sortBy) except that it can sort by multiple iteratees or property names.

If a property name is provided for an iteratee the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If an object is provided for an iteratee the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `iteratees` _(…(Function|Function[]|Object|Object[]|string|string[])_: The iteratees to sort by, specified as individual values or arrays of values.

#### Returns

_(Array)_: Returns the new sorted array.

#### Example

```
var users = [  { 'user': 'fred',   'age': 48 },  { 'user': 'barney', 'age': 36 },  { 'user': 'fred',   'age': 42 },  { 'user': 'barney', 'age': 34 }];_.map(_.sortByAll(users, ['user', 'age']), _.values);// → [['barney', 34], ['barney', 36], ['fred', 42], ['fred', 48]]_.map(_.sortByAll(users, 'user', function(chr) {  return Math.floor(chr.age / 10);}), _.values);// → [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 42]]
```

* * *

</div>

<div>

### <a id="sortByOrder"></a>`_.<span class="me1">sortByOrder</span><span class="br0">(</span>collection<span class="sy0">,</span> iteratees<span class="sy0">,</span> <span class="br0">[</span>orders<span class="br0">]</span><span class="br0">)</span>`

[#](#sortByOrder) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7355 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sortbyorder "See the npm package")

This method is like [`_.<span class="me1">sortByAll</span>`](#sortByAll) except that it allows specifying the sort orders of the iteratees to sort by. If `orders` is unspecified, all values are sorted in ascending order. Otherwise, a value is sorted in ascending order if its corresponding order is "asc", and descending if "desc".

If a property name is provided for an iteratee the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If an object is provided for an iteratee the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `iteratees` _(Function[]|Object[]|string[])_: The iteratees to sort by.
3.  `<span class="br0">[</span>orders<span class="br0">]</span>` _(string[])_: The sort orders of `iteratees`.

#### Returns

_(Array)_: Returns the new sorted array.

#### Example

```
var users = [  { 'user': 'fred',   'age': 48 },  { 'user': 'barney', 'age': 34 },  { 'user': 'fred',   'age': 42 },  { 'user': 'barney', 'age': 36 }];// sort by `user` in ascending order and by `age` in descending order_.map(_.sortByOrder(users, ['user', 'age'], ['asc', 'desc']), _.values);// → [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 42]]
```

* * *

</div>

<div>

### <a id="where"></a>`_.<span class="me1">where</span><span class="br0">(</span>collection<span class="sy0">,</span> source<span class="br0">)</span>`

[#](#where) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7400 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.where "See the npm package")

Performs a deep comparison between each element in `collection` and the source object, returning an array of all elements that have equivalent property values.

**Note:** This method supports comparing arrays, booleans, `Date` objects, numbers, `Object` objects, regexes, and strings. Objects are compared by their own, not inherited, enumerable properties. For comparing a single own or inherited property value see [`_.<span class="me1">matchesProperty</span>`](#matchesProperty).

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to search.
2.  `source` _(Object)_: The object of property values to match.

#### Returns

_(Array)_: Returns the new filtered array.

#### Example

```
var users = [  { 'user': 'barney', 'age': 36, 'active': false, 'pets': ['hoppy'] },  { 'user': 'fred',   'age': 40, 'active': true, 'pets': ['baby puss', 'dino'] }];_.pluck(_.where(users, { 'age': 36, 'active': false }), 'user');// → ['barney']_.pluck(_.where(users, { 'pets': ['dino'] }), 'user');// → ['fred']
```

* * *

</div>

</div>

<div>

## `“Date” Methods`

<div>

### <a id="now"></a>`_.<span class="me1">now</span>`

[#](#now) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7420 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.now "See the npm package")

Gets the number of milliseconds that have elapsed since the Unix epoch (1 January 1970 00:00:00 UTC).

#### Example

```
_.defer(function(stamp) {  console.log(_.now() - stamp);}, _.now());// → logs the number of milliseconds it took for the deferred function to be invoked
```

* * *

</div>

</div>

<div>

## `“<span class="kw2">Function</span>” Methods`

<div>

### <a id="after"></a>`_.<span class="me1">after</span><span class="br0">(</span>n<span class="sy0">,</span> func<span class="br0">)</span>`

[#](#after) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7449 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.after "See the npm package")

The opposite of [`_.<span class="me1">before</span>`](#before); this method creates a function that invokes `func` once it’s called `n` or more times.

#### Arguments

1.  `n` _(number)_: The number of calls before `func` is invoked.
2.  `func` _(Function)_: The function to restrict.

#### Returns

_(Function)_: Returns the new restricted function.

#### Example

```
var saves = ['profile', 'settings'];var done = _.after(saves.length, function() {  console.log('done saving!');});_.forEach(saves, function(type) {  asyncSave({ 'type': type, 'complete': done });});// → logs 'done saving!' after the two async saves have completed
```

* * *

</div>

<div>

### <a id="ary"></a>`_.<span class="me1">ary</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>n<span class="sy0">=</span>func.<span class="me1">length</span><span class="br0">]</span><span class="br0">)</span>`

[#](#ary) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7483 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.ary "See the npm package")

Creates a function that accepts up to `n` arguments ignoring any additional arguments.

#### Arguments

1.  `func` _(Function)_: The function to cap arguments for.
2.  `<span class="br0">[</span>n<span class="sy0">=</span>func.<span class="me1">length</span><span class="br0">]</span>` _(number)_: The arity cap.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
_.map(['6', '8', '10'], _.ary(parseInt, 1));// → [6, 8, 10]
```

* * *

</div>

<div>

### <a id="before"></a>`_.<span class="me1">before</span><span class="br0">(</span>n<span class="sy0">,</span> func<span class="br0">)</span>`

[#](#before) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7507 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.before "See the npm package")

Creates a function that invokes `func`, with the `<span class="kw1">this</span>` binding and arguments of the created function, while it’s called less than `n` times. Subsequent calls to the created function return the result of the last `func` invocation.

#### Arguments

1.  `n` _(number)_: The number of calls at which `func` is no longer invoked.
2.  `func` _(Function)_: The function to restrict.

#### Returns

_(Function)_: Returns the new restricted function.

#### Example

```
jQuery('#add').on('click', _.before(5, addContactToList));// → allows adding up to 4 contacts to the list
```

* * *

</div>

<div>

### <a id="bind"></a>`_.<span class="me1">bind</span><span class="br0">(</span>func<span class="sy0">,</span> thisArg<span class="sy0">,</span> <span class="br0">[</span>partials<span class="br0">]</span><span class="br0">)</span>`

[#](#bind) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7564 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.bind "See the npm package")

Creates a function that invokes `func` with the `<span class="kw1">this</span>` binding of `thisArg` and prepends any additional [`_.<span class="me1">bind</span>`](#bind) arguments to those provided to the bound function.

The `_.<span class="me1">bind</span>.<span class="me1">placeholder</span>` value, which defaults to `_` in monolithic builds, may be used as a placeholder for partially applied arguments.

**Note:** Unlike native `<span class="kw2">Function</span>#<span class="me1">bind</span>` this method does not set the "length" property of bound functions.

#### Arguments

1.  `func` _(Function)_: The function to bind.
2.  `thisArg` _(*)_: The `<span class="kw1">this</span>` binding of `func`.
3.  `<span class="br0">[</span>partials<span class="br0">]</span>` _(…*)_: The arguments to be partially applied.

#### Returns

_(Function)_: Returns the new bound function.

#### Example

```
var greet = function(greeting, punctuation) {  return greeting + ' ' + this.user + punctuation;};var object = { 'user': 'fred' };var bound = _.bind(greet, object, 'hi');bound('!');// → 'hi fred!'// using placeholdersvar bound = _.bind(greet, object, _, '!');bound('hi');// → 'hi fred!'
```

* * *

</div>

<div>

### <a id="bindAll"></a>`_.<span class="me1">bindAll</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>methodNames<span class="br0">]</span><span class="br0">)</span>`

[#](#bindAll) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7601 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.bindall "See the npm package")

Binds methods of an object to the object itself, overwriting the existing method. Method names may be specified as individual arguments or as arrays of method names. If no method names are provided all enumerable function properties, own and inherited, of `object` are bound.

**Note:** This method does not set the "length" property of bound functions.

#### Arguments

1.  `object` _(Object)_: The object to bind and assign the bound methods to.
2.  `<span class="br0">[</span>methodNames<span class="br0">]</span>` _(…(string|string[])_: The object method names to bind, specified as individual method names or arrays of method names.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
var view = {  'label': 'docs',  'onClick': function() {    console.log('clicked ' + this.label);  }};_.bindAll(view);jQuery('#docs').on('click', view.onClick);// → logs 'clicked docs' when the element is clicked
```

* * *

</div>

<div>

### <a id="bindKey"></a>`_.<span class="me1">bindKey</span><span class="br0">(</span>object<span class="sy0">,</span> key<span class="sy0">,</span> <span class="br0">[</span>partials<span class="br0">]</span><span class="br0">)</span>`

[#](#bindKey) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7658 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.bindkey "See the npm package")

Creates a function that invokes the method at `object<span class="br0">[</span>key<span class="br0">]</span>` and prepends any additional [`_.<span class="me1">bindKey</span>`](#bindKey) arguments to those provided to the bound function.

This method differs from [`_.<span class="me1">bind</span>`](#bind) by allowing bound functions to reference methods that may be redefined or don’t yet exist. See [Peter Michaux’s article](http://peter.michaux.ca/articles/lazy-function-definition-pattern) for more details.

The `_.<span class="me1">bindKey</span>.<span class="me1">placeholder</span>` value, which defaults to `_` in monolithic builds, may be used as a placeholder for partially applied arguments.

#### Arguments

1.  `object` _(Object)_: The object the method belongs to.
2.  `key` _(string)_: The key of the method.
3.  `<span class="br0">[</span>partials<span class="br0">]</span>` _(…*)_: The arguments to be partially applied.

#### Returns

_(Function)_: Returns the new bound function.

#### Example

```
var object = {  'user': 'fred',  'greet': function(greeting, punctuation) {    return greeting + ' ' + this.user + punctuation;  }};var bound = _.bindKey(object, 'greet', 'hi');bound('!');// → 'hi fred!'object.greet = function(greeting, punctuation) {  return greeting + 'ya ' + this.user + punctuation;};bound('!');// → 'hiya fred!'// using placeholdersvar bound = _.bindKey(object, 'greet', _, '!');bound('hi');// → 'hiya fred!'
```

* * *

</div>

<div>

### <a id="curry"></a>`_.<span class="me1">curry</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>arity<span class="sy0">=</span>func.<span class="me1">length</span><span class="br0">]</span><span class="br0">)</span>`

[#](#curry) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7707 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.curry "See the npm package")

Creates a function that accepts one or more arguments of `func` that when called either invokes `func` returning its result, if all `func` arguments have been provided, or returns a function that accepts one or more of the remaining `func` arguments, and so on. The arity of `func` may be specified if `func.<span class="me1">length</span>` is not sufficient.

The `_.<span class="me1">curry</span>.<span class="me1">placeholder</span>` value, which defaults to `_` in monolithic builds, may be used as a placeholder for provided arguments.

**Note:** This method does not set the "length" property of curried functions.

#### Arguments

1.  `func` _(Function)_: The function to curry.
2.  `<span class="br0">[</span>arity<span class="sy0">=</span>func.<span class="me1">length</span><span class="br0">]</span>` _(number)_: The arity of `func`.

#### Returns

_(Function)_: Returns the new curried function.

#### Example

```
var abc = function(a, b, c) {  return [a, b, c];};var curried = _.curry(abc);curried(1)(2)(3);// → [1, 2, 3]curried(1, 2)(3);// → [1, 2, 3]curried(1, 2, 3);// → [1, 2, 3]// using placeholderscurried(1)(_, 3)(2);// → [1, 2, 3]
```

* * *

</div>

<div>

### <a id="curryRight"></a>`_.<span class="me1">curryRight</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>arity<span class="sy0">=</span>func.<span class="me1">length</span><span class="br0">]</span><span class="br0">)</span>`

[#](#curryRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7746 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.curryright "See the npm package")

This method is like [`_.<span class="me1">curry</span>`](#curry) except that arguments are applied to `func` in the manner of [`_.<span class="me1">partialRight</span>`](#partialRight) instead of [`_.<span class="me1">partial</span>`](#partial).

The `_.<span class="me1">curryRight</span>.<span class="me1">placeholder</span>` value, which defaults to `_` in monolithic builds, may be used as a placeholder for provided arguments.

**Note:** This method does not set the "length" property of curried functions.

#### Arguments

1.  `func` _(Function)_: The function to curry.
2.  `<span class="br0">[</span>arity<span class="sy0">=</span>func.<span class="me1">length</span><span class="br0">]</span>` _(number)_: The arity of `func`.

#### Returns

_(Function)_: Returns the new curried function.

#### Example

```
var abc = function(a, b, c) {  return [a, b, c];};var curried = _.curryRight(abc);curried(3)(2)(1);// → [1, 2, 3]curried(2, 3)(1);// → [1, 2, 3]curried(1, 2, 3);// → [1, 2, 3]// using placeholderscurried(3)(1, _)(2);// → [1, 2, 3]
```

* * *

</div>

<div>

### <a id="debounce"></a>`_.<span class="me1">debounce</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>wait<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>options<span class="br0">]</span><span class="br0">)</span>`

[#](#debounce) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7811 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.debounce "See the npm package")

Creates a debounced function that delays invoking `func` until after `wait` milliseconds have elapsed since the last time the debounced function was invoked. The debounced function comes with a `cancel` method to cancel delayed invocations. Provide an options object to indicate that `func` should be invoked on the leading and/or trailing edge of the `wait` timeout. Subsequent calls to the debounced function return the result of the last `func` invocation.

**Note:** If `leading` and `trailing` options are `<span class="kw2">true</span>`, `func` is invoked on the trailing edge of the timeout only if the the debounced function is invoked more than once during the `wait` timeout.

See [David Corbacho’s article](http://drupalmotion.com/article/debounce-and-throttle-visual-explanation) for details over the differences between [`_.<span class="me1">debounce</span>`](#debounce) and [`_.<span class="me1">throttle</span>`](#throttle).

#### Arguments

1.  `func` _(Function)_: The function to debounce.
2.  `<span class="br0">[</span>wait<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The number of milliseconds to delay.
3.  `<span class="br0">[</span>options<span class="br0">]</span>` _(Object)_: The options object.
4.  `<span class="br0">[</span>options.<span class="me1">leading</span><span class="sy0">=</span><span class="kw2">false</span><span class="br0">]</span>` _(boolean)_: Specify invoking on the leading edge of the timeout.
5.  `<span class="br0">[</span>options.<span class="me1">maxWait</span><span class="br0">]</span>` _(number)_: The maximum time `func` is allowed to be delayed before it’s invoked.
6.  `<span class="br0">[</span>options.<span class="me1">trailing</span><span class="sy0">=</span><span class="kw2">true</span><span class="br0">]</span>` _(boolean)_: Specify invoking on the trailing edge of the timeout.

#### Returns

_(Function)_: Returns the new debounced function.

#### Example

```
// avoid costly calculations while the window size is in fluxjQuery(window).on('resize', _.debounce(calculateLayout, 150));// invoke `sendMail` when the click event is fired, debouncing subsequent callsjQuery('#postbox').on('click', _.debounce(sendMail, 300, {  'leading': true,  'trailing': false}));// ensure `batchLog` is invoked once after 1 second of debounced callsvar source = new EventSource('/stream');jQuery(source).on('message', _.debounce(batchLog, 250, {  'maxWait': 1000}));// cancel a debounced callvar todoChanges = _.debounce(batchLog, 1000);Object.observe(models.todo, todoChanges);Object.observe(models, function(changes) {  if (_.find(changes, { 'user': 'todo', 'type': 'delete'})) {    todoChanges.cancel();  }}, ['delete']);// …at some point `models.todo` is changedmodels.todo.completed = true;// …before 1 second has passed `models.todo` is deleted// which cancels the debounced `todoChanges` calldelete models.todo;
```

* * *

</div>

<div>

### <a id="defer"></a>`_.<span class="me1">defer</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>args<span class="br0">]</span><span class="br0">)</span>`

[#](#defer) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7936 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.defer "See the npm package")

Defers invoking the `func` until the current call stack has cleared. Any additional arguments are provided to `func` when it’s invoked.

#### Arguments

1.  `func` _(Function)_: The function to defer.
2.  `<span class="br0">[</span>args<span class="br0">]</span>` _(…*)_: The arguments to invoke the function with.

#### Returns

_(number)_: Returns the timer id.

#### Example

```
_.defer(function(text) {  console.log(text);}, 'deferred');// logs 'deferred' after one or more milliseconds
```

* * *

</div>

<div>

### <a id="delay"></a>`_.<span class="me1">delay</span><span class="br0">(</span>func<span class="sy0">,</span> wait<span class="sy0">,</span> <span class="br0">[</span>args<span class="br0">]</span><span class="br0">)</span>`

[#](#delay) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7958 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.delay "See the npm package")

Invokes `func` after `wait` milliseconds. Any additional arguments are provided to `func` when it’s invoked.

#### Arguments

1.  `func` _(Function)_: The function to delay.
2.  `wait` _(number)_: The number of milliseconds to delay invocation.
3.  `<span class="br0">[</span>args<span class="br0">]</span>` _(…*)_: The arguments to invoke the function with.

#### Returns

_(number)_: Returns the timer id.

#### Example

```
_.delay(function(text) {  console.log(text);}, 1000, 'later');// → logs 'later' after one second
```

* * *

</div>

<div>

### <a id="flow"></a>`_.<span class="me1">flow</span><span class="br0">(</span><span class="br0">[</span>funcs<span class="br0">]</span><span class="br0">)</span>`

[#](#flow) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L7982 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.flow "See the npm package")

Creates a function that returns the result of invoking the provided functions with the `<span class="kw1">this</span>` binding of the created function, where each successive invocation is supplied the return value of the previous.

#### Arguments

1.  `<span class="br0">[</span>funcs<span class="br0">]</span>` _(…Function)_: Functions to invoke.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
function square(n) {  return n * n;}var addSquare = _.flow(_.add, square);addSquare(1, 2);// → 9
```

* * *

</div>

<div>

### <a id="flowRight"></a>`_.<span class="me1">flowRight</span><span class="br0">(</span><span class="br0">[</span>funcs<span class="br0">]</span><span class="br0">)</span>`

[#](#flowRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8004 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.flowright "See the npm package")

This method is like [`_.<span class="me1">flow</span>`](#flow) except that it creates a function that invokes the provided functions from right to left.

#### Aliases

__.backflow, _.compose_

#### Arguments

1.  `<span class="br0">[</span>funcs<span class="br0">]</span>` _(…Function)_: Functions to invoke.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
function square(n) {  return n * n;}var addSquare = _.flowRight(square, _.add);addSquare(1, 2);// → 9
```

* * *

</div>

<div>

### <a id="memoize"></a>`_.<span class="me1">memoize</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>resolver<span class="br0">]</span><span class="br0">)</span>`

[#](#memoize) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8057 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.memoize "See the npm package")

Creates a function that memoizes the result of `func`. If `resolver` is provided it determines the cache key for storing the result based on the arguments provided to the memoized function. By default, the first argument provided to the memoized function is coerced to a string and used as the cache key. The `func` is invoked with the `<span class="kw1">this</span>` binding of the memoized function.

**Note:** The cache is exposed as the `cache` property on the memoized function. Its creation may be customized by replacing the `_.<span class="me1">memoize</span>.<span class="me1">Cache</span>` constructor with one whose instances implement the [`Map`](http://ecma-international.org/ecma-262/6.0/#sec-properties-of-the-map-prototype-object) method interface of `get`, `has`, and `set`.

#### Arguments

1.  `func` _(Function)_: The function to have its output memoized.
2.  `<span class="br0">[</span>resolver<span class="br0">]</span>` _(Function)_: The function to resolve the cache key.

#### Returns

_(Function)_: Returns the new memoizing function.

#### Example

```
var upperCase = _.memoize(function(string) {  return string.toUpperCase();});upperCase('fred');// → 'FRED'// modifying the result cacheupperCase.cache.set('fred', 'BARNEY');upperCase('fred');// → 'BARNEY'// replacing `_.memoize.Cache`var object = { 'user': 'fred' };var other = { 'user': 'barney' };var identity = _.memoize(_.identity);identity(object);// → { 'user': 'fred' }identity(other);// → { 'user': 'fred' }_.memoize.Cache = WeakMap;var identity = _.memoize(_.identity);identity(object);// → { 'user': 'fred' }identity(other);// → { 'user': 'barney' }
```

* * *

</div>

<div>

### <a id="modArgs"></a>`_.<span class="me1">modArgs</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>transforms<span class="br0">]</span><span class="br0">)</span>`

[#](#modArgs) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8108 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.modargs "See the npm package")

Creates a function that runs each argument through a corresponding transform function.

#### Arguments

1.  `func` _(Function)_: The function to wrap.
2.  `<span class="br0">[</span>transforms<span class="br0">]</span>` _(…(Function|Function[])_: The functions to transform arguments, specified as individual functions or arrays of functions.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
function doubled(n) {  return n * 2;}function square(n) {  return n * n;}var modded = _.modArgs(function(x, y) {  return [x, y];}, square, doubled);modded(1, 2);// → [1, 4]modded(5, 10);// → [25, 20]
```

* * *

</div>

<div>

### <a id="negate"></a>`_.<span class="me1">negate</span><span class="br0">(</span>predicate<span class="br0">)</span>`

[#](#negate) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8142 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.negate "See the npm package")

Creates a function that negates the result of the predicate `func`. The `func` predicate is invoked with the `<span class="kw1">this</span>` binding and arguments of the created function.

#### Arguments

1.  `predicate` _(Function)_: The predicate to negate.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
function isEven(n) {  return n % 2 == 0;}_.filter([1, 2, 3, 4, 5, 6], _.negate(isEven));// → [1, 3, 5]
```

* * *

</div>

<div>

### <a id="once"></a>`_.<span class="me1">once</span><span class="br0">(</span>func<span class="br0">)</span>`

[#](#once) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8168 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.once "See the npm package")

Creates a function that is restricted to invoking `func` once. Repeat calls to the function return the value of the first call. The `func` is invoked with the `<span class="kw1">this</span>` binding and arguments of the created function.

#### Arguments

1.  `func` _(Function)_: The function to restrict.

#### Returns

_(Function)_: Returns the new restricted function.

#### Example

```
var initialize = _.once(createApplication);initialize();initialize();// `initialize` invokes `createApplication` once
```

* * *

</div>

<div>

### <a id="partial"></a>`_.<span class="me1">partial</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>partials<span class="br0">]</span><span class="br0">)</span>`

[#](#partial) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8204 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.partial "See the npm package")

Creates a function that invokes `func` with `partial` arguments prepended to those provided to the new function. This method is like [`_.<span class="me1">bind</span>`](#bind) except it does **not** alter the `<span class="kw1">this</span>` binding.

The `_.<span class="me1">partial</span>.<span class="me1">placeholder</span>` value, which defaults to `_` in monolithic builds, may be used as a placeholder for partially applied arguments.

**Note:** This method does not set the "length" property of partially applied functions.

#### Arguments

1.  `func` _(Function)_: The function to partially apply arguments to.
2.  `<span class="br0">[</span>partials<span class="br0">]</span>` _(…*)_: The arguments to be partially applied.

#### Returns

_(Function)_: Returns the new partially applied function.

#### Example

```
var greet = function(greeting, name) {  return greeting + ' ' + name;};var sayHelloTo = _.partial(greet, 'hello');sayHelloTo('fred');// → 'hello fred'// using placeholdersvar greetFred = _.partial(greet, _, 'fred');greetFred('hi');// → 'hi fred'
```

* * *

</div>

<div>

### <a id="partialRight"></a>`_.<span class="me1">partialRight</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>partials<span class="br0">]</span><span class="br0">)</span>`

[#](#partialRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8237 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.partialright "See the npm package")

This method is like [`_.<span class="me1">partial</span>`](#partial) except that partially applied arguments are appended to those provided to the new function.

The `_.<span class="me1">partialRight</span>.<span class="me1">placeholder</span>` value, which defaults to `_` in monolithic builds, may be used as a placeholder for partially applied arguments.

**Note:** This method does not set the "length" property of partially applied functions.

#### Arguments

1.  `func` _(Function)_: The function to partially apply arguments to.
2.  `<span class="br0">[</span>partials<span class="br0">]</span>` _(…*)_: The arguments to be partially applied.

#### Returns

_(Function)_: Returns the new partially applied function.

#### Example

```
var greet = function(greeting, name) {  return greeting + ' ' + name;};var greetFred = _.partialRight(greet, 'fred');greetFred('hi');// → 'hi fred'// using placeholdersvar sayHelloTo = _.partialRight(greet, 'hello', _);sayHelloTo('fred');// → 'hello fred'
```

* * *

</div>

<div>

### <a id="rearg"></a>`_.<span class="me1">rearg</span><span class="br0">(</span>func<span class="sy0">,</span> indexes<span class="br0">)</span>`

[#](#rearg) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8267 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.rearg "See the npm package")

Creates a function that invokes `func` with arguments arranged according to the specified indexes where the argument value at the first index is provided as the first argument, the argument value at the second index is provided as the second argument, and so on.

#### Arguments

1.  `func` _(Function)_: The function to rearrange arguments for.
2.  `indexes` _(…(number|number[])_: The arranged argument indexes, specified as individual indexes or arrays of indexes.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
var rearged = _.rearg(function(a, b, c) {  return [a, b, c];}, 2, 0, 1);rearged('b', 'c', 'a')// → ['a', 'b', 'c']var map = _.rearg(_.map, [1, 0]);map(function(n) {  return n * 3;}, [1, 2, 3]);// → [3, 6, 9]
```

* * *

</div>

<div>

### <a id="restParam"></a>`_.<span class="me1">restParam</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>start<span class="sy0">=</span>func.<span class="me1">length</span><span class="sy0">-</span><span class="nu0">1</span><span class="br0">]</span><span class="br0">)</span>`

[#](#restParam) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8293 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.restparam "See the npm package")

Creates a function that invokes `func` with the `<span class="kw1">this</span>` binding of the created function and arguments from `start` and beyond provided as an array.

**Note:** This method is based on the [rest parameter](https://developer.mozilla.org/Web/JavaScript/Reference/Functions/rest_parameters).

#### Arguments

1.  `func` _(Function)_: The function to apply a rest parameter to.
2.  `<span class="br0">[</span>start<span class="sy0">=</span>func.<span class="me1">length</span><span class="sy0">-</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The start position of the rest parameter.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
var say = _.restParam(function(what, names) {  return what + ' ' + _.initial(names).join(', ') +    (_.size(names) > 1 ? ', & ' : '') + _.last(names);});say('hello', 'fred', 'barney', 'pebbles');// → 'hello fred, barney, & pebbles'
```

* * *

</div>

<div>

### <a id="spread"></a>`_.<span class="me1">spread</span><span class="br0">(</span>func<span class="br0">)</span>`

[#](#spread) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8353 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.spread "See the npm package")

Creates a function that invokes `func` with the `<span class="kw1">this</span>` binding of the created function and an array of arguments much like [`<span class="kw2">Function</span>#<span class="me1">apply</span>`](https://es5.github.io/#x15.3.4.3).

**Note:** This method is based on the [spread operator](https://developer.mozilla.org/Web/JavaScript/Reference/Operators/Spread_operator).

#### Arguments

1.  `func` _(Function)_: The function to spread arguments over.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
var say = _.spread(function(who, what) {  return who + ' says ' + what;});say(['fred', 'hello']);// → 'fred says hello'// with a Promisevar numbers = Promise.all([  Promise.resolve(40),  Promise.resolve(36)]);numbers.then(_.spread(function(x, y) {  return x + y;}));// → a Promise of 76
```

* * *

</div>

<div>

### <a id="throttle"></a>`_.<span class="me1">throttle</span><span class="br0">(</span>func<span class="sy0">,</span> <span class="br0">[</span>wait<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>options<span class="br0">]</span><span class="br0">)</span>`

[#](#throttle) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8401 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.throttle "See the npm package")

Creates a throttled function that only invokes `func` at most once per every `wait` milliseconds. The throttled function comes with a `cancel` method to cancel delayed invocations. Provide an options object to indicate that `func` should be invoked on the leading and/or trailing edge of the `wait` timeout. Subsequent calls to the throttled function return the result of the last `func` call.

**Note:** If `leading` and `trailing` options are `<span class="kw2">true</span>`, `func` is invoked on the trailing edge of the timeout only if the the throttled function is invoked more than once during the `wait` timeout.

See [David Corbacho’s article](http://drupalmotion.com/article/debounce-and-throttle-visual-explanation) for details over the differences between [`_.<span class="me1">throttle</span>`](#throttle) and [`_.<span class="me1">debounce</span>`](#debounce).

#### Arguments

1.  `func` _(Function)_: The function to throttle.
2.  `<span class="br0">[</span>wait<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The number of milliseconds to throttle invocations to.
3.  `<span class="br0">[</span>options<span class="br0">]</span>` _(Object)_: The options object.
4.  `<span class="br0">[</span>options.<span class="me1">leading</span><span class="sy0">=</span><span class="kw2">true</span><span class="br0">]</span>` _(boolean)_: Specify invoking on the leading edge of the timeout.
5.  `<span class="br0">[</span>options.<span class="me1">trailing</span><span class="sy0">=</span><span class="kw2">true</span><span class="br0">]</span>` _(boolean)_: Specify invoking on the trailing edge of the timeout.

#### Returns

_(Function)_: Returns the new throttled function.

#### Example

```
// avoid excessively updating the position while scrollingjQuery(window).on('scroll', _.throttle(updatePosition, 100));// invoke `renewToken` when the click event is fired, but not more than once every 5 minutesjQuery('.interactive').on('click', _.throttle(renewToken, 300000, {  'trailing': false}));// cancel a trailing throttled calljQuery(window).on('popstate', throttled.cancel);
```

* * *

</div>

<div>

### <a id="wrap"></a>`_.<span class="me1">wrap</span><span class="br0">(</span>value<span class="sy0">,</span> wrapper<span class="br0">)</span>`

[#](#wrap) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8438 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.wrap "See the npm package")

Creates a function that provides `value` to the wrapper function as its first argument. Any additional arguments provided to the function are appended to those provided to the wrapper function. The wrapper is invoked with the `<span class="kw1">this</span>` binding of the created function.

#### Arguments

1.  `value` _(*)_: The value to wrap.
2.  `wrapper` _(Function)_: The wrapper function.

#### Returns

_(Function)_: Returns the new function.

#### Example

```
var p = _.wrap(_.escape, function(func, text) {  return '<p>' + func(text) + '<p>';});p('fred, barney, & pebbles');// → '<p>fred, barney, &amp; pebbles<p>'
```

* * *

</div>

</div>

<div>

## `“Lang” Methods`

<div>

### <a id="clone"></a>`_.<span class="me1">clone</span><span class="br0">(</span>value<span class="sy0">,</span> <span class="br0">[</span>isDeep<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>customizer<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#clone) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8496 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.clone "See the npm package")

Creates a clone of `value`. If `isDeep` is `<span class="kw2">true</span>` nested objects are cloned, otherwise they are assigned by reference. If `customizer` is provided it’s invoked to produce the cloned values. If `customizer` returns `undefined` cloning is handled by the method instead. The `customizer` is bound to `thisArg` and invoked with up to three argument; (value [, index|key, object]).

**Note:** This method is loosely based on the [structured clone algorithm](http://www.w3.org/TR/html5/infrastructure.html#internal-structured-cloning-algorithm). The enumerable properties of `arguments` objects and objects created by constructors other than `Object` are cloned to plain `Object` objects. An empty object is returned for uncloneable values such as functions, DOM nodes, Maps, Sets, and WeakMaps.

#### Arguments

1.  `value` _(*)_: The value to clone.
2.  `<span class="br0">[</span>isDeep<span class="br0">]</span>` _(boolean)_: Specify a deep clone.
3.  `<span class="br0">[</span>customizer<span class="br0">]</span>` _(Function)_: The function to customize cloning values.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `customizer`.

#### Returns

_(*)_: Returns the cloned value.

#### Example

```
var users = [  { 'user': 'barney' },  { 'user': 'fred' }];var shallow = _.clone(users);shallow[0] === users[0];// → truevar deep = _.clone(users, true);deep[0] === users[0];// → false// using a customizer callbackvar el = _.clone(document.body, function(value) {  if (_.isElement(value)) {    return value.cloneNode(false);  }});el === document.body// → falseel.nodeName// → BODYel.childNodes.length;// → 0
```

* * *

</div>

<div>

### <a id="cloneDeep"></a>`_.<span class="me1">cloneDeep</span><span class="br0">(</span>value<span class="sy0">,</span> <span class="br0">[</span>customizer<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#cloneDeep) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8555 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.clonedeep "See the npm package")

Creates a deep clone of `value`. If `customizer` is provided it’s invoked to produce the cloned values. If `customizer` returns `undefined` cloning is handled by the method instead. The `customizer` is bound to `thisArg` and invoked with up to three argument; (value [, index|key, object]).

**Note:** This method is loosely based on the [structured clone algorithm](http://www.w3.org/TR/html5/infrastructure.html#internal-structured-cloning-algorithm). The enumerable properties of `arguments` objects and objects created by constructors other than `Object` are cloned to plain `Object` objects. An empty object is returned for uncloneable values such as functions, DOM nodes, Maps, Sets, and WeakMaps.

#### Arguments

1.  `value` _(*)_: The value to deep clone.
2.  `<span class="br0">[</span>customizer<span class="br0">]</span>` _(Function)_: The function to customize cloning values.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `customizer`.

#### Returns

_(*)_: Returns the deep cloned value.

#### Example

```
var users = [  { 'user': 'barney' },  { 'user': 'fred' }];var deep = _.cloneDeep(users);deep[0] === users[0];// → false// using a customizer callbackvar el = _.cloneDeep(document.body, function(value) {  if (_.isElement(value)) {    return value.cloneNode(true);  }});el === document.body// → falseel.nodeName// → BODYel.childNodes.length;// → 20
```

* * *

</div>

<div>

### <a id="gt"></a>`_.<span class="me1">gt</span><span class="br0">(</span>value<span class="sy0">,</span> other<span class="br0">)</span>`

[#](#gt) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8581 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.gt "See the npm package")

Checks if `value` is greater than `other`.

#### Arguments

1.  `value` _(*)_: The value to compare.
2.  `other` _(*)_: The other value to compare.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is greater than `other`, else `<span class="kw2">false</span>`.

#### Example

```
_.gt(3, 1);// → true_.gt(3, 3);// → false_.gt(1, 3);// → false
```

* * *

</div>

<div>

### <a id="gte"></a>`_.<span class="me1">gte</span><span class="br0">(</span>value<span class="sy0">,</span> other<span class="br0">)</span>`

[#](#gte) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8605 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.gte "See the npm package")

Checks if `value` is greater than or equal to `other`.

#### Arguments

1.  `value` _(*)_: The value to compare.
2.  `other` _(*)_: The other value to compare.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is greater than or equal to `other`, else `<span class="kw2">false</span>`.

#### Example

```
_.gte(3, 1);// → true_.gte(3, 3);// → true_.gte(1, 3);// → false
```

* * *

</div>

<div>

### <a id="isArguments"></a>`_.<span class="me1">isArguments</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isArguments) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8625 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isarguments "See the npm package")

Checks if `value` is classified as an `arguments` object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isArguments(function() { return arguments; }());// → true_.isArguments([1, 2, 3]);// → false
```

* * *

</div>

<div>

### <a id="isArray"></a>`_.<span class="me1">isArray</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isArray) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8646 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isarray "See the npm package")

Checks if `value` is classified as an `Array` object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isArray([1, 2, 3]);// → true_.isArray(function() { return arguments; }());// → false
```

* * *

</div>

<div>

### <a id="isBoolean"></a>`_.<span class="me1">isBoolean</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isBoolean) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8666 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isboolean "See the npm package")

Checks if `value` is classified as a boolean primitive or object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isBoolean(false);// → true_.isBoolean(null);// → false
```

* * *

</div>

<div>

### <a id="isDate"></a>`_.<span class="me1">isDate</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isDate) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8686 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isdate "See the npm package")

Checks if `value` is classified as a `Date` object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isDate(new Date);// → true_.isDate('Mon April 23 2012');// → false
```

* * *

</div>

<div>

### <a id="isElement"></a>`_.<span class="me1">isElement</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isElement) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8706 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.iselement "See the npm package")

Checks if `value` is a DOM element.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is a DOM element, else `<span class="kw2">false</span>`.

#### Example

```
_.isElement(document.body);// → true_.isElement('<body>');// → false
```

* * *

</div>

<div>

### <a id="isEmpty"></a>`_.<span class="me1">isEmpty</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isEmpty) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8737 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isempty "See the npm package")

Checks if `value` is empty. A value is considered empty unless it’s an `arguments` object, array, string, or jQuery-like collection with a length greater than `0` or an object with own enumerable properties.

#### Arguments

1.  `value` _(Array|Object|string)_: The value to inspect.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is empty, else `<span class="kw2">false</span>`.

#### Example

```
_.isEmpty(null);// → true_.isEmpty(true);// → true_.isEmpty(1);// → true_.isEmpty([1, 2, 3]);// → false_.isEmpty({ 'a': 1 });// → false
```

* * *

</div>

<div>

### <a id="isEqual"></a>`_.<span class="me1">isEqual</span><span class="br0">(</span>value<span class="sy0">,</span> other<span class="sy0">,</span> <span class="br0">[</span>customizer<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#isEqual) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8792 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isequal "See the npm package")

Performs a deep comparison between two values to determine if they are equivalent. If `customizer` is provided it’s invoked to compare values. If `customizer` returns `undefined` comparisons are handled by the method instead. The `customizer` is bound to `thisArg` and invoked with up to three arguments: (value, other [, index|key]).

**Note:** This method supports comparing arrays, booleans, `Date` objects, numbers, `Object` objects, regexes, and strings. Objects are compared by their own, not inherited, enumerable properties. Functions and DOM nodes are **not** supported. Provide a customizer function to extend support for comparing other values.

#### Aliases

__.eq_

#### Arguments

1.  `value` _(*)_: The value to compare.
2.  `other` _(*)_: The other value to compare.
3.  `<span class="br0">[</span>customizer<span class="br0">]</span>` _(Function)_: The function to customize value comparisons.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `customizer`.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if the values are equivalent, else `<span class="kw2">false</span>`.

#### Example

```
var object = { 'user': 'fred' };var other = { 'user': 'fred' };object == other;// → false_.isEqual(object, other);// → true// using a customizer callbackvar array = ['hello', 'goodbye'];var other = ['hi', 'goodbye'];_.isEqual(array, other, function(value, other) {  if (_.every([value, other], RegExp.prototype.test, /^h(?:i|ello)$/)) {    return true;  }});// → true
```

* * *

</div>

<div>

### <a id="isError"></a>`_.<span class="me1">isError</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isError) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8815 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.iserror "See the npm package")

Checks if `value` is an `Error`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, or `URIError` object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is an error object, else `<span class="kw2">false</span>`.

#### Example

```
_.isError(new Error);// → true_.isError(Error);// → false
```

* * *

</div>

<div>

### <a id="isFinite"></a>`_.<span class="me1">isFinite</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isFinite) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8846 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isfinite "See the npm package")

Checks if `value` is a finite primitive number.

**Note:** This method is based on [`Number.<span class="me1">isFinite</span>`](http://ecma-international.org/ecma-262/6.0/#sec-number.isfinite).

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is a finite number, else `<span class="kw2">false</span>`.

#### Example

```
_.isFinite(10);// → true_.isFinite('10');// → false_.isFinite(true);// → false_.isFinite(Object(10));// → false_.isFinite(Infinity);// → false
```

* * *

</div>

<div>

### <a id="isFunction"></a>`_.<span class="me1">isFunction</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isFunction) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8866 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isfunction "See the npm package")

Checks if `value` is classified as a `<span class="kw2">Function</span>` object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isFunction(_);// → true_.isFunction(/abc/);// → false
```

* * *

</div>

<div>

### <a id="isMatch"></a>`_.<span class="me1">isMatch</span><span class="br0">(</span>object<span class="sy0">,</span> source<span class="sy0">,</span> <span class="br0">[</span>customizer<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#isMatch) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8939 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.ismatch "See the npm package")

Performs a deep comparison between `object` and `source` to determine if `object` contains equivalent property values. If `customizer` is provided it’s invoked to compare values. If `customizer` returns `undefined` comparisons are handled by the method instead. The `customizer` is bound to `thisArg` and invoked with three arguments: (value, other, index|key).

**Note:** This method supports comparing properties of arrays, booleans, `Date` objects, numbers, `Object` objects, regexes, and strings. Functions and DOM nodes are **not** supported. Provide a customizer function to extend support for comparing other values.

#### Arguments

1.  `object` _(Object)_: The object to inspect.
2.  `source` _(Object)_: The object of property values to match.
3.  `<span class="br0">[</span>customizer<span class="br0">]</span>` _(Function)_: The function to customize value comparisons.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `customizer`.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `object` is a match, else `<span class="kw2">false</span>`.

#### Example

```
var object = { 'user': 'fred', 'age': 40 };_.isMatch(object, { 'age': 40 });// → true_.isMatch(object, { 'age': 36 });// → false// using a customizer callbackvar object = { 'greeting': 'hello' };var source = { 'greeting': 'hi' };_.isMatch(object, source, function(value, other) {  return _.every([value, other], RegExp.prototype.test, /^h(?:i|ello)$/) || undefined;});// → true
```

* * *

</div>

<div>

### <a id="isNaN"></a>`_.<span class="me1">isNaN</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isNaN) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8969 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isnan "See the npm package")

Checks if `value` is `NaN`.

**Note:** This method is not the same as [`isNaN`](https://es5.github.io/#x15.1.2.4) which returns `<span class="kw2">true</span>` for `undefined` and other non-numeric values.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is `NaN`, else `<span class="kw2">false</span>`.

#### Example

```
_.isNaN(NaN);// → true_.isNaN(new Number(NaN));// → trueisNaN(undefined);// → true_.isNaN(undefined);// → false
```

* * *

</div>

<div>

### <a id="isNative"></a>`_.<span class="me1">isNative</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isNative) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8991 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isnative "See the npm package")

Checks if `value` is a native function.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is a native function, else `<span class="kw2">false</span>`.

#### Example

```
_.isNative(Array.prototype.push);// → true_.isNative(_);// → false
```

* * *

</div>

<div>

### <a id="isNull"></a>`_.<span class="me1">isNull</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isNull) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9017 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isnull "See the npm package")

Checks if `value` is `<span class="kw2">null</span>`.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is `<span class="kw2">null</span>`, else `<span class="kw2">false</span>`.

#### Example

```
_.isNull(null);// → true_.isNull(void 0);// → false
```

* * *

</div>

<div>

### <a id="isNumber"></a>`_.<span class="me1">isNumber</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isNumber) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9043 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isnumber "See the npm package")

Checks if `value` is classified as a `Number` primitive or object.

**Note:** To exclude `Infinity`, `<span class="sy0">-</span>Infinity`, and `NaN`, which are classified as numbers, use the [`_.<span class="me1">isFinite</span>`](#isFinite) method.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isNumber(8.4);// → true_.isNumber(NaN);// → true_.isNumber('8.4');// → false
```

* * *

</div>

<div>

### <a id="isObject"></a>`_.<span class="me1">isObject</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isObject) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L8893 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isobject "See the npm package")

Checks if `value` is the [language type](https://es5.github.io/#x8) of `Object`. (e.g. arrays, functions, objects, regexes, `<span class="kw2">new</span> Number<span class="br0">(</span><span class="nu0">0</span><span class="br0">)</span>`, and `<span class="kw2">new</span> String<span class="br0">(</span><span class="st0">''</span><span class="br0">)</span>`)

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is an object, else `<span class="kw2">false</span>`.

#### Example

```
_.isObject({});// → true_.isObject([1, 2, 3]);// → true_.isObject(1);// → false
```

* * *

</div>

<div>

### <a id="isPlainObject"></a>`_.<span class="me1">isPlainObject</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isPlainObject) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9077 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isplainobject "See the npm package")

Checks if `value` is a plain object, that is, an object created by the `Object` constructor or one with a `<span class="br0">[</span><span class="br0">[</span>Prototype<span class="br0">]</span><span class="br0">]</span>` of `<span class="kw2">null</span>`.

**Note:** This method assumes objects created by the `Object` constructor have no inherited enumerable properties.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is a plain object, else `<span class="kw2">false</span>`.

#### Example

```
function Foo() {  this.a = 1;}_.isPlainObject(new Foo);// → false_.isPlainObject([1, 2, 3]);// → false_.isPlainObject({ 'x': 0, 'y': 0 });// → true_.isPlainObject(Object.create(null));// → true
```

* * *

</div>

<div>

### <a id="isRegExp"></a>`_.<span class="me1">isRegExp</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isRegExp) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9121 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isregexp "See the npm package")

Checks if `value` is classified as a `RegExp` object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isRegExp(/abc/);// → true_.isRegExp('/abc/');// → false
```

* * *

</div>

<div>

### <a id="isString"></a>`_.<span class="me1">isString</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isString) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9141 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isstring "See the npm package")

Checks if `value` is classified as a `String` primitive or object.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isString('abc');// → true_.isString(1);// → false
```

* * *

</div>

<div>

### <a id="isTypedArray"></a>`_.<span class="me1">isTypedArray</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isTypedArray) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9161 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.istypedarray "See the npm package")

Checks if `value` is classified as a typed array.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is correctly classified, else `<span class="kw2">false</span>`.

#### Example

```
_.isTypedArray(new Uint8Array);// → true_.isTypedArray([]);// → false
```

* * *

</div>

<div>

### <a id="isUndefined"></a>`_.<span class="me1">isUndefined</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#isUndefined) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9181 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.isundefined "See the npm package")

Checks if `value` is `undefined`.

#### Arguments

1.  `value` _(*)_: The value to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is `undefined`, else `<span class="kw2">false</span>`.

#### Example

```
_.isUndefined(void 0);// → true_.isUndefined(null);// → false
```

* * *

</div>

<div>

### <a id="lt"></a>`_.<span class="me1">lt</span><span class="br0">(</span>value<span class="sy0">,</span> other<span class="br0">)</span>`

[#](#lt) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9205 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.lt "See the npm package")

Checks if `value` is less than `other`.

#### Arguments

1.  `value` _(*)_: The value to compare.
2.  `other` _(*)_: The other value to compare.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is less than `other`, else `<span class="kw2">false</span>`.

#### Example

```
_.lt(1, 3);// → true_.lt(3, 3);// → false_.lt(3, 1);// → false
```

* * *

</div>

<div>

### <a id="lte"></a>`_.<span class="me1">lte</span><span class="br0">(</span>value<span class="sy0">,</span> other<span class="br0">)</span>`

[#](#lte) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9229 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.lte "See the npm package")

Checks if `value` is less than or equal to `other`.

#### Arguments

1.  `value` _(*)_: The value to compare.
2.  `other` _(*)_: The other value to compare.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `value` is less than or equal to `other`, else `<span class="kw2">false</span>`.

#### Example

```
_.lte(1, 3);// → true_.lte(3, 3);// → true_.lte(3, 1);// → false
```

* * *

</div>

<div>

### <a id="toArray"></a>`_.<span class="me1">toArray</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#toArray) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9248 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.toarray "See the npm package")

Converts `value` to an array.

#### Arguments

1.  `value` _(*)_: The value to convert.

#### Returns

_(Array)_: Returns the converted array.

#### Example

```
(function() {  return _.toArray(arguments).slice(1);}(1, 2, 3));// → [2, 3]
```

* * *

</div>

<div>

### <a id="toPlainObject"></a>`_.<span class="me1">toPlainObject</span><span class="br0">(</span>value<span class="br0">)</span>`

[#](#toPlainObject) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9284 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.toplainobject "See the npm package")

Converts `value` to a plain object flattening inherited enumerable properties of `value` to own properties of the plain object.

#### Arguments

1.  `value` _(*)_: The value to convert.

#### Returns

_(Object)_: Returns the converted plain object.

#### Example

```
function Foo() {  this.b = 2;}Foo.prototype.c = 3;_.assign({ 'a': 1 }, new Foo);// → { 'a': 1, 'b': 2 }_.assign({ 'a': 1 }, _.toPlainObject(new Foo));// → { 'a': 1, 'b': 2, 'c': 3 }
```

* * *

</div>

</div>

<div>

## `“Math” Methods`

<div>

### <a id="add"></a>`_.<span class="me1">add</span><span class="br0">(</span>augend<span class="sy0">,</span> addend<span class="br0">)</span>`

[#](#add) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L11803 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.add "See the npm package")

Adds two numbers.

#### Arguments

1.  `augend` _(number)_: The first number to add.
2.  `addend` _(number)_: The second number to add.

#### Returns

_(number)_: Returns the sum.

#### Example

```
_.add(6, 4);// → 10
```

* * *

</div>

<div>

### <a id="ceil"></a>`_.<span class="me1">ceil</span><span class="br0">(</span>n<span class="sy0">,</span> <span class="br0">[</span>precision<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="br0">)</span>`

[#](#ceil) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L11827 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.ceil "See the npm package")

Calculates `n` rounded up to `precision`.

#### Arguments

1.  `n` _(number)_: The number to round up.
2.  `<span class="br0">[</span>precision<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The precision to round up to.

#### Returns

_(number)_: Returns the rounded up number.

#### Example

```
_.ceil(4.006);// → 5_.ceil(6.004, 2);// → 6.01_.ceil(6040, -2);// → 6100
```

* * *

</div>

<div>

### <a id="floor"></a>`_.<span class="me1">floor</span><span class="br0">(</span>n<span class="sy0">,</span> <span class="br0">[</span>precision<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="br0">)</span>`

[#](#floor) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L11849 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.floor "See the npm package")

Calculates `n` rounded down to `precision`.

#### Arguments

1.  `n` _(number)_: The number to round down.
2.  `<span class="br0">[</span>precision<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The precision to round down to.

#### Returns

_(number)_: Returns the rounded down number.

#### Example

```
_.floor(4.006);// → 4_.floor(0.046, 2);// → 0.04_.floor(4060, -2);// → 4000
```

* * *

</div>

<div>

### <a id="max"></a>`_.<span class="me1">max</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#max) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L11898 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.max "See the npm package")

Gets the maximum value of `collection`. If `collection` is empty or falsey `<span class="sy0">-</span>Infinity` is returned. If an iteratee function is provided it’s invoked for each value in `collection` to generate the criterion by which the value is ranked. The `iteratee` is bound to `thisArg` and invoked with three arguments: (value, index, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(*)_: Returns the maximum value.

#### Example

```
_.max([4, 2, 8, 6]);// → 8_.max([]);// → -Infinityvar users = [  { 'user': 'barney', 'age': 36 },  { 'user': 'fred',   'age': 40 }];_.max(users, function(chr) {  return chr.age;});// → { 'user': 'fred', 'age': 40 }// using the `_.property` callback shorthand_.max(users, 'age');// → { 'user': 'fred', 'age': 40 }
```

* * *

</div>

<div>

### <a id="min"></a>`_.<span class="me1">min</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#min) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L11947 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.min "See the npm package")

Gets the minimum value of `collection`. If `collection` is empty or falsey `Infinity` is returned. If an iteratee function is provided it’s invoked for each value in `collection` to generate the criterion by which the value is ranked. The `iteratee` is bound to `thisArg` and invoked with three arguments: (value, index, collection).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(*)_: Returns the minimum value.

#### Example

```
_.min([4, 2, 8, 6]);// → 2_.min([]);// → Infinityvar users = [  { 'user': 'barney', 'age': 36 },  { 'user': 'fred',   'age': 40 }];_.min(users, function(chr) {  return chr.age;});// → { 'user': 'barney', 'age': 36 }// using the `_.property` callback shorthand_.min(users, 'age');// → { 'user': 'barney', 'age': 36 }
```

* * *

</div>

<div>

### <a id="round"></a>`_.<span class="me1">round</span><span class="br0">(</span>n<span class="sy0">,</span> <span class="br0">[</span>precision<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="br0">)</span>`

[#](#round) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L11969 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.round "See the npm package")

Calculates `n` rounded to `precision`.

#### Arguments

1.  `n` _(number)_: The number to round.
2.  `<span class="br0">[</span>precision<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The precision to round to.

#### Returns

_(number)_: Returns the rounded number.

#### Example

```
_.round(4.006);// → 4_.round(4.006, 2);// → 4.01_.round(4060, -2);// → 4100
```

* * *

</div>

<div>

### <a id="sum"></a>`_.<span class="me1">sum</span><span class="br0">(</span>collection<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#sum) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L12003 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.sum "See the npm package")

Gets the sum of the values in `collection`.

#### Arguments

1.  `collection` _(Array|Object|string)_: The collection to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(number)_: Returns the sum.

#### Example

```
_.sum([4, 6]);// → 10_.sum({ 'a': 4, 'b': 6 });// → 10var objects = [  { 'n': 4 },  { 'n': 6 }];_.sum(objects, function(object) {  return object.n;});// → 10// using the `_.property` callback shorthand_.sum(objects, 'n');// → 10
```

* * *

</div>

</div>

<div>

## `“Number” Methods`

<div>

### <a id="inRange"></a>`_.<span class="me1">inRange</span><span class="br0">(</span>n<span class="sy0">,</span> <span class="br0">[</span>start<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> end<span class="br0">)</span>`

[#](#inRange) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10321 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.inrange "See the npm package")

Checks if `n` is between `start` and up to but not including, `end`. If `end` is not specified it’s set to `start` with `start` then set to `0`.

#### Arguments

1.  `n` _(number)_: The number to check.
2.  `<span class="br0">[</span>start<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The start of the range.
3.  `end` _(number)_: The end of the range.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `n` is in the range, else `<span class="kw2">false</span>`.

#### Example

```
_.inRange(3, 2, 4);// → true_.inRange(4, 8);// → true_.inRange(4, 2);// → false_.inRange(2, 2);// → false_.inRange(1.2, 2);// → true_.inRange(5.2, 4);// → false
```

* * *

</div>

<div>

### <a id="random"></a>`_.<span class="me1">random</span><span class="br0">(</span><span class="br0">[</span>min<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>max<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>floating<span class="br0">]</span><span class="br0">)</span>`

[#](#random) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10359 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.random "See the npm package")

Produces a random number between `min` and `max` (inclusive). If only one argument is provided a number between `0` and the given number is returned. If `floating` is `<span class="kw2">true</span>`, or either `min` or `max` are floats, a floating-point number is returned instead of an integer.

#### Arguments

1.  `<span class="br0">[</span>min<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The minimum possible value.
2.  `<span class="br0">[</span>max<span class="sy0">=</span><span class="nu0">1</span><span class="br0">]</span>` _(number)_: The maximum possible value.
3.  `<span class="br0">[</span>floating<span class="br0">]</span>` _(boolean)_: Specify returning a floating-point number.

#### Returns

_(number)_: Returns the random number.

#### Example

```
_.random(0, 5);// → an integer between 0 and 5_.random(5);// → also an integer between 0 and 5_.random(5, true);// → a floating-point number between 0 and 5_.random(1.2, 5.2);// → a floating-point number between 1.2 and 5.2
```

* * *

</div>

</div>

<div>

## `“Object” Methods`

<div>

### <a id="assign"></a>`_.<span class="me1">assign</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>sources<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>customizer<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#assign) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9372 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.assign "See the npm package")

Assigns own enumerable properties of source object(s) to the destination object. Subsequent sources overwrite property assignments of previous sources. If `customizer` is provided it’s invoked to produce the assigned values. The `customizer` is bound to `thisArg` and invoked with five arguments:
(objectValue, sourceValue, key, object, source).

**Note:** This method mutates `object` and is based on [`Object.<span class="me1">assign</span>`](http://ecma-international.org/ecma-262/6.0/#sec-object.assign).

#### Aliases

__.extend_

#### Arguments

1.  `object` _(Object)_: The destination object.
2.  `<span class="br0">[</span>sources<span class="br0">]</span>` _(…Object)_: The source objects.
3.  `<span class="br0">[</span>customizer<span class="br0">]</span>` _(Function)_: The function to customize assigned values.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `customizer`.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
_.assign({ 'user': 'barney' }, { 'age': 40 }, { 'user': 'fred' });// → { 'user': 'fred', 'age': 40 }// using a customizer callbackvar defaults = _.partialRight(_.assign, function(value, other) {  return _.isUndefined(value) ? other : value;});defaults({ 'user': 'barney' }, { 'age': 36 }, { 'user': 'fred' });// → { 'user': 'barney', 'age': 36 }
```

* * *

</div>

<div>

### <a id="create"></a>`_.<span class="me1">create</span><span class="br0">(</span>prototype<span class="sy0">,</span> <span class="br0">[</span>properties<span class="br0">]</span><span class="br0">)</span>`

[#](#create) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9412 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.create "See the npm package")

Creates an object that inherits from the given `prototype` object. If a `properties` object is provided its own enumerable properties are assigned to the created object.

#### Arguments

1.  `prototype` _(Object)_: The object to inherit from.
2.  `<span class="br0">[</span>properties<span class="br0">]</span>` _(Object)_: The properties to assign to the object.

#### Returns

_(Object)_: Returns the new object.

#### Example

```
function Shape() {  this.x = 0;  this.y = 0;}function Circle() {  Shape.call(this);}Circle.prototype = _.create(Shape.prototype, {  'constructor': Circle});var circle = new Circle;circle instanceof Circle;// → truecircle instanceof Shape;// → true
```

* * *

</div>

<div>

### <a id="defaults"></a>`_.<span class="me1">defaults</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>sources<span class="br0">]</span><span class="br0">)</span>`

[#](#defaults) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9438 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.defaults "See the npm package")

Assigns own enumerable properties of source object(s) to the destination object for all destination properties that resolve to `undefined`. Once a property is set, additional values of the same property are ignored.

**Note:** This method mutates `object`.

#### Arguments

1.  `object` _(Object)_: The destination object.
2.  `<span class="br0">[</span>sources<span class="br0">]</span>` _(…Object)_: The source objects.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
_.defaults({ 'user': 'barney' }, { 'age': 36 }, { 'user': 'fred' });// → { 'user': 'barney', 'age': 36 }
```

* * *

</div>

<div>

### <a id="defaultsDeep"></a>`_.<span class="me1">defaultsDeep</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>sources<span class="br0">]</span><span class="br0">)</span>`

[#](#defaultsDeep) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9458 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.defaultsdeep "See the npm package")

This method is like [`_.<span class="me1">defaults</span>`](#defaults) except that it recursively assigns default properties.

**Note:** This method mutates `object`.

#### Arguments

1.  `object` _(Object)_: The destination object.
2.  `<span class="br0">[</span>sources<span class="br0">]</span>` _(…Object)_: The source objects.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
_.defaultsDeep({ 'user': { 'name': 'barney' } }, { 'user': { 'name': 'fred', 'age': 36 } });// → { 'user': { 'name': 'barney', 'age': 36 } }
```

* * *

</div>

<div>

### <a id="findKey"></a>`_.<span class="me1">findKey</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#findKey) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9508 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.findkey "See the npm package")

This method is like [`_.<span class="me1">find</span>`](#find) except that it returns the key of the first element `predicate` returns truthy for instead of the element itself.

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `object` _(Object)_: The object to search.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(string|undefined)_: Returns the key of the matched element, else `undefined`.

#### Example

```
var users = {  'barney':  { 'age': 36, 'active': true },  'fred':    { 'age': 40, 'active': false },  'pebbles': { 'age': 1,  'active': true }};_.findKey(users, function(chr) {  return chr.age < 40;});// → 'barney' (iteration order is not guaranteed)// using the `_.matches` callback shorthand_.findKey(users, { 'age': 1, 'active': true });// → 'pebbles'// using the `_.matchesProperty` callback shorthand_.findKey(users, 'active', false);// → 'fred'// using the `_.property` callback shorthand_.findKey(users, 'active');// → 'barney'
```

* * *

</div>

<div>

### <a id="findLastKey"></a>`_.<span class="me1">findLastKey</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#findLastKey) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9558 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.findlastkey "See the npm package")

This method is like [`_.<span class="me1">findKey</span>`](#findKey) except that it iterates over elements of a collection in the opposite order.

If a property name is provided for `predicate` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `predicate` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `object` _(Object)_: The object to search.
2.  `<span class="br0">[</span>predicate<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(string|undefined)_: Returns the key of the matched element, else `undefined`.

#### Example

```
var users = {  'barney':  { 'age': 36, 'active': true },  'fred':    { 'age': 40, 'active': false },  'pebbles': { 'age': 1,  'active': true }};_.findLastKey(users, function(chr) {  return chr.age < 40;});// → returns `pebbles` assuming `_.findKey` returns `barney`// using the `_.matches` callback shorthand_.findLastKey(users, { 'age': 36, 'active': true });// → 'barney'// using the `_.matchesProperty` callback shorthand_.findLastKey(users, 'active', false);// → 'fred'// using the `_.property` callback shorthand_.findLastKey(users, 'active');// → 'pebbles'
```

* * *

</div>

<div>

### <a id="forIn"></a>`_.<span class="me1">forIn</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#forIn) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9587 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.forin "See the npm package")

Iterates over own and inherited enumerable properties of an object invoking `iteratee` for each property. The `iteratee` is bound to `thisArg` and invoked with three arguments: (value, key, object). Iteratee functions may exit iteration early by explicitly returning `<span class="kw2">false</span>`.

#### Arguments

1.  `object` _(Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.forIn(new Foo, function(value, key) {  console.log(key);});// → logs 'a', 'b', and 'c' (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="forInRight"></a>`_.<span class="me1">forInRight</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#forInRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9614 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.forinright "See the npm package")

This method is like [`_.<span class="me1">forIn</span>`](#forIn) except that it iterates over properties of `object` in the opposite order.

#### Arguments

1.  `object` _(Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.forInRight(new Foo, function(value, key) {  console.log(key);});// → logs 'c', 'b', and 'a' assuming `_.forIn ` logs 'a', 'b', and 'c'
```

* * *

</div>

<div>

### <a id="forOwn"></a>`_.<span class="me1">forOwn</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#forOwn) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9643 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.forown "See the npm package")

Iterates over own enumerable properties of an object invoking `iteratee` for each property. The `iteratee` is bound to `thisArg` and invoked with three arguments: (value, key, object). Iteratee functions may exit iteration early by explicitly returning `<span class="kw2">false</span>`.

#### Arguments

1.  `object` _(Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.forOwn(new Foo, function(value, key) {  console.log(key);});// → logs 'a' and 'b' (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="forOwnRight"></a>`_.<span class="me1">forOwnRight</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#forOwnRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9670 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.forownright "See the npm package")

This method is like [`_.<span class="me1">forOwn</span>`](#forOwn) except that it iterates over properties of `object` in the opposite order.

#### Arguments

1.  `object` _(Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.forOwnRight(new Foo, function(value, key) {  console.log(key);});// → logs 'b' and 'a' assuming `_.forOwn` logs 'a' and 'b'
```

* * *

</div>

<div>

### <a id="functions"></a>`_.<span class="me1">functions</span><span class="br0">(</span>object<span class="br0">)</span>`

[#](#functions) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9687 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.functions "See the npm package")

Creates an array of function property names from all enumerable properties, own and inherited, of `object`.

#### Aliases

__.methods_

#### Arguments

1.  `object` _(Object)_: The object to inspect.

#### Returns

_(Array)_: Returns the new array of property names.

#### Example

```
_.functions(_);// → ['after', 'ary', 'assign', …]
```

* * *

</div>

<div>

### <a id="get"></a>`_.<span class="me1">get</span><span class="br0">(</span>object<span class="sy0">,</span> path<span class="sy0">,</span> <span class="br0">[</span>defaultValue<span class="br0">]</span><span class="br0">)</span>`

[#](#get) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9715 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.get "See the npm package")

Gets the property value at `path` of `object`. If the resolved value is `undefined` the `defaultValue` is used in its place.

#### Arguments

1.  `object` _(Object)_: The object to query.
2.  `path` _(Array|string)_: The path of the property to get.
3.  `<span class="br0">[</span>defaultValue<span class="br0">]</span>` _(*)_: The value returned if the resolved value is `undefined`.

#### Returns

_(*)_: Returns the resolved value.

#### Example

```
var object = { 'a': [{ 'b': { 'c': 3 } }] };_.get(object, 'a[0].b.c');// → 3_.get(object, ['a', '0', 'b', 'c']);// → 3_.get(object, 'a.b.c', 'default');// → 'default'
```

* * *

</div>

<div>

### <a id="has"></a>`_.<span class="me1">has</span><span class="br0">(</span>object<span class="sy0">,</span> path<span class="br0">)</span>`

[#](#has) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9742 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.has "See the npm package")

Checks if `path` is a direct property.

#### Arguments

1.  `object` _(Object)_: The object to query.
2.  `path` _(Array|string)_: The path to check.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `path` is a direct property, else `<span class="kw2">false</span>`.

#### Example

```
var object = { 'a': { 'b': { 'c': 3 } } };_.has(object, 'a');// → true_.has(object, 'a.b.c');// → true_.has(object, ['a', 'b', 'c']);// → true
```

* * *

</div>

<div>

### <a id="invert"></a>`_.<span class="me1">invert</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>multiValue<span class="br0">]</span><span class="br0">)</span>`

[#](#invert) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9783 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.invert "See the npm package")

Creates an object composed of the inverted keys and values of `object`. If `object` contains duplicate values, subsequent values overwrite property assignments of previous values unless `multiValue` is `<span class="kw2">true</span>`.

#### Arguments

1.  `object` _(Object)_: The object to invert.
2.  `<span class="br0">[</span>multiValue<span class="br0">]</span>` _(boolean)_: Allow multiple values per key.

#### Returns

_(Object)_: Returns the new inverted object.

#### Example

```
var object = { 'a': 1, 'b': 2, 'c': 1 };_.invert(object);// → { '1': 'c', '2': 'b' }// with `multiValue`_.invert(object, true);// → { '1': ['a', 'c'], '2': ['b'] }
```

* * *

</div>

<div>

### <a id="keys"></a>`_.<span class="me1">keys</span><span class="br0">(</span>object<span class="br0">)</span>`

[#](#keys) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9837 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.keys "See the npm package")

Creates an array of the own enumerable property names of `object`.

**Note:** Non-object values are coerced to objects. See the [ES spec](http://ecma-international.org/ecma-262/6.0/#sec-object.keys) for more details.

#### Arguments

1.  `object` _(Object)_: The object to query.

#### Returns

_(Array)_: Returns the array of property names.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.keys(new Foo);// → ['a', 'b'] (iteration order is not guaranteed)_.keys('hi');// → ['0', '1']
```

* * *

</div>

<div>

### <a id="keysIn"></a>`_.<span class="me1">keysIn</span><span class="br0">(</span>object<span class="br0">)</span>`

[#](#keysIn) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9868 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.keysin "See the npm package")

Creates an array of the own and inherited enumerable property names of `object`.

**Note:** Non-object values are coerced to objects.

#### Arguments

1.  `object` _(Object)_: The object to query.

#### Returns

_(Array)_: Returns the array of property names.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.keysIn(new Foo);// → ['a', 'b', 'c'] (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="mapKeys"></a>`_.<span class="me1">mapKeys</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#mapKeys) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9945 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.mapkeys "See the npm package")

The opposite of [`_.<span class="me1">mapValues</span>`](#mapValues); this method creates an object with the same values as `object` and keys generated by running each own enumerable property of `object` through `iteratee`.

#### Arguments

1.  `object` _(Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns the new mapped object.

#### Example

```
_.mapKeys({ 'a': 1, 'b': 2 }, function(value, key) {  return key + value;});// → { 'a1': 1, 'b2': 2 }
```

* * *

</div>

<div>

### <a id="mapValues"></a>`_.<span class="me1">mapValues</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#mapValues) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9988 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.mapvalues "See the npm package")

Creates an object with the same keys as `object` and values generated by running each own enumerable property of `object` through `iteratee`. The iteratee function is bound to `thisArg` and invoked with three arguments:
(value, key, object).

If a property name is provided for `iteratee` the created [`_.<span class="me1">property</span>`](#property) style callback returns the property value of the given element.

If a value is also provided for `thisArg` the created [`_.<span class="me1">matchesProperty</span>`](#matchesProperty) style callback returns `<span class="kw2">true</span>` for elements that have a matching property value, else `<span class="kw2">false</span>`.

If an object is provided for `iteratee` the created [`_.<span class="me1">matches</span>`](#matches) style callback returns `<span class="kw2">true</span>` for elements that have the properties of the given object, else `<span class="kw2">false</span>`.

#### Arguments

1.  `object` _(Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function|Object|string)_: The function invoked per iteration.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(Object)_: Returns the new mapped object.

#### Example

```
_.mapValues({ 'a': 1, 'b': 2 }, function(n) {  return n * 3;});// → { 'a': 3, 'b': 6 }var users = {  'fred':    { 'user': 'fred',    'age': 40 },  'pebbles': { 'user': 'pebbles', 'age': 1 }};// using the `_.property` callback shorthand_.mapValues(users, 'age');// → { 'fred': 40, 'pebbles': 1 } (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="merge"></a>`_.<span class="me1">merge</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>sources<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>customizer<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#merge) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L9338 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.merge "See the npm package")

Recursively merges own enumerable properties of the source object(s), that don’t resolve to `undefined` into the destination object. Subsequent sources overwrite property assignments of previous sources. If `customizer` is provided it’s invoked to produce the merged values of the destination and source properties. If `customizer` returns `undefined` merging is handled by the method instead. The `customizer` is bound to `thisArg` and invoked with five arguments: (objectValue, sourceValue, key, object, source).

#### Arguments

1.  `object` _(Object)_: The destination object.
2.  `<span class="br0">[</span>sources<span class="br0">]</span>` _(…Object)_: The source objects.
3.  `<span class="br0">[</span>customizer<span class="br0">]</span>` _(Function)_: The function to customize assigned values.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `customizer`.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
var users = {  'data': [{ 'user': 'barney' }, { 'user': 'fred' }]};var ages = {  'data': [{ 'age': 36 }, { 'age': 40 }]};_.merge(users, ages);// → { 'data': [{ 'user': 'barney', 'age': 36 }, { 'user': 'fred', 'age': 40 }] }// using a customizer callbackvar object = {  'fruits': ['apple'],  'vegetables': ['beet']};var other = {  'fruits': ['banana'],  'vegetables': ['carrot']};_.merge(object, other, function(a, b) {  if (_.isArray(a)) {    return a.concat(b);  }});// → { 'fruits': ['apple', 'banana'], 'vegetables': ['beet', 'carrot'] }
```

* * *

</div>

<div>

### <a id="omit"></a>`_.<span class="me1">omit</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#omit) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10013 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.omit "See the npm package")

The opposite of [`_.<span class="me1">pick</span>`](#pick); this method creates an object composed of the own and inherited enumerable properties of `object` that are not omitted.

#### Arguments

1.  `object` _(Object)_: The source object.
2.  `<span class="br0">[</span>predicate<span class="br0">]</span>` _(Function|…(string|string[])_: The function invoked per iteration or property names to omit, specified as individual property names or arrays of property names.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Object)_: Returns the new object.

#### Example

```
var object = { 'user': 'fred', 'age': 40 };_.omit(object, 'age');// → { 'user': 'fred' }_.omit(object, _.isNumber);// → { 'user': 'fred' }
```

* * *

</div>

<div>

### <a id="pairs"></a>`_.<span class="me1">pairs</span><span class="br0">(</span>object<span class="br0">)</span>`

[#](#pairs) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10041 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.pairs "See the npm package")

Creates a two dimensional array of the key-value pairs for `object`, e.g. `<span class="br0">[</span><span class="br0">[</span>key1<span class="sy0">,</span> value1<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>key2<span class="sy0">,</span> value2<span class="br0">]</span><span class="br0">]</span>`.

#### Arguments

1.  `object` _(Object)_: The object to query.

#### Returns

_(Array)_: Returns the new array of key-value pairs.

#### Example

```
_.pairs({ 'barney': 36, 'fred': 40 });// → [['barney', 36], ['fred', 40]] (iteration order is not guaranteed)
```

* * *

</div>

<div>

### <a id="pick"></a>`_.<span class="me1">pick</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>predicate<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#pick) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10082 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.pick "See the npm package")

Creates an object composed of the picked `object` properties. Property names may be specified as individual arguments or as arrays of property names. If `predicate` is provided it’s invoked for each property of `object` picking the properties `predicate` returns truthy for. The predicate is bound to `thisArg` and invoked with three arguments: (value, key, object).

#### Arguments

1.  `object` _(Object)_: The source object.
2.  `<span class="br0">[</span>predicate<span class="br0">]</span>` _(Function|…(string|string[])_: The function invoked per iteration or property names to pick, specified as individual property names or arrays of property names.
3.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `predicate`.

#### Returns

_(Object)_: Returns the new object.

#### Example

```
var object = { 'user': 'fred', 'age': 40 };_.pick(object, 'user');// → { 'user': 'fred' }_.pick(object, _.isString);// → { 'user': 'fred' }
```

* * *

</div>

<div>

### <a id="result"></a>`_.<span class="me1">result</span><span class="br0">(</span>object<span class="sy0">,</span> path<span class="sy0">,</span> <span class="br0">[</span>defaultValue<span class="br0">]</span><span class="br0">)</span>`

[#](#result) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10119 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.result "See the npm package")

This method is like [`_.<span class="me1">get</span>`](#get) except that if the resolved value is a function it’s invoked with the `<span class="kw1">this</span>` binding of its parent object and its result is returned.

#### Arguments

1.  `object` _(Object)_: The object to query.
2.  `path` _(Array|string)_: The path of the property to resolve.
3.  `<span class="br0">[</span>defaultValue<span class="br0">]</span>` _(*)_: The value returned if the resolved value is `undefined`.

#### Returns

_(*)_: Returns the resolved value.

#### Example

```
var object = { 'a': [{ 'b': { 'c1': 3, 'c2': _.constant(4) } }] };_.result(object, 'a[0].b.c1');// → 3_.result(object, 'a[0].b.c2');// → 4_.result(object, 'a.b.c', 'default');// → 'default'_.result(object, 'a.b.c', _.constant('default'));// → 'default'
```

* * *

</div>

<div>

### <a id="set"></a>`_.<span class="me1">set</span><span class="br0">(</span>object<span class="sy0">,</span> path<span class="sy0">,</span> value<span class="br0">)</span>`

[#](#set) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10155 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.set "See the npm package")

Sets the property value of `path` on `object`. If a portion of `path` does not exist it’s created.

#### Arguments

1.  `object` _(Object)_: The object to augment.
2.  `path` _(Array|string)_: The path of the property to set.
3.  `value` _(*)_: The value to set.

#### Returns

_(Object)_: Returns `object`.

#### Example

```
var object = { 'a': [{ 'b': { 'c': 3 } }] };_.set(object, 'a[0].b.c', 4);console.log(object.a[0].b.c);// → 4_.set(object, 'x[0].y.z', 5);console.log(object.x[0].y.z);// → 5
```

* * *

</div>

<div>

### <a id="transform"></a>`_.<span class="me1">transform</span><span class="br0">(</span>object<span class="sy0">,</span> <span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>accumulator<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>thisArg<span class="br0">]</span><span class="br0">)</span>`

[#](#transform) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10210 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.transform "See the npm package")

An alternative to [`_.<span class="me1">reduce</span>`](#reduce); this method transforms `object` to a new `accumulator` object which is the result of running each of its own enumerable properties through `iteratee`, with each invocation potentially mutating the `accumulator` object. The `iteratee` is bound to `thisArg` and invoked with four arguments: (accumulator, value, key, object). Iteratee functions may exit iteration early by explicitly returning `<span class="kw2">false</span>`.

#### Arguments

1.  `object` _(Array|Object)_: The object to iterate over.
2.  `<span class="br0">[</span>iteratee<span class="sy0">=</span>_.<span class="me1">identity</span><span class="br0">]</span>` _(Function)_: The function invoked per iteration.
3.  `<span class="br0">[</span>accumulator<span class="br0">]</span>` _(*)_: The custom accumulator value.
4.  `<span class="br0">[</span>thisArg<span class="br0">]</span>` _(*)_: The `<span class="kw1">this</span>` binding of `iteratee`.

#### Returns

_(*)_: Returns the accumulated value.

#### Example

```
_.transform([2, 3, 4], function(result, n) {  result.push(n *= n);  return n % 2 == 0;});// → [4, 9]_.transform({ 'a': 1, 'b': 2 }, function(result, n, key) {  result[key] = n * 3;});// → { 'a': 3, 'b': 6 }
```

* * *

</div>

<div>

### <a id="values"></a>`_.<span class="me1">values</span><span class="br0">(</span>object<span class="br0">)</span>`

[#](#values) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10257 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.values "See the npm package")

Creates an array of the own enumerable property values of `object`.

**Note:** Non-object values are coerced to objects.

#### Arguments

1.  `object` _(Object)_: The object to query.

#### Returns

_(Array)_: Returns the array of property values.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.values(new Foo);// → [1, 2] (iteration order is not guaranteed)_.values('hi');// → ['h', 'i']
```

* * *

</div>

<div>

### <a id="valuesIn"></a>`_.<span class="me1">valuesIn</span><span class="br0">(</span>object<span class="br0">)</span>`

[#](#valuesIn) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10284 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.valuesin "See the npm package")

Creates an array of the own and inherited enumerable property values of `object`.

**Note:** Non-object values are coerced to objects.

#### Arguments

1.  `object` _(Object)_: The object to query.

#### Returns

_(Array)_: Returns the array of property values.

#### Example

```
function Foo() {  this.a = 1;  this.b = 2;}Foo.prototype.c = 3;_.valuesIn(new Foo);// → [1, 2, 3] (iteration order is not guaranteed)
```

* * *

</div>

</div>

<div>

## `“String” Methods`

<div>

### <a id="camelCase"></a>`_.<span class="me1">camelCase</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#camelCase) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10415 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.camelcase "See the npm package")

Converts `string` to [camel case](https://en.wikipedia.org/wiki/CamelCase).

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to convert.

#### Returns

_(string)_: Returns the camel cased string.

#### Example

```
_.camelCase('Foo Bar');// → 'fooBar'_.camelCase('--foo-bar');// → 'fooBar'_.camelCase('__foo_bar__');// → 'fooBar'
```

* * *

</div>

<div>

### <a id="capitalize"></a>`_.<span class="me1">capitalize</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#capitalize) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10433 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.capitalize "See the npm package")

Capitalizes the first character of `string`.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to capitalize.

#### Returns

_(string)_: Returns the capitalized string.

#### Example

```
_.capitalize('fred');// → 'Fred'
```

* * *

</div>

<div>

### <a id="deburr"></a>`_.<span class="me1">deburr</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#deburr) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10452 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.deburr "See the npm package")

Deburrs `string` by converting [latin-1 supplementary letters](https://en.wikipedia.org/wiki/Latin-1_Supplement_(Unicode_block)#Character_table) to basic latin letters and removing [combining diacritical marks](https://en.wikipedia.org/wiki/Combining_Diacritical_Marks).

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to deburr.

#### Returns

_(string)_: Returns the deburred string.

#### Example

```
_.deburr('déjà vu');// → 'deja vu'
```

* * *

</div>

<div>

### <a id="endsWith"></a>`_.<span class="me1">endsWith</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>target<span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>position<span class="sy0">=</span>string.<span class="me1">length</span><span class="br0">]</span><span class="br0">)</span>`

[#](#endsWith) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10478 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.endswith "See the npm package")

Checks if `string` ends with the given target string.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to search.
2.  `<span class="br0">[</span>target<span class="br0">]</span>` _(string)_: The string to search for.
3.  `<span class="br0">[</span>position<span class="sy0">=</span>string.<span class="me1">length</span><span class="br0">]</span>` _(number)_: The position to search from.

#### Returns

_(boolean)_: Returns `<span class="kw2">true</span>` if `string` ends with `target`, else `<span class="kw2">false</span>`.

#### Example

```
_.endsWith('abc', 'c');// → true_.endsWith('abc', 'b');// → false_.endsWith('abc', 'b', 2);// → true
```

* * *

</div>

<div>

### <a id="escape"></a>`_.<span class="me1">escape</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#escape) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10523 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.escape "See the npm package")

Converts the characters "&", "<", ">", '"', "'", and "`", in `string` to their corresponding HTML entities.

**Note:** No other characters are escaped. To escape additional characters use a third-party library like [_he_](https://mths.be/he).

Though the ">" character is escaped for symmetry, characters like ">" and "/" don’t need escaping in HTML and have no special meaning unless they're part of a tag or unquoted attribute value. See [Mathias Bynens’s article](https://mathiasbynens.be/notes/ambiguous-ampersands) (under "semi-related fun fact") for more details.

Backticks are escaped because in Internet Explorer < 9, they can break out of attribute values or HTML comments. See [#59](https://html5sec.org/#59), [#102](https://html5sec.org/#102), [#108](https://html5sec.org/#108), and [#133](https://html5sec.org/#133) of the [HTML5 Security Cheatsheet](https://html5sec.org/) for more details.

When working with HTML you should always [quote attribute values](http://wonko.com/post/html-escaping) to reduce XSS vectors.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to escape.

#### Returns

_(string)_: Returns the escaped string.

#### Example

```
_.escape('fred, barney, & pebbles');// → 'fred, barney, &amp; pebbles'
```

* * *

</div>

<div>

### <a id="escapeRegExp"></a>`_.<span class="me1">escapeRegExp</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#escapeRegExp) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10545 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.escaperegexp "See the npm package")

Escapes the `RegExp` special characters "\", "/", "^", "$", ".", "|", "?", "*", "+", "(", ")", "[", "]", "{" and "}" in `string`.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to escape.

#### Returns

_(string)_: Returns the escaped string.

#### Example

```
_.escapeRegExp('[lodash](https://lodash.com/)');// → '\[lodash\]\(https:\/\/lodash\.com\/\)'
```

* * *

</div>

<div>

### <a id="kebabCase"></a>`_.<span class="me1">kebabCase</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#kebabCase) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10571 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.kebabcase "See the npm package")

Converts `string` to [kebab case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles).

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to convert.

#### Returns

_(string)_: Returns the kebab cased string.

#### Example

```
_.kebabCase('Foo Bar');// → 'foo-bar'_.kebabCase('fooBar');// → 'foo-bar'_.kebabCase('__foo_bar__');// → 'foo-bar'
```

* * *

</div>

<div>

### <a id="pad"></a>`_.<span class="me1">pad</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>length<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>chars<span class="sy0">=</span><span class="st0">' '</span><span class="br0">]</span><span class="br0">)</span>`

[#](#pad) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10597 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.pad "See the npm package")

Pads `string` on the left and right sides if it’s shorter than `length`. Padding characters are truncated if they can’t be evenly divided by `length`.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to pad.
2.  `<span class="br0">[</span>length<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The padding length.
3.  `<span class="br0">[</span>chars<span class="sy0">=</span><span class="st0">' '</span><span class="br0">]</span>` _(string)_: The string used as padding.

#### Returns

_(string)_: Returns the padded string.

#### Example

```
_.pad('abc', 8);// → '  abc   '_.pad('abc', 8, '_-');// → '_-abc_-_'_.pad('abc', 3);// → 'abc'
```

* * *

</div>

<div>

### <a id="padLeft"></a>`_.<span class="me1">padLeft</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>length<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>chars<span class="sy0">=</span><span class="st0">' '</span><span class="br0">]</span><span class="br0">)</span>`

[#](#padLeft) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10635 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.padleft "See the npm package")

Pads `string` on the left side if it’s shorter than `length`. Padding characters are truncated if they exceed `length`.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to pad.
2.  `<span class="br0">[</span>length<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The padding length.
3.  `<span class="br0">[</span>chars<span class="sy0">=</span><span class="st0">' '</span><span class="br0">]</span>` _(string)_: The string used as padding.

#### Returns

_(string)_: Returns the padded string.

#### Example

```
_.padLeft('abc', 6);// → '   abc'_.padLeft('abc', 6, '_-');// → '_-_abc'_.padLeft('abc', 3);// → 'abc'
```

* * *

</div>

<div>

### <a id="padRight"></a>`_.<span class="me1">padRight</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>length<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>chars<span class="sy0">=</span><span class="st0">' '</span><span class="br0">]</span><span class="br0">)</span>`

[#](#padRight) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10659 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.padright "See the npm package")

Pads `string` on the right side if it’s shorter than `length`. Padding characters are truncated if they exceed `length`.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to pad.
2.  `<span class="br0">[</span>length<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The padding length.
3.  `<span class="br0">[</span>chars<span class="sy0">=</span><span class="st0">' '</span><span class="br0">]</span>` _(string)_: The string used as padding.

#### Returns

_(string)_: Returns the padded string.

#### Example

```
_.padRight('abc', 6);// → 'abc   '_.padRight('abc', 6, '_-');// → 'abc_-_'_.padRight('abc', 3);// → 'abc'
```

* * *

</div>

<div>

### <a id="parseInt"></a>`_.<span class="me1">parseInt</span><span class="br0">(</span>string<span class="sy0">,</span> <span class="br0">[</span>radix<span class="br0">]</span><span class="br0">)</span>`

[#](#parseInt) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10684 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.parseint "See the npm package")

Converts `string` to an integer of the specified radix. If `radix` is `undefined` or `0`, a `radix` of `<span class="nu0">10</span>` is used unless `value` is a hexadecimal, in which case a `radix` of `<span class="nu0">16</span>` is used.

**Note:** This method aligns with the [ES5 implementation](https://es5.github.io/#E) of `parseInt`.

#### Arguments

1.  `string` _(string)_: The string to convert.
2.  `<span class="br0">[</span>radix<span class="br0">]</span>` _(number)_: The radix to interpret `value` by.

#### Returns

_(number)_: Returns the converted integer.

#### Example

```
_.parseInt('08');// → 8_.map(['6', '08', '10'], _.parseInt);// → [6, 8, 10]
```

* * *

</div>

<div>

### <a id="repeat"></a>`_.<span class="me1">repeat</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="sy0">,</span> <span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span><span class="br0">)</span>`

[#](#repeat) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10717 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.repeat "See the npm package")

Repeats the given string `n` times.

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to repeat.
2.  `<span class="br0">[</span>n<span class="sy0">=</span><span class="nu0">0</span><span class="br0">]</span>` _(number)_: The number of times to repeat the string.

#### Returns

_(string)_: Returns the repeated string.

#### Example

```
_.repeat('*', 3);// → '***'_.repeat('abc', 2);// → 'abcabc'_.repeat('abc', 0);// → ''
```

* * *

</div>

<div>

### <a id="snakeCase"></a>`_.<span class="me1">snakeCase</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#snakeCase) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10756 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.snakecase "See the npm package")

Converts `string` to [snake case](https://en.wikipedia.org/wiki/Snake_case).

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to convert.

#### Returns

_(string)_: Returns the snake cased string.

#### Example

```
_.snakeCase('Foo Bar');// → 'foo_bar'_.snakeCase('fooBar');// → 'foo_bar'_.snakeCase('--foo-bar');// → 'foo_bar'
```

* * *

</div>

<div>

### <a id="startCase"></a>`_.<span class="me1">startCase</span><span class="br0">(</span><span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span><span class="br0">)</span>`

[#](#startCase) [Ⓢ](https://github.com/lodash/lodash/blob/3.10.1/lodash.src.js#L10779 "View in source") [Ⓣ](#docs "Jump back to the TOC.") [Ⓝ](https://www.npmjs.com/package/lodash.startcase "See the npm package")

Converts `string` to [start case](https://en.wikipedia.org/wiki/Letter_case#Stylistic_or_specialised_usage).

#### Arguments

1.  `<span class="br0">[</span>string<span class="sy0">=</span><span class="st0">''</span><span class="br0">]</span>` _(string)_: The string to convert.

#### Returns

_(string)_: Returns the start cased string.

#### Example

```
_.startCase('--foo-bar');
```

</div>

</div>

</div>