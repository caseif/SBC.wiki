# SBC Specification
## Fundamental Principles
Data encoded in the SBC format is divided into sections, called *objects*. These objects may be one of two types, called *blobs* and *groups*.

*Blobs* are self-explanatory; they're simply a chunk of arbitrary binary data. *Groups* are a higher-level concept. They may contain child objects: either blobs, additional sub-groups, or any combination of the two. Groups may be nested virtually infinitely so long as they contain at least one blob at the deepest level.

All objects carry a unique, case-sensitive name. An object may not share a name with any other object on its same hierarchy level. This does not apply to objects on different hierarchy levels. As a result of these requirements, each object may be uniquely identified within the data chunk via its qualified name (fabricated from the object's name as well as its parents' names).

## Binary Format
### Magic Number
SBC data must start with the magic number `0xB10BFE57`. If it does not, it is considered invalid.

### Everything Else
The remainder of the data following the magic number consists only of raw objects. There is no container structure for the raw data.

### Tags
Objects are defined via byte tags. The available tags as well as their functions are described in the below table.

| Name | Byte | Description
|---|---|---
| `END` | `0x0` | Denotes the end of a group object.
| `GROUP` | `0x1` | Denotes the start of a new group.
| `BLOB` | `0x2` | Denotes the start of a binary blob.

### Object Structure
#### Groups
Each group object must start with a `GROUP` tag. Immediately following this must be a [name structure](#Name-Structures) (described below).

Each group object must be paired to an `END` tag at the conclusion of its payload (think of XML). There exists a difference of one hierarchy level between the data on either side of this tag.

#### Blobs
Each blob object must start with a `BLOB` tag. Immeduately following this must be a [name structure](#Name-Structures) (described below), followed by an unsigned 4-byte integer representing the length of this blob's data in bytes (not including the bytes for the tag, name, and length). The tag is considered closed once the specified number of bytes has been read.

### Name Structures
All objects contain a name structure at their start. This consists first of the length in bytes of the object's unqualified name as a UTF-8 string, stored in 2 bytes as an unsigned integer. Following this is the UTF-8-encoded string itself.

## Limitations
Because of its simplicity, the SBC format carries very few limitations. However, a few specific ones are listed below.

- Object names may not exceed 65,536 (2^16) bytes in length
  - This results from the fact that name structures use 2 bytes for length. But really, why would you need more?
- Binary blobs may not exceed 4,294,964,896 bytes in length
  - Again, this is because blob objects use 4 bytes for the length. But, there's no reason to encode 4 GB of data in an SBC chunk in the first place.