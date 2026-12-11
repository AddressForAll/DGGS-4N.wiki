&nbsp; How the Option 2 DNGS national grids align across countries on a single IVEA plane

**Abstract**

The DNGS family promises global interoperability: zones of the same level have the same area in every country, and the aggregation and disaggregation algorithms do not depend on the country. Equal area, however, is not enough for the zones of neighbouring countries to coincide. For that, all national grids must be anchored to one common lattice. This article proposes that common lattice, called the *global snap grid*. It is a family of nested square lattices, with sides in powers of two metres, drawn on an unfolding of the IVEA icosahedron that is cut open along seams running only over the ocean. Each Option 2 country chooses its cover exponent k₀ and places its level-0 coverage on a node of the lattice of that k₀. As a result, zones of equal area and orientation in any two countries on the same plane are either identical or disjoint. The snap is a reference, not a hard constraint: where part of a country's territory lies beyond a seam, the national grid remains valid there and only loses its alignment with its neighbours. The article describes the problem, the chosen solution, the coverage figures, the consequences for implementation in PROJ and PostGIS, and what remains to be verified.

**Keywords**: discrete national grid; DNGS; DGGS; IVEA; polyhedral equal-area projection; interoperability; icosahedral net.

## Purpose

The DGGS-4N proposal offers each country two options. In Option 1, the national coverage is a subset of a global rhombic hierarchy. In Option 2, the DNGS-IVEA profile, the coverage consists of up to 16 square or 1:2 rectangular zones, positioned freely by the country on the IVEA plane, with nominal areas in powers of two square metres. Option 2 offers the square grid familiar to GIS users and statistical agencies. If each country could choose (x₀, y₀) freely, however, its zones would not coincide with those of its neighbour, even though they have the same area.

This article proposes a common alignment rule that leaves each country in control of its grid, and shows that a single global lattice is geometrically possible on IVEA, provided one accepts that it does not cover the whole globe.

## Why zones of 2<sup>k</sup> m² do not cover the globe

A global DGGS, in the sense of ISO&nbsp;19170-1 and OGC&nbsp;21-038r1, covers the whole surface of the Earth without gaps or overlaps. Equal-area DGGSs achieve this by refining the faces of a polyhedron: the area of each zone is a fraction of the area of a face, and the sum closes exactly. A DNGS zone, by contrast, has a fixed area in square metres, 2<sup>k</sup> m², chosen so that the same level has the same area in every country and the level of unit area, 1 m², is common to all. The area of the Earth is not a multiple of 2<sup>k</sup> m², and a triangular face of the icosahedron is not covered by axis-aligned squares. The square lattice can therefore exist only within an unfolding of the icosahedron, and it is interrupted wherever the unfolding is cut open.

The useful question is thus not how to cover the globe, but where to leave the gaps. The proposed answer is: only over the ocean.

## The net and its interruptions

<img width="620" alt="fig0_ivea_net" src="https://github.com/user-attachments/assets/9475d381-2b93-479b-a1ac-18d7a09cbffc" />


*Figure 1. The 20 faces of the IVEA icosahedron in its single net, with the orientation adopted to minimize vertices on land and cuts through it. The light lines are meridians and parallels every 15°. The 12 vertices lie in the ocean, but the cuts of this net still tear countries such as Brazil, the United States, Russia and China.*

