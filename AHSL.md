AHSL is a custom scripting language inspired by LuaU which is available for use inside Admin House. This language extends the capabilities of what could previously be done.  
  
# Information
  
- AHSL does not support metatables
- AHSL does not support functions that use 'self'
- Instances in AHSL do not support Tags or Attributes
- AHSL does not support 'export','do','type', and 'repeat until' loops
- AHSL Source Code does not use loadstring by any circumstance, AHSL is a custom scripting language written from scratch
- AHSL runs in the Server, features available only in the Client cannot be used

## DEV
Some elements on this page may contain the [ᴰᴱⱽ](https://github.com/GustaGamerMTW/Admin-House/wiki/AHSL#DEV) tag on it, this means that the feature has likely not released yet but is in-dev or has finished development
  
# Datatypes
Datatypes that are exclusive to AHSL and are not present on luau:

## Mouse
Player:GetMouse(): Mouse  
  
**Details**
<!-- STARTOFTABLEREQUIRED -->
| Name          | Type           | Description                                                      |
|---------------|----------------|------------------------------------------------------------------|
| type          | string         | The type of the datatype, always "Mouse"                         |
| Active        | boolean        | Determines if the Mouse can still be used                        |
| Destroy       | function(self) | Sets the Mouse's Active status to false                          |
| Hit           | CFrame         | The 3D world position where the mouse is pointing                |
| Icon          | string         | The mouse cursor icon                                            |
| Origin        | CFrame         | The origin point of the mouse ray                                |
| Target        | Instance       | The object the mouse is pointing at                              |
| TargetSurface | Enum.NormalId  | The Enum.NormalId (surface) of the target being pointed at       |
| TargetFilter  | Instance       | Object & its descendants the mouse should ignore when raycasting |
| ViewSizeX     | number         | The width of the screen view in pixels                           |
| ViewSizeY     | number         | The height of the screen view in pixels                          |
| X             | number         | The X position of the mouse on the screen                        |
| Y             | number         | The Y position of the mouse on the screen                        |
<!-- ENDOFTABLEREQUIRED -->
***
## KeyBinding
BindingService.BindPress(...): KeyBinding  
BindingService.BindLongPress(...): KeyBinding  
  
**Details**
<!-- STARTOFTABLEREQUIRED -->
| Name   | Type           | Description                                     |
|--------|----------------|-------------------------------------------------|
| type   | string         | The type of the datatype, always "KeyBinding"   |
| Active | boolean        | Determines if the function is still binded      |
| Unbind | function(self) | Unbinds the key to the function                 |
| Fire   | function(self) | Triggers the function as if the key was pressed |
<!-- ENDOFTABLEREQUIRED -->
  
# Values
  
## LocalPlayer: Player
  
**References the Local Player (you) running the code**
_Aliases: MyPlayer, MyPlr, localplr_
  
## Documentation: table
  
**Contains data about every Instance you can access/create along with their accessible properties, events, functions and special attributes. This value is equivalent to [AHSLObjectsAndProperties.json](https://github.com/GustaGamerMTW/Admin-House/blob/main/AHSLObjectsAndProperties.json)**  
  
## Workspace: Workspace
  
**Workspace is a container which holds all physical objects in the server, such as player characters, parts, etc.**  
_Aliases: workspace, WorldRoot_  
  
## Game: DataModel
  
**Game is the container which stores every¹ Instance in the game, you can also read useful information about the game in this object's properties**  
_¹Instances parented to nil do not have game as it's top ancestor, this usually happens to destroyed Instances_  
_Aliases: game, DataModel_  
  
## PhysicalProperties: table
  
_Taken from [Creator Hub - PhysicalProperties](https://create.roblox.com/docs/reference/engine/datatypes/PhysicalProperties)_  
**The [PhysicalProperties](https://create.roblox.com/docs/reference/engine/datatypes/PhysicalProperties) data type describes several physical properties of a [BasePart](https://create.roblox.com/docs/reference/engine/classes/BasePart): [Density](https://create.roblox.com/docs/reference/engine/datatypes/PhysicalProperties#Density), [Elasticity](https://create.roblox.com/docs/reference/engine/datatypes/PhysicalProperties#Elasticity), and [Friction](https://create.roblox.com/docs/reference/engine/datatypes/PhysicalProperties#Friction). It is used in the similarly-named [BasePart.CustomPhysicalProperties](https://create.roblox.com/docs/reference/engine/classes/BasePart#CustomPhysicalProperties) property.**
  
## Rect: table
  
_Taken from [Creator Hub - Rect](https://create.roblox.com/docs/reference/engine/datatypes/Rect)_  
**Rect describes a rectangle on a 2D plane. It is constructed using two corners, either two [Vector2](https://create.roblox.com/docs/reference/engine/datatypes/Vector2) positions or four numbers**
  
## task: table
  
**This custom task library is similar to roblox's task library, but only contains spawn and wait::**
<!-- STARTOFTABLEREQUIRED -->
| Name  | Type               | Description                                                                      |
|-------|--------------------|----------------------------------------------------------------------------------|
| spawn | function(function) | Takes in a function and 'spawns' it in a new coroutine                           |
| wait  | function(number)   | Takes a number and waits until the time equal or higher to the number has passed |
<!-- ENDOFTABLEREQUIRED -->
  
## math: table
  
**AHSL's math library contains every function/value from Roblox's math library + 4 custom ones:**
<!-- STARTOFTABLEREQUIRED -->
| Name     | Type             | Description                              |
|----------|------------------|------------------------------------------|
| add      | function(...)    | Adds all the given values together       |
| subtract | function(...)    | Subtracts all the given values together  |
| multiply | function(...)    | Multiplies all the given values together |
| divide   | function(...)    | Divides all the given values together    |
| ...      | function, number | [Roblox's math library](https://create.roblox.com/docs/reference/engine/libraries/math)                    |
<!-- ENDOFTABLEREQUIRED -->
  
## table: table
  
**AHSL's table library contains every function/value from Roblox's table library + 4 custom ones:**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type                    | Description                                                        |
|------|-------------------------|--------------------------------------------------------------------|
| new  | function(...)           | Creates a new table with all the given values                      |
| set  | function(t, Key, Value) | Sets a value with given Key in a table                             |
| get  | function(t, Key)        | Gets a value in a table by using the given Key                     |
| len  | function(t)             | Returns the length of the array, dictionaries will always return 0 |
| ...  | function                | [Roblox's table library](https://create.roblox.com/docs/reference/engine/libraries/table)                                             |
<!-- ENDOFTABLEREQUIRED -->
  
## Enum: Enums
  
**Stores all Enums which can be used in Roblox.**
  
## Vector3: table
  
**Library used to create new Vector3 values, these are often used as parts' Position and Orientation, [more info](https://create.roblox.com/docs/reference/engine/datatypes/Vector3)**
  
## Vector2: table
  
**Library used to create new Vector2 values, [more info](https://create.roblox.com/docs/reference/engine/datatypes/Vector2)**
  
## Color3: table
  
**Library used to create new Color3 values which describe color in Roblox, [more info](https://create.roblox.com/docs/reference/engine/datatypes/Color3)**
  
## CFrame: table
  
**Library used to create new CFrame values, these are often used to store both Position and Orientation of parts, [more info](https://create.roblox.com/docs/reference/engine/datatypes/CFrame)**
  
## UDim2: table
  
**Library used to create new UDim2 values, these are often used to store Size or Position of UI elements, [more info](https://create.roblox.com/docs/reference/engine/datatypes/UDim2)**
  
## UDim: table
  
**Library used to create new UDim values, these are often used in certain utility UI elements, [more info](https://create.roblox.com/docs/reference/engine/datatypes/UDim)**
  
## NumberRange: table
  
**Library used to create new NumberRange values, these are often used in particle emitters, [more info](https://create.roblox.com/docs/reference/engine/datatypes/NumberRange)**
  
## NumberSequence: table
  
**Library used to create new NumberSequence values, these are often used in particle emitters, [more info](https://create.roblox.com/docs/reference/engine/datatypes/NumberSequence)**
  
## NumberSequenceKeypoint: table
  
**Library used to create new NumberSequenceKeypoint values, these are used to create NumberSequences, [more info](https://create.roblox.com/docs/reference/engine/datatypes/NumberSequenceKeypoint)**
  
## DateTime: table
  
**Roblox Library used for advanced time handling, [more info](https://create.roblox.com/docs/reference/engine/datatypes/DateTime)**
  
## os: table
  
**Roblox Library used for basic time handling, [more info](https://create.roblox.com/docs/reference/engine/libraries/os)**
  
## BrickColor: table
  
**Library for Roblox's old color system, these are used in Team objects and can still be used for Parts as an alternative to Color3, [more info](https://create.roblox.com/docs/reference/engine/datatypes/BrickColor)**
  
## ColorSequence: table
  
**Library used to create new ColorSequence values, these are often used in particle emitters and UIGradients, [more info](https://create.roblox.com/docs/reference/engine/datatypes/ColorSequence)**
  
## ColorSequenceKeypoint: table
  
**Library used to create new ColorSequenceKeypoint values, these are used to create ColorSequences, [more info](https://create.roblox.com/docs/reference/engine/datatypes/ColorSequenceKeypoint)**
  
## TweenInfo: table
  
**Library used to create new TweenInfo values, these are used to create Tween objects, [more info](https://create.roblox.com/docs/reference/engine/datatypes/TweenInfo)**
  
## Font: table
  
**Library used to create Font objects, these objects allow for custom fonts to be used + give room for lots of customization, [more info](https://create.roblox.com/docs/reference/engine/datatypes/Font)**
  
## string: table
  
**AHSL's string library contains every function/value from Roblox's string library + 1 custom one:**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type          | Description                                                |
|------|---------------|------------------------------------------------------------|
| form | function(...) | Forms a string by combining all the given strings together |
| ...  | function      | [Roblox's string library](https://create.roblox.com/docs/reference/engine/libraries/string)                                    |
<!-- ENDOFTABLEREQUIRED -->
  
## Instance: table
  
**AHSL's custom Instance library for creating Instances:**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type                                     | Description |
|------|------------------------------------------|-------------|
| new  | function(ClassName, Parent, Properties?) |             |
<!-- ENDOFTABLEREQUIRED -->
Creates a new Instance with given ClassName and parented to the given Parent, an optional Properties dictionary can be provided which will choose the default properties that the Instance spawns with  
  
## AntiAbuse: table
  
**AHSL's library which allows you to monitor your AntiAbuse's rate limits, if a rate limit for one of the limits is reached, the code will error**
<!-- STARTOFTABLEREQUIRED -->
| Name           | Type       | Description                                                             |
|----------------|------------|-------------------------------------------------------------------------|
| GetTotalLimits | function() | Returns a Dictionary with the Rate Limits for most AHSL related actions |
| GetUsedLimits  | function() | Returns a Dictionary representing your usage on every Rate Limit        |
<!-- ENDOFTABLEREQUIRED -->
  
## Datastore: table
  
_Requires [API Expansion](https://www.roblox.com/game-pass/1061803669/)_  
  
**AHSL's datastore library which allows you to save/load data**
<!-- STARTOFTABLEREQUIRED -->
| Name               | Type       | Description                                                                           |
|--------------------|------------|---------------------------------------------------------------------------------------|
| GetGlobalDatastore | function() | Returns the Global Datastore accessible by EVERY Admin House player, DO NOT USE THIS! |
| GetDatastore       | function() | Returns your own Datastore which only you can access                                  |
<!-- ENDOFTABLEREQUIRED -->
  
_Note that these datastores are custom AHSL datastores, they use '.' instead of ':' to call functions and do not have "Async", example: MyDatastore.Get("PlayerData")_
  
## Http: table
  
_Requires [API Expansion](https://www.roblox.com/game-pass/1061803669/)_  
  
**AHSL's http library which allows you to run HTTP requests and JSON operations**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type | Description |
|-|-|-|
JSONEncode | function(table) | Encodes a table into a JSON string
JSONDecode | function(string) | Decodes a JSON string into a table
URLEncode | function(string) | Encodes a string into an URL safe string
Request | function(RequestData) | Runs a HTTP request with the given [RequestData](https://create.roblox.com/docs/reference/engine/classes/HttpService#RequestAsync)
Get | function(URL, NoCache?, Headers?) | Runs a GET request. [More info](https://create.roblox.com/docs/reference/engine/classes/HttpService#GetAsync)
Post | function(URL, Data: string, ContentType?: Enum.HttpContentType, Compress?: boolean, Headers) | Runs a POST request. [More info](https://create.roblox.com/docs/reference/engine/classes/HttpService#PostAsync)
<!-- ENDOFTABLEREQUIRED -->
  
## Tween: table
  
_Requires [Extra Features Expansion](https://www.roblox.com/game-pass/1062053495/)_  
  
**AHSL's tween library which allows you to tween objects**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type | Description |
|-|-|-|
Create | function(Instance, TweenInfo, Properties) | Creates a Tween Table with Play and Cancel functions
<!-- ENDOFTABLEREQUIRED -->

_Example: Tween.Create(Part, TweenInfo.new(), {Position = Part2.Position}).Play()_
  
## NPC: table
  
_Requires [Extra Features Expansion](https://www.roblox.com/game-pass/1062053495/)_  
  
**AHSL's NPC library which allows you to create NPCs with pathfinding**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type | Description |
|-|-|-|
Create | function(RigType: string, Position, NPCName) | Creates an NPC
WalkToPosition | function(NPC, Position, [AgentParameters?](https://create.roblox.com/docs/reference/engine/classes/PathfindingService#CreatePath), KeepTrying?) | Attempts to make the NPC walk to the desired Position, with optional AgentParameters and optional KeepTrying boolean
DisplayBubble | function(Players to display to: table or Player, Part Or Character, Text: string) | Displays a Chat Bubble above the Part or Character's head only to the provided players, if you don't provide players then all players will see the bubble: function(Part Or Character, Text)
<!-- ENDOFTABLEREQUIRED -->
  
## PartIndexing: table
  
_Requires [Extra Features Expansion](https://www.roblox.com/game-pass/1062053495/)_  
  
**PartIndexing library which allows you to access directly PartIndexing which Adonis uses**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type | Description |
|-|-|-|
IndexPart | function(Part, Number) | Gives the Part an index
GetIndexInPart | function(Part) | Returns the index of the given part or 0 if none
GetPartsWithIndex | function(Number) | Returns a table with every part that has the given index
<!-- ENDOFTABLEREQUIRED -->
  

## BindingService: table
  
**AHSL's custom BindingService which allows you to bind hotkeys to certain functions**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type | Description |
|-|-|-|
BindPress | function(Enum.KeyCode, Function): [KeyBinding](https://github.com/GustaGamerMTW/Admin-House/wiki/AHSL#KeyBinding) | Binds the Function to when the Key is pressed
BindLongPress | function(Enum.KeyCode, Function, Duration?): [KeyBinding](https://github.com/GustaGamerMTW/Admin-House/wiki/AHSL#KeyBinding) | Binds the Function to when the Key is pressed for a minimum amount of time
<!-- ENDOFTABLEREQUIRED -->

## SoundAPI[ᴰᴱⱽ](https://github.com/GustaGamerMTW/Admin-House/wiki/AHSL#DEV): table

**AHSL's custom Sound API which allows you to create and edit sounds**
<!-- STARTOFTABLEREQUIRED -->
| Name | Type | Description |
|-|-|-|
? | ? | ?
<!-- ENDOFTABLEREQUIRED -->
  
# Functions
  
## unpack(table)
**Converts an array into a tuple: {true,0,"!"} -> true,0,"!"**
_Tuples are barely supported in AHSL so avoid using them_
## tonumber(any)
**Converts a value into the equivalent number or nil if not possible**
## tostring(any)
**Converts a value into the equivalent string or nil if not possible**
## tick()
**Gets the current 'tick' time, this WILL return inaccurate results, use workspace:GetServerTimeNow() or os.time()**
## GetRanks(Player)
**Gets information about a Player in a dictionary:**  
<!-- STARTOFTABLEREQUIRED -->
| Name | Value |
|-|-|
| AdminLevel | int: 0 to 10 |
| AdminRank | string: Unknown/Player/Admin/VIP Owner/Trial Staff/Staff/Head Staff/Developer Candidate/Developer |
| TrueAdminRank | string: Adonis's rank name/Unknown |
| Trusted | boolean |
| Perm | boolean: Permanent Admin Status |
| PermType | string: None/Purchased/Gifted/Blacklisted |
<!-- ENDOFTABLEREQUIRED -->
## collectgarbage(Variable)
**Will turn a local variable to nil and clear it from the list**
_DO NOT insert the variable's name into this, insert the variable itself_
## SaveVariable(Name, Value)
**Saves a variable into the current mod's Storage, this cannot save Instances**
## LoadVariable(Name)
**Loads a variable from the current mod's Storage**
## SaveInstance(Name, Instance)
**Saves an Instance into the current mod's Storage**
## LoadInstance(Name, Parent)
**Loads an Instance from the current mod's Storage with the given Name, if found, the Instance is parented to the given Parent**
## RunMod(Name)
**Runs one of your saved AHSL mods by name**
## RunAdonisCommand(Command)
**Runs an Adonis Command. Example: RunAdonisCommand(":fly|:btools")**
## GetLocalPlayer()
**Returns the Local Player, equivalent to the variable localplr**
## SetVar(Name, Value)
**Equivalent to using 'var .. = ..'**
_Aliases: svar_
## GetVar(Name)
**Equivalent to just referencing a global variable by name**
_Aliases: gvar_
## Print(...)
**Prints the given values to the console**
_Aliases: print_
## Warning(...)
**Prints the given values to the console in orange text**
_Aliases: warn, warning_
## Error(message)
**Halts execution of the current code with the given error message**
_Aliases: error_
## GetPlayerByName(Username)
**Returns a Player in the same server with given Username**
## GetPlayerById(UserId)
**Returns  a Player in the same server with given UserId**
## GetAllPlayers()
**Returns an array with every active player in the server**
## GetPlayersFromAdonis(string)
**Returns an array of players using Adonis, like 'all' or 'others'**
## GetChild(Instance, Name, Recursive)
**Equivalent to Instance:FindFirstChild**
## GetChildOfClass(Instance, ClassName)
**Equivalent to Instance:FindFirstChildOfClass**
## WaitForChild(Instance, Name, Timeout)
**Equivalent to Instance:WaitForChild**
## GetChildren(Instance)
**Equivalent to Instance:GetChildren, this will not return restricted Instances (Instances that cannot be accessed by AHSL)**
## GetDescendants(Instance)
**Equivalent to Instance:GetDescendants, this will not return restricted Instances (Instances that cannot be accessed by AHSL)**
## ClearAllChildren(Instance)
**Equivalent to Instance:ClearAllChildren, this will not deleted restricted or undestroyable Instances**
## IsA(Instance, Class)
**Equivalent to Instance:IsA**
## Destroy(Instance)
**Equivalent to Instance:Destroy**
## Clone(Instance)
**Equivalent to Instance:Clone, after using you have 5 seconds to parent the clone to something**
## Set(Instance, Property, Value)
**Equivalent to `Instance[Property] = Value`**
## Get(Instance, Property)
**Equivalent to `Instance[Property]`**
## Wait(Duration)
**Waits until the time equal or higher than Duration has passed, equivalent to task.wait**
_Aliases: wait_
## type(value)
**Returns the lua-type of the value, values that aren't from vanilla lua get considered as 'userdata'**
## typeof(value)
**Returns the type of the value**
## loadstring(string)
**Runs AHSL code by using the string**
## pcall(function, ...)
**Runs the function with the given args in a protected environment safe from errors, this function returns success (boolean) and any other args returned by the function**
## spawn(function)
**'Spawns' a function in a new coroutine so that the current code and the function can run at the same time. Equivalent to task.spawn**
## RegisterAdonisCommand(Command, ParameterCount, function)
**Creates a custom Adonis command which triggers the function whenever it is used**