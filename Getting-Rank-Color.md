### Example

```csharp
var client = new R6Client( new R6Cofig{
     ApiKey="xxxx-xxxx-xxxx"
}
);
var player = client.ParseById(9bd44bde-9c48-48ae-9c2b-4e11e4b16083);
Color rankColor = player.Ranked.RankColor;
```