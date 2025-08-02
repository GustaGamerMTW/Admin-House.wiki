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