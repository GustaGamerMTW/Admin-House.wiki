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
| New Index | (Optional) New Index for the cloned part |

Clones all parts with the specified Index and optionally gives them a new index

## :unindex

`:delindex, :removeindex`
| Parameter | Description |
|-|-|
| Index | Number from 1-100000 |

Clears the index from all parts with the specified index