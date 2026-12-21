In this preliminary review article, we emphasize that DGGS standardization accommodates a diversity of grids and implementations rather than prescribing a single solution. We examine whether, nearly ten years after the initial standard was published, this flexibility has translated into a sufficiently mature market to offer countries a credible range of options for selecting an official national grid.

## DGGS and the market

The DGGS standard was established in 2017 and expanded in 2021, providing a normative foundation for the development of interoperable solutions. By preserving freedom of choice among different grids and implementations, the standard supports product diversity and competition among suppliers.

Nearly ten years after its initial publication, how developed is the market for DGGS solutions? How extensive are its product offerings, user base, and support ecosystem? What can comparisons with established Geographic Information Systems (GIS) ecosystems tell us about its maturity?

More specifically, does the DGGS market offer enough mature alternatives to support an informed choice of an official national grid for a developing country? Such a choice requires assessing both the properties of the grid and the availability, maintainability, and interoperability of the software that implements it.

## Market adoption and community activity

The development of DGGS standards demonstrates progress in standardization, but does not by itself establish widespread market adoption. Specifications, scientific publications, and working implementations provide evidence of technical feasibility and institutional interest. Assessing market maturity also requires evidence of sustained production use, a diverse supplier base, integration with commonly used tools, and reliable support and maintenance.

Our preliminary exploration of public channels identified substantially less DGGS-related activity than activity associated with established geospatial ecosystems such as QGIS and PostGIS. Technical questions, issue reports, and implementation discussions provide indirect evidence of practical use and community engagement. Low activity may indicate a small publicly active community, although it can also reflect differences in support channels, software maturity, or the visibility of enterprise deployments.

These observations require systematic validation. QGIS and PostGIS serve broader purposes than individual DGGS implementations, so their activity levels should be treated as contextual benchmarks. Public activity alone cannot establish the size of a user base or provide a direct estimate of market share.

It is also necessary to distinguish the adoption of hierarchical global grids from the adoption of OGC DGGS standards. H3, for example, has documented operational use at Uber. This demonstrates the usefulness of a specific implementation, but does not, by itself, establish standards compliance or interoperability between independent implementations. OGC distinguishes a grid hierarchy from the integrated system of referencing, operations, and interoperability defined in its specifications.

One hypothesis worth investigating is that the benefits of DGGS standardization are not yet sufficiently accessible or demonstrated to outweigh the costs of integration, data conversion, and training for many potential adopters. For an organization, adoption depends on concrete improvements to its workflows compared with the tools it already uses. Evaluating this hypothesis requires implementation studies and evidence of operational outcomes.

Our provisional assessment is that the maturity of DGGS as an interoperable market ecosystem remains insufficiently documented. Establishing its suitability for national adoption requires broader evidence of production use, long-term maintenance, and effective interoperability between independently developed solutions.

## A benefit within reach: integer geoprocessing

One of the most concrete benefits that a standardized hierarchical grid can offer has nothing specifically global about it. When every zone has a hierarchical identifier that fits in a 64-bit integer, a large part of everyday geoprocessing becomes integer arithmetic. The parent and the children of a zone are obtained by a bit shift and a mask, containment between zones of different levels reduces to the comparison of intervals along a space-filling curve such as Morton or Hilbert, a spatial join between two datasets quantized to the same grid becomes a join on equal keys, and aggregation to a coarser level becomes a `GROUP BY` on an identifier prefix. These operations run on ordinary B-tree indexes rather than on R-trees, and they are exact, deterministic and reproducible on any platform, with no tolerance and no rounding error.

Conventional GIS works with floating-point coordinates, on which the robustness of geometric predicates is a recurring difficulty. Exact computational geometry, such as the CGAL kernel that PostGIS exposes through SFCGAL, overcomes it with arbitrary-precision rational arithmetic, at the cost of speed. A grid obtains exactness and speed together, because it replaces continuous geometry by a discretization that is fixed and known in advance. Exactness then applies to zones rather than to the original geometry, and quantization takes place once, on input. Uncertainty itself is then expressed by an integer, the level of the zone, so that even the propagation of error is controlled in integer arithmetic. For addresses, official statistics, land administration and most other applications of a national grid, this is the appropriate trade-off.

