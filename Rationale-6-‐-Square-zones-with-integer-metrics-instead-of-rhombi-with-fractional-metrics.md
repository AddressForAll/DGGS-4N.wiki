&nbsp; *Why Option 2 of DGGS-4N recommends square zones with integer areas, in exact powers of two square metres, while Option 1 keeps the rhombic zones aligned with the IVEA faces only as a compatibility path with global DGGRSs.*

## Summary

&nbsp; <img width="800" alt="fig_options_en" src="https://github.com/user-attachments/assets/2fc827f9-bcba-47a2-880a-a7cfab7e046e" /><!-- <br/>&nbsp; *Figura&nbsp;1. As duas opções de cobertura nacional do DGGS-4N sobre o mesmo plano IVEA: zonas rômbicas alinhadas às faces porém com  área fracionária (Opção&nbsp;1) e zonas quadradas de área inteira (Opção&nbsp;2).* -->

The choice between the two options is decided by the applications that a national grid must serve, and almost all of them already work on square cells in metres.

| Application | What it already uses | Why Option 2 serves it and Option 1 does not |
|---|---|---|
| Earth observation and data cubes | Square pixels on projected planes: Sentinel-2 (UTM, 10/20/60 m), Landsat ARD (Albers, 30 m), MODIS (sinusoidal), EASE-Grid 2.0 and Equi7Grid (equal-area or continental planes), Brazil Data Cube (IBGE Albers) | Square zones receive and deliver pixels without resampling; rhombic zones require resampling in both directions, mixing neighbouring values |
| Image analysis and artificial intelligence | Convolution kernels, morphological operators, texture measures and convolutional neural networks, all defined on orthogonal lattices | On a rhombic lattice every operator is sheared by 30° in ground space and becomes anisotropic |
| Official statistics | Square statistical grids: EU census 2021 on the 1 km² Grid_ETRS89-LAEA, IBGE grid from 200 m to 500 km, Japan's grid squares | Same cell shape, and areas that convert exactly to km² |
| Cadastre and land administration | Inner and outer covers certified by interval arithmetic, which operates on axis-aligned boxes | Option 2 zones are boxes of the projected CRS; in Option 1 boxes exist only in oblique coordinates, which no other dataset uses |
| Postal codes and geocodes with legal effect | Deterministic assignment of each address to one code | Quantization by powers of two is exact on every platform; with √3 and irrational sides, two conforming implementations may disagree near zone edges |
| Maps, tiling and field work | WMTS, Cloud Optimized GeoTIFF, measurement along two orthogonal directions | A "32 m square" can be checked on the ground; a rhombus of 29.28 m side cannot |

Every time the Earth observation community has needed an equal-area or low-distortion grid, it has chosen square pixels on a projected plane, which is the design of Option 2. Even the OGC recognizes this geometry in rHEALPix. Beyond the applications, Option 2 zones are better quantizers (15% to 73% fewer zones for the same positional error), their areas are defined by the metre rather than by a model of the Earth, their level table holds on any equal-area projection, and they survive future changes of orientation or projection without breaking historical series. The sections below substantiate each claim.

## Purpose

