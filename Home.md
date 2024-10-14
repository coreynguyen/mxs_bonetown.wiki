# BoneTown File Format Specification

This document provides a detailed specification of the **BoneTown** game's file formats, specifically focusing on the **Dynamix Three Space (DTS)** model format used by the Torque3D Game Engine (TGE). The specification is organized into various structures, each represented in a table detailing their respective fields.

## Table of Contents

1. [fmtDTS](#fmtdts)
2. [fmtDTS_Bounds](#fmtdts_bounds)
3. [fmtDTS_Node](#fmtdts_node)
4. [fmtDTS_Object](#fmtdts_object)
5. [fmtDTS_Decal](#fmtdts_decal)
6. [fmtDTS_Primative](#fmtdts_primative)
7. [fmtDTS_Junk](#fmtdts_junk)
8. [fmtDTS_Mesh](#fmtdts_mesh)
9. [fmtDTS_DetailLevel](#fmtdts_detaillevel)
10. [fmtDSQ_Sequence](#fmtdsq_sequence)
11. [fmtDSQ](#fmtdsq)
12. [fmtUNK](#fmtunk)
13. [fmtDSQ_File](#fmtdsq_file)

---

### fmtDTS

| Relative Position | Data Type         | Size (Bytes) | Variable Name      | Description                                |
|-------------------|-------------------|--------------|--------------------|--------------------------------------------|
| 0                 | uint16_t          | 2            | version            | Version number of the DTS format (e.g., 29)|
| 2                 | uint16_t          | 2            | exp_ver            | Exporter version (always 0)                |
| 4                 | fmtDTS_Bounds     | 44           | bound              | Bounding information for the model         |
| 48                | uint32_t          | 4            | node_count         | Number of nodes (bones) in the model       |
| 52                | fmtDTS_Node[]     | 20 * node_count | nodes          | Array of node (bone) structures            |
| ...               | ...               | ...          | ...                | ...                                        |
| (variable)        | string[]          | variable     | strings            | Array of strings used in the model         |
| ...               | ...               | ...          | ...                | ...                                        |

*Note: The structure continues with various counts and arrays for objects, decals, rotations, positions, LODs, meshes, sequences, and textures.*

---

### fmtDTS_Bounds

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                         |
|-------------------|-----------|--------------|---------------|-------------------------------------|
| 0                 | float     | 4            | radius        | Radius around the bounding box      |
| 4                 | float     | 4            | tubeRadius    | Tube radius around the mesh         |
| 8                 | float[3]  | 12           | center        | Center coordinates (x, y, z)        |
| 20                | float[6]  | 24           | bounds        | Minimum and maximum bounds (min/max)|

---

### fmtDTS_Node

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                        |
|-------------------|-----------|--------------|---------------|------------------------------------|
| 0                 | int32_t   | 4            | nameIndex     | Index into the strings array for the node's name |
| 4                 | int32_t   | 4            | parent        | Index of the parent node (bone)     |
| 8                 | int32_t   | 4            | reserved      | Reserved field (always -1)         |
| 12                | int32_t   | 4            | childIndex    | Index of the first child node       |
| 16                | int32_t   | 4            | siblingIndex  | Index of the sibling node           |

---

### fmtDTS_Object

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                                |
|-------------------|-----------|--------------|---------------|--------------------------------------------|
| 0                 | int32_t   | 4            | nameIndex     | Index into the strings array for the object's name |
| 4                 | int32_t   | 4            | numMeshes     | Number of meshes associated with the object |
| 8                 | int32_t   | 4            | firstMesh     | Index of the first mesh in the meshes array |
| 12                | int32_t   | 4            | nodeIndex     | Index of the associated node (bone)        |
| 16                | int32_t   | 4            | siblingIndex  | Index of the sibling object                |
| 20                | int32_t   | 4            | firstDecal    | (Deprecated) Index of the first decal      |

---

### fmtDTS_Decal

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                              |
|-------------------|-----------|--------------|---------------|------------------------------------------|
| 0                 | uint32_t  | 4            | firstNode     | Index of the first node (always 1)       |
| 4                 | uint32_t  | 4            | firstObject   | Index of the first object                |
| 8                 | uint32_t  | 4            | firstDecal    | Number of decals or specific decal index |

---

### fmtDTS_Primative

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                                                  |
|-------------------|-----------|--------------|---------------|--------------------------------------------------------------|
| 0                 | uint16_t  | 2            | firstElement  | Starting index for elements (faces)                         |
| 2                 | uint16_t  | 2            | numElements   | Number of elements (faces) to read                           |
| 4                 | uint32_t  | 4            | type          | Type and material ID (bitmask)                                |

**Type Flags:**

| Flag Name         | Bit Mask        | Description                              |
|-------------------|------------------|------------------------------------------|
| Triangles         | 0x00000000       | Standard triangle list                   |
| NoMaterial        | 0x10000000       | No material assigned                     |
| Indexed           | 0x20000000       | Indexed primitive                        |
| Strip             | 0x40000000       | Triangle strip                           |
| Fan               | 0x80000000       | Triangle fan                             |
| TypeMask          | 0xC0000000       | Mask to extract type information          |
| MaterialMask      | 0x0FFFFFFF       | Mask to extract material ID               |

---

### fmtDTS_Junk

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                                     |
|-------------------|-----------|--------------|---------------|-------------------------------------------------|
| 0                 | float[6]  | 24           | bound         | Bounding coordinates (min and max)             |
| 24                | float[3]  | 12           | center        | Center coordinates (x, y, z)                    |
| 36                | float     | 4            | radius        | Radius value                                    |

*Note: This structure appears to contain uninitialized or redundant data.*

---

### fmtDTS_Mesh

| Relative Position | Data Type        | Size (Bytes) | Variable Name | Description                                    |
|-------------------|------------------|--------------|---------------|------------------------------------------------|
| 0                 | uint32_t         | 4            | type          | Mesh type (e.g., T_Standard, T_Skin)           |
| 4                 | fmtDTS_Junk      | 40           | crap          | Placeholder for additional mesh data           |
| 44                | uint32_t         | 4            | position_count | Number of vertex positions                     |
| 48                | float[3][]       | 12 * position_count | positions | Array of vertex positions                      |
| ...               | ...              | ...          | ...           | ...                                            |
| (variable)        | ...              | ...          | ...           | ...                                            |

*Note: The structure includes counts and arrays for texture coordinates, normals, primitives, faces, blend weights, and more.*

---

### fmtDTS_DetailLevel

| Relative Position | Data Type  | Size (Bytes) | Variable Name | Description                                |
|-------------------|------------|--------------|---------------|--------------------------------------------|
| 0                 | uint32_t   | 4            | nameIndex     | Index into the strings array for LOD name   |
| 4                 | uint32_t   | 4            | subshapeIndex | Subshape index associated with the LOD      |
| 8                 | uint32_t   | 4            | LOD_Level     | Level of Detail index                      |
| 12                | float      | 4            | minDrawSize   | Minimum draw size for the LOD              |
| 16                | float      | 4            | avgError      | Average error (always 0)                    |
| 20                | float      | 4            | maxError      | Maximum error (always 0)                    |
| 24                | uint32_t   | 4            | polygon_count | Number of polygons in this LOD             |

---

### fmtDSQ_Sequence

| Relative Position | Data Type  | Size (Bytes) | Variable Name | Description                               |
|-------------------|------------|--------------|---------------|-------------------------------------------|
| 0                 | uint32_t   | 4            | unk012        | Unknown flag                              |
| 4                 | uint32_t   | 4            | unk013        | Number of frames                          |
| 8                 | float      | 4            | unk014        | Duration in seconds                       |
| 12                | uint32_t   | 4            | unk015        | Starting bone index                       |
| 16                | uint32_t   | 4            | unk016        | Number of bones in the skeleton            |
| 20                | string[]   | variable     | unk016_Array  | Array of bone names                        |
| ...               | ...        | ...          | ...           | ...                                         |

*Note: The structure includes various unknown fields related to animation sequences.*

---

### fmtDSQ

| Relative Position | Data Type     | Size (Bytes) | Variable Name | Description                                 |
|-------------------|---------------|--------------|---------------|---------------------------------------------|
| 0                 | uint16_t      | 2            | version       | Version number                              |
| 2                 | uint16_t      | 2            | exporter      | Exporter identifier                          |
| 4                 | uint16_t      | 2            | count         | Count of nodes                              |
| 6                 | string[]      | variable     | nodes         | Array of node names                          |
| ...               | ...           | ...          | ...           | ...                                         |

*Note: This structure handles different sequence types based on the `type` field.*

---

### fmtUNK

| Relative Position | Data Type | Size (Bytes) | Variable Name | Description                         |
|-------------------|-----------|--------------|---------------|-------------------------------------|
| 0                 | uint16_t  | 2            | unk040        | Unknown field                       |
| 2                 | uint32_t  | 4            | unk041        | Unknown field                       |
| 6                 | uint32_t  | 4            | unk042        | Unknown field                       |
| 10                | uint32_t  | 4            | unk043        | Unknown field                       |
| 14                | uint32_t  | 4            | unk044        | Unknown field                       |
| 18                | string[]  | variable     | unk045        | Unknown string array                 |
| ...               | ...       | ...          | ...           | ...                                  |

*Note: This structure appears to handle additional unknown data segments.*

---

### fmtDSQ_File

| Relative Position | Data Type  | Size (Bytes) | Variable Name | Description                               |
|-------------------|------------|--------------|---------------|-------------------------------------------|
| 0                 | uint16_t   | 2            | type          | Type identifier (e.g., 0x1D, 0x1E)         |
| 2                 | fmtDSQ_Sequence or fmtUNK | variable | dsq or unk | Sequence or unknown structure based on type |

*Note: Handles different file types within the sequences.*

---

## Additional Resources

- **Torque3D DTS File Format Documentation**:
  - [Official Documentation](https://torquegameengines.github.io/T3D-Documentation/content/documentation/Artist%20Guide/Formats/dts_format.html#MESHES)
  - [DTS File Format PDF](http://shaderman.com/Torque/TGEA/resources/DTS-FileFormat/DTS-FileFormat.pdf)
  - [DTS File Format English Version](http://shaderman.com/Torque/TGEA/resources/DTS-FileFormat/DTS-FileFormat_eng.htm)

- **Community Tools and References**:
  - [MS2DTS Exporter Plus](https://github.com/nzchris/ms2dtsExporterPlus)
  - [IO_Scene_DTS Plugin](https://github.com/qoh/io_scene_dts)

- **Forums and Discussions**:
  - [GarageGames Community Forums](http://www.garagegames.com/community/forums/viewthread/48429)
  - [Additional Thread](http://www.garagegames.com/community/forums/viewthread/130081)

---

## Notes

- **Mesh Variants**: BoneTown utilizes a centralized base mesh with morph targets for different body types. This design requires any modifications to the base mesh to be consistently applied across all related meshes to avoid game crashes.
- **Clothing Models**: Clothing and accessories replace entire sections of the base mesh rather than adding on top. Therefore, editing a model necessitates updating all associated clothing assets.
- **Modding Challenges**: The lack of official tool support complicates the modding process, as it requires handling multiple model formats and ensuring compatibility with the game's NPC generator system.

---
