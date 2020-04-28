# Welcome to R6Tab.Net Wiki

## Getting Started
```csharp
var config = new R6Config()
{
   ApiKey = "xxxx-xxxx-xxxx-xxxx"
};
var client = new R6Client(config);

//Parsing By Name
var result = client.ParseByName("baiier", Platform.Uplay);

//Parse by Id
var result = client.ParseById(9bd44bde-9c48-48ae-9c2b-4e11e4b16083);

///Getting Leaderboard
var leaderboard = client.GetLeaderboard(Platform.Uplay, Region.All);

//Update Player Info 
var result = client.UpdatePlayer(9bd44bde-9c48-48ae-9c2b-4e11e4b16083);
```