Tutorials for features on Admin House

# AHSL

## 1. Making a custom command

You can use [`RegisterAdonisCommand(Command, ParameterCount, Function)`](https://github.com/GustaGamerMTW/Admin-House/wiki/AHSL#registeradoniscommandcommand-parametercount-function) to do this:

```lua
RegisterAdonisCommand("helloworld",0,function()
    print("Hello World!")
end)
```

A more complex command:

```lua
RegisterAdonisCommand("randomspeed",3,function(Players,Min,Max)
    Min = tonumber(Min) or 8
    Max = tonumber(Max) or 32
    Players = GetPlayersFromAdonis(Players)
    for _,Player in Players do
        local char = Player.Character
        if char and char.Humanoid then
            char.Humanoid.WalkSpeed = math.random(Min,Max)
        end
    end
end)
```
Running `:randomspeed all 1 100` will give all a random speed between 1 and 100

***

Make sure the Parameter Count is always equivalent to the amount of parameters you want to receive in your function
  
_Note that received parameters will always be strings, make sure to convert them to the value you want using tonumber, GetPlayersFromAdonis, etc..._

## 2. Making animations
_Requires [Extra Features Expansion](https://www.roblox.com/game-pass/1062053495/)_  
  
You can make animations by using Tweening:

```lua
local Part = Instance.new("Part",workspace,{
  Anchored = true,
  Size = Vector3.new(3,3,3),
  Position = localplr.Character:GetPivot().Position
})
local Info = TweenInfo.new(5,Enum.EasingStyle.Linear)
local TweenObject = Tween.Create(Part,Info,{
  Position = Part.Position+Vector3.new(0,10,0)
})
TweenObject.Play()
```
## 3. Saving and Loading Data
### 3.1. Mod Storage
Using the current mod's Storage, you can save values and Instances to the mod itself, even if you share the mod on Asset Library the mod's storage stays
  
**You can only save tables, strings, numbers and booleans using SaveVariable**
  
This is an example of how to use a mod's storage:
```lua
------Variables------

SaveVariable("Data", 12345)
local Data = LoadVariable("Data") --12345

------Instances------

--Load a build from F3X
RunAdonisCommand(":loadb CoolBuild")

--Save it to the mod
SaveInstance("Build1", workspace.Model)

--Destroy the build from workspace
workspace.Model:Destroy()

--Now let's test loading it:
--Load it again using AHSL's Storage instead of F3X
LoadInstance("Build1",workspace) --Loads Build1 into workspace
```

### 3.2. DataStore
_Requires [API Expansion](https://www.roblox.com/game-pass/1061803669/)_  
   
You can only save tables, strings, numbers and booleans using DataStore, Instances and other datatypes are not supported.

DataStore does an HTTP request and may fail, use the mod's local storage instead of DataStore unless you need to save huge amounts of data

Using DataStore has 2 purposes:
- Saving large amounts of data
- Accessing/saving to the global DataStore to allow for code-communication between you and other Admin House players

```lua
local DS = Datastore.GetDatastore()
--Set the data...
DS.Set("MyData",{Key = true})
--Get the data...
local Data = DS.Get("MyData") --{Key = true}
--For global datastores...
DS = Datastore.GetGlobalDatastore
```

## 4. HTTP Requests

### 4.1. Requesting
_Requires [API Expansion](https://www.roblox.com/game-pass/1061803669/)_  
  
You can perform HTTP requests using AHSL:
- POST requests using Http.Post
- GET requests using Http.Get
- ANY METHOD using Http.Request  
_[More info](https://github.com/GustaGamerMTW/Admin-House/wiki/AHSL#http-table)_

```lua
--Get
local GetURL = "https://games.roproxy.com/v1/games?universeIds=123497871"
local GetResult = Http.Get(GetURL)
--Post
local PostURL = "https://httpbin.org/post"
local PostResult = Http.Post(PostURL,"hello")
--Others...
local URL = "https://httpbin.org/anything"
local Result = Http.Request({
    Method = "ANY", --GET, POST, PATCH, DELETE, PUT, etc
    Url = URL,
    Headers = {}
})
```

### 4.2. JSON
_Requires [API Expansion](https://www.roblox.com/game-pass/1061803669/)_  
  
JSON Strings are tables but stored as strings, they are easy to share and store, and are widely used in HTTP, whenever you get an HTTP result from a request, the result/body will likely be a JSON String, to convert this into a table that can easily be accessed in AHSL, you can use `Http.JSONDecode(string)`. The same can be done for encoding (table -> JSON string): `Http.JSONEncode(table)`  
  
_Note that invalid values (other than nil, table, number, string or boolean) will be set to null, you cannot store Roblox values in JSON (such as Vector3, Color3)_