### Example

```csharp
var config = new R6Config()
{
   ApiKey = "xxxx-xxxx-xxxx-xxxx"
};
var client = new R6Client(config);

var player = client.ParseById(9bd44bde-9c48-48ae-9c2b-4e11e4b16083);

if(!player.Operators.OpStats.TryGetValue("Zofia",out var stats))
     return;
```
**Every Operator Name is Formatted to Have Pascal Casing(Leading Capital Case, Followed by Lower Case Letters)**