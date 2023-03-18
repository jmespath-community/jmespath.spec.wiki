## Common requests

|To achieve this…|…write JMESPath expression|Description|
|---|---|---|
|`x ? y : z`|`(x && y) \|\| z`|[Ternary operator](./ternary-operator)|
|discard `null`|`` from_items( items(@) [?@[1]] ) ``|[Discarding null or empty values](./discarding-nulls)|


## How to

- [Ternary operator](./ternary-operator)
- [Discarding null or empty values](./discarding-nulls)