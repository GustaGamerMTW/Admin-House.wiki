Part Indexing is a simple yet powerful system that lets you manipulate parts automatically using commands without the use of F3X.  
Part Indexing works by giving parts a number (called index), whenever you run a command specifying an index, all parts that have that index number get affected by the command.
Indexes have a limited range of 1-100000 and must be integers (no decimals)

# Commands

## :makepart

`:makecustpart, :newpart, :part`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Makes a part in your current position with the specified Index

## :deletepart

`:removepart, :destroypart, :delpart, :dpart, :delete`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Deletes all parts with the specified Index

## :clonepart

`:duplicatepart, :partmitosis, :cpart`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| (Optional) New Index | New Index for the cloned part |

Clones all parts with the specified Index and optionally gives them a new Index

## :unindex

`:delindex, :removeindex`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Clears the index from all parts with the specified Index
  
## :indexall

**Server Owner Command**
`:applyindextoworld, :globalindex`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Applies the specified Index to every part in the world that doesn't have an Index yet
  
## :indexbuild

`:ibuild, :applyindextobuild`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| (Optional) Build Name | Apply only to specific build |

Applies the specified Index to all parts that have been loaded by any/specific build
  
## :setanchored

`:anchored, :anchor`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Anchor? | true or false |

Sets the anchor for all parts with the specified Index
  
## :setcollision

`:cancollide, :collision`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Collision? | true or false |

Sets the collision for all parts with the specified Index
  
## :setmassless

`:massless, :nogravp`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Massless? | true or false |

Sets massless for all parts with the specified Index
  
## :hasshadow

`:hasshadow, :castshadow, :shadowenabled, :pshadow`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Shadow? | true or false |

Sets Shadow-Enabled for all parts with the specified Index
  
## :setshape

`:setparttype, :shape, :parttype`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Shape | [Part Type](https://create.roblox.com/docs/reference/engine/enums/PartType) or Logic PartType Value |

Sets the shape for all parts with the specified Index
  
## :setmaterial

`:setmat, :changemat`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Material | Part Material (!matlist or [Enum.Material](https://create.roblox.com/docs/reference/engine/enums/Material))|

Sets the material for all parts with the specified Index
  
## :settransparency

`:parttransparency, :ptransparency`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Transparency | Number |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection)

Sets the transparency for all parts with the specified Index
  
## :setreflectance

`:partreflectance, :preflectance`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Reflectance | Number |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection)

Sets the reflectance for all parts with the specified Index
  
## :setpcolor

`:pcolor, :partcolor, :colorp, :colorpart`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Color | r,g,b or Logic Color Value |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection)

Sets the color for all parts with the specified Index
  
## :movepart

`:tweenpart, :movep`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Movement Type | **Relative:** Move based on current position, **Exact:** Move to the exact coordinates in the world  |
| Position | x,y,z or Logic Vector3 Value |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) |

Moves all parts with the specified Index
  
## :rotatepart

`:rotatep`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Rotation Type | **Relative:** Rotate based on current rotation, **Exact:** Rotate to the exact rotation |
| Rotation | x,y,z or Logic Vector3 Value |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) |

Rotates all parts with the specified Index
  
## :resizepart

`:sizep`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Size Type | **Relative:** Resize based on current size, **Exact:** Resize to the exact size |
| Size | x,y,z or Logic Vector3 Value |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) |

Resizes all parts with the specified Index
  
## :editphysicalproperties

`:editproperties, :editphysical`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Density | Sets how heavy an object is per stud |
| Friction | Sets how well the object grips to surfaces, low friction being slippery while high friction has grip |
| Elasticity | Elasticity determines the bounciness of an object |
| Friction Weight | Friction Weight is the priority of this object's friction, if 2 objects collide, the one with higher weight will have it's friction impact more |
| Elasticity Weight | Elasticity Weight is the priority of this object's elasticity, if 2 objects collide, the one with higher weight will have it's elasticity impact more |

Edits the Physical Properties of all parts with the specified Index. [More info](https://create.roblox.com/docs/reference/engine/datatypes/PhysicalProperties)
  
## :linearvelocity

`:assemblylinearvelocity, :velocity`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Velocity | x,y,z or Logic Vector3 Value |

Changes the linear velocity of all parts with the specified Index.
  
## :angularvelocity

`:assemblyangularvelocity, :angvelocity`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Velocity | x,y,z or Logic Vector3 Value |

Changes the angular (rotation) velocity of all parts with the specified Index.
  
## :localmovepart

`:movepartlocal, :localmovep`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Direction | [Enum.NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value |
| Distance | Number in Studs |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) |

Moves of all parts with the specified Index along an axis based on the Direction. Similar to F3X's Local movement type
  
## :setproperties

`:partproperties, :pproperties`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Collision? | true or false |
| Anchored? | true or false |
| Massless? | true or false |
| Material | Part Material: !matlist, [Enum.Material](https://create.roblox.com/docs/reference/engine/enums/Material) |
| Shape | [Enum.PartType](https://create.roblox.com/docs/reference/engine/enums/PartType) or Logic PartType Value |
| Transparency | Number |
| Reflectance | Number |
| Color | r,g,b or Logic Color Value |
| Position | x,y,z or Logic Vector3 Value |
| Size | x,y,z or Logic Vector3 Value |
| Rotation | x,y,z or Logic Vector3 Value |
| Surface | [Enum.SurfaceType](https://create.roblox.com/docs/reference/engine/enums/SurfaceType) or Logic SurfaceType Value |

Sets multiple properties for all parts with the specified Index
  