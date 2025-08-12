AHSL is a custom scripting language inspired by LuaU which is available for use inside Admin House. This language extends the capabilities of what could previously be done.  
  
  
# Datatypes
Datatypes that are exclusive to AHSL and are not present on luau:

## Mouse
Player:GetMouse(): Mouse  
  
**Details**
| Name | Type | Description |
|-|-|-|
type | string | The type of the datatype, always "Mouse"
Active | boolean | Determines if the Mouse can still be used
Destroy | function(self) | Sets the Mouse's Active status to false
Hit | CFrame | The 3D world position where the mouse is pointing
Icon | string | The mouse cursor icon
Origin | CFrame | The origin point of the mouse ray
Target | Instance | The object the mouse is pointing at
TargetSurface | Enum.NormalId | The Enum.NormalId (surface) of the target being pointed at
TargetFilter | Instance | Object & its descendants the mouse should ignore when raycasting
ViewSizeX | number | The width of the screen view in pixels
ViewSizeY | number | The height of the screen view in pixels
X | number | The X position of the mouse on the screen
Y | number | The Y position of the mouse on the screen
***
## KeyBinding
BindingService.BindPress(...): KeyBinding  
BindingService.BindLongPress(...): KeyBinding  
  
**Details**
| Name | Type | Description |
|-|-|-|
type | string | The type of the datatype, always "KeyBinding"
Active | boolean | Determines if the function is still binded
Unbind | function(self) | Unbinds the key to the function
Fire | function(self) | Triggers the function as if the key was pressed
  
# Values
  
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
  
# task: table
  
**This custom task library is similar to roblox's task library, but only contains spawn and wait::**
| Name | Type | Description |
|-|-|-|
spawn | function | Takes in a function and 'spawns' it in a new coroutine
wait | function | Takes a number and waits until the time equal or higher to the number has passed

# math: table
**AHSL's math library contains every function/value from Roblox's math library + 4 custom ones:**
| Name | Type | Description |
|-|-|-|
add | function | Adds all the given values together
subtract | function | Subtracts all the given values together
multiply | function | Multiplies all the given values together
divide | function | Divides all the given values together
... | function, number | [Roblox's math library](https://create.roblox.com/docs/reference/engine/libraries/math)