[IVEA](https://proj.org/en/stable/operations/projections/ivea.html) projects the ellipsoid onto the 20 faces of an [icosahedron](https://en.wikipedia.org/wiki/Icosahedron), preserving area. To obtain a plane, the icosahedron must be cut open along 11 of its edges. These cuts are the *plane interruptions* of the DGGS-4N proposal: two neighbouring points on the Earth, on opposite sides of a cut, lie far apart on the plane. The proposal rightly forbids a zone from crossing an interruption, because a square that crosses one is no longer a continuous region on the Earth and loses its nominal area.

From [version 9.9, PROJ](https://github.com/OSGeo/PROJ/releases/tag/9.9.0) implements IVEA (`+proj=ivea`) with a single net, Snyder's Figure 12 [3], [4]. Where the cuts fall on the Earth depends on the orientation of the icosahedron. With the default orientation (`+orient=isea`), also used by IVEA9R in Annex B of OGC&nbsp;21-038r1, one vertex falls in the Skagerrak and the cuts tear Europe: the Netherlands, Belgium, France, Spain, Poland, Slovakia, Hungary, Romania, Bulgaria, Greece, Denmark, Sweden and Norway have parts separated by thousands of kilometres on the plane. A systematic search showed that no orientation, with Snyder's net, leaves intact all 39 countries with more than 50 million inhabitants or more than 1.5 million km²: the 11 cuts add up to about 77 000 km, and the best result found still tears two of those countries.

Figure 2 shows the effect on a level-0 zone in Brazil, with the orientation adopted in this article and Snyder's net. Only 24% of the square exists on the Earth: the rest falls outside the net, where PROJ has no answer, and the part of Brazil on the other side of the cut lies about 3 000 km away on the plane.

<img width="800" alt="fig13_cut_brazil_en" src="https://github.com/user-attachments/assets/71b9c750-c8f1-403e-b4e9-1a1ab7728618" /><br/> *Figure 2. Left, the IVEA PROJ plane with the adopted orientation: in grey, the region outside Snyder's net; in green, Brazil; in red, a zone of side 1 Mim over the cut. Right, the same zone on the Earth: only the red triangle exists.*

## The solution: cutting the icosahedron open over the ocean

The *global snap grid* solves the problem by choosing where to cut the icosahedron open. A single IVEA projection is kept for every country, with an orientation that places the 12 vertices of the icosahedron in the open ocean:

```
+proj=ivea +ellps=WGS84 +orient_lat=23.64071245219153
           +orient_lon=-67.5 +azi=26.0 +x_0=0 +y_0=0 +units=m +no_defs
```

The vertex closest to the main landmass lies about 107 km offshore; the Norwegian Sea, the Yellow Sea and Bohai Sea, and the Río de la Plata are unavoidable. The icosahedron is then cut open along seams that run only over the ocean, traced as least-cost paths that avoid land and stay as far from it as possible. The result is the *snap-grid layout*, made of three planes of the same IVEA, without overlap:

- a main plane, continuous, with the Americas, Europe, Africa and Asia;
- a plane for Oceania;
- a plane for Antarctica.

Oceania and Antarctica are cut out in the spirit of GLANCE [5], which uses one plane per continent, but here the three planes come from the same projection rather than from seven different azimuthal projections. Within each plane, the faces of the icosahedron are joined by rigid motions along the edges that are not seams, so that area remains exact and the square lattice crosses the inner edges without interruption.

The lattice of each level is drawn from the origin of each plane: side 2<sup>k/2</sup> m when k is even, and rectangles of 2<sup>(k−1)/2</sup> by 2<sup>(k+1)/2</sup> m when k is odd. Since all sides are powers of two, the nodes of a coarser lattice are also nodes of every finer lattice.

<img width="800" alt="fig11_k38" src="https://github.com/user-attachments/assets/4533e0ae-9fd4-4095-a5d8-60e28c18df6b" /><br/> *Figure 3. The three planes of the snap-grid layout with level-0 zones of 512 Kim (k₀ = 38). Blue: whole zones; orange: zones cut by a seam; red: gaps, all over the ocean.*

<img width="800" alt="fig12_globe_k38" src="https://github.com/user-attachments/assets/b97c7818-948c-4f35-94ad-1764689744aa" /> <br/> *Figure 4. The same solution on the globe, from four viewpoints. The seams (red) run over the ocean; the lattice is continuous over the continents.*

## Coverage

The table summarizes the share of land covered by whole zones, by zones cut by a seam and by gaps, for three level-0 sizes.

| k₀ | Level-0 side | Whole zones | Cut zones | Land in whole zones | Land in cut zones | Land in gaps |
|---|---|---|---|---|---|---|
| 36 | 256 Kim | 6 685 | 986 | 99.6% | 0.34% | 0.01% |
| 38 | 512 Kim | 1 563 | 476 | 99.0% | 0.95% | 0.01% |
| 40 | 1 Mim | 329 | 233 | 97.3% | 2.7% | 0.01% |

The few gaps over land lie on the boundary between Asia and Oceania, in Indonesia and Palau. Cut zones over land appear on the coasts of China and the Koreas, Norway, Indonesia, Australia and Iceland. With level-0 sides above 1 Mim, the share of land in cut zones grows quickly (10.5% with 2 Mim), which makes that size the practical limit.

## The snap as a reference, not a constraint

The proposed rule for Option 2 is simple: the country declares its plane of the layout and its k₀, and the point (x₀, y₀) of its level-0 coverage shall be a node of the lattice of that k₀. As a consequence, every zone of every level of every country that follows the rule belongs to the same family of lattices. Two zones of equal area and orientation, in any two countries on the same plane, are either identical or disjoint, whatever the k₀ of each country. This is what makes aggregation and disaggregation independent of the country.

The snap, however, is a reference. A country with part of its territory beyond a seam, or over a gap, keeps its national grid continuous and valid over its whole territory, using a national net derived from that of its plane. It only loses its alignment with its neighbours in that part. The cost of anchoring (x₀, y₀) on a lattice node is a looser fit of the coverage to the territory, since the fine-tuning now proceeds in steps of the level-0 zone side.

Option 1 does not need the snap, because its rhombic hierarchy is already global, but it adopts the same IVEA with the same orientation: the whole standard has a single PROJ definition. The rhombic hierarchy works with any orientation, since the 10 global rhombi are pairs of faces of the icosahedron, and the adopted orientation even favours it, because the vertices, which are singular points for rhombic zones, lie in the ocean. No compatibility with IVEA9R of OGC&nbsp;21-038r1 is lost, since its refinement ratio is 9 while DGGS-4N fixes ratio 2; the numbering of the rhombi and the axis of the first cut are fixed by the standard itself.

### Example: Japan

Japan shows how the snap works for a country at the edge of a seam (Figure 5). The territory considered is the land plus the 12-nautical-mile territorial sea, approximated by a 22.2 km band around a 0.1° land mask; very remote islands, such as Minamitorishima and Okinotorishima, do not appear in that mask. The smallest level-0 coverage with at most 16 zones is that of k₀ = 38, with 14 squares of side 512 Kim.

Japan lies on the main plane. Over the archipelago, the coordinates of the snap-grid layout coincide with those of plain `+proj=ivea`, and no interruption of Snyder's net passes within 257 km of the territory. The country can therefore use the PROJ definition itself as its national SRID and choose (x₀, y₀) on a node of the 512 Kim lattice. From then on, the Japanese grid is independent: it is refined by binary steps over the whole territory, without any gap.

The snap to the *global snap grid* holds for 95.6% of the territory. The remaining 4.0%, the Ryukyu archipelago with Okinawa, lies in a region where the *global snap grid* belongs to another piece of the layout, the same as Taiwan and the Philippines, rotated with respect to the Japanese plane. Another 0.4%, north of Amami, lies over the seam band, where the *global snap grid* has no zones. In those parts the Japanese zones remain ordinary squares, with the nominal area of their level; they simply do not coincide with the zones of Taiwan or the Philippines, should those countries anchor on their own piece. The gaps of the *global snap grid* are therefore interoperability gaps, not gaps in the national grid.

<img width="800" alt="fig14_japan_en" src="https://github.com/user-attachments/assets/b7196d6e-e79e-438b-844f-ce441eaaf873" /> <br/> *Figure 5. Japan on the IVEA plane. Black squares: the 14 level-0 zones of the national grid (k₀ = 38), anchored on a node of the global snap grid and continuous over the whole territory. Blue lines: the 256 Kim lattice of the global snap grid where it coincides with the Japanese plane. Red: seam band. Orange: region where the global snap grid belongs to another piece of the layout. The territory marked in orange and red has an ordinary national grid, but does not snap to its neighbours.*

## Consequences for implementation

### The net in PROJ

For polyhedral projections, PROJ separates two things: the projection of each face, which for IVEA is already complete and accepts the orientation above, and the net, defined as a tree of faces and selected by name with the `+net` parameter [4]. For IVEA only Snyder's net exists today. The net of the *global snap grid* is different: relative to PROJ coordinates, North America, Japan, Siberia and Australia coincide, but Europe, Africa and Asia appear shifted by 38 372 km, Brazil rotated by 180°, Andean America by 120° and Mexico by 60°.

An analysis of land samples showed that, in 24 of the 26 combinations of face and plane, all the land uses a single rigid motion. One net per plane, with whole faces, is therefore enough to reproduce the *global snap grid* over almost all land. What PROJ lacks is support for a user-defined net, rather than only named ones. The two exceptions, a face in East Asia where a seam runs between Taiwan and the Philippines on one side and Japan on the other, and a minimal residue on the face of Brazil and West Africa, are cases of lost snap, not of an invalid grid. Until PROJ offers this, the alternative is to apply `ivea` followed by the rigid motion of the face, for instance with `ST_Affine` in PostGIS.

### Encoding and decoding

Encoding, from latitude and longitude to XY, poses no problem: every point on the Earth falls on a face, and PROJ always chooses the same one. A point exactly on a cut goes deterministically to one side, like any point on the edge of a zone, and the half-open boundary convention of the proposal settles its assignment.

Decoding a point also works, provided the XY lies inside the net. Decoding a polygon requires more care, because PostGIS `ST_Transform` transforms vertex by vertex: a vertex outside the net raises the error "Point outside of projection domain", and an edge that is straight on the IVEA plane, and curved on the Earth, becomes straight in latitude and longitude. The `ST_Transform_Resilient` function [6], which densifies the geometry in proportion to its characteristic diameter before transforming it, solves the second problem. A clipping parameter by the net, added in the tests for this article, solves the first.

| Case (1 Mim zone) | `ST_Transform` | `ST_Transform_Resilient` | `ST_Transform_Resilient` with clip |
|---|---|---|---|
| Brazil, crosses a cut | error | error | 86 points, deviation 0.02 km |
| Patagonia, crosses a face edge | 5 points, deviation 30 km | 77 points, 0.16 km | 81 points, 0.35 km |
| Central Africa, crosses a face edge | 5 points, deviation 2.7 km | 77 points, 0.04 km | 79 points, 0.04 km |

Deviation was measured against the same zone densified every 1 km. The area on the Earth of the clipped zone matched the area of the clipped plane polygon within 6×10⁻⁶, which confirms that the part outside the net simply does not exist on the Earth. Adding vertices at face edges, where the direction of distortion changes, brought no measurable gain: in IVEA that change is small compared with the overall curvature of the edges.

In a conformant national grid no zone crosses a cut, and clipping is not needed. Densification is, and it is therefore suggested that the proposal require the result while leaving the method open: when the geometry of a zone is delivered in the base CRS, its edges shall be densified so that the deviation from the true edge does not exceed the tolerance declared in the national DGGRS.

## Comparison with GLANCE

GLANCE [5] solves a similar problem, tiling the globe with square grids for remote-sensing data, with seven azimuthal equal-area planes, one per continent, and tiles of 150 km. All its zones are whole, its projections are common and its angular distortion is moderate, but interoperability holds only within each continent: across continents, only through aggregation. The *global snap grid* makes the opposite trade-off. It uses a single projection and a single continuous plane for four continents, at the cost of cut zones next to the seams, all over the ocean or on the coast. For the DNGS family, whose central argument is global interoperability, the second trade-off is the right one.

## Limits and open questions

The orientation was searched on a 2° grid over the sphere, with an approximate authalic latitude, and validated in PROJ with the ellipsoid. The land masks use Natural Earth at 1:50 million and a 0.5° grid. The minimum width of the seams, about 160 km, comes from the subdivision used in the test and can be reduced. Angular distortion was not measured. The origin of the Oceania and Antarctica planes was chosen arbitrarily and needs a rule. It remains to verify whether the three nets of whole faces overlap on the plane, and to list the countries whose territory crosses a seam.

## References

[1] OPEN GEOSPATIAL CONSORTIUM. *OGC API – Discrete Global Grid Systems – Part 1: Core*, OGC&nbsp;21-038r1. <https://docs.ogc.org/is/21-038r1/21-038r1.html>

[2] ISO&nbsp;19170-1:2021 / OGC&nbsp;Topic&nbsp;21. *Geographic information — Discrete Global Grid Systems Specifications — Part 1: Core Reference System and Operations, and Equal Area Earth Reference System*.

[3] SNYDER, J. P. An equal-area map projection for polyhedral globes. *Cartographica*, v. 29, n. 1, pp. 10–21, 1992.

[4] PROJ. Icosahedral Vertex-oriented great circle Equal Area (ivea) and Polyhedral projections. PROJ documentation, version 9.9. <https://proj.org/en/stable/operations/projections/ivea.html>; <https://proj.org/en/stable/operations/projections/polyhedral.html>

[5] GLANCE. GLANCE grids: parameters. <https://measures-glance.github.io/glance-grids/params>

[6] KRAUSS, P. How to reduce the clothesline-effect in ST_Transform? Geographic Information Systems Stack Exchange, 2022–2024. <https://gis.stackexchange.com/q/444441>

[7] KRAUSS, P. *DGGS-4N proposal* and Rationale articles 1 to 4. DGGS-4N wiki, AddressForAll. <https://github.com/AddressForAll/DGGS-4N/wiki>