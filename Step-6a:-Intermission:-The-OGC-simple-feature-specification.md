Before we continue coding, we need to understand some terms which will be used in the following chapters. The spatial objects we use are objects defined by the OGC simple feature specification.

### 1. There are types geometric types
Basically point, line and polygon. And compisitions of these types.
[[images/OGCTypes.png]]
**Note:** Polygons can not be described by a single sequence of points.
They can have islands and holes (and islands within holdes). Here are to multipolgons: Rastatt and Baden-Baden. Rasstatt has a hole, which is filled out by Baden-Baden. But inside this hole there are some exclaves, which are holes of the Baden-Baden polygons.
[[images/Rastatt.png]]

### 2. There are operations and predicates on these types
[[images/OGCOperations.png]]

### 2. There are binary and texual representations
[[images/WkbWkt.png]]