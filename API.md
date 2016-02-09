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
