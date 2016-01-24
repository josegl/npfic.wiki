In my everyday work I usually need to iterate over a bunch of asynchronous functions which are a
cascade process to a single item. Before ES6 was standart and Nodejs didn't have builtin native
promises, I used the great [async](https://github.com/caolan/async) lib to build cascades, and to iterate over that asynchronous cascades.

But one day native Promises came to Nodejs, and I realized that I could build a cascade asynchronous process
in a very easy way with them. After that, I continued using async for iterate over my own
native cascades made with Promises. 

Suddenly, one day I realized I was getting a very strange error which, after many debugging
hours, I found it was related to how [async](https://github.com/caolan/async) was working when, for a bunch of process where all of them must be
executed, even if some of them finish with errors. I could fix the issue, but I didn't like the
solution, in fact, I didn't like to use async when I actually knew I could get the same functionality (at least the functionality I needed) with
native code. So at this point is when I start to develop npfic.

If you are running a Nodejs version with native Promises support, and you only use async to take control of Promises iteration, then Npfic is good for
you. 
