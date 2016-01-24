## 1.5.0
In all the examples we will do the same, but achieving it in different ways, `rAll` will run all process at once, `rES` will run all process waiting to process each one in n seconds, and `rLimit` will process n elements at once each time. 

This is the process to be applied to each item:
```javascript
function step1 (item){
  return new Promise((resolve, reject) => {
    if (item % 2 === 1)
      reject(new Error('Item no valid'));
    setTimeout(()=>{
      resolve('step 1 for item ' + item);
    }, 1000);
  });
}

function step2 (item){
  return new Promise((resolve, reject) => {
     setTimeout(()=>{
       resolve('step 2 for item ' + item);
     }, 1000);
  });
}

function step3 (item){
  return new Promise((resolve, reject) => {
    setTimeout(()=>{
      resolve('step 3 for item ' + item);
    }, 1000);
  });
}

function processItem (item) {
  return step1(item).then(result =>{
     console.log(result);
     return step2(item);
  }).then(result =>{
     console.log(result);
     return step3(item);
  }).then(result =>{
     console.log(result);
     return ('finished process of item ' + item);
  }).catch(err =>{
     throw (err);
  });
}
```

***

### <a name="rAll"></a> * `rAll`
```javascript
function main(){
  let a = [1,2,3,4,5,6,7,8,9,10];
  rAll(a, processItem).then(result => {
    console.log(result);
  }).catch(err => {
    console.log(err);
  });
}
main();
```
**NOTE:** It is up to you to return a result, if you don't want any verbosity, then feel free to
do not return any result.

***

###<a name="rES"></a> * `rES`
```javascript
function main(){
  let a = [1,2,3,4,5,6,7,8,9,10];
  rES(a, processItem, 5).then(result => {
    console.log(result);
  }).catch(err => {
    console.log(err);
  });
}
main();
```
**NOTE:** It is up to you to return a result, if you don't want any verbosity, then feel free to
do not return any result.

***

###<a name="rLimit"></a> * `rLimit`
```javascript
function main(){
  let a = [1,2,3,4,5,6,7,8,9,10];
  rLimit(a, processItem, 3).then(result => {
    console.log(result);
  }).catch(err => {
    console.log(err);
  });
}
main();
```
**NOTE:** It is up to you to return a result, if you don't want any verbosity, then feel free to
do not return any result.
