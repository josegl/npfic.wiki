## 2.0.0 <a name='v200'></a> 
___
#### `rAll(fn)(set)`

**Definition:** Apply the function `fn` to all items of `set`, where `set` is an array. This function runs `fn` to all items of `set` _at the same time_ (in fact, it launches all the functions in a very fast sequence), and waits to all the functions to be finished. It returns a Promise.

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**Why that function name?** Its for resolve all the fn promises for each item of the array.
___
#### `rES(set, fn, n)`
**Definition:** Apply the function `fn` to all items of `set`, where `set` is an array, and
run n process each second.It returns a Promise.

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**n definition**: This is a possitive integer number which specifies how many process can be run
each second.

**Why that function name?** Its for resolve n fn promises Each Second for each item of the array.
**Important note**: If `fn` is a function that takes to long to finish, then the first n will be launched within the first second, but the others will not start until the previous ones have finished. 

***
### `rSubSeq(set, fn, l)`
>**rLimit new implementation**
>rLimit had no sense because it didn't limited anything at all.

**Definition:** Apply the function `fn` to all items of `set`, where `set` is an array. This function applies `fn` to `rAll`, and makes a sequence by subsets of length `l`. Summary: It divides the `set` in subsets of length `l`, then applies `rAll` to each subset, all `rAll` calls are made in sequence. This means that a subset will not be processed until the previous subset has finished.

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**l definition**: This is a possitive integer number which specifies how many process can be run
each time. 
Npfic has been written following the SuckLess principles, so if `l >= set.length` will fail, and will not bee invoked `rAll` with the original array and function. If that is your case, then call directly `rAll`, not `rSubSeq`.


**Why that function name?** Because it the resolution of promises subsets in sequence. 

***
### `rSeq(fn, set)`
**Definition:** Apply the function `fn` to all items of `set`, where `set` is an array in sequence. The execution of `fn` for a single item will not start until the current execution of `fn` for the current item has finished.
 It returns a Promise.

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**Why that function name?** Because it's the resolution of promises in sequence. 
___
___
## 1.5.0 <a name='v150'></a> 
___
#### `rAll(set, fn)`
>**Deprecation note** In next 2.0.0 release, this function will have another specification.

**Definition:** Apply the function `fn` to all items of `set`, where `set` is an iterable
structure like an array. It returns a Promise.

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**Why that function name?** Its for resolve all the fn promises for each item of the array.
___
#### `rES(set, fn, n, [i])`
**Definition:** Apply the function `fn` to all items of `set`, where `set` is an iterable, and
run n process each second.It returns a Promise.

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**n definition**: This is a possitive integer number which specifies how many process can be run
each second.

**i definition**: This is a possitive integer number which specifies the initial iterable
structure index to be process. 0 if no present when the function is called.

**Why that function name?** Its for resolve n fn promises Each Second for each item of the array.

***
### `rLimit(set, fn, l, [i])`

>**Deprecation note**
>In next 2.0.0 release this function will have another specification, or even won't exist at all. But an alternative >will be available. When 2.0.0 release will be launched, check the new API version documentation (will be available >at time).

**Definition:** Apply the function `fn` to all items of `set`, where `set` is an iterable, and
apply to `l` items each time, when the `l` items have finished, it starts the following `l` items until all items have been processed. It retuns a Promise

**`fn` specification:** `fn` must be an abstraction of the whole asynchronous process to be applied to a
single item. It must return a promise, or a _thenable_ object.

**l definition**: This is a possitive integer number which specifies how many process can be run
each time.

**i definition**: This is a possitive integer number which specifies the initial iterable
subset to be process. 0 if no present when the function is called.

**Why that function name?** Its for resolve Limit `l` promises each time.
