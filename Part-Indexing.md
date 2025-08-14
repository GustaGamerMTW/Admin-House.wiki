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

**⚠ Private Server Owner Permission required**  
  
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
| Shape | [PartType](https://create.roblox.com/docs/reference/engine/enums/PartType) or Logic PartType Value |

Sets the shape for all parts with the specified Index
  
## :setmaterial

`:setmat, :changemat`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Material | Part Material (!matlist or [Material](https://create.roblox.com/docs/reference/engine/enums/Material))|

Sets the material for all parts with the specified Index
  
## :setsurface

`:partsurface`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Material | Part Material (!matlist or [Material](https://create.roblox.com/docs/reference/engine/enums/Material))|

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
| Direction | [NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value |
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
| Material | Part Material: !matlist, [Material](https://create.roblox.com/docs/reference/engine/enums/Material) |
| Shape | [PartType](https://create.roblox.com/docs/reference/engine/enums/PartType) or Logic PartType Value |
| Transparency | Number |
| Reflectance | Number |
| Color | r,g,b or Logic Color Value |
| Position | x,y,z or Logic Vector3 Value |
| Size | x,y,z or Logic Vector3 Value |
| Rotation | x,y,z or Logic Vector3 Value |
| Surface | [SurfaceType](https://create.roblox.com/docs/reference/engine/enums/SurfaceType) or Logic SurfaceType Value |

Sets multiple properties for all parts with the specified Index
  
## :partaudio

`:paudio, :partmusic, :pmusic`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Audio | AudioId |
| Looped? | true or false |
| Pitch | Number |
| Volume| Number |
| Play On Removal? | true or false |
| Tag | Number from 1 to 100. Works like Part Indexes but for audios inside the same part |
| RollOff Min | Determines the minimum distance in studs that the sound will start to fade away (Similar to FogStart) |
| RollOff Max | Determines the maximum distance, at this distance the audio will have fully faded away (Similar to FogEnd) |

Places an audio in every part with the specified Index
  
## :unpartaudio

`:unpaudio, :unpartmusic, :unpmusic`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| (Optional) Tag | Number from 1 to 100000, will remove only audios with this tag if provided |

Removes an audio in every part with the specified Index
  
## :partlookat

`:lookat`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Secondary Index/Player | Another Index or a Player (Or Logic Players Value) |
| (Optional) Duration | Number in seconds (or infinite if not provided) |

Makes all parts with the specified Index look at a: Part with Secondary Index or a Player's character
  
## :moveparttoplayer

`:movetoplayer, :movetop`
| Parameter | Description |
|-|-|
| Player | Player or Logic Players Value |
| Index | Number from 1-100000 |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) |

Moves all parts with the specified Index to a Player's character
  
## :weldtocharacter

`:weldtochar, :weldchar, :weldc`
| Parameter | Description |
|-|-|
| Player | Player or Logic Players Value |
| Index | Number from 1-100000 |
| (Optional) Body Part | Body Part such as Torso (R6), LowerTorso (R15), Left Leg (R6). Make sure to check the Rig Type first! |

Welds all parts with the specified Index to a Player's character or body part
  
## :explodeat

`:explodepart, :explodep, :boomp`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Radius | Explosion radius (max distance) in studs |
| Pressure | Number: Blast Pressure |
| Joint Destroy Percent | Percentage of range that joints will be destroyed, 1 means joints up to the Radius can be destroyed, 0.5 means joints far away up to 50% of the Radius get destroyed, 0 means no joints get destroyed |
| Explosion Type | [ExplosionType](https://create.roblox.com/docs/reference/engine/enums/ExplosionType) or Logic ExplosionType Value |
| Visible | true or false: Visibility of the explosion particle/effect |

Explodes at every part with the specified Index
  
## :damagepart

`:dpart`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Damage | Damage amount, a default character has 100 HP |
| Cooldown | Cooldown between each damage (per-player cooldown) |
| Duration | Duration of the Damage |

Turns every part with the specified Index into a damage part which deals damage upon touch
  
## :applyvelocity

`:partvelocity, :pvelocity, :makebodyvelocity, :applyv, :bv, :bodyvelocity`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Velocity | x,y,z or Logic Vector3 Value|
| Max Force | Number |
| Power | Number |
| Duration | Duration in seconds |

Adds a Velocity object to all parts with the specified Index. [More info](https://create.roblox.com/docs/reference/engine/classes/BodyVelocity#properties)
  
## :pointlight

`:lightpart`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Range | Number up to 60 |
| Brightness | Number |
| Shadow? | true or false: Determines if light can get blocked by objects or it goes through walls |
| Color | r,g,b or Logic Color Value |

Creates a Point Light (Spreads in all directions) in all parts with the specified Index
  
## :spotlight

`:anglelight`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Side | [NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value
| Angle | Number: The amount of degrees that the spot light will cover |
| Range | Number up to 60 |
| Brightness | Number |
| Shadow? | true or false: Determines if light can get blocked by objects or it goes through walls |
| Color | r,g,b or Logic Color Value |

Creates a Spot Light (Light reaches only a specific spot) in all parts with the specified Index
  
## :surfacelight

`:sidelight, :facelight`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Side | [NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value
| Angle | Number: The amount of degrees that the surface light will cover |
| Range | Number up to 60 |
| Brightness | Number |
| Shadow? | true or false: Determines if light can get blocked by objects or it goes through walls |
| Color | r,g,b or Logic Color Value |

Creates a Surface Light (Light spreads from the chosen surface) in all parts with the specified Index
  
## :disablelights

`:lightsoff, :loff`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| (Optional) Light Type | Only disables lights of the specified light type: Point/Surface/Spot |

Disables lights in all parts with the specified Index
  
## :enablelights

`:lightson, :elights, :lon`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| (Optional) Light Type | Only enables lights of the specified light type: Point/Surface/Spot |

Enables lights in all parts with the specified Index
  
## :clearlights

`:clearlight, :dellights, :dellight, :deletelights, :deletelight`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Deletes all lights in all parts with the specified Index
  
## :setdecal

`:partdecal, :adddecal`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Side | [NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value |
| Image | ImageId |
| Transparency | Number |
| Layer | Number |
| Color | r,g,b or Logic Color Value |

Set a decal in all parts with the specified Index
  
## :cleardecals

`:cleardecal, :deldecals, :deldecal, :deletedecals, :deletedecal`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Clears all decals from all parts with the specified Index
  
## :settexture

`:addtexture, :texturep, :settxt`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Image | ImageId |
| Side | [NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value |
| Transparency | Number |
| Color | r,g,b or Logic Color Value |
| Layer | Number |
| StudsPerTileV | Number |
| StudsPerTileU | Number |
| OffsetStudsV | Number |
| OffsetStudsU | Number |

Set a decal in all parts with the specified Index
  
## :cleartextures

`:cleartexture, :deltextures, :deltexture, :deletetextures, :deletetexture`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Clears all textures from all parts with the specified Index
  
## :setmesh

`:addmesh`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| MeshType | [MeshType](https://create.roblox.com/docs/reference/engine/enums/MeshType) or Logic MeshType Value |
| ScaleX | Number |
| ScaleY | Number |
| ScaleZ | Number |
| OffsetX | Number |
| OffsetY | Number |
| OffsetZ | Number |
| Texture | ImageId |
| Mesh | MeshId |

Adds a mesh to all parts with the specified Index
  
## :delmesh

`:deletemesh`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Deletes meshes from all parts with the specified Index
  
## :makemeshpart

`:meshpart`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Mesh | MeshId |
| Texture | ImageId |

Makes a meshpart with the specified Index
  
## :effectpart

`:particlepart, :particleemitter, :pparticle`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Image | MeshId |
| Enabled? | true or false|
| Size | Number |
| Speed | Min,Max or Logic NumberRange Value |
| Lifetime | Min,Max or Logic NumberRange Value |
| Rate | Number |
| Color | r,g,b or Logic Color Value |
| Transparency | Number |
| Orientation | [ParticleOrientation](https://create.roblox.com/docs/reference/engine/enums/ParticleOrientation) or Logic ParticleOrientation Value|
| Emission Direction | [NormalId](https://create.roblox.com/docs/reference/engine/enums/NormalId) or Logic NormalId Value|
| Rotation | Min,Max or Logic NumberRange Value |
| Locked To Part | true or false: Spawned particles move with the part (true) or get left behind (false) |
| Light Influence | Number: From 0-1 how much does light impact the particles (e.g.: influence 1 in a dark room causes particles to be dark too) |
| Light Emission | Number: How much light gets emitted from particles|
| Shape | [ParticleEmitterShape](https://create.roblox.com/docs/reference/engine/enums/ParticleEmitterShape) or Logic ParticleEmitterShape Value |
| Acceleration | x,y,z or Logic Vector3 Value |
| Squash | Number: How much the image gets squashed |
| Time Scale | Number |
| Spread Angle | x,y or Logic Vector2 Value: The range of degrees in each axis that the particles will randomly spread |
| Rotation Speed | Min,Max or Logic NumberRange Value |
| Drag | Number: The rate that particles will lose their speed |
| ZOffset | Number: [ZOffset](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#ZOffset) |

Adds a Particle Emitter to all parts with the specified Index
  
## :enableparticles

`:enablepartic, :enablepartics, :particleson`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Enables all Particle Emitters from all parts with the specified Index
  
## :disableparticles

`:disablepartic, :disablepartics, :particlesoff`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Disables all Particle Emitters from all parts with the specified Index
  
## :emit

`:emitparticles`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Amount | Number: Amount of particles to emit at once |

Emits an amount of particles at once (even if the emitter is disabled) at every Particle Emitter from all parts with the specified Index
  
## :cleareffects

`:deleteeffect, :deleteparticle, :deleteparticleemitter, :deleffect`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Deletes all Particle Emitters from all parts with the specified Index
  
## :terrainpart

`:fillterrainaspart, :fillpart`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Material | [Material](https://create.roblox.com/docs/reference/engine/enums/Material) or Logic Material Value |

Transforms all parts with the specified Index into terrain
  
## :floatingimage

`:billboardgui, :fimage`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Image | ImageId |
| Size | ScaleX,OffsetX,ScaleY,OffsetY or Logic UDim2 Value |
| Max Distance | Maximum Distance the image can be viewed from |
| Light Influence | Number: How much light impacts the image (e.g.: influence 1 in a dark room means the image turns dark) |
| Studs Offset | x,y,z or Logic Vector3 Value |
| Studs Offset World Space | x,y,z or Logic Vector3 Value |

Makes a floating image at every part with the specified Index
  
## :unfloatingimage

`:unbillboardgui, :clearfloatingimages, :delfloatingimage, :unfimage`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Delete all floating images from every part with the specified Index
  
## :makegroup

`:groupparts, :makemodel, :group, :model`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Groups all parts with the specified Index into a single Model
  
## :ungroup

`:unmodel`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Ungroups all parts with the specified Index
  
## :ungroup

`:unmodel`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Ungroups all parts with the specified Index
  
## :indexmodel

`:applyindextomodel, :imodel`
| Parameter | Description |
|-|-|
| Primary Index | Number from 1-100000 |
| Secondary Index | Number from 1-100000: The parts inside the models from the Primary Index will get indexed as the Secondary Index except the original Primary Index part |
| Include Primary Index? | true or false: If the Secondary Index will also be applied to the original Primary Index parts |

Applies Secondary Index to all parts present in models with Primary Index
  
## :movemodel

`:pivotmodel, :movemodelto`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Movement Type | **Relative:** Move based on current position, **Exact:** Move to the exact coordinates in the world |
| Position | x,y,z or Logic Vector3 Value |
| (Optional) Use Player Position | true or false: Sets Position to your current position instead |

Moves all models containing a part with specified Index
  
## :rotatemodel

`:rotatemodelto`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Rotation Type | **Relative:** Rotate based on current rotation, **Exact:** Rotate to the exact rotation |
| Rotation | x,y,z or Logic Vector3 Value |

Rotates all models containing a part with specified Index
  
## :scalemodel

`:scaleto, :setscale`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Scale | Number: Scales all objects in the model based on this multiplier |

Scales all models containing a part with specified Index
  
## :smoothscalemodel

`:smoothscaleto, :smoothsetscale`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |
| Scale | Number: Scales all objects in the model based on this multiplier |
| (Optional) Interpolation | Number in seconds, duration of the interpolation/tweening |
| (Optional) Easing Style | [Interpolation Style](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) |
| (Optional) Easing Direction | [Interpolation Direction](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) |

Smooth scales all models containing a part with specified Index
  
## :weldmodel

`:weldto, :weldtolast, :weld`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Welds all parts inside models containing a part with specified Index
  
## :breakwelds

`:unweld, :nowelds`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Breaks the wleds of all parts inside models containing a part with specified Index
  