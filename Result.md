Result is an abstraction layer and the container type similar to that of Result in Rust programming language or Either in Haskell. 

_ _ _

### [`Result(x)`]()

Abstract parent class for `Err` and `Ok` subclasses, indicates any result value. 

#### `.unwrap()` 
Returns the value currently held as Result's `x`.

*Example*:

```javascript
const result = Ok.of(1234);
// Also possible to use new constructor, as in `new Ok(1234)`.
// It is, however, considered safer to use `.of` in case you'd miss
// constructor.

result.unwrap(); // 1234 

```

#### `.unwrapOr(x)`
Execute unwrap. If type is `Ok`, then returns a value, if not, returns an alternative provided value `x`.

#### `.unwrapOrElse(fn)`  
Execute unwrap.Iif `Ok`, then returns a value, if not, executes a callback function  `fn`and then returns the resulting value.

#### `.isOk()` 
Determines whether a result is `Ok` type of container.

*Example*:

```javascript
result.isOk() // true
```


#### `.isErr()`
Determines whether a result is `Err` type of container.

*Example*:

```javascript
result.isErr() // false
```

#### `.inspect()`
Returns a `string` with representation of a container type and current `x` value. Helpful for pattern matching.

*Example*:

```javascript
switch(result.inspect()) {
  case 'Ok([object Promise])':
    parseAndDo(result.unwrap());
    break;
  case 'Err(404)':
    catch404(result.unwrap());
    break;
  default: 
    otherwise(result.unwrap())
    break;
}
```

_ _ _

### [`Result.Err(x)`]()
 
Also known as `Either.Left`, indicates abstraction layer on top of more low level error handling, through `catch(err)`. 


#### `.map(_)`
Returns a constant, would not map the value if `Err`.

*Example*:

```javascript
const error = new Err('Error has occurred.');
// Also possible to use new constructor, as in `new Err('Error has occurred.')`.
// It is, however, considered safer to use `.of` in case you'd miss
// constructor.

const mapped = error.map(x => true);
mapped.unwrap(); // still 'Error has occurred.'
```


#### `.orElse(fn)`
Will map the `Err` container value. Won't map if type is `Ok`.


```javascript
const error = Err.of('Error has occurred.');

const mapped = error.map(x => true)
     .orElse(_ => 'Hey! I am new here.');
mapped.unwrap(); // now 'Hey! I am new here.'
```

#### `.andThen(fn)`
It will call `fn` on the promise value within `Result` container. The next returned value will be a new promise. If not a promise, and check for `.then` presence fails, it will fall back to a `.map` default behaviour. Note that  there is a clear and intentional distinction: calling `.andThen` is NOT the same as calling `.then`, but rather a simple wrapper around it for executing some side effects.  


```javascript
client.fetchJSON(API_GET['200'])
   .then(Result => Result.andThen(handleOk).orElse(x => 'Error'))
                         .andThen(x => {success: x})); 
// ^ above will always ignore orElse.

```

_ _ _

### [`Result.Ok(x)`]()
 
Or `Either.Right`, indicates similar alternative for successful `try` attempt. 


#### `.map(fn)`
will map the `Ok` container value.

*Example*:

```javascript

const ok = {
 value: new Ok(1234),
 deferred: new Ok(new Promise(res => res(1234)))
}

const value = ok.value.map(x => x * 2);
value.unwrap(); // now 2468

const deferred = ok.deferred.map(x => x.then(v => v * 2));
deferred.unwrap().then(x => x); // now 2468
```
Note: The above `Promise` example is crude in its nature as `.map` is a very low-level way of resolving any asynchronous result within the container. For a better way, see `.andThen`.

#### `.orElse(_)`
returns a constant, would not map the value.

*Example*:

```javascript
const ok = new Ok('Some value.');

const mapped = ok.orElse(_ => 'Some other value!');
mapped.unwrap(); // now 'Some value.'
```


_ _ _

*Example use of Result API*:

**1.** Standard way, using `.map` and `.orElse` :

```javascript
import { middlewareClient } from 'thru';
 

const API_GET = {
  200: 'https://jsonplaceholder.typicode.com/posts/1',
  404: 'https://jsonplaceholder.typicode.com/bad-route'
};

const client = middlewareClient(x => x.body); // get post body

const handleOk = (x) => alert(JSON.stringify(x)),
      handleErr = (err) =>  alert(`Error: ${err}`);

client.fetchJSON(API_GET['200'])
   .then(Result => Result.andThen(handleOk)
          	     .orElse(handleErr)); // alert box will show post body.

client.fetchJSON(API_GET['404'])
   .then(Result => Result.andThen(handleOk)
          	     .orElse(handleErr)); // alert box will show Error: 404.

```

**2.** Pattern matching alternative (for more fine grained `Err` control):

```javascript
import { middlewareClient } from 'thru';


const API_GET = {
  200: 'https://jsonplaceholder.typicode.com/posts/1',
  404: 'https://jsonplaceholder.typicode.com/bad-route'
};

const client = middlewareClient(x => x.body); // retrieve comment body 

const badRequest = (x) => console.warn('Bad Request: ', x);
const redirect = () => console.log('Redirecting on 423....');
const pageNotFound = () => console.warn('Page Not Found!');

const handleOk = (x) => { 
  alert(JSON.stringify(x))
  return x;
}

function handleResult(Result) {  
	switch(Result.inspect()) {
		case 'Err(404)' :
          pageNotFound();
          return Result;
        case 'Err(423)' :
          redirect();
          return Result;
        case 'Ok([object Promise])':
          return Result;
        default: 
          badRequest(Result.unwrap());
          return Result;
    }
 }

client.fetchJSON(API_GET['200'])
   .then(Result => handleResult(Result).andThen(handleOk));
      
```