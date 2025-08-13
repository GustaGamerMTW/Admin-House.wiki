Tutorials for features on Admin House

# AHSL

## 1. Making a custom command

You can use `RegisterAdonisCommand(Command, ParameterCount, Function)` to do this:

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
_(Requires extra features expansion)_  
You can make animations by using Tweening:

```lua
local Part = Instance.new("Part",workspace,{
  Anchored = true,
  Size = Vector3.new(3,3,3),
  Position = localplr.Character:GetPivot().Position
}
local Info = TweenInfo.new(5,Enum.EasingStyle.Linear)
local TweenObject = Tween.Create(Part,Info,{
  Position = math.add(Part.Position,Vector3.new(0,10,0)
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

### 3.2 DataStore
_(API Expansion is required)_  
You can only save tables, strings, numbers and booleans using DataStore, Instances and other datatypes are not supported.

DataStore does an HTTP request and may fail, use the mod's local storage instead of DataStore unless you need to save huge amounts of data

Using DataStore has 2 purposes:
- Saving large amounts of data
- Accessing/saving to the global DataStore to allow for code-communication between you and other Admin House players