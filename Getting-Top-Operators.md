### Example
```csharp
var config = new R6Config()
{
   ApiKey = "xxxx-xxxx-xxxx-xxxx"
};
var client = new R6Client(config);

var player = client.ParseById(9bd44bde-9c48-48ae-9c2b-4e11e4b16083);

var topPlayed = player.Operators.TopPlayedOverall; //Collection of Operators with Most Play Time

string topOpName = topPlayed.First().Key;
```

In general it is not possible to have more than one operator with the identical "top" stat, so its generally safe to get the first data of the collection.