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