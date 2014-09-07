Before we continue coding, we need to understand some terms which will be used in the following chapters. The spatial objects we use are objects defined by the [OGC simple feature specification](http://www.opengeospatial.org/standards/sfa). You don't have to read the document, just to understand the three basic topics:

### 1. There are basic geometric types
Basically point, line and polygon. And compisitions of these types.
[[images/OGCTypes.png]]
**Note:** Polygons can not be described by a single sequence of points.
They can have islands and holes (and islands within holdes). Here are two multipolgons: Rastatt and Baden-Baden. Rasstatt has a hole, which is filled out by Baden-Baden. But inside this hole there are some enclaves of Rastatt, which are holes of the Baden-Baden polygons.
[[images/Rastatt.png]]

### 2. There are operations and predicates on these types
You can also check the relation between two geometries (intersects or contains).
[[images/OGCOperations.png]]

### 3. There are binary and texual representations
Objects can be serializied binary (well-known-binary WKT) or textual (well-known-text WKT) GeoJson is no OGC-standard, but quite similar to WKT
[[images/WkbWkt.png]]