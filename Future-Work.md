## Current Requirements
- Linear ring - minimum 3 points for polygons,
- Line segment - minimum 2 points for lines,
- Clipping polygon, lines and points,
- Not invalid polygons - must be simple - not self intersections,
- Simplification - topology preserving - create an index.
- Read GeoJSON.

### Current Implementation

- Clip Line - Cohen-Sutherland
- Clip Polygon - Sutherland-Hodgman
- Quantize points/lines/polygons
- Simplification - Douglas-Peucker
- hs-geojson for GeoJSON parsing.

## Clip Line

### Summary:
http://www.netgraphics.sk/clipping-an-abcissa

### Comparison
http://ijarcsse.com/Before_August_2017/docs/papers/Volume_7/1_January2017/V7I1-0149.pdf

### Cohen-Sutherland

https://www.cs.helsinki.fi/group/goa/viewing/leikkaus/lineClip.html

### Liang-Barsky and Cyrus-Beck Line Clipping

More complicated but more efficient - replaces division and multiplication with addition and division by 2.

## Clip Polygon

More general approach:
- https://en.wikipedia.org/wiki/Boolean_operations_on_polygons

### Sutherland-Hodgman

https://rosettacode.org/wiki/Sutherland-Hodgman_polygon_clipping
https://en.wikipedia.org/wiki/Sutherland%E2%80%93Hodgman_algorithm

### Vatti

https://en.wikipedia.org/wiki/Vatti_clipping_algorithm

### Weiler Atherton

https://en.wikipedia.org/wiki/Weiler%E2%80%93Atherton_clipping_algorithm

### Greiner Hormann 
More efficient than Vatti.

https://en.wikipedia.org/wiki/Greiner%E2%80%93Hormann_clipping_algorithm

### Martinez-Rueda 

http://www4.ujaen.es/~fmartin/bool_op.html

## Simplification
https://www.jasondavies.com/simplify/

Topology preserving requires a R*Tree or some sort of index to maintain adjacent polgyons:
“The number of intersection tests can be reduced drastically using a spatial index, e.g. an R*-tree is used in the current implementation (RBush) with excellent results.”

## Checks
```SELECT
	ST_AsText(location(ST_IsValidDetail(
		ST_GeomFromText(
			'POLYGON((1453 1105, 1453 1105,  … , 1453 1104, 1453 1105))'
		)
	))) AS good_line
```

## Proposed Future Work

### Flexible Input Type

GeoJSON uses 50% of the computation and most of the memory.  

Switching to WKT/WKB should reduce this overhead and having separate properties from geometry format.

This would allow custom properties like precomputing areas for simplification.

### Types
Problem with current implementation:
- Create an tree (like RTree or AVL) to ensure polygon doesn't self intersect/remains simple.
- Invalid geometries - current bug
- 2 points for lines
- 3 points for polygons.

### Clip Line
At least move to Liang-Barsky - more performant?

### Clip Polygon
https://github.com/w8r/martinez

### Simplification
- Create a RTree or similar (Quadtree or STR-tree) for use with topology preserving simplification
- How to http://tschaub.net/blog/2014/03/04/topology-preserving-simplification.html

