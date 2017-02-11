Result is an abstraction layer and the container type similar to that of Result in Rust programming language or Either in Haskell. 

_ _ _

### [`Result(x)`]()

Abstract parent class for `Err` and `Ok` subclasses, indicates any result value. 

_ _ _

#### `.unwrap()` 
returns the value currently held as Result's `x`.

*Example*:

```javascript
const result = new Ok(1234);

result.unwrap(); // 1234 
```

_ _ _

#### `.isOk()` 
 determines whether a result is `Ok` type of container.

*Example*:

```javascript
result.isOk() // true
```

_ _ _

#### `.isErr()`
determines whether a result is `Err` type of container.

*Example*:

```javascript
result.isError() // false
```

_ _ _

#### `.inspect()`
returns a `string` with representation of a container type and current `x` value. Helpful for pattern matching.

*Example*:

```javascript
match(result.inspect()) {
  case 'Ok(1234)':
    parseResult(result.unwrap());
    break;
  case 'Err(NaN)':
    catchNaN(result.unwrap());
    break;
  default: 
    otherwise(result.unwrap())
    break;
}
```

_ _ _

### [`Result.Err(x)`]()
 
Also known as `Either.Left`, indicates abstraction layer on top of more low level error handling, through `catch(err)`. 

_ _ _

#### `.map(_)`
returns a constant, would not map the value.

*Example*:

```javascript
const error = new Err('Error has occurred.');

const mapped = error.map(x => true);
mapped.unwrap(); // still 'Error has occurred.'
```

_ _ _

#### `.orElse(fn)`
will map the `Err` container value.


```javascript
const error = new Err('Error has occurred.');

const mapped = error.map(x => true)
     .orElse(_ => 'Hey! I am new here.');
mapped.unwrap(); // now 'Hey! I am new here.'
```

_ _ _

### [`Result.Ok(x)`]()
 
Or `Either.Right`, indicates similar alternative for successful `try` attempt. 

_ _ _

#### `.map(fn)`
will map the `Ok` container value.

*Example*:

```javascript
const ok = new Ok(1234);

const mapped = ok.map(x => x * 2);
mapped.unwrap(); // now 2468
```

_ _ _
#### `.orElse(_)`
returns a constant, would not map the value.

*Example*:

```javascript
const ok = new Ok('Some value.');

const mapped = ok.orElse(_ => 'Some other value!');
mapped.unwrap(); // now 'Some value.'
```


_ _ _