[DGGS-4N](https://git.AddressForAll.org/DGGS-4N) lets each country choose between two national coverages on the same IVEA plane. Option 1 takes zones from a global rhombic hierarchy, formed by pairs of icosahedral faces, with nominal areas *A*<sub>R</sub> · 2<sup>−<i>d</i></sup>, where *A*<sub>R</sub> is one tenth of the area of the authalic sphere. Option 2 takes squares and 1:2 rectangles aligned with the axes of the plane, with nominal areas of exactly 2<sup><i>k</i></sup> m². Both options share the binary hierarchy, the zone identifier, the geocode and all operations, so the choice is narrow. It is nevertheless the choice that decides whether a national grid can receive the data that countries already have, and whether its numbers will still mean the same thing in thirty years.

At first sight, the arguments for Option 2 look like matters of taste: squares are familiar, and round numbers are pleasant. This page shows that each of them rests on a measurable property. The case is made in four parts: the geometry of the zone, the metrological status of its area, the independence of the convention from the projection that realizes it, and its resilience to the future evolution of that projection. Claims that are judgments, rather than measurements, are marked as such.

## 1. Geometry: the rhombus is a worse quantizer than the square

A grid zone is a quantization cell. Every position recorded as a zone identifier is replaced by the zone, and the error of that replacement depends only on the shape of the zone, once its area is fixed. The theory of lattice quantization (Conway & Sloane, 1999) measures it with the normalized second moment *G*, and the literature on global grids (Kimerling et al., 1999) uses the same family of scale-invariant measures. The table compares the four zone shapes of DGGS-4N at equal area *A*, computed in the plane.

| Measure (equal area *A*) | Square | 1:2 rectangle | Rhombus 60°/120° | Rhombic 1:2 parallelogram |
|---|---|---|---|---|
| RMS distance to centroid, in √*A* | 0.408 | 0.456 | 0.439 | 0.491 |
| Maximum distance to centroid, in √*A* | 0.707 | 0.791 | 0.931 | 1.005 |
| Diameter (longest chord), in √*A* | 1.414 | 1.581 | 1.861 | 2.010 |
| Perimeter, in √*A* | 4.000 | 4.243 | 4.298 | 4.559 |
| Normalized second moment *G* | 0.0833 | 0.104 | 0.0962 | 0.120 |
| Anisotropy factor | 1 | 4 | 3 | 6.2 |

Read as costs, these numbers are not small. For the same RMS positional error, a rhombic grid needs 15.5% more zones than a square grid, and for the same worst-case error, which governs any guarantee of the kind "the true position lies within the zone", it needs 73% more zones. The perimeter, which governs the number of boundary zones in the inner and outer covers of a polygon, is 7.5% longer. The comparison between the odd levels, rectangle against parallelogram, gives the same picture. No level of Option 1 is isotropic, while every other level of Option 2 is.

The rhombus also carries a distortion of its own that the square does not. Both options live on the same IVEA plane, so both inherit its angular distortion on the ellipsoid, which in a test over mainland Ecuador reached a maximum angular deformation *ω* between 5.6° and 7.6°. A square zone on that plane is therefore a quadrilateral whose angles depart from 90° by a few degrees. A rhombic zone departs from 90° by 30° by construction, before any projection effect is added. In Option 1, the shape error is dominated by the definition of the zone, not by the projection.

### Which applications benefit

The practical consequence is compatibility with almost all gridded data in existence. Earth observation is the clearest case. Sentinel-2 products are delivered in 110 km tiles on the UTM planes of the Military Grid Reference System, with square pixels of 10, 20 and 60 m. The U.S. Landsat Analysis Ready Data are tiled on an Albers equal-area plane with square pixels of 30 m (USGS, 2018). MODIS land products use square pixels on a sinusoidal plane. EASE-Grid 2.0, the equal-area grid of NSIDC for passive microwave and soil moisture data, uses square cells of nested sizes on Lambert azimuthal and cylindrical equal-area planes (Brodzik et al., 2012). Equi7Grid, built by TU Wien for Sentinel-1, divides the Earth into seven continental planes and tiles each with square pixels (Bauer-Marschallinger et al., 2014). The Brazil Data Cube processes Sentinel-2, Landsat and CBERS images on the official Albers equal-area plane of IBGE. Every time the Earth observation community has needed an equal-area or low-distortion grid, it has chosen square pixels on a projected plane, often one plane per continent, which is the design of Option 2 and of the global snap grid (Rationale 5).

A rhombic zone cannot receive these pixels without resampling, in both directions: on ingestion, from the square pixel to the rhombus, and on delivery, from the rhombus back to the square pixel expected by every downstream tool. Each resampling mixes the values of neighbouring pixels and degrades the radiometric and thematic accuracy that analysis-ready data are designed to preserve. Rhombic zones can be stored as arrays along their oblique axes, but in ground space every array operation is then sheared by 30°: convolution kernels, morphological operators, texture measures and the convolutional neural networks now used for land-cover classification all assume an orthogonal lattice, and become anisotropic on a rhombic one. The same holds for mathematical morphology (Banon & Barrera, 1998): erosion, dilation, opening, closing, skeletons and distance transforms, with their 4- and 8-neighbourhood structuring elements, apply unchanged to square zones, in every country and at every square level, whereas on rhombic zones the 8-neighbourhood mixes the short and the long diagonals and the operators become anisotropic.

The same holds for official statistics and land administration. The 2021 EU census was disseminated on the 1 km² Grid_ETRS89-LAEA (Commission Implementing Regulation (EU) 2018/1799). IBGE publishes its statistical grid in square cells from 200 m to 500 km on its Albers plane. Japan's grid square statistics refine by 2 × 2 subdivision. Interval arithmetic, which certifies the inner cover of a parcel (Rationale 1, property P7), operates natively on boxes, that is, on axis-aligned rectangles. Map tiling (WMTS, Cloud Optimized GeoTIFF) and the field measurement of a zone with a tape or a GNSS receiver along two orthogonal directions complete the list. Rationale 1 assessed these applications against triangles and hexagons. The rhombus behaves like the triangle in that assessment: it nests exactly, but it loses raster alignment, interval subpaving and the cartographic legacy.

The DGGS community itself does not dispute this. The rHEALPix DGGRS, listed in OGC 21-038r1, has square zones on an equal-area projected plane, which is the geometry of Option 2 with a refinement ratio of 9 instead of 2. In the ISEA3H scheme of the same document, the root rhombi serve as indexing scaffolding for hexagonal and pentagonal zones, and are not offered to the user as analysis cells. Option 1 would hand to national users, as their final zone, a shape that global grids use mainly as internal structure.

### Reuse of standard raster tools

Mathematical morphology (Banon & Barrera, 1998) and map algebra (Tomlin, 1990) are theories; today they are delivered as raster tools, such as the raster extension of PostGIS (ST_MapAlgebra), GDAL, scikit-image and OpenCV. A national grid does not need to reimplement them. Zones can be kept in SQL tables keyed by zone_id, where local operations and aggregation by prefix are already exact and efficient, and converted to raster tiles only when a focal operation is needed, then back to the table. Under Option 2 this round trip is a lossless reindexing: the zones of a level form a north-up raster whose pixel side is a power of two metres and whose origin is a multiple of it, so no resampling occurs. The convention of square zones therefore guarantees the reuse of classic raster libraries and frameworks, and of the consolidated theories, concepts and techniques behind them, with no function written specially for the grid, and it brings geoprocessing and image processing under the same tools. Under Option 1, the same tools would operate on a sheared raster, which most of them do not support or treat as anisotropic.

## 2. Areas in powers of two square metres

### Metrological anchoring

In Option 2, the area of a zone is a defined quantity in units of the SI: a zone of level *L* has exactly 2<sup><i>k</i>₀−<i>L</i></sup> m², by definition, in every country. In Option 1, the area of a zone is a derived quantity, *A*<sub>R</sub> · 2<sup>−<i>d</i></sup>, where *A*<sub>R</sub> = 51 006 562.172 km² follows from the authalic radius of the WGS 84 ellipsoid. The zone of Option 1 is therefore sized by a model of the Earth, while the zone of Option 2 is sized by a unit. The difference in magnitude between ellipsoids is negligible (GRS 80 changes *A*<sub>R</sub> by about 560 m² in 51 million km²), and it is not the point. The point is the one that led the 2019 revision of the SI to define every unit through fixed constants rather than through artefacts (BIPM, 2019): a quantity defined by a unit is stable by construction, while a quantity derived from a model is stable only for as long as the model is.

### Exact and reproducible arithmetic

Powers of two are exactly representable in binary floating point (IEEE 754) and in integer arithmetic. In Option 2, quantizing a projected coordinate reduces to floor((*x* − *x*₀) / Δ*x*) with Δ*x* a power of two metres, which is an exact operation, a bit shift (`x >> m`) on integer coordinates, and gives the same result on every platform. In Option 1, quantization goes through oblique coordinates with factors of √3 and an irrational zone side, so a point near a zone edge may be assigned to different zones by two conforming implementations that differ only in rounding. For a postal code or any geocode with legal effect, where the same address must receive the same code whoever computes it, this is a defect of the specification, not of the implementations. The same holds for areas: the total area of *n* zones of Option 2 is the exact integer *n* · 2<sup><i>k</i></sup> m², while in Option 1 it is a rounded product of an integer by an irrational constant.

Conversions to customary units are exact as well. A zone of 2<sup>20</sup> m² measures exactly 1.048576 km², so a density per zone converts to a density per km² by an exact rational factor. In Option 1, the corresponding factor is an irrational number that depends on the reference ellipsoid adopted by the standard.

Densities, the most common indicators computed on a grid, and far from the only ones (they underlie the [intensive/extensive](https://en.wikipedia.org/wiki/Intensive_and_extensive_properties) and [geo-field/geo-object](https://www.researchgate.net/publication/2379029_Fields_and_Objects_Algebras_for_GIS_Operations) conversions that pervade grid-oriented data modelling), benefit in the same way. The density of a zone of level *L* is its count *p* divided by its area, and in Option 2 that division is by a power of two: on integers it is a right shift by *k* bits (`p >> k`), and in floating point it only changes the exponent, so the result *p* · 2<sup>−<i>k</i></sup> is exact and identical on every platform. Equivalently, the integer count itself is the density in fixed-point form, with the level as its implicit scale, so densities of zones of the same level are compared by comparing integers, and the density of a parent zone, (*p*₁ + *p*₂) · 2<sup>−(<i>k</i>+1)</sup>, is obtained without any rounding. In Option 1, every density is a quotient by an irrational area, rounded once in each computation and possibly differently in each implementation. Such divisions are repeated millions of times per indicator and across hundreds of applications, so the saving in computation is real; the gain in exactness and reproducibility matters even more.

Both options share hierarchical integer identifiers, so ancestry, containment, spatial join and aggregation already reduce to integer operations on keys (see Rationale 3). This replaces the floating-point arithmetic of classic GIS, whose rounding errors propagate uncontrolled through each operation, by exact integer arithmetic, in which uncertainty is itself expressed by an integer, the level of the zone. Option 2 extends this integer algebra from the identifiers to the metric itself.

Beyond integer arithmetic, square zones inherit two mature bodies of theory built on ℤ²: digital geometry and topology (Klette & Rosenfeld, 2004), with its exact notions of connectivity, boundary, convexity and discrete distance, and mathematical morphology (Banon & Barrera, 1998). Both have produced decades of results, yet they are rarely exploited by geospatial standards; DNGS makes them directly applicable at national scale.

### Legibility

The legibility argument is real but secondary, and it is presented here as a judgment. At every square level of Option 2 at or above the unit level, the side of the zone is an integer number of metres, 1, 2, 4, … 1 024 m. Below the metre the notion of a geographic zone loses its purpose, and a 64-bit identifier is practically exhausted near that level, so the relevant range is entirely integer. At comparable levels, the sides of Option 1 are 29.28 m and 936.8 m. A zone that can be described as "a 32 m square" can be checked on the ground, drawn on a sketch, explained to a mail carrier or written into a regulation. A rhombus of 29.28 m side with angles of 60° and 120° cannot. Psychological research on numerical cognition shows that round numbers act as reference points (Rosch, 1975). Powers of two are round in binary rather than in decimal, but digital culture has already absorbed the approximation 2<sup>10</sup> ≈ 10<sup>3</sup> through the binary prefixes of IEC 80000-13 (kibi, mebi), so that a 1 024 m side reads naturally as "about one kilometre".

A decimal grid is not an alternative. A hierarchy of refinement ratio 2 cannot keep decimal sizes beyond a single level: the INSPIRE grids jump from 1 km to 10 km by a factor of 100. Powers of two square metres are the only way to combine refinement ratio 2, exact nesting and anchoring in the metre at every level.

## 3. A convention independent of the projection that realizes it

The level table of Option 2 (Annex C1 of DGGS-4N) is a convention about areas, not about a particular projection. Any equal-area projection on the same ellipsoid realizes it exactly: a zone of 2<sup>20</sup> m² drawn on the IVEA plane, on the ETRS89-LAEA plane adopted by the DNGS-EU profile, or on the Albers plane that IBGE already uses for its statistical grid and that the Brazil Data Cube uses for its image cubes, contains exactly the same area of the Earth. The zones of different realizations are not aligned with each other, but their measures are commensurable, so statistics expressed per zone can be compared, aggregated and converted between them without the irrational factors of section 2.

This matters for adoption. A country with a mature equal-area infrastructure, such as Brazil with its Albers plane, can adopt the DNGS family on that plane without discarding the installed base of statistical grids, data cubes and cadastral software built on it, and remain metrically interoperable with countries that adopt IVEA. If it later migrates to IVEA, its level table, its identifiers and its historical indicators remain valid. Option 1 offers no such path: its zone sizes exist only on the icosahedron, so a country can join it only by abandoning its own plane.

## 4. Resilience to the evolution of the projection

Projections and their implementations evolve, and recent history offers several examples. IVEA entered PROJ only in version 9.9.0 (PROJ, pull request #4817). PROJ 9.7.0 replaced the computation of the authalic latitude in its Albers, Lambert azimuthal, cylindrical equal-area, Equal Earth, HEALPix and rHEALPix projections (pull request #4441), following Karney (2023). During the preparation of DGGS-4N, the orientation of the icosahedron was itself changed, from the conventional ISEA orientation, which splits Europe across faces, to an orientation chosen to keep land masses whole (Rationale 5). DGGS-4N also anticipates that RTEA, based on the rhombic triacontahedron, may one day replace IVEA.

Under Option 1, each of these changes reaches the zones themselves. A new orientation moves every zone on the Earth. A replacement of IVEA by RTEA changes the root area from *S*/10 to *S*/30, a factor of 3, which is not a power of two, so no level of the old hierarchy coincides in area with any level of the new one: every historical series indexed by zone would break irreparably, and the identifiers, rooted in the numbering of the global rhombi, would have to be reissued. Under Option 2, the level table, the structure of the identifier and every indicator per zone are invariant. Only the footprint of the zones on the Earth moves, and the conversion of historical data is a resampling between equal-area zones of identical size, which preserves totals.

Geodesy draws the same distinction between a reference system and its realizations: the International Terrestrial Reference System is a definition, and its successive frames, ITRF2014 and ITRF2020 among them, are realizations that improve without changing the definition. Option 2 places the definition of the grid in the metre, which does not change, and treats the projection as its current realization. Option 1 places the definition in the projection itself, so that any improvement of the projection is a redefinition of the grid.

## Anticipated objections

**"A rhombus is just a square in oblique coordinates."** Topologically, yes, and this is why Option 1 can share the identifier and the operations of Option 2. Metrically, no: the quantization error, the worst-case positional error, the perimeter and the resampling of raster data are all measured on the ground, where the rhombus is sheared by 30° (section 1).

**"Option 2 is not a DGGS."** It is not, and DGGS-4N says so: Option 2 is a DNGS profile that adopts the terminology of OGC 21-038r1 without claiming conformance to ISO 19170-1. Its geometry, square zones on an equal-area plane, is however the geometry of rHEALPix, which the OGC already recognizes. Global alignment between Option 2 countries is provided by the global snap grid (Rationale 5).

**"Squares on the IVEA plane are not squares on the ellipsoid."** True, and true of every zone of every DGGRS based on a polyhedral projection. Over a national extent, the angular deformation of the IVEA plane is a few degrees; the rhombus adds 30° on top of it.

**"Powers of two are not human-friendly."** They are not decimal, but they are exact, they keep integer sides in metres, and they are the only sizes compatible with refinement ratio 2 and with the metre at every level (section 2).

**"Then why keep Option 1?"** Because a country that values exact membership in a global rhombic hierarchy above the properties described here should be able to adhere. Option 1 is a compatibility path; Option 2 is the recommended option.

## Conclusion

Option 2 does not rest on preference. Its zones are better quantizers, by 15% to 73% depending on the error measure; they receive the square pixels of Earth observation and the square cells of official statistics without resampling; their areas are defined in the SI rather than derived from a model of the Earth, which makes quantization exact and reproducible across implementations; their level table is shared by every equal-area projection, which lets countries adopt the grid on the plane they already use; and they survive any future change of orientation or of projection without breaking a single historical series. Option 1 buys exact membership in a global hierarchy at the cost of all five properties.

## References

- AddressForAll. DGGS-4N proposal (DGGS for Nations). https://git.AddressForAll.org/DGGS-4N
- Banon, G. J. F.; Barrera, J. (1998). *Bases da morfologia matemática para análise de imagens binárias*, 2nd edition. INPE, São José dos Campos (INPE-11429-RPQ/767). https://users.ime.usp.br/~jb/articles/banon-barrera-bases-morfologia-matematica-analise-imagens-binarias.pdf
- Bauer-Marschallinger, B.; Sabel, D.; Wagner, W. (2014). Optimisation of global grids for high-resolution remote sensing data. *Computers & Geosciences*, 72, 84–93.
- BIPM (2019). *The International System of Units (SI)*, 9th edition. Bureau International des Poids et Mesures.
- Brodzik, M. J.; Billingsley, B.; Haran, T.; Raup, B.; Savoie, M. H. (2012). EASE-Grid 2.0: Incremental but significant improvements for Earth-gridded data sets. *ISPRS International Journal of Geo-Information*, 1(1), 32–45. https://www.mdpi.com/2220-9964/1/1/32
- Câmara, G.; Freitas, U. M.; Casanova, M. A. (1995). Fields and objects algebras for GIS operations. *Brazilian Symposium on Geoprocessing (SBG)*. https://www.researchgate.net/publication/2379029_Fields_and_Objects_Algebras_for_GIS_Operations
- Conway, J. H.; Sloane, N. J. A. (1999). *Sphere Packings, Lattices and Groups*, 3rd edition. Springer. Chapter 21, on quantizers.
- European Commission (2018). Commission Implementing Regulation (EU) 2018/1799 on the dissemination of selected topics of the 2021 population and housing census geocoded to a 1 km² grid.
- Gibb, R. G. (2016). The rHEALPix Discrete Global Grid System. *IOP Conference Series: Earth and Environmental Science*, 34, 012012.
- IBGE. Grades de referência estatística (Albers equal-area plane, SIRGAS 2000, square cells from 200 m to 500 km). https://www.ibge.gov.br/apps/quadrogeografico/pdf/35_Grades%20de%20Referencia%20Estatistica.pdf
- IEC 80000-13:2008. Quantities and units, Part 13: Information science and technology (binary prefixes).
- Karney, C. F. F. (2023). On auxiliary latitudes. *Survey Review*. arXiv:2212.05818.
- Klette, R.; Rosenfeld, A. (2004). *Digital Geometry: Geometric Methods for Digital Picture Analysis*. Morgan Kaufmann.
- Kimerling, A. J.; Sahr, K.; White, D.; Song, L. (1999). Comparing geometrical properties of global grids. *Cartography and Geographic Information Science*, 26(4), 271–288.
- OGC 21-038r1. OGC API – Discrete Global Grid Systems – Part 1: Core.
- PROJ release notes, versions 9.7.0 and 9.9.0. https://github.com/OSGeo/PROJ/blob/master/NEWS.md
- Rosch, E. (1975). Cognitive reference points. *Cognitive Psychology*, 7(4), 532–547.
- Tomlin, C. D. (1990). *Geographic Information Systems and Cartographic Modeling*. Prentice Hall.
- USGS (2018). *U.S. Landsat Analysis Ready Data (ARD) Data Format Control Book*.
- Brazil Data Cube. BDC projection (Albers equal-area, IBGE parameters). https://brazil-data-cube.github.io/specifications/bdc-projection.html
- DGGS-4N Rationale 1 (cell shape), Rationale 3 (maturity of DGGS) and Rationale 5 (global snap grid). https://git.AddressForAll.org/DGGS-4N/wiki