## Common requests

|To achieve this…|…write JMESPath expression|Description|
|---|---|---|
|discard `null`|`` from_items( items(@) [?@[1]] ) ``|[Discarding null or empty values](./discarding-nulls)|
|`x ? y : z`|`(x && y) \|\| z`|[Ternary operator](./ternary-operator)|

## How to

- [Ternary operator](./ternary-operator)
- [Discarding null or empty values](./discarding-nulls)