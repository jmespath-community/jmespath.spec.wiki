## Problem statement

Most languages have support for simple conditions:

```
if x then y else z
```

Popular languages also support combining a condition
to return a particular value for assignment, using
the ternary operator:

```
x ? y : z
```

- Does JMESPath support the ternary operator?
- How to assign based on a condition?

## How to

JMESPath supports logical operators with
[Or Expression](https://jmespath-unofficial.github.io/jmespath.site/specification.html#or-expressions) `||` and
[And Expressions](https://jmespath-unofficial.github.io/jmespath.site/specification.html#and-expressions) `&&`.

JMESPath has a peculiar concept of _falsy_ values.
A _falsy_ value corresponds to any of the following
conditions:

- Empty list: `[]`
- Empty object: `{}`
- Empty string: `""`
- Boolean False: `false`
- Null value: `null`

A _truthy_ value corresponds to any value that is not false.

With that in mind, you can emulate the ternary operator like so:

```
(x && y) || z
```
