Result is an abstraction layer and the container type similar to that of Result in Rust programming language or Either in Haskell. 

## `Result(x)`

Abstract parent class for `Err` and `Ok` subclasses, indicates any result value. 

#### `.unwrap()` : 
returns the value currently held as Result's `x`.

*Example*:

```javascript
const result = new Ok(1234);

result.unwrap(); // 1234 
```

#### `.isOk()` : 
 determines whether a result is `Ok` type of container.

*Example*:

```javascript
result.isOk() // true
```

#### `.isError()`: 
determines whether a result is `Err` type of container.

*Example*:

```javascript
result.isError() // false
```

`.inspect()`: 
returns a `string` with representation of a container type and current `x` value. Helpful for pattern matching.

*Example*:

```javascript
match(result.inspect()) {
  case 'Ok(1234)':
    parseResult(result.unwrap());
    break;
  case 'Err(NaN)':
    catchNaNError(result.unwrap());
    break;
  default: 
    otherwise(result.unwrap())
    break;
}
```

## `Result.Err(x)`
 
Also known as `Either.Left`, indicates abstraction layer on top of more low level error handling, through `catch(err)`. 

#### `.map(_)`:
returns a constant, would not map the value.

*Example*:

```javascript
const error = new Err('Error has occurred.');

error.map(x => true);
error.unwrap(); // still 'Error has occurred.'
```

#### `.orElse()`:

## `Result.Ok(x)`
 
Or `Either.Right`, indicates similar alternative for successful `try` attempt. 

#### `.map()`
#### `.orElse()`