## Common requests

|To achieve this…|…write JMESPath expression|Description|
|---|---|---|
|`x ? y : z`|`(x && y) \|\| z`|[Ternary operator](./patterns/ternary-operator)|
|discard `null`|`` from_items( items(@) [?@[1]] ) ``|[Discarding null or empty values](./patterns/discarding-nulls)|


## How to

- [Ternary operator](./patterns/ternary-operator)
- [Discarding null or empty values](./patterns/discarding-nulls)