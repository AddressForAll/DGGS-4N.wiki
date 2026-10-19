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

## Proposed surveys

We propose two complementary systematic surveys to assess:

1. **Product maturity and competitiveness:** identify available DGGS solutions and assess their functionality, licensing, standards conformance, interoperability, maintenance, support, and documented production use.
2. **Community activity and support:** measure the extent and continuity of public initiatives, technical discussions, contributions, and support surrounding these solutions.

We have not yet identified studies in the scientific literature that jointly address these questions at the proposed scope. This observation should be verified through a structured literature search.

An initial phase would focus on open-source solutions, allowing both surveys to examine publicly accessible evidence in greater depth. Relevant sources include [[GitHub](https://github.com/)](https://github.com/)—particularly issues and their associated discussions—[[GIS Stack Exchange](https://gis.stackexchange.com/)](https://gis.stackexchange.com/), [[Stack Overflow](https://stackoverflow.com/)](https://stackoverflow.com/), and specialized public forums. Where available, platform APIs and public activity histories would support reproducible data collection.

The proposed methodology would:

- Define the inclusion criteria for DGGS solutions and distinguish claimed standards conformance from independently verified conformance.
- Collect evidence over a common observation period, using documented search and classification procedures.
- Measure activity, participation, and support responsiveness while filtering irrelevant matches and duplicate records.
- Distinguish observable community activity from evidence of production use and market adoption.
- Compare the findings with selected GIS ecosystems, including QGIS and PostGIS, while accounting for differences in scope and support channels.

Together, these surveys would provide a firmer basis for assessing whether the available DGGS solutions offer the technical capabilities and sustained support needed for national adoption.