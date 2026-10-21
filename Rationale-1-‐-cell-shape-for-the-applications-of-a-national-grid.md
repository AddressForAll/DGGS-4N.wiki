&nbsp; *Comparison of quadrilateral, triangular and hexagonal zones in the DGGS-4N proposal*<br/>&nbsp; Main section [Step 2](#step-2-relevance-of-the-properties-and-score-per-application)

## Purpose

A discrete national grid serves very different users: official statistics, cadastre and land registry, remote sensing, postal addressing, health, logistics and data federation among public agencies. Each country joins DGGS-4N by defining a national DGGRS, and the shape of its zones is not neutral with respect to these applications. Each geometry favours some operations and hinders others. The applications below are generic to any country; Brazilian institutions are cited only as examples.

This page assesses, application by application, the suitability of three zone shapes: quadrilateral (with a nested binary hierarchy, quadtree-compatible), triangular and hexagonal. The aim is to verify whether imposing the quadrilateral zone is justified by the applications, rather than by preference or tradition.

The assessment separates what is objective (the geometric properties of each shape) from what is judgment (how much each application depends on each property). The weights in the second step are the author's baseline, to be submitted to a panel using the Delphi method. To submit the survey questionnaires, the repository [git.afa.codes/dngs-cell-geometry](https://git.afa.codes/dngs-cell-geometry) was set up. The results here, in the “Step 2” section, remain preliminary.

## Two-stage method

The comparison is not made by a simple average, because some properties admit no compensation. The method therefore has two stages.

**Elimination filter.** Applications whose results have legal or accounting effect, or that depend on a unique key, require exact nesting between refinement levels. A geometry that fails this requirement is inadmissible for those applications, whatever its performance on the other criteria.

**Multi-criteria weighting.** For the admissible geometries, the score of each application is the mean of the property ratings, weighted by the relevance of each property to that application:

> score = Σ (weight × rating) / Σ weight

The result ranges from 0 to 1 and can be read as the degree, in percent, to which the relevant properties are satisfied.

## Step 1: rating of each shape per property

Ratings range from 0 (not satisfied) to 1 (fully satisfied).

| Property | Type | Quad. | Tri. | Hex. |
|---|---|---|---|---|
| P1a Exact nesting between refinement levels | objective | 1 | 1 | 0 |
| P1b Usable approximate hierarchy | judgment | 1 | 1 | 0.7 |
| P2 Raster alignment | judgment | 1 | 0.2 | 0.2 |
| P3 Prefix geocode / space-filling curve | judgment | 1 | 0.7 | 0.5 |
| P4 Uniform neighbourhood | judgment | 0.5 | 0.3 | 1 |
| P5 Congruent zone orientation | objective | 1 | 0.5 | 1 |
| P6 Compactness (normalised IPQ) | objective | 0.87 | 0.67 | 1 |
| P7 Interval subpaving | objective | 1 | 0.4 | 0.2 |
| P8 Compatibility with the cartographic legacy | judgment | 1 | 0.2 | 0.3 |

### Rationale for the ratings

**P1a, exact nesting.** Quadrilateral and triangular zones partition exactly into child zones. Under binary refinement, a square splits into two 1:2 rectangles and each rectangle into two squares, so nesting remains exact at every level. [No aperture of a hexagonal hierarchy partitions a hexagon exactly into smaller hexagons](https://math.stackexchange.com/a/4829230/70274): in H3, for example, the seven child zones cover the parent zone only approximately, with overlaps and gaps along the edges. Aggregates that do nest exactly, such as Gosper islands, have fractal boundaries and are no longer hexagons. The hexagon's rating is therefore zero. <br/>&nbsp; <img width="840" src="https://github.com/user-attachments/assets/225e44a2-f38d-404a-9a08-2cd49fdf5e4b" />

**P1b, usable approximate hierarchy.** Separated from P1a to acknowledge that the logical hierarchy of a hexagonal index, with compact and uncompact operations, is useful for indexing and for analyses that tolerate small inaccuracies along the edges.

**P2, raster alignment.** Remote-sensing pixels and tiles are square. Only the quadrilateral zone receives them without resampling.

**P3, prefix geocode.** Bit interleaving along Morton and Hilbert curves produces zone identifiers whose truncation is exactly equivalent to moving up one refinement level. In DGGS-4N, the geocode is the textual form of the zone identifier (zone_id), so this property applies to both. Triangles admit analogous schemes, but with additional orientation rules. Hexagons admit them only over approximate hierarchies.

**P4, uniform neighbourhood.** The hexagon has six equidistant neighbours, all sharing an edge. The square has four edge neighbours and four vertex neighbours, at two different distances (three for the 1:2 rectangles of odd levels). The triangle has three types of neighbourhood.<br/>&nbsp; <img width="430" alt="Neighbourhood of a cell in a triangular grid (left) and a quadrilateral grid (right)" src="https://github.com/user-attachments/assets/589a1027-2e0f-4b00-ae62-365a6fb62037" />

**P5, congruent orientation.** Triangular zones alternate between upward and downward orientation, which complicates operations and encoding. Squares and hexagons are all congruent under translation.

**P6, compactness.** Measured by the isoperimetric quotient IPQ = 4πA/P²: hexagon 0.907, square 0.785 and triangle 0.605. The ratings are these values normalised to the hexagon.

**P7, interval subpaving.** Interval arithmetic operates natively on boxes, which are Cartesian products of intervals, that is, quadrilaterals. It is the basis of the guaranteed inner cover of a polygon.

**P8, cartographic legacy.** Map sheets, WMTS tiles and statistical grids (INSPIRE, IBGE) are square or rectangular.

Four ratings are strictly objective and should not be put to a vote: P1a, P5, P6 and P7. The others are reasoned judgments, open to revision by the panel.

## Step 2: relevance of the properties and score per application

The relevance weights of each property for each application range from 0 to 3. The table below shows the decisive properties of each application, whether it requires exact nesting, and the resulting score of each shape.

| Application | Decisive properties | Requires P1a? | Quad. | Tri. | Hex. |
|---|---|---|---|---|---|
| Official statistics and disclosure control | P1a, P8 | yes | 0.98 | 0.61 | eliminated |
| Inter-census comparability | P1a, P8 | yes | 1.00 | 0.68 | eliminated |
| Addressing and postal codes | P3, P1a | yes | 1.00 | 0.77 | eliminated |
| Demarcation by inner cover | P7, P1a | yes | 1.00 | 0.67 | eliminated |
| Cadastral overlap detection | P7, P1a, P3 | yes | 1.00 | 0.70 | eliminated |
| Data federation | P3, P1a | yes | 1.00 | 0.85 | eliminated |
| Distributed partitioning | P3, P1a | yes | 1.00 | 0.82 | eliminated |
| Remote sensing | P2, P1b, P8 | no | 1.00 | 0.43 | 0.37 |
| Environmental and rural land registries | P2, P1b, P7 | no | 1.00 | 0.53 | 0.37 |
| Municipal and sectoral indicators | P1b, P8 | no | 0.90 | 0.56 | 0.67 |
| Risk triage | P7, P2 | no | 1.00 | 0.44 | 0.30 |
| Epidemiological surveillance | P4, P6 | no | 0.71 | 0.54 | **0.95** |
| Logistics and mobility | P4, P6 | no | 0.71 | 0.49 | **0.92** |
| Emergency services | P3, P4 | no | 0.77 | 0.53 | **0.80** |

**Consolidated result**:

| Group | Quad. | Tri. | Hex. |
|---|---|---|---|
| YES, requires exact nesting (7 applications) | **100%** | 73% | eliminated (26% without filter) |
| NO, no such requirement (7 applications) | **87%** | 50% | 62% |
| Total (14 applications) | **93%** | 62% | 31% (44% without filter) |

Each percentage is the mean degree to which the properties relevant to the group are satisfied. In the filtered total, the eliminated hexagon counts as zero in the YES group applications.

### The applications and the role of zone shape

**Official statistics and disclosure control.** Gridded dissemination requires aggregating zones until the minimum number of units that protects statistical confidentiality is reached. The nested hierarchy does this adaptively, with fine zones in dense areas and aggregated zones in sparse ones, and the sums are exact only if nesting is exact. This is established practice: the 2021 EU census was disseminated on the 1 km² Grid_ETRS89-LAEA grid, with confidential values suppressed (Commission Implementing Regulation (EU) 2018/1799), and national offices such as INSEE (200 m), Statistics Netherlands (100 m and 500 m) and IBGE (200 m in urban areas, 1 km in rural areas) publish grid statistics.

**Inter-census comparability.** Zones that are fixed in time, unlike census tracts and municipal boundaries, allow successive censuses to be compared. The comparison depends on exact aggregation across different resolutions. Statistics Japan and IBGE justify their statistical grids precisely by this stability against changes in municipal and enumeration boundaries.

**Addressing and postal codes.** This is the most critical application for nesting, whether for a new national postal code or for the reform of an existing one, such as Brazil's CEP. A hierarchical postal geocode works only if truncating the geocode is exactly equivalent to moving up one refinement level, that is, if every point of the child zone lies within the parent zone. With approximate nesting, the same address could have two region codes, depending on whether one starts from the full geocode or from the location. For a postal code this is unacceptable, because it creates ambiguity in the delimitation of delivery regions and legal uncertainty about the address. Postal administrations are already adopting grid geocodes: India's DIGIPIN, developed by India Post, is an open national grid geocode with a resolution of about 4 m.

**Demarcation by inner cover.** Applied to a boundary polygon, the nested hierarchy produces three disjoint sets: zones certainly inside, undetermined boundary zones, and zones certainly outside. The inner zones form an undisputed core, and any dispute is confined to the boundary fringe. The guarantee depends on two operations that only exact nesting preserves: merging inner child zones into their parent zone without including outside area, and refining a boundary zone without creating gaps or overlaps. On an equal-area projection, the parcel's area is moreover bounded by a guaranteed interval.

**Cadastral overlap detection.** Inner covers of distinct parcels cannot overlap. Any intersection indicates an inconsistency in titles or surveys, detectable at national scale by simple comparison of zone identifiers. No national cadastre yet applies this method or demarcation by inner cover; both are proposed here as extensions of the grid to land administration.

**Data federation and distributed partitioning.** The zone identifier serves as a common key across cadastres, statistics, environmental data and addressing. Each agency keeps its own database and its own confidentiality, and records are joined through the zone identifier. Prefix partitioning organises storage and institutional responsibility across territorial subdivisions. Both require an unambiguous key and exact partitions. This is Principle 2 of the UN Global Statistical Geospatial Framework, under which every statistical unit record should be linked to a geocode; its Principle 3 recognises grids as a common geography for dissemination.

**Remote sensing, environmental registries and risk triage.** These depend mainly on raster alignment and on the inner cover of declared polygons, as in rural environmental registries such as Brazil's CAR. They tolerate approximate hierarchies, but the quadrilateral zone wins by a wide margin on the criteria that matter. The U.S. Landsat Analysis Ready Data, for example, are tiled on an Albers equal-area grid of 5,000 × 5,000 pixels of 30 m (USGS, 2018).

**Municipal and sectoral indicators.** Health, education, social assistance and urban planning gain indicators that are comparable across municipalities of different sizes and boundaries. Small municipalities benefit most, because they receive a ready-made base. Japan's Grid Square Statistics, refined down to 500 m and 250 m by successive 2×2 subdivisions, are used by government for city planning, regional development and disaster prevention.

**Epidemiological surveillance, logistics and emergency services.** These are the applications dominated by neighbourhood: diffusion, movement and service coverage. Here the hexagon wins, thanks to its six equidistant neighbours and its greater compactness. Gridded population data supported the vaccination microplanning of Nigeria's National Primary Health Care Development Agency in the polio eradication campaign (GRID3).

**Efficient polygon modelling: why the quadtree matters.** Several of the applications above (demarcation by inner cover, cadastral overlap detection, environmental registries, risk triage and adaptive aggregation in official statistics) must represent arbitrary polygons, such as parcels, declared areas or confidentiality regions, as sets of zones. The quadtree, or its binary variant, does this efficiently: large zones fill the interior and only the boundary is refined, so the number of zones grows with the perimeter of the polygon rather than with its area (Hunter & Steiglitz, 1979). Stored as a linear quadtree (Gargantini, 1982), a polygon becomes a short sorted list of zone identifiers, and set operations such as union, intersection and overlap reduce to comparisons of prefixes and integer intervals, which ordinary database indexes handle at national scale (Tropf & Herzog, 1981). This capability is not rated as a separate property because it results from the combination of P1a, P3 and P7. Among the shapes compared, only the quadrilateral zone satisfies all three in full.

&nbsp; <img width="820" src="https://github.com/user-attachments/assets/7e003a79-327a-4038-94c7-aaacbe9d5c00" />

**Why the inner cover carries the lowest uncertainty.** The guarantee rests on established mathematical theory. In interval analysis, set inversion by subpavings brackets any set X between an inner and an outer subpaving, X⁻ ⊆ X ⊆ X⁺, with the inclusion certified rather than estimated (Jaulin & Walter, 1993; Jaulin et al., 2001). The inner subpaving X⁻ corresponds to the lower approximation of rough set theory (Pawlak, 1982) and to the certain core, the "yolk", of regions with indeterminate boundaries (Cohn & Gotts, 1996). The positional error of a surveyed boundary is modelled as a band of width ε around the line (Perkal, 1956). If the inner cover is tested against the parcel polygon eroded by ε, every inner zone lies inside the parcel for any position of the boundary within that band, so membership uncertainty inside X⁻ is zero. All uncertainty is confined to the fringe X⁺ \ X⁻, whose area is approximately bounded by 2P(ε + d), where P is the perimeter of the parcel and d the diagonal of the finest zones. On an equal-area projection, the parcel's area is moreover bounded by the exact areas of X⁻ and X⁺. Relative uncertainty therefore decreases as parcels grow and zones get finer, and the quadtree reaches the required fineness by refining only the fringe. This is why an inner-cover option matters for land demarcation: the inner cover can be registered as an undisputed core even from a coarse survey, while costly precision surveying and legal analysis are reserved for the fringe, where disputes actually arise.

### Note on scale, institutional fit and coexistence with vector GIS

Beyond the suitability of each application, DGGS-4N databases can leverage economies of scale in distributed databases, as well as efficiency in data partitioning, federation and online usage.

Video games illustrate the gain in scale that comes from partitioning space into discrete units. Minecraft organises its world into blocks, a quantised model of reality similar to DGGS modelling, grouped into fixed-size chunks. Quantisation simplifies the game twice over: the physics of the world reduces to operations on blocks (rather than continuous dynamics), and each player receives and processes only the chunks around them. In 2011, when match-based games typically supported up to 64 simultaneous players, a single Minecraft server brought together 2,622 players, a record registered by Guinness World Records.

The same principle applies to distributed DGGS-4N databases. As shown above for polygon modelling, containment and set operations reduce to comparisons of prefixes and intervals of zone identifiers. Since the country identifier is the leading prefix and each refinement level appends one bit, the same comparisons route each query to the nodes, and to the agencies, holding the relevant zones, without a global spatial index and without moving unrelated data across the network.

There is also an argument of institutional fit. Francisco et al. (2020) argue that public-sector engagement with geospatial technologies should follow an "à la carte" approach, balancing technology, governance and the maturity of both government and community. Applied to municipal geoprocessing standards, including land demarcation and the formalisation of georeferenced addresses, this principle opens room for grid technologies (grid geocodes, inner-cover quadtrees, etc.). Their resolution is bounded by the finest level used, but their uncertainty is certified, as shown above for the inner cover. They therefore suit three scenarios: users with low technological maturity, applications that require less precision, and pre-processing in distributed high-precision applications, where the grid serves as an index and filter before vector computation.

Grid and vector models can also coexist. The vector model, standardised as Simple Features (ISO 19125) and implemented in tools such as PostGIS, GeoPackage and QGIS, is the established reference for exact boundaries, and DGGS-4N requires neither abandoning it nor adopting it. A country or municipality may rely on the grid alone, paying with finer resolution what it saves by not keeping vector data in synchronisation. Between these options, coexistence suits the diversity of technological maturity within a country, where well-equipped and poorly equipped municipalities share the same national data (in Brazil, only 21% of municipalities had a georeferenced cadastral database in 2019; Barbiero & Vieira, 2025), as well as the many applications with low demand for vector precision. This extends to grids the logic of fit-for-purpose land administration, in which accuracy relates to purpose and is upgraded incrementally (Enemark et al., 2014), and it has a practical precedent in addressing, where grid geocodes have been adopted in place of street addresses by administrations that could not afford conventional addressing.

ISO 19170-1 already anticipates this range among its quantization roles. At the vector end, `asDataTiles` stores vector features clipped to zones, with the zone identifier as partition key; `asTags` uses the zone as a bounding container, the grid counterpart of the bounding box in the long-established "filter and refine" strategy, in which a coarse approximation selects candidates and exact geometry decides (Orenstein, 1986); and `asCoordinates` replaces each coordinate tuple with a zone sized to its positional uncertainty, while keeping the feature's vector topology. At the grid end, `asDataCells` assigns values to the zones themselves. DGGS-4N realises `asCoordinates` natively, since its encoding selects the zone level from the uncertainty of the Geo URI, so the precision of the code matches the precision of the measurement. In the opposite direction, because zones are defined in a national projected CRS with a valid SRID, each zone converts exactly to a vector polygon in that CRS. In land demarcation, for example, the inner cover can be registered as the undisputed core, with or without a surveyed vector boundary for the fringe. A DGGS-4N implementation can therefore be adopted at each institution's own pace.

## Note on DGGS as a new GIS paradigm

Perhaps the broadest requirement of a DGGS is its **use as an information system**.

In a hierarchical grid, the identifier of the parent cell is a prefix of its children's, and parent cells aggregate the information of their children. It is then possible to: (i) record information in the smallest cells of the hierarchy; (ii) compare it, which equal area allows; (iii) retrieve it summarized in parent cells, at the desired scale; (iv) summarizing it in coverage zones expressed as a [quadtree](https://en.wikipedia.org/wiki/Quadtree) of cells; and (v) make inferences through [map algebra](https://en.wikipedia.org/wiki/Map_algebra). 

<img width="840" alt="Grid as information system" src="https://github.com/user-attachments/assets/e28cc3b1-7290-4d03-81a7-99f4658fc32a" />

All applications can be implemented operationally with much greater efficiency when the grid system also serves as the primary information system, replacing traditional GIS. In this context, we can evaluate whether the cell shape has an impact, and, if so, which shape allows for a better implementation of the information system. Two properties can be highlighted:

1. Precision and performance in summarizations: exact nesting between refinement levels (P1a) will provide the best performance.
2. Number of hierarchical levels: the more, the better. Quadrilateral cells offer exact nesting and the lowest refinement ratio, 2.  

## Open data and simpler data management

The Global Open Data Index, a civil-society audit of government open data run by Open Knowledge (conducted annually from 2013 to 2017), assessed key national datasets in 94 places in its last edition; only 11% of the entries were fully open. The geographic datasets most relevant to a national grid ranked low: locations, that is, postcodes with their coordinates, averaged 16% openness, and land ownership 8%, the lowest of the fifteen datasets. Administrative boundaries reached 45% and national statistics, the best ranked, 72%.

The Index rests on two assumptions that a national grid directly serves. The national government is responsible for the open publication of key datasets even when a third party holds them, as postal operators often hold postcode data. And the national government is expected to consolidate data from sub-national governments into a single dataset.

| Index dataset | Avg. openness | Contribution of the grid |
|---|---|---|
| Land ownership | 8% | Parcel geometry can be published as inner and outer zone covers, with guaranteed area intervals, separately from the owners' personal data, which remain under privacy rules. |
| Locations | 16% | When the geocode is computed from coordinates by an open algorithm, the code is the location. The postcode-to-coordinate table becomes derivable, free and openly licensed by construction, with no dependence on a proprietary database. |
| Administrative boundaries | 45% | Boundaries can be published as zone covers in one uniform format, and boundary changes no longer break historical series. |
| National statistics | 72% | Gridded dissemination with suppression of small counts opens data that would be disclosive at address level. |

More generally, the grid simplifies the collection and management of national data. A location is recorded once, as a zone identifier at the finest level, and every coarser aggregation follows by truncation, without re-geocoding. Municipal and sectoral datasets keyed by zone identifiers can be consolidated nationally without first harmonising their boundaries, which is precisely the consolidated dataset the Index expects of national governments.

## Reading the results

The hexagon is eliminated in seven of the fourteen applications. These are precisely the institutional core of a national grid: official statistics, cadastre, addressing and data federation. In them, the choice of the quadrilateral is not a matter of degree but of admissibility.

In the remaining seven applications, where the hexagon competes freely, the quadrilateral still has the highest mean (87% against 62%). The hexagon wins in three applications dominated by neighbourhood, but by small margins (0.03 to 0.24). Where it loses, it loses by large margins (0.23 to 0.70).

There is an asymmetry that strengthens the argument. A quadrilateral grid serves neighbourhood analyses reasonably well, through eight-zone neighbourhoods or aggregation. A hexagonal grid, by contrast, cannot recover exact nesting or a guaranteed inner cover.

The triangle passes every filter, because it nests exactly, but it trails the quadrilateral in all fourteen applications. What holds it back is the combination of alternating orientation, the lack of native interval arithmetic, and incompatibility with raster data and with the cartographic legacy.

Without the elimination filter, the hexagon reaches 44% in total, less than half of the quadrilateral's 93%.

## Limits of the assessment and Delphi validation

The main weakness is circularity: the criteria and weights were chosen by the author of the proposal, and several criteria naturally favour the quadrilateral. The weights of step 2 should therefore be treated as a hypothesis.

The planned validation has four components:

- submit the weights to an independent panel, using the Delphi method, with experts in official statistics, cadastre and registry, remote sensing, addressing and logistics, health and emergency services, and academia;
- allow the panel to add applications and properties, including those favourable to the hexagon and the triangle;
- weight the applications by the institutional size of their users;
- check, by simulation, how far the ranking of the geometries withstands variations in the weights.

In the baseline, random perturbations of ±1 and ±2 applied to all nonzero weights kept the ranking quadrilateral > triangle > hexagon in every simulation. This test, however, does not alter the filter, the ratings, or the properties relevant to each application, which are precisely what the Delphi rounds should challenge.

The quadrilateral advantage is likely to hold as long as P1a, P2 and P7 carry relevant weight. These are the most objective criteria in the assessment.

## References

- Barbiero, M. A.; Vieira, C. A. O. (2025). Spatialization of Territorial Parcels for Efficient Land Management. *FIG Brazil Joint Land Administration Conference (3DLA2025)*, 1(1). https://ojs.sites.ufsc.br/index.php/fig/article/view/8844
- Cohn, A. G.; Gotts, N. M. (1996). The 'egg-yolk' representation of regions with indeterminate boundaries. In: Burrough, P. A.; Frank, A. U. (eds.), *Geographic Objects with Indeterminate Boundaries*. Taylor & Francis, pp. 171–187.
- Enemark, S.; Bell, K. C.; Lemmen, C.; McLaren, R. (2014). *Fit-For-Purpose Land Administration*. FIG Publication No. 60. Joint FIG / World Bank publication. International Federation of Surveyors. https://www.fig.net/pub/figpub/pub60/figpub60.htm
- European Commission (2018). Commission Implementing Regulation (EU) 2018/1799 of 21 November 2018 on the establishment of a temporary direct statistical action for the dissemination of selected topics of the 2021 population and housing census geocoded to a 1 km² grid.
- Francisco, E. R. et al. (2020). Towards an "à la carte" approach to public-sector engagement: balancing technology, governance, and maturity. In: *Proceedings of the 2nd Brazilian Symposium on Spatial Data Infrastructure (SBIDE)*. INDE, pp. 158–159. https://web.archive.org/web/20220722021706/https://www.inde.gov.br/images/inde/ANAIS_2SBIDE.pdf
- Gargantini, I. (1982). An effective way to represent quadtrees. *Communications of the ACM*, 25(12), 905–910.
- GRID3 (n.d.). Using geospatial data techniques to fight disease and improve population estimates. Royal Geographical Society. https://www.rgs.org/about-us/what-is-geography/impact-of-geography/grid3-using-geospatial-data-techniques-to-fight-disease-and-improve-population-estimates/
- Guinness World Records (2011). Most concurrent players in one Minecraft world (Yogscast, 1 August 2011). https://guinnessworldrecords.com/world-records/117555-most-concurrent-players-in-one-minecraft-world
- Hunter, G. M.; Steiglitz, K. (1979). Operations on images using quad trees. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 1(2), 145–153.
- IBGE (n.d.). Grade Estatística (Statistical Grid).
- IBGE (2016). Grade Estatística permite obter dados do Censo 2010 para diversos recortes espaciais. Agência IBGE Notícias.
- India Post (n.d.). DIGIPIN. https://github.com/INDIAPOST-gov/digipin
- ISO (2004). ISO 19125-1:2004. Geographic information — Simple feature access — Part 1: Common architecture.
- ISO (2021). ISO 19170-1:2021. Discrete Global Grid Systems — Part 1.
- Jaulin, L.; Kieffer, M.; Didrit, O.; Walter, É. (2001). *Applied Interval Analysis*. Springer.
- Jaulin, L.; Walter, É. (1993). Set inversion via interval analysis for nonlinear bounded-error estimation. *Automatica*, 29(4), 1053–1064.
- Linstone, H. A.; Turoff, M. (eds.) (1975). *The Delphi Method: Techniques and Applications*. Addison-Wesley.
- Open Geospatial Consortium (n.d.). OGC 21-038r1. OGC API – Discrete Global Grid Systems, Part 1: Core.
- Open Knowledge International (2015). Global Open Data Index: Methodology. https://index.okfn.org/methodology/
- Open Knowledge International (2017). Global Open Data Index: Dataset overview (2016 edition). https://index.okfn.org/dataset/ (archived project).
- Orenstein, J. A. (1986). Spatial query processing in an object-oriented database system. In: *Proceedings of the 1986 ACM SIGMOD International Conference on Management of Data*, pp. 326–336. Also in *SIGMOD Record*, 15(2).
- Pawlak, Z. (1982). Rough sets. *International Journal of Computer and Information Sciences*, 11(5), 341–356.
- Perkal, J. (1956). On epsilon length. *Bulletin de l'Académie Polonaise des Sciences*, Cl. III, 4, 399–403.
- Sahr, K.; White, D.; Kimerling, A. J. (2003). Geodesic discrete global grid systems. *Cartography and Geographic Information Science*, 30(2), 121–134.
- Statistics Bureau of Japan (n.d.). Grid Square Statistics: Main Feature; Method of Demarcation. https://www.stat.go.jp/english/data/mesh/index.html
- Statistics Netherlands (CBS) (n.d.). Vierkantstatistieken (square statistics), 100 m and 500 m. https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/ruimtelijke-statistieken/vierkanten
- Tropf, H.; Herzog, H. (1981). Multidimensional range search in dynamically balanced trees. *Angewandte Informatik*, 2/1981, 71–77.
- UN-GGIM (n.d.). Global Statistical Geospatial Framework, Principles 2 and 3.
- USGS (2018). U.S. Landsat Analysis Ready Data. Fact Sheet 2018–3053. https://pubs.usgs.gov/fs/2018/3053/fs20183053.pdf
- World Bank Group (2021). *Global Productivity: Trends, Drivers, and Policies*. https://documents1.worldbank.org/curated/en/834231623049152769/pdf/Global-Productivity-Trends-Drivers-and-Policies.pdf
- World Wide Web Foundation (2016). *Open Data Barometer: Global Report*, 3rd edition. https://opendatabarometer.org/doc/3rdEdition/ODB-3rdEdition-GlobalReport.pdf
