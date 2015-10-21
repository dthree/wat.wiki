<div id="sidebar" class="interface">[Underscore.js <span class="version">(1.8.3)</span>](#)

*   » [GitHub Repository](https://github.com/jashkenas/underscore)
*   » [Annotated Source](docs/underscore.html)
*   » [Underscore-contrib](http://documentcloud.github.io/underscore-contrib/)

[Introduction](#) [Collections](#collections)

*   - [each](#each)
*   - [map](#map)
*   - [reduce](#reduce)
*   - [reduceRight](#reduceRight)
*   - [find](#find)
*   - [filter](#filter)
*   - [where](#where)
*   - [findWhere](#findWhere)
*   - [reject](#reject)
*   - [every](#every)
*   - [some](#some)
*   - [contains](#contains)
*   - [invoke](#invoke)
*   - [pluck](#pluck)
*   - [max](#max)
*   - [min](#min)
*   - [sortBy](#sortBy)
*   - [groupBy](#groupBy)
*   - [indexBy](#indexBy)
*   - [countBy](#countBy)
*   - [shuffle](#shuffle)
*   - [sample](#sample)
*   - [toArray](#toArray)
*   - [size](#size)
*   - [partition](#partition)

[Arrays](#arrays)

*   - [first](#first)
*   - [initial](#initial)
*   - [last](#last)
*   - [rest](#rest)
*   - [compact](#compact)
*   - [flatten](#flatten)
*   - [without](#without)
*   - [union](#union)
*   - [intersection](#intersection)
*   - [difference](#difference)
*   - [uniq](#uniq)
*   - [zip](#zip)
*   - [unzip](#unzip)
*   - [object](#object)
*   - [indexOf](#indexOf)
*   - [lastIndexOf](#lastIndexOf)
*   - [sortedIndex](#sortedIndex)
*   - [findIndex](#findIndex)
*   - [findLastIndex](#findLastIndex)
*   - [range](#range)

[Functions](#functions)

*   - [bind](#bind)
*   - [bindAll](#bindAll)
*   - [partial](#partial)
*   - [memoize](#memoize)
*   - [delay](#delay)
*   - [defer](#defer)
*   - [throttle](#throttle)
*   - [debounce](#debounce)
*   - [once](#once)
*   - [after](#after)
*   - [before](#before)
*   - [wrap](#wrap)
*   - [negate](#negate)
*   - [compose](#compose)

[Objects](#objects)

*   - [keys](#keys)
*   - [allKeys](#allKeys)
*   - [values](#values)
*   - [mapObject](#mapObject)
*   - [pairs](#pairs)
*   - [invert](#invert)
*   - [create](#create)
*   - [functions](#object-functions)
*   - [findKey](#findKey)
*   - [extend](#extend)
*   - [extendOwn](#extendOwn)
*   - [pick](#pick)
*   - [omit](#omit)
*   - [defaults](#defaults)
*   - [clone](#clone)
*   - [tap](#tap)
*   - [has](#has)
*   - [matcher](#matcher)
*   - [property](#property)
*   - [propertyOf](#propertyOf)
*   - [isEqual](#isEqual)
*   - [isMatch](#isMatch)
*   - [isEmpty](#isEmpty)
*   - [isElement](#isElement)
*   - [isArray](#isArray)
*   - [isObject](#isObject)
*   - [isArguments](#isArguments)
*   - [isFunction](#isFunction)
*   - [isString](#isString)
*   - [isNumber](#isNumber)
*   - [isFinite](#isFinite)
*   - [isBoolean](#isBoolean)
*   - [isDate](#isDate)
*   - [isRegExp](#isRegExp)
*   - [isNaN](#isNaN)
*   - [isNull](#isNull)
*   - [isUndefined](#isUndefined)

[Utility](#utility)

*   - [noConflict](#noConflict)
*   - [identity](#identity)
*   - [constant](#constant)
*   - [noop](#noop)
*   - [times](#times)
*   - [random](#random)
*   - [mixin](#mixin)
*   - [iteratee](#iteratee)
*   - [uniqueId](#uniqueId)
*   - [escape](#escape)
*   - [unescape](#unescape)
*   - [result](#result)
*   - [now](#now)
*   - [template](#template)

[Chaining](#chaining)

*   - [chain](#chain)
*   - [value](#value)

[Links](#links) [Change Log](#changelog)</div>

<div class="container">

![Underscore.js](docs/images/underscore.png)

[Underscore](http://github.com/jashkenas/underscore/) is a JavaScript library that provides a whole mess of useful functional programming helpers without extending any built-in objects. It’s the answer to the question: “If I sit down in front of a blank HTML page, and want to start being productive immediately, what do I need?” … and the tie to go along with [jQuery](http://jquery.com)'s tux and [Backbone](http://backbonejs.org)'s suspenders.

Underscore provides over 100 functions that support both your favorite workaday functional helpers: **map**, **filter**, **invoke** — as well as more specialized goodies: function binding, javascript templating, creating quick indexes, deep equality testing, and so on.

A complete [Test Suite](test/) is included for your perusal.

You may also read through the [annotated source code](docs/underscore.html).

Enjoying Underscore, and want to _turn it up to 11?_ Try [Underscore-contrib](http://documentcloud.github.io/underscore-contrib/).

The project is [hosted on GitHub](https://github.com/jashkenas/underscore). You can report bugs and discuss features on the [issues page](https://github.com/jashkenas/underscore/issues), or on Freenode in the <tt>#documentcloud</tt> channel.

_Underscore is an open-source component of [DocumentCloud](http://documentcloud.org/)._

## Downloads _(Right-click, and use "Save As")_

| [Development Version (1.8.3)](underscore.js) | _52kb, Uncompressed with Plentiful Comments_ |
| [Production Version (1.8.3)](underscore-min.js) | _5.7kb, Minified and Gzipped_  <small>([Source Map](underscore-min.map))</small> |
| [Edge Version](https://raw.github.com/jashkenas/underscore/master/underscore.js) | _Unreleased, current <tt>master</tt>, use at your own risk_ |

## Installation

*   **Node.js** <tt>npm install underscore</tt>
*   **Meteor.js** <tt>meteor add underscore</tt>
*   **Require.js** <tt>require(["underscore"], ...</tt>
*   **Bower** <tt>bower install underscore</tt>
*   **Component** <tt>component install jashkenas/underscore</tt>

<div id="documentation">

## Collection Functions (Arrays or Objects)

**each**`_.each(list, iteratee, [context])` <span class="alias">Alias: **forEach**</span>
Iterates over a **list** of elements, yielding each in turn to an **iteratee** function. The **iteratee** is bound to the **context** object, if one is passed. Each invocation of **iteratee** is called with three arguments: <tt>(element, index, list)</tt>. If **list** is a JavaScript object, **iteratee**'s arguments will be <tt>(value, key, list)</tt>. Returns the **list** for chaining.

<pre>_.each([1, 2, 3], alert);
=> alerts each number in turn...
_.each({one: 1, two: 2, three: 3}, alert);
=> alerts each number value in turn...</pre>

_Note: Collection functions work on arrays, objects, and array-like objects such as_ <tt>arguments</tt>, <tt>NodeList</tt> _and similar. But it works by duck-typing, so avoid passing objects with a numeric <tt>length</tt> property. It's also good to note that an <tt>each</tt> loop cannot be broken out of — to break, use **_.find** instead._

**map**`_.map(list, iteratee, [context])` <span class="alias">Alias: **collect**</span>
Produces a new array of values by mapping each value in **list** through a transformation function (**iteratee**). The <tt>iteratee</tt> is passed three arguments: the <tt>value</tt>, then the <tt>index</tt> (or <tt>key</tt>) of the iteration, and finally a reference to the entire <tt>list</tt>.

<pre>_.map([1, 2, 3], function(num){ return num * 3; });
=> [3, 6, 9]
_.map({one: 1, two: 2, three: 3}, function(num, key){ return num * 3; });
=> [3, 6, 9]
_.map([[1, 2], [3, 4]], _.first);
=> [1, 3]</pre>

**reduce**`_.reduce(list, iteratee, [memo], [context])` <span class="alias">Aliases: **inject, foldl**</span>
Also known as **inject** and **foldl**, reduce boils down a **list** of values into a single value. **Memo** is the initial state of the reduction, and each successive step of it should be returned by **iteratee**. The iteratee is passed four arguments: the <tt>memo</tt>, then the <tt>value</tt> and <tt>index</tt> (or key) of the iteration, and finally a reference to the entire <tt>list</tt>.

If no memo is passed to the initial invocation of reduce, the iteratee is not invoked on the first element of the list. The first element is instead passed as the memo in the invocation of the iteratee on the next element in the list.

<pre>var sum = _.reduce([1, 2, 3], function(memo, num){ return memo + num; }, 0);
=> 6
</pre>

**reduceRight**`_.reduceRight(list, iteratee, memo, [context])` <span class="alias">Alias: **foldr**</span>
The right-associative version of **reduce**. Delegates to the JavaScript 1.8 version of **reduceRight**, if it exists. **Foldr** is not as useful in JavaScript as it would be in a language with lazy evaluation.

<pre>var list = [[0, 1], [2, 3], [4, 5]];
var flat = _.reduceRight(list, function(a, b) { return a.concat(b); }, []);
=> [4, 5, 2, 3, 0, 1]
</pre>

**find**`_.find(list, predicate, [context])` <span class="alias">Alias: **detect**</span>
Looks through each value in the **list**, returning the first one that passes a truth test (**predicate**), or <tt>undefined</tt> if no value passes the test. The function returns as soon as it finds an acceptable element, and doesn't traverse the entire list.

<pre>var even = _.find([1, 2, 3, 4, 5, 6], function(num){ return num % 2 == 0; });
=> 2
</pre>

**filter**`_.filter(list, predicate, [context])` <span class="alias">Alias: **select**</span>
Looks through each value in the **list**, returning an array of all the values that pass a truth test (**predicate**).

<pre>var evens = _.filter([1, 2, 3, 4, 5, 6], function(num){ return num % 2 == 0; });
=> [2, 4, 6]
</pre>

**where**`_.where(list, properties)`
Looks through each value in the **list**, returning an array of all the values that contain all of the key-value pairs listed in **properties**.

<pre>_.where(listOfPlays, {author: "Shakespeare", year: 1611});
=> [{title: "Cymbeline", author: "Shakespeare", year: 1611},
    {title: "The Tempest", author: "Shakespeare", year: 1611}]
</pre>

**findWhere**`_.findWhere(list, properties)`
Looks through the **list** and returns the _first_ value that matches all of the key-value pairs listed in **properties**.

If no match is found, or if **list** is empty, _undefined_ will be returned.

<pre>_.findWhere(publicServicePulitzers, {newsroom: "The New York Times"});
=> {year: 1918, newsroom: "The New York Times",
  reason: "For its public service in publishing in full so many official reports,
  documents and speeches by European statesmen relating to the progress and
  conduct of the war."}
</pre>

**reject**`_.reject(list, predicate, [context])`
Returns the values in **list** without the elements that the truth test (**predicate**) passes. The opposite of **filter**.

<pre>var odds = _.reject([1, 2, 3, 4, 5, 6], function(num){ return num % 2 == 0; });
=> [1, 3, 5]
</pre>

**every**`_.every(list, [predicate], [context])` <span class="alias">Alias: **all**</span>
Returns _true_ if all of the values in the **list** pass the **predicate** truth test.

<pre>_.every([true, 1, null, 'yes'], _.identity);
=> false
</pre>

**some**`_.some(list, [predicate], [context])` <span class="alias">Alias: **any**</span>
Returns _true_ if any of the values in the **list** pass the **predicate** truth test. Short-circuits and stops traversing the list if a true element is found.

<pre>_.some([null, 0, 'yes', false]);
=> true
</pre>

**contains**`_.contains(list, value, [fromIndex])` <span class="alias">Alias: **includes**</span>
Returns _true_ if the **value** is present in the **list**. Uses **indexOf** internally, if **list** is an Array. Use **fromIndex** to start your search at a given index.

<pre>_.contains([1, 2, 3], 3);
=> true
</pre>

**invoke**`_.invoke(list, methodName, *arguments)`
Calls the method named by **methodName** on each value in the **list**. Any extra arguments passed to **invoke** will be forwarded on to the method invocation.

<pre>_.invoke([[5, 1, 7], [3, 2, 1]], 'sort');
=> [[1, 5, 7], [1, 2, 3]]
</pre>

**pluck**`_.pluck(list, propertyName)`
A convenient version of what is perhaps the most common use-case for **map**: extracting a list of property values.

<pre>var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
_.pluck(stooges, 'name');
=> ["moe", "larry", "curly"]
</pre>

**max**`_.max(list, [iteratee], [context])`
Returns the maximum value in **list**. If an **iteratee** function is provided, it will be used on each value to generate the criterion by which the value is ranked. _-Infinity_ is returned if **list** is empty, so an [isEmpty](#isEmpty) guard may be required.

<pre>var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
_.max(stooges, function(stooge){ return stooge.age; });
=> {name: 'curly', age: 60};
</pre>

**min**`_.min(list, [iteratee], [context])`
Returns the minimum value in **list**. If an **iteratee** function is provided, it will be used on each value to generate the criterion by which the value is ranked. _Infinity_ is returned if **list** is empty, so an [isEmpty](#isEmpty) guard may be required.

<pre>var numbers = [10, 5, 100, 2, 1000];
_.min(numbers);
=> 2
</pre>

**sortBy**`_.sortBy(list, iteratee, [context])`
Returns a (stably) sorted copy of **list**, ranked in ascending order by the results of running each value through **iteratee**. iteratee may also be the string name of the property to sort by (eg. <tt>length</tt>).

<pre>_.sortBy([1, 2, 3, 4, 5, 6], function(num){ return Math.sin(num); });
=> [5, 4, 6, 3, 1, 2]

var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
_.sortBy(stooges, 'name');
=> [{name: 'curly', age: 60}, {name: 'larry', age: 50}, {name: 'moe', age: 40}];
</pre>

**groupBy**`_.groupBy(list, iteratee, [context])`
Splits a collection into sets, grouped by the result of running each value through **iteratee**. If **iteratee** is a string instead of a function, groups by the property named by **iteratee** on each of the values.

<pre>_.groupBy([1.3, 2.1, 2.4], function(num){ return Math.floor(num); });
=> {1: [1.3], 2: [2.1, 2.4]}

_.groupBy(['one', 'two', 'three'], 'length');
=> {3: ["one", "two"], 5: ["three"]}
</pre>

**indexBy**`_.indexBy(list, iteratee, [context])`
Given a **list**, and an **iteratee** function that returns a key for each element in the list (or a property name), returns an object with an index of each item. Just like [groupBy](#groupBy), but for when you know your keys are unique.

<pre>var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
_.indexBy(stooges, 'age');
=> {
  "40": {name: 'moe', age: 40},
  "50": {name: 'larry', age: 50},
  "60": {name: 'curly', age: 60}
}
</pre>

**countBy**`_.countBy(list, iteratee, [context])`
Sorts a list into groups and returns a count for the number of objects in each group. Similar to <tt>groupBy</tt>, but instead of returning a list of values, returns a count for the number of values in that group.

<pre>_.countBy([1, 2, 3, 4, 5], function(num) {
  return num % 2 == 0 ? 'even': 'odd';
});
=> {odd: 3, even: 2}
</pre>

**shuffle**`_.shuffle(list)`
Returns a shuffled copy of the **list**, using a version of the [Fisher-Yates shuffle](http://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle).

<pre>_.shuffle([1, 2, 3, 4, 5, 6]);
=> [4, 1, 6, 3, 5, 2]
</pre>

**sample**`_.sample(list, [n])`
Produce a random sample from the **list**. Pass a number to return **n** random elements from the list. Otherwise a single random item will be returned.

<pre>_.sample([1, 2, 3, 4, 5, 6]);
=> 4

_.sample([1, 2, 3, 4, 5, 6], 3);
=> [1, 6, 2]
</pre>

**toArray**`_.toArray(list)`
Creates a real Array from the **list** (anything that can be iterated over). Useful for transmuting the **arguments** object.

<pre>(function(){ return _.toArray(arguments).slice(1); })(1, 2, 3, 4);
=> [2, 3, 4]
</pre>

**size**`_.size(list)`
Return the number of values in the **list**.

<pre>_.size({one: 1, two: 2, three: 3});
=> 3
</pre>

**partition**`_.partition(array, predicate)`
Split **array** into two arrays: one whose elements all satisfy **predicate** and one whose elements all do not satisfy **predicate**.

<pre>_.partition([0, 1, 2, 3, 4, 5], isOdd);
=> [[1, 3, 5], [0, 2, 4]]
</pre>

## Array Functions

_Note: All array functions will also work on the **arguments** object. However, Underscore functions are not designed to work on "sparse" arrays._

**first**`_.first(array, [n])` <span class="alias">Alias: **head**, **take**</span>
Returns the first element of an **array**. Passing **n** will return the first **n** elements of the array.

<pre>_.first([5, 4, 3, 2, 1]);
=> 5
</pre>

**initial**`_.initial(array, [n])`
Returns everything but the last entry of the array. Especially useful on the arguments object. Pass **n** to exclude the last **n** elements from the result.

<pre>_.initial([5, 4, 3, 2, 1]);
=> [5, 4, 3, 2]
</pre>

**last**`_.last(array, [n])`
Returns the last element of an **array**. Passing **n** will return the last **n** elements of the array.

<pre>_.last([5, 4, 3, 2, 1]);
=> 1
</pre>

**rest**`_.rest(array, [index])` <span class="alias">Alias: **tail, drop**</span>
Returns the **rest** of the elements in an array. Pass an **index** to return the values of the array from that index onward.

<pre>_.rest([5, 4, 3, 2, 1]);
=> [4, 3, 2, 1]
</pre>

**compact**`_.compact(array)`
Returns a copy of the **array** with all falsy values removed. In JavaScript, _false_, _null_, _0_, _""_, _undefined_ and _NaN_ are all falsy.

<pre>_.compact([0, 1, false, 2, '', 3]);
=> [1, 2, 3]
</pre>

**flatten**`_.flatten(array, [shallow])`
Flattens a nested **array** (the nesting can be to any depth). If you pass **shallow**, the array will only be flattened a single level.

<pre>_.flatten([1, [2], [3, [[4]]]]);
=> [1, 2, 3, 4];

_.flatten([1, [2], [3, [[4]]]], true);
=> [1, 2, 3, [[4]]];
</pre>

**without**`_.without(array, *values)`
Returns a copy of the **array** with all instances of the **values** removed.

<pre>_.without([1, 2, 1, 0, 3, 1, 4], 0, 1);
=> [2, 3, 4]
</pre>

**union**`_.union(*arrays)`
Computes the union of the passed-in **arrays**: the list of unique items, in order, that are present in one or more of the **arrays**.

<pre>_.union([1, 2, 3], [101, 2, 1, 10], [2, 1]);
=> [1, 2, 3, 101, 10]
</pre>

**intersection**`_.intersection(*arrays)`
Computes the list of values that are the intersection of all the **arrays**. Each value in the result is present in each of the **arrays**.

<pre>_.intersection([1, 2, 3], [101, 2, 1, 10], [2, 1]);
=> [1, 2]
</pre>

**difference**`_.difference(array, *others)`
Similar to **without**, but returns the values from **array** that are not present in the **other** arrays.

<pre>_.difference([1, 2, 3, 4, 5], [5, 2, 10]);
=> [1, 3, 4]
</pre>

**uniq**`_.uniq(array, [isSorted], [iteratee])` <span class="alias">Alias: **unique**</span>
Produces a duplicate-free version of the **array**, using _===_ to test object equality. In particular only the first occurence of each value is kept. If you know in advance that the **array** is sorted, passing _true_ for **isSorted** will run a much faster algorithm. If you want to compute unique items based on a transformation, pass an **iteratee** function.

<pre>_.uniq([1, 2, 1, 4, 1, 3]);
=> [1, 2, 4, 3]
</pre>

**zip**`_.zip(*arrays)`
Merges together the values of each of the **arrays** with the values at the corresponding position. Useful when you have separate data sources that are coordinated through matching array indexes. If you're working with a matrix of nested arrays, <tt>_.zip.apply</tt> can transpose the matrix in a similar fashion.

<pre>_.zip(['moe', 'larry', 'curly'], [30, 40, 50], [true, false, false]);
=> [["moe", 30, true], ["larry", 40, false], ["curly", 50, false]]

</pre>

**unzip**`_.unzip(*arrays)`
The opposite of [zip](#zip). Given a number of **arrays**, returns a series of new arrays, the first of which contains all of the first elements in the input arrays, the second of which contains all of the second elements, and so on. Use with <tt>apply</tt> to pass in an array of arrays.

<pre>_.unzip([['moe', 'larry', 'curly'], [30, 40, 50], [true, false, false]])
=> ["moe", 30, true], ["larry", 40, false], ["curly", 50, false]
</pre>

**object**`_.object(list, [values])`
Converts arrays into objects. Pass either a single list of <tt>[key, value]</tt> pairs, or a list of keys, and a list of values. If duplicate keys exist, the last value wins.

<pre>_.object(['moe', 'larry', 'curly'], [30, 40, 50]);
=> {moe: 30, larry: 40, curly: 50}

_.object([['moe', 30], ['larry', 40], ['curly', 50]]);
=> {moe: 30, larry: 40, curly: 50}
</pre>

**indexOf**`_.indexOf(array, value, [isSorted])`
Returns the index at which **value** can be found in the **array**, or _-1_ if value is not present in the **array**. If you're working with a large array, and you know that the array is already sorted, pass <tt>true</tt> for **isSorted** to use a faster binary search ... or, pass a number as the third argument in order to look for the first matching value in the array after the given index.

<pre>_.indexOf([1, 2, 3], 2);
=> 1
</pre>

**lastIndexOf**`_.lastIndexOf(array, value, [fromIndex])`
Returns the index of the last occurrence of **value** in the **array**, or _-1_ if value is not present. Pass **fromIndex** to start your search at a given index.

<pre>_.lastIndexOf([1, 2, 3, 1, 2, 3], 2);
=> 4
</pre>

**sortedIndex**`_.sortedIndex(list, value, [iteratee], [context])`
Uses a binary search to determine the index at which the **value** _should_ be inserted into the **list** in order to maintain the **list**'s sorted order. If an **iteratee** function is provided, it will be used to compute the sort ranking of each value, including the **value** you pass. The iteratee may also be the string name of the property to sort by (eg. <tt>length</tt>).

<pre>_.sortedIndex([10, 20, 30, 40, 50], 35);
=> 3

var stooges = [{name: 'moe', age: 40}, {name: 'curly', age: 60}];
_.sortedIndex(stooges, {name: 'larry', age: 50}, 'age');
=> 1
</pre>

**findIndex**`_.findIndex(array, predicate, [context])`
Similar to [<tt>_.indexOf</tt>](#indexOf), returns the first index where the **predicate** truth test passes; otherwise returns _-1_.

<pre>_.findIndex([4, 6, 8, 12], isPrime);
=> -1 // not found
_.findIndex([4, 6, 7, 12], isPrime);
=> 2
</pre>

**findLastIndex**`_.findLastIndex(array, predicate, [context])`
Like [<tt>_.findIndex</tt>](#findIndex) but iterates the array in reverse, returning the index closest to the end where the **predicate** truth test passes.

<pre>var users = [{'id': 1, 'name': 'Bob', 'last': 'Brown'},
             {'id': 2, 'name': 'Ted', 'last': 'White'},
             {'id': 3, 'name': 'Frank', 'last': 'James'},
             {'id': 4, 'name': 'Ted', 'last': 'Jones'}];
_.findLastIndex(users, {
  name: 'Ted'
});
=> 3
</pre>

**range**`_.range([start], stop, [step])`
A function to create flexibly-numbered lists of integers, handy for <tt>each</tt> and <tt>map</tt> loops. **start**, if omitted, defaults to _0_; **step** defaults to _1_. Returns a list of integers from **start** (inclusive) to **stop** (exclusive), incremented (or decremented) by **step**, exclusive. Note that ranges that **stop** before they **start** are considered to be zero-length instead of negative — if you'd like a negative range, use a negative **step**.

<pre>_.range(10);
=> [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
_.range(1, 11);
=> [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
_.range(0, 30, 5);
=> [0, 5, 10, 15, 20, 25]
_.range(0, -10, -1);
=> [0, -1, -2, -3, -4, -5, -6, -7, -8, -9]
_.range(0);
=> []
</pre>

## Function (uh, ahem) Functions

**bind**`_.bind(function, object, *arguments)`
Bind a **function** to an **object**, meaning that whenever the function is called, the value of _this_ will be the **object**. Optionally, pass **arguments** to the **function** to pre-fill them, also known as **partial application**. For partial application without context binding, use [partial](#partial).

<pre>var func = function(greeting){ return greeting + ': ' + this.name };
func = _.bind(func, {name: 'moe'}, 'hi');
func();
=> 'hi: moe'
</pre>

**bindAll**`_.bindAll(object, *methodNames)`
Binds a number of methods on the **object**, specified by **methodNames**, to be run in the context of that object whenever they are invoked. Very handy for binding functions that are going to be used as event handlers, which would otherwise be invoked with a fairly useless _this_. **methodNames** are required.

<pre>var buttonView = {
  label  : 'underscore',
  onClick: function(){ alert('clicked: ' + this.label); },
  onHover: function(){ console.log('hovering: ' + this.label); }
};
_.bindAll(buttonView, 'onClick', 'onHover');
// When the button is clicked, this.label will have the correct value.
jQuery('#underscore_button').bind('click', buttonView.onClick);
</pre>

**partial**`_.partial(function, *arguments)`
Partially apply a function by filling in any number of its **arguments**, _without_ changing its dynamic <tt>this</tt> value. A close cousin of [bind](#bind). You may pass <tt>_</tt> in your list of **arguments** to specify an argument that should not be pre-filled, but left open to supply at call-time.

<pre>var subtract = function(a, b) { return b - a; };
sub5 = _.partial(subtract, 5);
sub5(20);
=> 15

// Using a placeholder
subFrom20 = _.partial(subtract, _, 20);
subFrom20(5);
=> 15
</pre>

**memoize**`_.memoize(function, [hashFunction])`
Memoizes a given **function** by caching the computed result. Useful for speeding up slow-running computations. If passed an optional **hashFunction**, it will be used to compute the hash key for storing the result, based on the arguments to the original function. The default **hashFunction** just uses the first argument to the memoized function as the key. The cache of memoized values is available as the <tt>cache</tt> property on the returned function.

<pre>var fibonacci = _.memoize(function(n) {
  return n < 2 ? n: fibonacci(n - 1) + fibonacci(n - 2);
});
</pre>

**delay**`_.delay(function, wait, *arguments)`
Much like **setTimeout**, invokes **function** after **wait** milliseconds. If you pass the optional **arguments**, they will be forwarded on to the **function** when it is invoked.

<pre>var log = _.bind(console.log, console);
_.delay(log, 1000, 'logged later');
=> 'logged later' // Appears after one second.
</pre>

**defer**`_.defer(function, *arguments)`
Defers invoking the **function** until the current call stack has cleared, similar to using **setTimeout** with a delay of 0\. Useful for performing expensive computations or HTML rendering in chunks without blocking the UI thread from updating. If you pass the optional **arguments**, they will be forwarded on to the **function** when it is invoked.

<pre>_.defer(function(){ alert('deferred'); });
// Returns from the function before the alert runs.
</pre>

**throttle**`_.throttle(function, wait, [options])`
Creates and returns a new, throttled version of the passed function, that, when invoked repeatedly, will only actually call the original function at most once per every **wait** milliseconds. Useful for rate-limiting events that occur faster than you can keep up with.

By default, **throttle** will execute the function as soon as you call it for the first time, and, if you call it again any number of times during the **wait** period, as soon as that period is over. If you'd like to disable the leading-edge call, pass <tt>{leading: false}</tt>, and if you'd like to disable the execution on the trailing-edge, pass
<tt>{trailing: false}</tt>.

<pre>var throttled = _.throttle(updatePosition, 100);
$(window).scroll(throttled);
</pre>

**debounce**`_.debounce(function, wait, [immediate])`
Creates and returns a new debounced version of the passed function which will postpone its execution until after **wait** milliseconds have elapsed since the last time it was invoked. Useful for implementing behavior that should only happen _after_ the input has stopped arriving. For example: rendering a preview of a Markdown comment, recalculating a layout after the window has stopped being resized, and so on.

Pass <tt>true</tt> for the **immediate** argument to cause **debounce** to trigger the function on the leading instead of the trailing edge of the **wait** interval. Useful in circumstances like preventing accidental double-clicks on a "submit" button from firing a second time.

<pre>var lazyLayout = _.debounce(calculateLayout, 300);
$(window).resize(lazyLayout);
</pre>

**once**`_.once(function)`
Creates a version of the function that can only be called one time. Repeated calls to the modified function will have no effect, returning the value from the original call. Useful for initialization functions, instead of having to set a boolean flag and then check it later.

<pre>var initialize = _.once(createApplication);
initialize();
initialize();
// Application is only created once.
</pre>

**after**`_.after(count, function)`
Creates a version of the function that will only be run after first being called **count** times. Useful for grouping asynchronous responses, where you want to be sure that all the async calls have finished, before proceeding.

<pre>var renderNotes = _.after(notes.length, render);
_.each(notes, function(note) {
  note.asyncSave({success: renderNotes});
});
// renderNotes is run once, after all notes have saved.
</pre>

**before**`_.before(count, function)`
Creates a version of the function that can be called no more than **count** times. The result of the last function call is memoized and returned when **count** has been reached.

<pre>var monthlyMeeting = _.before(3, askForRaise);
monthlyMeeting();
monthlyMeeting();
monthlyMeeting();
// the result of any subsequent calls is the same as the second call
</pre>

**wrap**`_.wrap(function, wrapper)`
Wraps the first **function** inside of the **wrapper** function, passing it as the first argument. This allows the **wrapper** to execute code before and after the **function** runs, adjust the arguments, and execute it conditionally.

<pre>var hello = function(name) { return "hello: " + name; };
hello = _.wrap(hello, function(func) {
  return "before, " + func("moe") + ", after";
});
hello();
=> 'before, hello: moe, after'
</pre>

**negate**`_.negate(predicate)`
Returns a new negated version of the **predicate** function.

<pre>var isFalsy = _.negate(Boolean);
_.find([-2, -1, 0, 1, 2], isFalsy);
=> 0
</pre>

**compose**`_.compose(*functions)`
Returns the composition of a list of **functions**, where each function consumes the return value of the function that follows. In math terms, composing the functions _f()_, _g()_, and _h()_ produces _f(g(h()))_.

<pre>var greet    = function(name){ return "hi: " + name; };
var exclaim  = function(statement){ return statement.toUpperCase() + "!"; };
var welcome = _.compose(greet, exclaim);
welcome('moe');
=> 'hi: MOE!'
</pre>

## Object Functions

**keys**`_.keys(object)`
Retrieve all the names of the **object**'s own enumerable properties.

<pre>_.keys({one: 1, two: 2, three: 3});
=> ["one", "two", "three"]
</pre>

**allKeys**`_.allKeys(object)`
Retrieve _all_ the names of **object**'s own and inherited properties.

<pre>function Stooge(name) {
  this.name = name;
}
Stooge.prototype.silly = true;
_.allKeys(new Stooge("Moe"));
=> ["name", "silly"]
</pre>

**values**`_.values(object)`
Return all of the values of the **object**'s own properties.

<pre>_.values({one: 1, two: 2, three: 3});
=> [1, 2, 3]
</pre>

**mapObject**`_.mapObject(object, iteratee, [context])`
Like [map](#map), but for objects. Transform the value of each property in turn.

<pre>_.mapObject({start: 5, end: 12}, function(val, key) {
  return val + 5;
});
=> {start: 10, end: 17}
</pre>

**pairs**`_.pairs(object)`
Convert an object into a list of <tt>[key, value]</tt> pairs.

<pre>_.pairs({one: 1, two: 2, three: 3});
=> [["one", 1], ["two", 2], ["three", 3]]
</pre>

**invert**`_.invert(object)`
Returns a copy of the **object** where the keys have become the values and the values the keys. For this to work, all of your object's values should be unique and string serializable.

<pre>_.invert({Moe: "Moses", Larry: "Louis", Curly: "Jerome"});
=> {Moses: "Moe", Louis: "Larry", Jerome: "Curly"};
</pre>

**create**`_.create(prototype, props)`
Creates a new object with the given prototype, optionally attaching **props** as _own_ properties. Basically, <tt>Object.create</tt>, but without all of the property descriptor jazz.

<pre>var moe = _.create(Stooge.prototype, {name: "Moe"});
</pre>

**functions**`_.functions(object)` <span class="alias">Alias: **methods**</span>
Returns a sorted list of the names of every method in an object — that is to say, the name of every function property of the object.

<pre>_.functions(_);
=> ["all", "any", "bind", "bindAll", "clone", "compact", "compose" ...
</pre>

**findKey**`_.findKey(object, predicate, [context])`
Similar to [<tt>_.findIndex</tt>](#findIndex) but for keys in objects. Returns the _key_ where the **predicate** truth test passes or _undefined_.

**extend**`_.extend(destination, *sources)`
Copy all of the properties **in** the **source** objects over to the **destination** object, and return the **destination** object. It's in-order, so the last source will override properties of the same name in previous arguments.

<pre>_.extend({name: 'moe'}, {age: 50});
=> {name: 'moe', age: 50}
</pre>

**extendOwn**`_.extendOwn(destination, *sources)` <span class="alias">Alias: **assign**</span>
Like **extend**, but only copies _own_ properties over to the destination object.

**pick**`_.pick(object, *keys)`
Return a copy of the **object**, filtered to only have values for the whitelisted **keys** (or array of valid keys). Alternatively accepts a predicate indicating which keys to pick.

<pre>_.pick({name: 'moe', age: 50, userid: 'moe1'}, 'name', 'age');
=> {name: 'moe', age: 50}
_.pick({name: 'moe', age: 50, userid: 'moe1'}, function(value, key, object) {
  return _.isNumber(value);
});
=> {age: 50}
</pre>

**omit**`_.omit(object, *keys)`
Return a copy of the **object**, filtered to omit the blacklisted **keys** (or array of keys). Alternatively accepts a predicate indicating which keys to omit.

<pre>_.omit({name: 'moe', age: 50, userid: 'moe1'}, 'userid');
=> {name: 'moe', age: 50}
_.omit({name: 'moe', age: 50, userid: 'moe1'}, function(value, key, object) {
  return _.isNumber(value);
});
=> {name: 'moe', userid: 'moe1'}
</pre>

**defaults**`_.defaults(object, *defaults)`
Fill in <tt>undefined</tt> properties in **object** with the first value present in the following list of **defaults** objects.

<pre>var iceCream = {flavor: "chocolate"};
_.defaults(iceCream, {flavor: "vanilla", sprinkles: "lots"});
=> {flavor: "chocolate", sprinkles: "lots"}
</pre>

**clone**`_.clone(object)`
Create a shallow-copied clone of the provided _plain_ **object**. Any nested objects or arrays will be copied by reference, not duplicated.

<pre>_.clone({name: 'moe'});
=> {name: 'moe'};
</pre>

**tap**`_.tap(object, interceptor)`
Invokes **interceptor** with the **object**, and then returns **object**. The primary purpose of this method is to "tap into" a method chain, in order to perform operations on intermediate results within the chain.

<pre>_.chain([1,2,3,200])
  .filter(function(num) { return num % 2 == 0; })
  .tap(alert)
  .map(function(num) { return num * num })
  .value();
=> // [2, 200] (alerted)
=> [4, 40000]
</pre>

**has**`_.has(object, key)`
Does the object contain the given key? Identical to <tt>object.hasOwnProperty(key)</tt>, but uses a safe reference to the <tt>hasOwnProperty</tt> function, in case it's been [overridden accidentally](http://www.devthought.com/2012/01/18/an-object-is-not-a-hash/).

<pre>_.has({a: 1, b: 2, c: 3}, "b");
=> true
</pre>

**property**`_.property(key)`
Returns a function that will itself return the <tt>key</tt> property of any passed-in object.

<pre>var stooge = {name: 'moe'};
'moe' === _.property('name')(stooge);
=> true
</pre>

**propertyOf**`_.propertyOf(object)`
Inverse of <tt>_.property</tt>. Takes an object and returns a function which will return the value of a provided property.

<pre>var stooge = {name: 'moe'};
_.propertyOf(stooge)('name');
=> 'moe'</pre>

**matcher**`_.matcher(attrs)` <span class="alias">Alias: **matches**</span>
Returns a predicate function that will tell you if a passed in object contains all of the key/value properties present in **attrs**.

<pre>var ready = _.matcher({selected: true, visible: true});
var readyToGoList = _.filter(list, ready);</pre>

**isEqual**`_.isEqual(object, other)`
Performs an optimized deep comparison between the two objects, to determine if they should be considered equal.

<pre>var stooge = {name: 'moe', luckyNumbers: [13, 27, 34]};
var clone  = {name: 'moe', luckyNumbers: [13, 27, 34]};
stooge == clone;
=> false
_.isEqual(stooge, clone);
=> true
</pre>

**isMatch**`_.isMatch(object, properties)`
Tells you if the keys and values in **properties** are contained in **object**.

<pre>var stooge = {name: 'moe', age: 32};
_.isMatch(stooge, {age: 32});
=> true
</pre>

**isEmpty**`_.isEmpty(object)`
Returns _true_ if an enumerable **object** contains no values (no enumerable own-properties). For strings and array-like objects <tt>_.isEmpty</tt> checks if the length property is 0.

<pre>_.isEmpty([1, 2, 3]);
=> false
_.isEmpty({});
=> true
</pre>

**isElement**`_.isElement(object)`
Returns _true_ if **object** is a DOM element.

<pre>_.isElement(jQuery('body')[0]);
=> true
</pre>

**isArray**`_.isArray(object)`
Returns _true_ if **object** is an Array.

<pre>(function(){ return _.isArray(arguments); })();
=> false
_.isArray([1,2,3]);
=> true
</pre>

**isObject**`_.isObject(value)`
Returns _true_ if **value** is an Object. Note that JavaScript arrays and functions are objects, while (normal) strings and numbers are not.

<pre>_.isObject({});
=> true
_.isObject(1);
=> false
</pre>

**isArguments**`_.isArguments(object)`
Returns _true_ if **object** is an Arguments object.

<pre>(function(){ return _.isArguments(arguments); })(1, 2, 3);
=> true
_.isArguments([1,2,3]);
=> false
</pre>

**isFunction**`_.isFunction(object)`
Returns _true_ if **object** is a Function.

<pre>_.isFunction(alert);
=> true
</pre>

**isString**`_.isString(object)`
Returns _true_ if **object** is a String.

<pre>_.isString("moe");
=> true
</pre>

**isNumber**`_.isNumber(object)`
Returns _true_ if **object** is a Number (including <tt>NaN</tt>).

<pre>_.isNumber(8.4 * 5);
=> true
</pre>

**isFinite**`_.isFinite(object)`
Returns _true_ if **object** is a finite Number.

<pre>_.isFinite(-101);
=> true

_.isFinite(-Infinity);
=> false
</pre>

**isBoolean**`_.isBoolean(object)`
Returns _true_ if **object** is either _true_ or _false_.

<pre>_.isBoolean(null);
=> false
</pre>

**isDate**`_.isDate(object)`
Returns _true_ if **object** is a Date.

<pre>_.isDate(new Date());
=> true
</pre>

**isRegExp**`_.isRegExp(object)`
Returns _true_ if **object** is a RegExp.

<pre>_.isRegExp(/moe/);
=> true
</pre>

**isError**`_.isError(object)`
Returns _true_ if **object** inherrits from an Error.

<pre>try {
  throw new TypeError("Example");
} catch (o_O) {
  _.isError(o_O)
}
=> true
</pre>

**isNaN**`_.isNaN(object)`
Returns _true_ if **object** is _NaN_.
Note: this is not the same as the native **isNaN** function, which will also return true for many other not-number values, such as <tt>undefined</tt>.

<pre>_.isNaN(NaN);
=> true
isNaN(undefined);
=> true
_.isNaN(undefined);
=> false
</pre>

**isNull**`_.isNull(object)`
Returns _true_ if the value of **object** is _null_.

<pre>_.isNull(null);
=> true
_.isNull(undefined);
=> false
</pre>

**isUndefined**`_.isUndefined(value)`
Returns _true_ if **value** is _undefined_.

<pre>_.isUndefined(window.missingVariable);
=> true
</pre>

## Utility Functions

**noConflict**`_.noConflict()`
Give control of the <tt>_</tt> variable back to its previous owner. Returns a reference to the **Underscore** object.

<pre>var underscore = _.noConflict();
</pre>

**identity**`_.identity(value)`
Returns the same value that is used as the argument. In math: <tt>f(x) = x</tt>
This function looks useless, but is used throughout Underscore as a default iteratee.

<pre>var stooge = {name: 'moe'};
stooge === _.identity(stooge);
=> true
</pre>

**constant**`_.constant(value)`
Creates a function that returns the same value that is used as the argument of <tt>_.constant</tt>.

<pre>var stooge = {name: 'moe'};
stooge === _.constant(stooge)();
=> true</pre>

**noop**`_.noop()`
Returns <tt>undefined</tt> irrespective of the arguments passed to it. Useful as the default for optional callback arguments.

<pre>obj.initialize = _.noop;
</pre>

**times**`_.times(n, iteratee, [context])`
Invokes the given iteratee function **n** times. Each invocation of **iteratee** is called with an <tt>index</tt> argument. Produces an array of the returned values.
_Note: this example uses the [chaining syntax](#chaining)_.

<pre>_(3).times(function(n){ genie.grantWishNumber(n); });</pre>

**random**`_.random(min, max)`
Returns a random integer between **min** and **max**, inclusive. If you only pass one argument, it will return a number between <tt>0</tt> and that number.

<pre>_.random(0, 100);
=> 42</pre>

**mixin**`_.mixin(object)`
Allows you to extend Underscore with your own utility functions. Pass a hash of <tt>{name: function}</tt> definitions to have your functions added to the Underscore object, as well as the OOP wrapper.

<pre>_.mixin({
  capitalize: function(string) {
    return string.charAt(0).toUpperCase() + string.substring(1).toLowerCase();
  }
});
_("fabio").capitalize();
=> "Fabio"
</pre>

**iteratee**`_.iteratee(value, [context])`
A mostly-internal function to generate callbacks that can be applied to each element in a collection, returning the desired result — either identity, an arbitrary callback, a property matcher, or a property accessor.
The full list of Underscore methods that transform predicates through <tt>_.iteratee</tt> is <tt>map</tt>, <tt>find</tt>, <tt>filter</tt>, <tt>reject</tt>, <tt>every</tt>, <tt>some</tt>, <tt>max</tt>, <tt>min</tt>, <tt>sortBy</tt>, <tt>groupBy</tt>, <tt>indexBy</tt>, <tt>countBy</tt>, <tt>sortedIndex</tt>, <tt>partition</tt>, and <tt>unique</tt>.

<pre>var stooges = [{name: 'curly', age: 25}, {name: 'moe', age: 21}, {name: 'larry', age: 23}];
_.map(stooges, _.iteratee('age'));
=> [25, 21, 23];
</pre>

**uniqueId**`_.uniqueId([prefix])`
Generate a globally-unique id for client-side models or DOM elements that need one. If **prefix** is passed, the id will be appended to it.

<pre>_.uniqueId('contact_');
=> 'contact_104'</pre>

**escape**`_.escape(string)`
Escapes a string for insertion into HTML, replacing <tt>&</tt>, <tt><</tt>, <tt>></tt>, <tt>"</tt>, <tt>`</tt>, and <tt>'</tt> characters.

<pre>_.escape('Curly, Larry & Moe');
=> "Curly, Larry &amp; Moe"</pre>

**unescape**`_.unescape(string)`
The opposite of [**escape**](#escape), replaces <tt>&amp;</tt>, <tt>&lt;</tt>, <tt>&gt;</tt>, <tt>&quot;</tt>, <tt>&#96;</tt> and <tt>&#x27;</tt> with their unescaped counterparts.

<pre>_.unescape('Curly, Larry &amp; Moe');
=> "Curly, Larry & Moe"</pre>

**result**`_.result(object, property, [defaultValue])`
If the value of the named **property** is a function then invoke it with the **object** as context; otherwise, return it. If a default value is provided and the property doesn't exist or is undefined then the default will be returned. If <tt>defaultValue</tt> is a function its result will be returned.

<pre>var object = {cheese: 'crumpets', stuff: function(){ return 'nonsense'; }};
_.result(object, 'cheese');
=> "crumpets"
_.result(object, 'stuff');
=> "nonsense"
_.result(object, 'meat', 'ham');
=> "ham"
</pre>

**now**`_.now()`
Returns an integer timestamp for the current time, using the fastest method available in the runtime. Useful for implementing timing/animation functions.

<pre>_.now();
=> 1392066795351
</pre>

**template**`_.template(templateString, [settings])`
Compiles JavaScript templates into functions that can be evaluated for rendering. Useful for rendering complicated bits of HTML from JSON data sources. Template functions can both interpolate values, using <tt><%= … %></tt>, as well as execute arbitrary JavaScript code, with <tt><% … %></tt>. If you wish to interpolate a value, and have it be HTML-escaped, use <tt><%- … %></tt>. When you evaluate a template function, pass in a **data** object that has properties corresponding to the template's free variables. The **settings** argument should be a hash containing any <tt>_.templateSettings</tt> that should be overridden.

<pre>var compiled = _.template("hello: <%= name %>");
compiled({name: 'moe'});
=> "hello: moe"

var template = _.template("<b><%- value %></b>");
template({value: '<script>'});
=> "<b>&lt;script&gt;</b>"</pre>

You can also use <tt>print</tt> from within JavaScript code. This is sometimes more convenient than using <tt><%= ... %></tt>.

<pre>var compiled = _.template("<% print('Hello ' + epithet); %>");
compiled({epithet: "stooge"});
=> "Hello stooge"</pre>

If ERB-style delimiters aren't your cup of tea, you can change Underscore's template settings to use different symbols to set off interpolated code. Define an **interpolate** regex to match expressions that should be interpolated verbatim, an **escape** regex to match expressions that should be inserted after being HTML-escaped, and an **evaluate** regex to match expressions that should be evaluated without insertion into the resulting string. You may define or omit any combination of the three. For example, to perform [Mustache.js](https://github.com/janl/mustache.js#readme)-style templating:

<pre>_.templateSettings = {
  interpolate: /\{\{(.+?)\}\}/g
};

var template = _.template("Hello {{ name }}!");
template({name: "Mustache"});
=> "Hello Mustache!"</pre>

By default, **template** places the values from your data in the local scope via the <tt>with</tt> statement. However, you can specify a single variable name with the **variable** setting. This can significantly improve the speed at which a template is able to render.

<pre>_.template("Using 'with': <%= data.answer %>", {variable: 'data'})({answer: 'no'});
=> "Using 'with': no"</pre>

Precompiling your templates can be a big help when debugging errors you can't reproduce. This is because precompiled templates can provide line numbers and a stack trace, something that is not possible when compiling templates on the client. The **source** property is available on the compiled template function for easy precompilation.

<pre><script>
  JST.project = <%= _.template(jstText).source %>;
</script></pre>

## Chaining

You can use Underscore in either an object-oriented or a functional style, depending on your preference. The following two lines of code are identical ways to double a list of numbers.

<pre>_.map([1, 2, 3], function(n){ return n * 2; });
_([1, 2, 3]).map(function(n){ return n * 2; });</pre>

Calling <tt>chain</tt> will cause all future method calls to return wrapped objects. When you've finished the computation, call <tt>value</tt> to retrieve the final value. Here's an example of chaining together a **map/flatten/reduce**, in order to get the word count of every word in a song.

<pre>var lyrics = [
  {line: 1, words: "I'm a lumberjack and I'm okay"},
  {line: 2, words: "I sleep all night and I work all day"},
  {line: 3, words: "He's a lumberjack and he's okay"},
  {line: 4, words: "He sleeps all night and he works all day"}
];

_.chain(lyrics)
  .map(function(line) { return line.words.split(' '); })
  .flatten()
  .reduce(function(counts, word) {
    counts[word] = (counts[word] || 0) + 1;
    return counts;
  }, {})
  .value();

=> {lumberjack: 2, all: 4, night: 2 ... }</pre>

In addition, the [Array prototype's methods](https://developer.mozilla.org/en/JavaScript/Reference/Global_Objects/Array/prototype) are proxied through the chained Underscore object, so you can slip a <tt>reverse</tt> or a <tt>push</tt> into your chain, and continue to modify the array.

**chain**`_.chain(obj)`
Returns a wrapped object. Calling methods on this object will continue to return wrapped objects until <tt>value</tt> is called.

<pre>var stooges = [{name: 'curly', age: 25}, {name: 'moe', age: 21}, {name: 'larry', age: 23}];
var youngest = _.chain(stooges)
  .sortBy(function(stooge){ return stooge.age; })
  .map(function(stooge){ return stooge.name + ' is ' + stooge.age; })
  .first()
  .value();
=> "moe is 21"
</pre>

**value**`_(obj).value()`
Extracts the value of a wrapped object.

<pre>_([1, 2, 3]).value();
=> [1, 2, 3]
</pre>

## Links & Suggested Reading

The Underscore documentation is also available in [Simplified Chinese](http://learning.github.io/underscore/).

[Underscore.lua](http://mirven.github.io/underscore.lua/), a Lua port of the functions that are applicable in both languages. Includes OOP-wrapping and chaining. ([source](https://github.com/mirven/underscore.lua))

[Dollar.swift](http://www.dollarswift.org/), a Swift port of many of the Underscore.js functions and more. ([source](https://github.com/ankurp/Dollar.swift))

[Underscore.m](http://underscorem.org/), an Objective-C port of many of the Underscore.js functions, using a syntax that encourages chaining. ([source](https://github.com/robb/Underscore.m))

[_.m](http://kmalakoff.github.io/_.m/), an alternative Objective-C port that tries to stick a little closer to the original Underscore.js API. ([source](https://github.com/kmalakoff/_.m))

[Underscore.php](http://brianhaveri.github.io/Underscore.php/), a PHP port of the functions that are applicable in both languages. Includes OOP-wrapping and chaining. ([source](https://github.com/brianhaveri/Underscore.php))

[Underscore-perl](http://vti.github.io/underscore-perl/), a Perl port of many of the Underscore.js functions, aimed at on Perl hashes and arrays. ([source](https://github.com/vti/underscore-perl))

[Underscore.cfc](http://russplaysguitar.github.io/UnderscoreCF/), a Coldfusion port of many of the Underscore.js functions. ([source](https://github.com/russplaysguitar/underscorecf))

[Underscore.string](http://epeli.github.io/underscore.string/), an Underscore extension that adds functions for string-manipulation: <tt>trim</tt>, <tt>startsWith</tt>, <tt>contains</tt>, <tt>capitalize</tt>, <tt>reverse</tt>, <tt>sprintf</tt>, and more.

[Underscore-java](http://javadev.github.io/underscore-java/), a java port of the functions that are applicable in both languages. Includes OOP-wrapping and chaining. ([source](https://github.com/javadev/underscore-java))

Ruby's [Enumerable](http://ruby-doc.org/core/classes/Enumerable.html) module.

[Prototype.js](http://prototypejs.org/), which provides JavaScript with collection functions in the manner closest to Ruby's Enumerable.

Oliver Steele's [Functional JavaScript](http://osteele.com/sources/javascript/functional/), which includes comprehensive higher-order function support as well as string lambdas.

Michael Aufreiter's [Data.js](https://github.com/substance/data), a data manipulation + persistence library for JavaScript.

Python's [itertools](http://docs.python.org/library/itertools.html).

[PyToolz](http://toolz.readthedocs.org/), a Python port that extends itertools and functools to include much of the Underscore API.

[Funcy](https://github.com/Suor/funcy), a practical collection of functional helpers for Python, partially inspired by Underscore.

## Change Log

**1.8.3** — <small>_April 2, 2015_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.8.2...1.8.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.8.3/index.html)

*   Adds an <tt>_.create</tt> method, as a slimmed down version of <tt>Object.create</tt>.
*   Works around an iOS bug that can improperly cause <tt>isArrayLike</tt> to be JIT-ed. Also fixes a bug when passing <tt>0</tt> to <tt>isArrayLike</tt>.

**1.8.2** — <small>_Feb. 22, 2015_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.8.1...1.8.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.8.2/index.html)

*   Restores the previous old-Internet-Explorer edge cases changed in 1.8.1.
*   Adds a <tt>fromIndex</tt> argument to <tt>_.contains</tt>.

**1.8.1** — <small>_Feb. 19, 2015_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.8.0...1.8.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.8.1/index.html)

*   Fixes/changes some old-Internet Explorer and related edge case behavior. Test your app with Underscore 1.8.1 in an old IE and let us know how it's doing...

**1.8.0** — <small>_Feb. 19, 2015_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.7.0...1.8.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.8.0/index.html)

*   Added <tt>_.mapObject</tt>, which is similar to <tt>_.map</tt>, but just for the values in your object. (A real crowd pleaser.)
*   Added <tt>_.allKeys</tt> which returns _all_ the enumerable property names on an object.
*   Reverted a 1.7.0 change where <tt>_.extend</tt> only copied "own" properties. Hopefully this will un-break you — if it breaks you again, I apologize.
*   Added <tt>_.extendOwn</tt> — a less-useful form of <tt>_.extend</tt> that only copies over "own" properties.
*   Added <tt>_.findIndex</tt> and <tt>_.findLastIndex</tt> functions, which nicely complement their twin-twins <tt>_.indexOf</tt> and <tt>_.lastIndexOf</tt>.
*   Added an <tt>_.isMatch</tt> predicate function that tells you if an object matches key-value properties. A kissing cousin of <tt>_.isEqual</tt> and <tt>_.matcher</tt>.
*   Added an <tt>_.isError</tt> function.
*   Restored the <tt>_.unzip</tt> function as the inverse of <tt>zip</tt>. Flip-flopping. I know.
*   <tt>_.result</tt> now takes an optional fallback value (or function that provides the fallback value).
*   Added the <tt>_.propertyOf</tt> function generator as a mirror-world version of <tt>_.property</tt>.
*   Deprecated <tt>_.matches</tt>. It's now known by a more harmonious name — <tt>_.matcher</tt>.
*   Various and diverse code simplifications, changes for improved cross-platform compatibility, and edge case bug fixes.

**1.7.0** — <small>_August 26, 2014_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.6.0...1.7.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.7.0/index.html)

*   For consistency and speed across browsers, Underscore now ignores native array methods for <tt>forEach</tt>, <tt>map</tt>, <tt>reduce</tt>, <tt>reduceRight</tt>, <tt>filter</tt>, <tt>every</tt>, <tt>some</tt>, <tt>indexOf</tt>, and <tt>lastIndexOf</tt>. "Sparse" arrays are officially dead in Underscore.
*   Added <tt>_.iteratee</tt> to customize the iterators used by collection functions. Many Underscore methods will take a string argument for easier <tt>_.property</tt>-style lookups, an object for <tt>_.where</tt>-style filtering, or a function as a custom callback.
*   Added <tt>_.before</tt> as a counterpart to <tt>_.after</tt>.
*   Added <tt>_.negate</tt> to invert the truth value of a passed-in predicate.
*   Added <tt>_.noop</tt> as a handy empty placeholder function.
*   <tt>_.isEmpty</tt> now works with <tt>arguments</tt> objects.
*   <tt>_.has</tt> now guards against nullish objects.
*   <tt>_.omit</tt> can now take an iteratee function.
*   <tt>_.partition</tt> is now called with <tt>index</tt> and <tt>object</tt>.
*   <tt>_.matches</tt> creates a shallow clone of your object and only iterates over own properties.
*   Aligning better with the forthcoming ECMA6 <tt>Object.assign</tt>, <tt>_.extend</tt> only iterates over the object's own properties.
*   Falsey guards are no longer needed in <tt>_.extend</tt> and <tt>_.defaults</tt>—if the passed in argument isn't a JavaScript object it's just returned.
*   Fixed a few edge cases in <tt>_.max</tt> and <tt>_.min</tt> to handle arrays containing <tt>NaN</tt> (like strings or other objects) and <tt>Infinity</tt> and <tt>-Infinity</tt>.
*   Override base methods like <tt>each</tt> and <tt>some</tt> and they'll be used internally by other Underscore functions too.
*   The escape functions handle backticks (<tt>`</tt>), to deal with an IE ≤ 8 bug.
*   For consistency, <tt>_.union</tt> and <tt>_.difference</tt> now only work with arrays and not variadic args.
*   <tt>_.memoize</tt> exposes the cache of memoized values as a property on the returned function.
*   <tt>_.pick</tt> accepts <tt>iteratee</tt> and <tt>context</tt> arguments for a more advanced callback.
*   Underscore templates no longer accept an initial <tt>data</tt> object. <tt>_.template</tt> always returns a function now.
*   Optimizations and code cleanup aplenty.

**1.6.0** — <small>_February 10, 2014_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.5.2...1.6.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.6.0/index.html)

*   Underscore now registers itself for AMD (Require.js), Bower and Component, as well as being a CommonJS module and a regular (Java)Script. An ugliness, but perhaps a necessary one.
*   Added <tt>_.partition</tt>, a way to split a collection into two lists of results — those that pass and those that fail a particular predicate.
*   Added <tt>_.property</tt>, for easy creation of iterators that pull specific properties from objects. Useful in conjunction with other Underscore collection functions.
*   Added <tt>_.matches</tt>, a function that will give you a predicate that can be used to tell if a given object matches a list of specified key/value properties.
*   Added <tt>_.constant</tt>, as a higher-order <tt>_.identity</tt>.
*   Added <tt>_.now</tt>, an optimized way to get a timestamp — used internally to speed up <tt>debounce</tt> and <tt>throttle</tt>.
*   The <tt>_.partial</tt> function may now be used to partially apply any of its arguments, by passing <tt>_</tt> wherever you'd like a placeholder variable, to be filled-in later.
*   The <tt>_.each</tt> function now returns a reference to the list for chaining.
*   The <tt>_.keys</tt> function now returns an empty array for non-objects instead of throwing.
*   … and more miscellaneous refactoring.

**1.5.2** — <small>_September 7, 2013_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.5.1...1.5.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.5.2/index.html)

*   Added an <tt>indexBy</tt> function, which fits in alongside its cousins, <tt>countBy</tt> and <tt>groupBy</tt>.
*   Added a <tt>sample</tt> function, for sampling random elements from arrays.
*   Some optimizations relating to functions that can be implemented in terms of <tt>_.keys</tt> (which includes, significantly, <tt>each</tt> on objects). Also for <tt>debounce</tt> in a tight loop.
*   The <tt>_.escape</tt> function no longer escapes '/'.

**1.5.1** — <small>_July 8, 2013_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.5.0...1.5.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.5.1/index.html)

*   Removed <tt>unzip</tt>, as it's simply the application of <tt>zip</tt> to an array of arguments. Use <tt>_.zip.apply(_, list)</tt> to transpose instead.

**1.5.0** — <small>_July 6, 2013_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.4.4...1.5.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.5.0/index.html)

*   Added a new <tt>unzip</tt> function, as the inverse of <tt>_.zip</tt>.
*   The <tt>throttle</tt> function now takes an <tt>options</tt> argument, allowing you to disable execution of the throttled function on either the **leading** or **trailing** edge.
*   A source map is now supplied for easier debugging of the minified production build of Underscore.
*   The <tt>defaults</tt> function now only overrides <tt>undefined</tt> values, not <tt>null</tt> ones.
*   Removed the ability to call <tt>_.bindAll</tt> with no method name arguments. It's pretty much always wiser to white-list the names of the methods you'd like to bind.
*   Removed the ability to call <tt>_.after</tt> with an invocation count of zero. The minimum number of calls is (naturally) now <tt>1</tt>.

**1.4.4** — <small>_January 30, 2013_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.4.3...1.4.4) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.4.4/index.html)

*   Added <tt>_.findWhere</tt>, for finding the first element in a list that matches a particular set of keys and values.
*   Added <tt>_.partial</tt>, for partially applying a function _without_ changing its dynamic reference to <tt>this</tt>.
*   Simplified <tt>bind</tt> by removing some edge cases involving constructor functions. In short: don't <tt>_.bind</tt> your constructors.
*   A minor optimization to <tt>invoke</tt>.
*   Fix bug in the minified version due to the minifier incorrectly optimizing-away <tt>isFunction</tt>.

**1.4.3** — <small>_December 4, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.4.2...1.4.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.4.3/index.html)

*   Improved Underscore compatibility with Adobe's JS engine that can be used to script Illustrator, Photoshop, and friends.
*   Added a default <tt>_.identity</tt> iterator to <tt>countBy</tt> and <tt>groupBy</tt>.
*   The <tt>uniq</tt> function can now take <tt>array, iterator, context</tt> as the argument list.
*   The <tt>times</tt> function now returns the mapped array of iterator results.
*   Simplified and fixed bugs in <tt>throttle</tt>.

**1.4.2** — <small>_October 6, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.4.1...1.4.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.4.2/index.html)

*   For backwards compatibility, returned to pre-1.4.0 behavior when passing <tt>null</tt> to iteration functions. They now become no-ops again.

**1.4.1** — <small>_October 1, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.4.0...1.4.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.4.1/index.html)

*   Fixed a 1.4.0 regression in the <tt>lastIndexOf</tt> function.

**1.4.0** — <small>_September 27, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.3.3...1.4.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.4.0/index.html)

*   Added a <tt>pairs</tt> function, for turning a JavaScript object into <tt>[key, value]</tt> pairs ... as well as an <tt>object</tt> function, for converting an array of <tt>[key, value]</tt> pairs into an object.
*   Added a <tt>countBy</tt> function, for counting the number of objects in a list that match a certain criteria.
*   Added an <tt>invert</tt> function, for performing a simple inversion of the keys and values in an object.
*   Added a <tt>where</tt> function, for easy cases of filtering a list for objects with specific values.
*   Added an <tt>omit</tt> function, for filtering an object to remove certain keys.
*   Added a <tt>random</tt> function, to return a random number in a given range.
*   <tt>_.debounce</tt>'d functions now return their last updated value, just like <tt>_.throttle</tt>'d functions do.
*   The <tt>sortBy</tt> function now runs a stable sort algorithm.
*   Added the optional <tt>fromIndex</tt> option to <tt>indexOf</tt> and <tt>lastIndexOf</tt>.
*   "Sparse" arrays are no longer supported in Underscore iteration functions. Use a <tt>for</tt> loop instead (or better yet, an object).
*   The <tt>min</tt> and <tt>max</tt> functions may now be called on _very_ large arrays.
*   Interpolation in templates now represents <tt>null</tt> and <tt>undefined</tt> as the empty string.
*   ~~Underscore iteration functions no longer accept <tt>null</tt> values as a no-op argument. You'll get an early error instead.~~
*   A number of edge-cases fixes and tweaks, which you can spot in the [diff](https://github.com/jashkenas/underscore/compare/1.3.3...1.4.0). Depending on how you're using Underscore, **1.4.0** may be more backwards-incompatible than usual — please test when you upgrade.

**1.3.3** — <small>_April 10, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.3.1...1.3.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.3.3/index.html)

*   Many improvements to <tt>_.template</tt>, which now provides the <tt>source</tt> of the template function as a property, for potentially even more efficient pre-compilation on the server-side. You may now also set the <tt>variable</tt> option when creating a template, which will cause your passed-in data to be made available under the variable you named, instead of using a <tt>with</tt> statement — significantly improving the speed of rendering the template.
*   Added the <tt>pick</tt> function, which allows you to filter an object literal with a whitelist of allowed property names.
*   Added the <tt>result</tt> function, for convenience when working with APIs that allow either functions or raw properties.
*   Added the <tt>isFinite</tt> function, because sometimes knowing that a value is a number just ain't quite enough.
*   The <tt>sortBy</tt> function may now also be passed the string name of a property to use as the sort order on each object.
*   Fixed <tt>uniq</tt> to work with sparse arrays.
*   The <tt>difference</tt> function now performs a shallow flatten instead of a deep one when computing array differences.
*   The <tt>debounce</tt> function now takes an <tt>immediate</tt> parameter, which will cause the callback to fire on the leading instead of the trailing edge.

**1.3.1** — <small>_January 23, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.3.0...1.3.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.3.1/index.html)

*   Added an <tt>_.has</tt> function, as a safer way to use <tt>hasOwnProperty</tt>.
*   Added <tt>_.collect</tt> as an alias for <tt>_.map</tt>. Smalltalkers, rejoice.
*   Reverted an old change so that <tt>_.extend</tt> will correctly copy over keys with undefined values again.
*   Bugfix to stop escaping slashes within interpolations in <tt>_.template</tt>.

**1.3.0** — <small>_January 11, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.2.4...1.3.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.3.0/index.html)

*   Removed AMD (RequireJS) support from Underscore. If you'd like to use Underscore with RequireJS, you can load it as a normal script, wrap or patch your copy, or download a forked version.

**1.2.4** — <small>_January 4, 2012_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.2.3...1.2.4) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.2.4/index.html)

*   You now can (and probably should, as it's simpler) write <tt>_.chain(list)</tt> instead of <tt>_(list).chain()</tt>.
*   Fix for escaped characters in Underscore templates, and for supporting customizations of <tt>_.templateSettings</tt> that only define one or two of the required regexes.
*   Fix for passing an array as the first argument to an <tt>_.wrap</tt>'d function.
*   Improved compatibility with ClojureScript, which adds a <tt>call</tt> function to <tt>String.prototype</tt>.

**1.2.3** — <small>_December 7, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.2.2...1.2.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.2.3/index.html)

*   Dynamic scope is now preserved for compiled <tt>_.template</tt> functions, so you can use the value of <tt>this</tt> if you like.
*   Sparse array support of <tt>_.indexOf</tt>, <tt>_.lastIndexOf</tt>.
*   Both <tt>_.reduce</tt> and <tt>_.reduceRight</tt> can now be passed an explicitly <tt>undefined</tt> value. (There's no reason why you'd want to do this.)

**1.2.2** — <small>_November 14, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.2.1...1.2.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.2.1/index.html)

*   Continued tweaks to <tt>_.isEqual</tt> semantics. Now JS primitives are considered equivalent to their wrapped versions, and arrays are compared by their numeric properties only <small>(#351)</small>.
*   <tt>_.escape</tt> no longer tries to be smart about not double-escaping already-escaped HTML entities. Now it just escapes regardless <small>(#350)</small>.
*   In <tt>_.template</tt>, you may now leave semicolons out of evaluated statements if you wish: <tt><% }) %></tt> <small>(#369)</small>.
*   <tt>_.after(callback, 0)</tt> will now trigger the callback immediately, making "after" easier to use with asynchronous APIs <small>(#366)</small>.

**1.2.1** — <small>_October 24, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.2.0...1.2.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.2.1/index.html)

*   Several important bug fixes for <tt>_.isEqual</tt>, which should now do better on mutated Arrays, and on non-Array objects with <tt>length</tt> properties. <small>(#329)</small>
*   [James Burke](https://github.com/jrburke) contributed Underscore exporting for AMD module loaders, and [Tony Lukasavage](https://github.com/tonylukasavage) for Appcelerator Titanium. <small>(#335, #338)</small>
*   You can now <tt>_.groupBy(list, 'property')</tt> as a shortcut for grouping values by a particular common property.
*   <tt>_.throttle</tt>'d functions now fire immediately upon invocation, and are rate-limited thereafter <small>(#170, #266)</small>.
*   Most of the <tt>_.is[Type]</tt> checks no longer ducktype.
*   The <tt>_.bind</tt> function now also works on constructors, a-la ES5 ... but you would never want to use <tt>_.bind</tt> on a constructor function.
*   <tt>_.clone</tt> no longer wraps non-object types in Objects.
*   <tt>_.find</tt> and <tt>_.filter</tt> are now the preferred names for <tt>_.detect</tt> and <tt>_.select</tt>.

**1.2.0** — <small>_October 5, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.7...1.2.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.2.0/index.html)

*   The <tt>_.isEqual</tt> function now supports true deep equality comparisons, with checks for cyclic structures, thanks to Kit Cambridge.
*   Underscore templates now support HTML escaping interpolations, using <tt><%- ... %></tt> syntax.
*   Ryan Tenney contributed <tt>_.shuffle</tt>, which uses a modified Fisher-Yates to give you a shuffled copy of an array.
*   <tt>_.uniq</tt> can now be passed an optional iterator, to determine by what criteria an object should be considered unique.
*   <tt>_.last</tt> now takes an optional argument which will return the last N elements of the list.
*   A new <tt>_.initial</tt> function was added, as a mirror of <tt>_.rest</tt>, which returns all the initial values of a list (except the last N).

**1.1.7** — <small>_July 13, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.6...1.1.7) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.7/index.html)
Added <tt>_.groupBy</tt>, which aggregates a collection into groups of like items. Added <tt>_.union</tt> and <tt>_.difference</tt>, to complement the (re-named) <tt>_.intersection</tt>. Various improvements for support of sparse arrays. <tt>_.toArray</tt> now returns a clone, if directly passed an array. <tt>_.functions</tt> now also returns the names of functions that are present in the prototype chain.

**1.1.6** — <small>_April 18, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.5...1.1.6) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.6/index.html)
Added <tt>_.after</tt>, which will return a function that only runs after first being called a specified number of times. <tt>_.invoke</tt> can now take a direct function reference. <tt>_.every</tt> now requires an iterator function to be passed, which mirrors the ES5 API. <tt>_.extend</tt> no longer copies keys when the value is undefined. <tt>_.bind</tt> now errors when trying to bind an undefined value.

**1.1.5** — <small>_March 20, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.4...1.1.5) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.5/index.html)
Added an <tt>_.defaults</tt> function, for use merging together JS objects representing default options. Added an <tt>_.once</tt> function, for manufacturing functions that should only ever execute a single time. <tt>_.bind</tt> now delegates to the native ES5 version, where available. <tt>_.keys</tt> now throws an error when used on non-Object values, as in ES5. Fixed a bug with <tt>_.keys</tt> when used over sparse arrays.

**1.1.4** — <small>_January 9, 2011_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.3...1.1.4) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.4/index.html)
Improved compliance with ES5's Array methods when passing <tt>null</tt> as a value. <tt>_.wrap</tt> now correctly sets <tt>this</tt> for the wrapped function. <tt>_.indexOf</tt> now takes an optional flag for finding the insertion index in an array that is guaranteed to already be sorted. Avoiding the use of <tt>.callee</tt>, to allow <tt>_.isArray</tt> to work properly in ES5's strict mode.

**1.1.3** — <small>_December 1, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.2...1.1.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.3/index.html)
In CommonJS, Underscore may now be required with just:
<tt>var _ = require("underscore")</tt>. Added <tt>_.throttle</tt> and <tt>_.debounce</tt> functions. Removed <tt>_.breakLoop</tt>, in favor of an ES5-style un-_break_-able each implementation — this removes the try/catch, and you'll now have better stack traces for exceptions that are thrown within an Underscore iterator. Improved the **isType** family of functions for better interoperability with Internet Explorer host objects. <tt>_.template</tt> now correctly escapes backslashes in templates. Improved <tt>_.reduce</tt> compatibility with the ES5 version: if you don't pass an initial value, the first item in the collection is used. <tt>_.each</tt> no longer returns the iterated collection, for improved consistency with ES5's <tt>forEach</tt>.

**1.1.2** — <small>_October 15, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.1...1.1.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.2/index.html)
Fixed <tt>_.contains</tt>, which was mistakenly pointing at <tt>_.intersect</tt> instead of <tt>_.include</tt>, like it should have been. Added <tt>_.unique</tt> as an alias for <tt>_.uniq</tt>.

**1.1.1** — <small>_October 5, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.1.0...1.1.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.1/index.html)
Improved the speed of <tt>_.template</tt>, and its handling of multiline interpolations. Ryan Tenney contributed optimizations to many Underscore functions. An annotated version of the source code is now available.

**1.1.0** — <small>_August 18, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.0.4...1.1.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.1.0/index.html)
The method signature of <tt>_.reduce</tt> has been changed to match the ES5 signature, instead of the Ruby/Prototype.js version. This is a backwards-incompatible change. <tt>_.template</tt> may now be called with no arguments, and preserves whitespace. <tt>_.contains</tt> is a new alias for <tt>_.include</tt>.

**1.0.4** — <small>_June 22, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.0.3...1.0.4) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.0.4/index.html)
[Andri Möll](http://themoell.com/) contributed the <tt>_.memoize</tt> function, which can be used to speed up expensive repeated computations by caching the results.

**1.0.3** — <small>_June 14, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.0.2...1.0.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.0.3/index.html)
Patch that makes <tt>_.isEqual</tt> return <tt>false</tt> if any property of the compared object has a <tt>NaN</tt> value. Technically the correct thing to do, but of questionable semantics. Watch out for NaN comparisons.

**1.0.2** — <small>_March 23, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.0.1...1.0.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.0.2/index.html)
Fixes <tt>_.isArguments</tt> in recent versions of Opera, which have arguments objects as real Arrays.

**1.0.1** — <small>_March 19, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/1.0.0...1.0.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.0.1/index.html)
Bugfix for <tt>_.isEqual</tt>, when comparing two objects with the same number of undefined keys, but with different names.

**1.0.0** — <small>_March 18, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.6.0...1.0.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/1.0.0/index.html)
Things have been stable for many months now, so Underscore is now considered to be out of beta, at **1.0**. Improvements since **0.6** include <tt>_.isBoolean</tt>, and the ability to have <tt>_.extend</tt> take multiple source objects.

**0.6.0** — <small>_February 24, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.8...0.6.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.6.0/index.html)
Major release. Incorporates a number of [Mile Frawley's](https://github.com/ratbeard) refactors for safer duck-typing on collection functions, and cleaner internals. A new <tt>_.mixin</tt> method that allows you to extend Underscore with utility functions of your own. Added <tt>_.times</tt>, which works the same as in Ruby or Prototype.js. Native support for ES5's <tt>Array.isArray</tt>, and <tt>Object.keys</tt>.

**0.5.8** — <small>_January 28, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.7...0.5.8) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.8/index.html)
Fixed Underscore's collection functions to work on [NodeLists](https://developer.mozilla.org/En/DOM/NodeList) and [HTMLCollections](https://developer.mozilla.org/En/DOM/HTMLCollection) once more, thanks to [Justin Tulloss](https://github.com/JustinTulloss).

**0.5.7** — <small>_January 20, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.6...0.5.7) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.7/index.html)
A safer implementation of <tt>_.isArguments</tt>, and a faster <tt>_.isNumber</tt>,
thanks to [Jed Schmidt](http://jedschmidt.com/).

**0.5.6** — <small>_January 18, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.5...0.5.6) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.6/index.html)
Customizable delimiters for <tt>_.template</tt>, contributed by [Noah Sloan](https://github.com/iamnoah).

**0.5.5** — <small>_January 9, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.4...0.5.5) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.5/index.html)
Fix for a bug in MobileSafari's OOP-wrapper, with the arguments object.

**0.5.4** — <small>_January 5, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.2...0.5.4) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.4/index.html)
Fix for multiple single quotes within a template string for <tt>_.template</tt>. See: [Rick Strahl's blog post](http://www.west-wind.com/Weblog/posts/509108.aspx).

**0.5.2** — <small>_January 1, 2010_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.1...0.5.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.2/index.html)
New implementations of <tt>isArray</tt>, <tt>isDate</tt>, <tt>isFunction</tt>, <tt>isNumber</tt>, <tt>isRegExp</tt>, and <tt>isString</tt>, thanks to a suggestion from [Robert Kieffer](http://www.broofa.com/). Instead of doing <tt>Object#toString</tt> comparisons, they now check for expected properties, which is less safe, but more than an order of magnitude faster. Most other Underscore functions saw minor speed improvements as a result. [Evgeniy Dolzhenko](http://dolzhenko.org/) contributed <tt>_.tap</tt>, [similar to Ruby 1.9's](http://ruby-doc.org/core-1.9/classes/Object.html#M000191), which is handy for injecting side effects (like logging) into chained calls.

**0.5.1** — <small>_December 9, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.5.0...0.5.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.1/index.html)
Added an <tt>_.isArguments</tt> function. Lots of little safety checks and optimizations contributed by [Noah Sloan](https://github.com/iamnoah) and [Andri Möll](http://themoell.com/).

**0.5.0** — <small>_December 7, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.7...0.5.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.5.0/index.html)
**[API Changes]** <tt>_.bindAll</tt> now takes the context object as its first parameter. If no method names are passed, all of the context object's methods are bound to it, enabling chaining and easier binding. <tt>_.functions</tt> now takes a single argument and returns the names of its Function properties. Calling <tt>_.functions(_)</tt> will get you the previous behavior. Added <tt>_.isRegExp</tt> so that <tt>isEqual</tt> can now test for RegExp equality. All of the "is" functions have been shrunk down into a single definition. [Karl Guertin](https://github.com/grayrest) contributed patches.

**0.4.7** — <small>_December 6, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.6...0.4.7) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.7/index.html)
Added <tt>isDate</tt>, <tt>isNaN</tt>, and <tt>isNull</tt>, for completeness. Optimizations for <tt>isEqual</tt> when checking equality between Arrays or Dates. <tt>_.keys</tt> is now <small>_**25%–2X**_</small> faster (depending on your browser) which speeds up the functions that rely on it, such as <tt>_.each</tt>.

**0.4.6** — <small>_November 30, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.5...0.4.6) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.6/index.html)
Added the <tt>range</tt> function, a port of the [Python function of the same name](http://docs.python.org/library/functions.html#range), for generating flexibly-numbered lists of integers. Original patch contributed by [Kirill Ishanov](https://github.com/kylichuku).

**0.4.5** — <small>_November 19, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.4...0.4.5) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.5/index.html)
Added <tt>rest</tt> for Arrays and arguments objects, and aliased <tt>first</tt> as <tt>head</tt>, and <tt>rest</tt> as <tt>tail</tt>, thanks to [Luke Sutton](https://github.com/lukesutton)'s patches. Added tests ensuring that all Underscore Array functions also work on _arguments_ objects.

**0.4.4** — <small>_November 18, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.3...0.4.4) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.4/index.html)
Added <tt>isString</tt>, and <tt>isNumber</tt>, for consistency. Fixed <tt>_.isEqual(NaN, NaN)</tt> to return _true_ (which is debatable).

**0.4.3** — <small>_November 9, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.2...0.4.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.3/index.html)
Started using the native <tt>StopIteration</tt> object in browsers that support it. Fixed Underscore setup for CommonJS environments.

**0.4.2** — <small>_November 9, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.1...0.4.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.2/index.html)
Renamed the unwrapping function to <tt>value</tt>, for clarity.

**0.4.1** — <small>_November 8, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.4.0...0.4.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.1/index.html)
Chained Underscore objects now support the Array prototype methods, so that you can perform the full range of operations on a wrapped array without having to break your chain. Added a <tt>breakLoop</tt> method to **break** in the middle of any Underscore iteration. Added an <tt>isEmpty</tt> function that works on arrays and objects.

**0.4.0** — <small>_November 7, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.3.3...0.4.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.4.0/index.html)
All Underscore functions can now be called in an object-oriented style, like so: <tt>_([1, 2, 3]).map(...);</tt>. Original patch provided by [Marc-André Cournoyer](http://macournoyer.com/). Wrapped objects can be chained through multiple method invocations. A [<tt>functions</tt>](#object-functions) method was added, providing a sorted list of all the functions in Underscore.

**0.3.3** — <small>_October 31, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.3.2...0.3.3) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.3.3/index.html)
Added the JavaScript 1.8 function <tt>reduceRight</tt>. Aliased it as <tt>foldr</tt>, and aliased <tt>reduce</tt> as <tt>foldl</tt>.

**0.3.2** — <small>_October 29, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.3.1...0.3.2) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.3.2/index.html)
Now runs on stock [Rhino](http://www.mozilla.org/rhino/) interpreters with: <tt>load("underscore.js")</tt>. Added [<tt>identity</tt>](#identity) as a utility function.

**0.3.1** — <small>_October 29, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.3.0...0.3.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.3.1/index.html)
All iterators are now passed in the original collection as their third argument, the same as JavaScript 1.6's **forEach**. Iterating over objects is now called with <tt>(value, key, collection)</tt>, for details see [<tt>_.each</tt>](#each).

**0.3.0** — <small>_October 29, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.2.0...0.3.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.3.0/index.html)
Added [Dmitry Baranovskiy](https://github.com/DmitryBaranovskiy)'s comprehensive optimizations, merged in [Kris Kowal](https://github.com/kriskowal)'s patches to make Underscore [CommonJS](http://wiki.commonjs.org/wiki/CommonJS) and [Narwhal](http://narwhaljs.org/) compliant.

**0.2.0** — <small>_October 28, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.1.1...0.2.0) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.2.0/index.html)
Added <tt>compose</tt> and <tt>lastIndexOf</tt>, renamed <tt>inject</tt> to <tt>reduce</tt>, added aliases for <tt>inject</tt>, <tt>filter</tt>, <tt>every</tt>, <tt>some</tt>, and <tt>forEach</tt>.

**0.1.1** — <small>_October 28, 2009_</small> — [Diff](https://github.com/jashkenas/underscore/compare/0.1.0...0.1.1) — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.1.1/index.html)
Added <tt>noConflict</tt>, so that the "Underscore" object can be assigned to other variables.

**0.1.0** — <small>_October 28, 2009_</small> — [Docs](https://cdn.rawgit.com/jashkenas/underscore/0.1.1/index.html)
Initial release of Underscore.js.

[![A DocumentCloud Project](http://jashkenas.s3.amazonaws.com/images/a_documentcloud_project.png)](http://documentcloud.org/ "A DocumentCloud Project") 

</div>

</div>