___
#### 9th February 2016
> _2.0.0 Release finished._

It has took too long to finish the the v2.0.0 release, I've not enough time to develop my own projects, but finally it's here. It is not ready in npm, I want to update the docs here, and when it's done, then I will publish it. 

**Update** 
API documentation for v2.0.0 it's available.
Real usage examples for v2.0.0 will come soon. 

___
#### 24th January 2016.
> _2.0.0 Release in active development, and new wiki._

After the 1.5.0 release I was thinking that npfic internal algorithms were too complex to achieve what npfic was designed to. So I started to read and study further about functional programming paradigm. 

After some research and study, I was able to rewrite the npc code 100% following the functional paradigm. I was so impressed with the result, that I decided to follow 100% the SuckLess philosophy as well. The result was a code base reduction near to 60%. 

In 2.0.0 Release there are a bunch of changes, and **some function calls that where used in versions previous 2.0.0 may not work in release 2.0.0**. For instance, rAll function has been curryfied, explicit iterable support has been removed (now npfic is designed to work only with arrays, so you must transform your iterable structure in an array before passing it as argument to a npfic function) and many other changes. 

Along with the code base reduction and optimization, there is available a new wiki where news about npfic will be published, all API documentation, motivation, and examples will be available in the wiki. The wiki has been concibed as the developers documentation point.

Version 2.0.0 is not ready yet to be published. I have to rewrite test units, and review and fix one function. When all that work is done, v2.0.0 will be released. Of course it will be published here and in Twitter. 

Although v2.0.0. is not finished yet, I've a plan to design and implement a real `rLimit` function. The `rLimit` function will accept an array of items, and the function process to be applied to each of the items, but only n items can be processed at the same time. So, the array will be treated as a queue. n items of the queue will be extracted and processed. When one item has been finished, then a slot is available, and the firt item of the remaining queue will be pushed inside the available slot, and will be processed.

When all the queue has been processed, then the function resolves a promise.
All news will be published here as was said above. 
___

####21st December 2015.
> _1.5.0 Release just launched._

Version 1.5.0 has just been released. It supports any kind of iterable object but only for API function `rAll` the others doesn't support anykind of Iterable objects yet. I will keep in version 1.5 meanwhile I complete the implementation for the other API functions releasing minor version numbers (1.5.x) until the Iterable can be used by all of the api calls.
___

#### 20th December 2015
> _Exicintg news._

I have just finished the first implementation for anykind of iterable object, not just the builtins iterables (set, array, string etc)
___

#### 16th December 2015
> _Information about the 1.5 release._

Even tough 1.5 release will not add any new extra functionality, I plan to update internal algorithms to use Iterators and Iterables instead of loops. This update will provide a mechanism to architecture any kind of Iterable collection object, or other kind of object you can imagine, and apply asynchronous functions to all its keys/items/whatever. 
I plan to update it before 2016 starts.