A regular lattice also brings the solid theory of discrete mathematics. [Mathematical morphology](https://en.wikipedia.org/wiki/Mathematical_morphology) ([Banon&nbsp;&&nbsp;Barrera,&nbsp;1998](https://users.ime.usp.br/~jb/articles/banon-barrera-bases-morfologia-matematica-analise-imagens-binarias.pdf)) formulates erosion, dilation, opening, closing, skeletons and distance transforms on ℤ², with structuring elements defined by 4- or 8-neighbourhoods. On square zones aligned with the axes of a plane these operators apply as they stand, and so do the widely used libraries that implement them, which yields discrete buffers, boundary smoothing, connectivity and component analysis, and cartographic generalization between levels, all exact and with identical results in every country and at every level. Digital geometry and topology (Klette&nbsp;&&nbsp;Rosenfeld,&nbsp;2004) add, on the same lattice, exact notions of connectivity, boundary, convexity and discrete distance. Both bodies of theory have produced decades of results, yet they are rarely exploited by geospatial standards. [Rationale&nbsp;6](https://git.AddressForAll.org/DGGS-4N/wiki/Rationale-6-‐-Square-zones-with-integer-metrics-instead-of-rhombi-with-fractional-metrics) compares square and rhombic lattices in this respect.

DGGS standardization could already be enabling all of this. OGC&nbsp;21-038r1 defines a 64-bit integer encoding for zone lists, although it requires textual zone identifiers and leaves integer identifiers optional, and integer indexes are central to implementations such as H3. Integer geoprocessing is nevertheless seldom presented as a reason to adopt a DGGS for the ordinary applications of a country, and the uses most often put forward concern global problems, such as Earth observation and climate. This is consistent with the hypothesis stated above, that the benefits of DGGS standardization are not yet sufficiently accessible or demonstrated.

A national grid does not need to wait for that ecosystem to mature, nor to restrict its scope to global problems. The DNGS family, and Option&nbsp;2 of [DGGS-4N](https://git.AddressForAll.org/DGGS-4N) in particular, makes this integer algebra available now, for the everyday applications of a single country: square zones aligned with the axes of an equal-area plane, hierarchical 64-bit identifiers and areas of exactly 2<sup><i>k</i></sup>&nbsp;m², so that even the metric of the grid is an integer. The operations described above can then be implemented with the standard tools of relational databases and image processing that national institutions already use. Zones are kept in SQL tables keyed by their identifiers, where local operations and aggregation are already exact, and are converted into raster tiles only when a neighbourhood operation is needed. Under Option&nbsp;2 this round trip is a lossless reindexing, with no resampling, so that [map algebra](https://en.wikipedia.org/wiki/Map_algebra) (Tomlin,&nbsp;1990) and the raster tools that implement it, such as the raster extension of PostGIS, GDAL, scikit-image and OpenCV, are reused as they stand, with no function written specially for the grid. Geoprocessing and image processing thus come under the same tools.

## Proposed surveys

We propose two complementary systematic surveys to assess:

1. **Product maturity and competitiveness:** identify available DGGS solutions and assess their functionality, licensing, standards conformance, support for integer zone identifiers and operations, interoperability, maintenance, support, and documented production use.
2. **Community activity and support:** measure the extent and continuity of public initiatives, technical discussions, contributions, and support surrounding these solutions.

We have not yet identified studies in the scientific literature that jointly address these questions at the proposed scope. This observation should be verified through a structured literature search.

An initial phase would focus on open-source solutions, allowing both surveys to examine publicly accessible evidence in greater depth. Relevant sources include [GitHub](https://github.com/) (particularly _issues_ and their associated discussions), [GIS Stack Exchange](https://gis.stackexchange.com/), [Stack Overflow](https://stackoverflow.com/) and specialized public forums. Where available, platform APIs and public activity histories would support reproducible data collection.

The proposed methodology would:

- Define the inclusion criteria for DGGS solutions and distinguish claimed standards conformance from independently verified conformance.
- Collect evidence over a common observation period, using documented search and classification procedures.
- Measure activity, participation, and support responsiveness while filtering irrelevant matches and duplicate records.
- Distinguish observable community activity from evidence of production use and market adoption.
- Compare the findings with selected GIS ecosystems, including QGIS and PostGIS, while accounting for differences in scope and support channels.

Together, these surveys would provide a firmer basis for assessing whether the available DGGS solutions offer the technical capabilities and sustained support needed for national adoption.