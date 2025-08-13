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
  