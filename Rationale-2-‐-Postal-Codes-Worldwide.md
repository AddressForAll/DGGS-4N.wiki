&nbsp; *Postal Codes Worldwide: Limits of Classic Postal Codes and Requirements for Modern Ones*

&nbsp; DGGS-4N as solution, that meets the demand for more efficient, multipurpose postal codes, particularly in developing nations.

**Abstract**

Classic postal codes, most of them designed between the 1960s and the 1980s to organise letter sorting on the model of the US ZIP code, are undergoing a simultaneous crisis of capacity, purpose, transparency and technology. This article argues that the crisis is structural: the design decisions that sustained the classic model, such as hierarchies of ranges reserved from demographic projections and the central authority that assigns the codes, have turned from advantages into limitations. It then derives seven requirements that a modern and efficient postal code should meet: multipurpose use, reuse of the grid as an information system, equal-area cells aligned with the official statistical grid, quadrilateral cells, a national domain, brevity, and openness with national sovereignty.

**Keywords**: postal code; classic postal codes; geocode; discrete geographic grid; open data; universal addressing.

# 1. The classic postal code model

A **postal code** is a geocode included in a postal address in order to classify mail logistically [1] and to lend some integrity to the information in the full written address. Because it is a nationwide service that requires regulation, a postal code system is necessarily an official system of the country, and each country is sovereign in choosing the geocode system it adopts.

&nbsp; <img width="420" alt="postal illustration" src="https://github.com/user-attachments/assets/b46757fc-5290-4f37-9ab9-bdd64be13194" /> *Figure 0. The Brazilian CEP as postal  code example.*

Most postal codes in use, which this article collectively calls "classic postal codes" (the ZIP code, Brazil's CEP and their equivalents), were introduced between the 1960s and the 1980s and follow the model popularised by the US *ZIP code* (1963): a sequence of 3 to 10 characters, usually digits, read from left to right as a hierarchy of postal zones, sometimes with final digits identifying streets or smaller zones without hierarchy [1]. As a general model, typical postal codes follow the syntax **DD...D-DDD**, where "D" is a decimal or alphanumeric digit, "..." stands for further digits according to national convention, and "-" is an optional separator used to aid reading and memorisation.

This **classic postal code model** has the purposes and design decisions summarised in Table 1.

| Purposes (requirements) | General decisions |
|:---------------------------------|:---------------------------------|
| **f1. Ensure address integrity**: the postal code carries redundant but confirmatory information about the postal address written out in the form &lt;city name, street name, house number&gt;. | **d1. Identify geographic entities of the address**, such as municipalities, administrative zones, streets, street segments and block faces: entities directly or indirectly mentioned in the full address. Rationale: to satisfy f1 in a way that is readable by postal workers (f3) and citizens (f4). |
| **f2. Be stable**: remain unchanged for decades or, if necessary, change by extension without affecting existing codes (e.g. by adding digits). | **d2. Form a syntactic hierarchy**, in which prefixes already carry some information for routing (f3) and for address confirmation (f1), i.e. they already indicate some geographic entity (d1). |
| **f3. Support postal routing**: in sorting centres, mail is organised and grouped by postal code; thanks to the hierarchy, prefixes identify sorting stages. | **d3. Be easy to remember** for citizens (f4), who must memorise their own home code for years (f2): a short code (few digits) and/or a mnemonic one (associated with names). |
| **f4. Support citizens in logistics operations in general**: use of the postal code to describe the address of a delivery or meeting point. | **d4. Limit the precision** of the entities identified, in order to reduce creation and maintenance costs, ensure greater stability (f2) and shorter length (d3). |

*Table 1. Purposes (f1, f2, ...) and design decisions (d1, d2, ...) of the classic model.  Note that the "f" and "d" numbers are not related.*

Some specific decisions typical of this model should also be noted:

- The hierarchical code (d2) is given a **lexicographic ordering**, within which *ranges* are set aside where the code behaves as a serial identifier.
- **House numbering** is also, where possible, subject to integrity (f1) and routing (f3), by assigning different codes to different number ranges and/or parities ("even side" and "odd side" of the street).
- Because of f2, f4 and d3, the postal code becomes **part of the country's culture**: an element of language for referring to addresses and an element of citizenship, by ensuring that citizens have a valid domicile.

Small and stable countries, such as the Netherlands, reach the desired precision with few characters (six in that case), identifying a street segment. Large and/or demographically unstable countries, such as the United States, Canada, Brazil or India, need more digits and still fail to reach the same precision everywhere. The initial design then resorts to a risky decision: **prioritising the most populated areas**. The hierarchy identifies high-density areas more precisely and leaves the details of low-density areas unidentified. Given the expected lifetime of the code (f2), a rough estimate of the future population distribution is made, and the densest regions are "rewarded" with larger code *ranges*. In Brazil, for example, the 1970s design reserved for Greater São Paulo a range one hundred times larger than for other zones of the country; growth estimation errors later penalised regions such as the state of Roraima and mid-sized cities that grew more than expected. Since a code's capacity is limited, when some win, others lose.

<img width="540" alt="Population density peaks in Colombia" src="https://github.com/user-attachments/assets/701eb7f3-b3f9-4c3b-a5e9-aa0bba195e02" /><br/>*Figure 1. Population density peaks in Colombia: the uneven distribution that the classic design tries to anticipate.*

Despite these problems, during the first decades the goals of classic postal codes were achieved in the countries that fully implemented them. Along the way, they displayed three **cultural characteristics** that we can still require of future postal codes:

1. **Every citizen** knows that the postal code exists, how to use it, and memorises the most important codes and/or prefixes, such as that of their own home.
2. The postal code is a **national, long-term standard**. It standardises not only how an address is written on mail, but a form of **communication**: the way people and logistics agents "talk" about addresses in general.
3. Being a **cultural good**, the postal code must be accessible to everyone, and therefore **free** of royalties or licences.

As Section 2 shows, the third characteristic is precisely the most neglected one.

# 2. Why the classic model is exhausted

The world changed profoundly between the 1960s and the 2020s. Letter mail was replaced by e-mail; deliveries came to rely far more on GPS, digital maps and routing software than on postal codes; and urban populations grew and redistributed in ways no 1970s projection anticipated. These changes give rise to four overlapping crises: of capacity, of purpose, of technology and of transparency.

## 2.1 Capacity crisis

There are more people and more addresses, and once sparsely populated cities have become dense. The projections that guided the allocation of ranges were not accurate enough: there are surplus identifiers for zones that do not need them and a shortage of codes in zones that grew beyond expectations. The historical response was *capacity extension*, that is, adding digits or changing the alphabet: ZIP+4 in the US (1983), the move from five to eight digits in Brazil (1992), Argentina's CPA (1998), Japan's seven-digit code (1998), and the successive Korean reforms.

Exhaustion can be quantified where a complete address register exists. Brazil's CEP, with eight decimal digits, has a nominal capacity of 10⁸ = 100 million codes, less than the 106.8 million addresses recorded in the 2022 Census [2]: even with perfect efficiency, the format cannot accommodate address-level granularity. Actual efficiency is, moreover, much lower than nominal, because a range-based hierarchy (d2) imposes **reservations**. If at each of *k* hierarchical levels only a fraction *u* of the reserved ranges is ever actually used, the useful fraction of the code space is approximately *u*ᵏ; with *u* = 0.5 and five levels, only about 3% of the possible codes are used. This waste is not an implementation flaw of any one country: it is the direct consequence of allocating capacity according to demographic estimates, and it recurs in any range-based code.

As long as the logic of ranges is maintained, extension only **postpones** exhaustion, because the new ranges are again allocated according to new projections. The Korean trajectory illustrates the cost of this cycle: each reform forced the whole of society to relearn the code, and the latest one had to redefine the very unit being identified [3].

## 2.2 Crisis of purpose

Of the purposes in Table 1, the only one that has remained fully relevant is **integrity** (f1). **Routing** (f3) has moved to information systems that operate on coordinates: automated sorting reads the full address and geocodes it. Decision d4, limiting precision to reduce costs, has lost its justification: when the code is computed algorithmically, the marginal cost of an extra digit of precision is practically zero.

Even integrity is compromised wherever house numbers or street names are missing, a situation that affects everything from informal settlements in developing countries to almost a quarter of the addresses in a middle-income country such as Brazil, where 22.8% of the addresses recorded in the 2022 Census have no house number [4], [2], [5]. And where the code does not designate an area, as in the US, it cannot even be directly reused as a statistical unit [6]. When the geographic position of the delivery point becomes part of the address, it offers stronger integrity than the classic code and can make it redundant.

Finally, it would be unfeasible today to repeat the decades-long investment that led the population to adopt the postal code for postal purposes alone; the failure of Argentina's CPA to gain acceptance speaks volumes [7]. The implementation cost of a widely adopted standard must be **shared with other purposes**, as the 2015 Korean reform did in its own way [3] (Section 3.1).

## 2.3 Technological obsolescence: identifiers and central authority

Street names and vehicle licence plates identify their objects. What they have in common is that a central authority is responsible for naming the object: the city council names streets, the vehicle registration authority names vehicles. By contrast, naming objects such as condominiums and companies is free; it requires no central authority, only a centralised or federated register to make the name official.

Names, licence plate numbers, barcodes and many other elements of communication and formal registration are regarded as *identifiers*. From a mathematical and computational point of view, the definition is more rigorous. For a given set of objects, the assignment of the respective [unique identifiers](https://en.wikipedia.org/wiki/Unique_identifier) (IDs) must establish an [injective relation](https://en.wikipedia.org/wiki/Injective_function) from objects to IDs: distinct objects must receive distinct identifiers within the context in which they are used. Typical IDs are names, codes, serial numbers or randomly generated numbers, provided their uniqueness is ensured. In a [relational database](https://en.wikipedia.org/wiki/Relational_database), a column that is a candidate ID must be validated as a unique key. For reasons of economy and performance, 32-, 64- or 128-bit integers are often preferred, and **dual representation** is common: integers inside the database (*internal representation*) and names or alphanumeric codes for human communication (*mnemonic representation*).

The most popular mechanism since around 1980 has been the auto-incremented serial integer ID: to obtain the ID of a new object one must consult the **central authority** in charge of the counter. From the 1990s onwards, randomly generated 128-bit identifiers became popular, generated in a **decentralised** way; the UUID version 4 standard [8] was particularly important. At the same time, hash functions came into widespread use, especially cryptographic hashes, which deterministically convert names or files into numbers with negligible collision probability. Finally, in the 2010s a special type of hash became popular, the Geohash [9], which turns latitude and longitude into an identifier whose length is proportional to the desired precision and which, unlike a cryptographic hash, **has no collisions**, since it is a bijection between grid cells and codes.

| ID type / examples | Central authority? | Requires metadata? | Internal representation |
|:------------------------|:--------------|:---------------------|:-------------|
| *Serial integer* / 1, 2, 3, 4 | yes | no | int32 or int64 |
| *Controlled abbreviation* / FR-75, IN-MH, CM-LT | yes (or federated) | yes (e.g. name) | text |
| *Random code* / 99, 2, 41, 25 | no | no | int64 or int128 |
| *Cryptographic hash* / 959ef6db3501a2bc, ... | no | yes (e.g. name) | int64 or int128 |
| *Geographic hash* / 75c25, 75cm2txp6, ... | no | yes (e.g. latitude and longitude) | bit string |

*Table 2. Types of identifier and their dependence on a central authority.*

The controlled abbreviation, exemplified by the ISO 3166-2 standard, is a reminder that abbreviations are commonly adopted, at least as prefixes, in postal codes. The hierarchical serial, a hierarchy of auto-increments or "range counters", is precisely the mechanism of the classic postal code and inherits the capacity losses described in Section 2.1. In the geographic hash, by contrast, the hierarchy is **native**: each child cell is obtained by regular subdivision of the parent cell, with no reservations or losses when the goal is complete territorial coverage.

Mature alternatives therefore exist to mechanisms that require a central authority. The question *"why keep using IDs that depend on a central authority?"* has no good technical answer, and the cases in Section 2.4 suggest it has no good institutional answer either. Decentralised or semi-decentralised solutions are preferable, especially **federated** ones, in which a central authority merely validates and/or adjusts a code previously chosen by a local authority (or by the users themselves).

The argument that centralised solutions can be offset by participation policies **does not apply** to postal code management: the technological mechanism itself already limits participation, and there is strong pressure against such policies, owing to the **profitable monopoly** created for the centralising agent, whether a national postal operator or a global platform, and to the cost of participation mechanisms.

## 2.4 Transparency crisis

Accurate addresses are necessary for all citizens and for the entire supply chain. When an address is poorly defined, letters and parcels go undelivered, causing losses to both senders and recipients. The availability of addressing information in open, up-to-date databases is therefore a strategic resource, as the 31-to-1 benefit-cost ratio observed in Denmark demonstrates [10].

Yet where the code can only be known by consulting the operator's register, whoever controls the register controls access. The United Kingdom, Canada and Germany illustrate the same conflict under three different institutional arrangements: a privatised operator, a state-owned one, and a privatised one under federal regulation [11], [12], [13]. With the emergence of **open and decentralised technologies**, such as Geohash and the Open Location Code (OLC) [14], which do not depend on a central authority to define the geocode, the foundations of this business model have been called into question.

## 2.5 Diagnosis: exhaustion is structural

The four crises share a common root. Each design decision of the classic model was a reasonable solution to the technological constraints of its time and has become an obstacle under present conditions, regardless of a country's size, income or institutional model. Table 3 summarises the diagnosis.

| Classic decision | Why it fails today | What replaces it |
|:----------------------|:---------------------------|:---------------------------|
| **c1.** Identify administrative entities (streets, block faces, post offices) | Entities change names and boundaries; where names and numbers are missing, there is nothing to identify. | Identify **zones of space** (cells), stable by definition. |
| **c2.** Hierarchy of ranges reserved according to projections | Projections are wrong; reservations waste most of the capacity; successive reforms. | Hierarchy **by regular subdivision** of the grid, without reservations. |
| **c3.** Short, memorable code | Still valid, but incompatible with d4 when precision is required. | Brevity achieved through the **national extent** and a larger alphabet (Section 3.6). |
| **c4.** Limit precision to reduce cost | The cost of precision is zero when the code is computed. | **Variable** precision: code length is proportional to resolution. |
| **c5.** Central authority that assigns and sells the code | Creates monopoly, opacity and exclusion of the unserved. | Code **computable** by anyone; the authority merely validates. |

*Table 3. Why the classic decisions no longer work.*

It follows that classic postal codes are **exhausted**, because their capacity cannot accommodate address-level granularity without a change of format and extensions merely postpone the problem, and **technologically obsolete**, because their architecture of ranges and central authority has been superseded by computable hierarchical identifiers. Patches solve neither the crisis of purpose nor the transparency crisis, and offer no path to universal addressing. A new code is needed, and the next section states what it must satisfy.

# 3. Requirements for a modern postal code

Governments in several countries are considering replacing or supplementing their classic codes with fine-grained codes, while others are implementing universal addressing for the first time. 



&nbsp; <img width="800" alt="Maximum resolution required for a postal code" src="https://github.com/user-attachments/assets/f0c0fc6c-1ae8-45c2-b149-295fee21fa74" /><br/>&nbsp; *Figure 2. Fine-grained postal codes and the resolution necessary for urban (~4 m) and rural (~20 m) environments.*

This is a delicate decision: the system must remain stable for decades, and an inappropriate choice may take a long time to reverse. The seven requirements below should guide the choice. They rest on one design principle: the code should be **generated by the grid, not by a register**. A grid-based geocode is a function of coordinates. Given a point, anyone with a public algorithm obtains the code; given the code, one obtains the cell. The address register remains necessary, but its role changes: it no longer *generates* the code but *validates* the association between address and cell. This inversion answers the crises of Section 2 at once: capacity no longer depends on reservations; integrity becomes geometric and independent of street names and house numbers; naming becomes decentralised, so that a resident of an informal settlement can obtain a code before the street is named; and the code can be computed offline, without consulting a monopoly, whether public or private.

## 3.1 Multipurpose use

In classic codes, part of the investment went into persuading every citizen to memorise the code of their home. Younger generations, who do not write letters, would hardly be motivated to memorise a new code full of digits; the smartphone acts as an external memory. Even so, the habit of memorising the postal code produced, in many countries, positive externalities that went beyond mail: a lost child who knows their code can get home with an adult's help; civil defence can direct flood alerts to particular prefixes; companies use prefixes to build statistical groupings of customers. The 2015 Korean reform institutionalised this trend by defining the new code on the basis of basic zones also used for statistics, fire services, police, school districts and elections [3].

At the same time, with digital maps and GPS, we have come to use point locations as references: the front door, the parcel delivery point, the meeting place. All are points on a map, identifiable by latitude and longitude, and the Geo URI standard [15] provides a simple, unambiguous syntax to express them: "geo:48.8584,2.2945". A modern, multipurpose postal code would resemble an **abbreviated and discretised** Geo URI: a short name for a portion of space, serving integrity and many other purposes.

Multipurpose use is, above all, an **economic requirement**. Since persuading a community to adopt a geocode is expensive, the cost is diluted if the same geocode serves several user communities. The ideal geocode becomes part of the nation's culture: in language, to express points and portions of the territory; and in data visualisation, such as national statistics or land demarcation. Three communities should be represented in its design:

- **Logistics**: national bodies and representatives of postal and logistics services.
- **Land administration**: institutions responsible for administrative boundaries, land surveyors, land databases and property registries.
- **Science**: economic geography and statistics (censuses), environment and other scientific analyses.

## 3.2 The grid as an information system

Multipurpose use can also be required computationally. Perhaps the broadest requirement of a geographic grid system is its **reuse as an information system**. The ISO 19170-1 standard [16], consolidated in 2021, set out a modern view of GIS in which spatial information is related directly to grid cells: the *Discrete Global Grid System* (DGGS). This requires equal-area cells, refined according to a hierarchy of child cells, but it does not require a global system. A less ambitious derived specification replaces global coverage with national coverage, resulting in what we call a *DGGS for Nations* (DGGS-4N).

> **Note.** ISO 19170-1 and the OGC API DGGS prefer the term *zone* for the region identified by a zone identifier, reserving *cell* for its geometry. This article follows the usage of national grids (INSPIRE, JIS X 0410, DIGIPIN) and of Geohash, S2 and H3, and uses *cell* throughout, equivalent to the DGGS *zone*. In a quadtree hierarchy with exact nesting, as adopted here, the two notions coincide, since every child cell is entirely contained in its parent.

In a hierarchical grid, the identifier of the parent cell is a prefix of its children's, and parent cells aggregate the information of their children. It is then possible to: (i) record information in the smallest cells of the hierarchy; (ii) compare it statistically, which equal area allows; (iii) retrieve it summarised in parent cells, at the desired scale; (iv) summarise it in coverage zones expressed as a [quadtree](https://en.wikipedia.org/wiki/Quadtree) of cells; and (v) make inferences through [map algebra](https://en.wikipedia.org/wiki/Map_algebra). Since these operations reduce to prefix comparisons and operations on bit strings ordered by a space-filling curve [17], these systems are efficient both in Big Data and on smartphones.

<img width="840" alt="Grid as information system" src="https://github.com/user-attachments/assets/e28cc3b1-7290-4d03-81a7-99f4658fc32a" /><br/>*Figure 3. Cells as information collections, and parent cells as summarisers.*

If the postal code is the cell identifier itself, every address is spatially indexed from birth, and the code prefix automatically becomes a statistical aggregation unit. It is this coincidence that allows the implementation cost to be shared among logistics, cadastre and science. China offers the largest-scale instance of this coincidence: the GeoSOT model [29], a quadtree over latitude and longitude, became the basis of its national grid standards, and since 2023 the national standard for delivery addresses encodes each delivery location as a cell of the BeiDou variant of that grid [30].

## 3.3 Equal area and association with the official statistical grid

National statistical grids are nothing new. Japan standardised its statistical grid squares in 1973, formalised in 1976 as JIS X 0410 and used ever since to publish census data by cell [18]. European countries adopt the INSPIRE Tile System [19], and Brazil formalised its Statistical Grid [20]. The key feature of the more recent grids is the adoption of an [equal-area projection](https://en.wikipedia.org/wiki/Equal-area_projection), which grids based directly on latitude and longitude, such as the Japanese grid, Geohash or OLC, lack: their cells vary in area with latitude. If the postal code adopts the same equal-area projection as the statistical grid, its purpose broadens: beyond postal use, it can serve statistical applications. The country invests once in standardisation and reaps benefits across all purposes.

> **Note.** The requirement is equal area, not a particular projection. Each country remains free to adopt its official equal‑area projection, such as the [Albers conic](https://proj.org/en/stable/operations/projections/aea.html) in Brazil or the [Lambert azimuthal](https://proj.org/en/stable/operations/projections/laea.html) projection used across Europe under INSPIRE, which also preserves continuity with its existing statistical grid and cartography. Alternatively, a country may adopt a shared global equal‑area projection, such as [IVEA](https://proj.org/en/stable/operations/projections/ivea.html), which places national grids on a common plane and favours cross‑border comparison. Conformal projections such as UTM remain useful for surveying and engineering, but not for a multipurpose grid whose zones must have equal area.

## 3.4 Quadrilateral cells

Geographic grid systems such as INSPIRE and ISO 19170-1 require a regular tessellation, i.e. cells that act as tiles, filling space without changing shape or area. This is geometrically possible only with [regular polygons](https://en.wikipedia.org/wiki/Euclidean_tilings_by_convex_regular_polygons) of three, four or six sides: triangles, quadrilaterals or hexagons.

Multipurpose use, especially in information systems, requires coverages and an unambiguous association between every point in space and its cell, at every level. Hexagons cannot be subdivided exactly into smaller hexagons: in the H3 system, for example, child cells only approximate the parent cell [22]. As a result, hierarchical aggregation is no longer exact. Quadrilateral cells, by contrast, work well in coverages, in a quadtree hierarchy.

When considering postal and logistics applications, as well as the full spectrum of applications relevant to government management, as examined in the assessment of "cell shape for the applications of a national grid" in [**Rationale 1**](https://github.com/AddressForAll/DGGS-4N/wiki/Rationale-1-%E2%80%90-cell-shape-for-the-applications-of-a-national-grid#step-2-relevance-of-the-properties-and-score-per-application); the final conclusion, as presented in the "Step 2" section, shows a 93% preference for quadrilateral tessellations, 62% for triangular, and 31% for hexagonal.

It is no coincidence that the national grids mentioned here, INSPIRE, JIS X 0410, the Chinese GeoSOT and BeiDou grids [29], [30], DIGIPIN [23], GhanaPostGPS [24] and the new Panamanian code [25], are all quadrilateral. The postal code grid should therefore be **quadrilateral**, with a refinement-2 hierarchy (a quadtree with rectangular intermediate levels).

## 3.5 National domain

The few fine-grained postal geocodes already official or in the process of becoming so, such as DIGIPIN, GhanaPostGPS and the Panamanian code, highlight an important point: the geocode must take advantage of the country's geographic extent, whose area is tens to thousands of times smaller than the Earth's surface. Global geocodes such as Geohash, OLC, H3 and S2 need not be discarded, but they should be **adapted to the local extent**, as the INSPIRE Tile System suggests [19]. Germany's national coverage under INSPIRE and India's under DIGIPIN, which uses its own bounding box [23], are examples of this adaptation.

&nbsp; 
<img width="400" alt="Germany in the INSPIRE grid" src="https://github.com/user-attachments/assets/f1121c26-b722-4c4f-9183-9211ea3decf1" />&nbsp;<img width="400" alt="India in DIGIPIN" src="https://github.com/user-attachments/assets/8ee04133-b63d-4401-958c-4e28f5a95664" /><br/>*Figure 4. National coverages: Germany in the INSPIRE standard (left) and India in DIGIPIN (right).*

> **Note**. Adapting to the national extent also involves the choice of projection, which entails a trade‑off. A country’s official equal‑area projection minimises distortion over its own territory and preserves continuity with its existing statistical grid and cartography. A projection shared by several countries, by contrast, places their grids on a common plane, so that zones on either side of a border align and cross‑border statistics can be compared directly. Either choice preserves basic interoperability: since every zone identifier begins with the country identifier, zones from different national grids never collide and can coexist in the same database.

## 3.6 Brevity

Brevity (d3) remains a legitimate requirement: the postal code is also language. The national extent is precisely what makes it compatible with high resolution. In base 32, each digit carries 5 bits, and the number of digits needed to identify cells of area *a* in a domain of area *A* is approximately log₃₂(*A*/*a*). Table 4 applies this relation to countries of different sizes.

| Domain | Approximate area | Urban cell, 16 m² (4 × 4 m) | Rural cell, ~300 m² |
|:--------------------------|:-----------------------|:-----------------|:-------------|
| Global (Earth's surface) | 510 million km² | 9 digits | 9 digits |
| Canada / Brazil | 10.0 / 8.5 million km² | **8 digits** | 7 digits |
| India | 3.3 million km² | **8 digits** | 7 digits |
| Colombia / Nigeria | 1.1 / 0.9 million km² | **8 digits** | 7 digits |
| Ireland / Netherlands | 70 / 42 thousand km² | **7 digits** | 6 digits |
| Municipality of ~1,500 km² | 1,500 km² | **6 digits** + prefix | 5 digits + prefix |

*Table 4. Base-32 digits required by domain and resolution (lower-bound estimate, rounded up; actual coverages may require an extra margin).*

Even in the largest countries in the world, an eight-character national code is enough to identify a 4 × 4 m cell, a length equal to or shorter than that of many classic codes that identify only a street or a post office. In small countries seven characters suffice, and with a mnemonic municipal prefix the suffix drops to about six. No global system achieves this: the saving comes solely from the restricted domain. The base-32 alphabet should exclude ambiguous characters (such as "a", "i", "l" and "o", excluded from the Geohash alphabet [9]) to reduce transcription errors and avoid accidentally forming words.

## 3.7 Openness, sovereignty and transparency

The postal code is a cultural good and must be **free** of royalties. This requires more than a permissive licence: it requires the **entire algorithm** (encoding, decoding and any name resolution) to be published and reproducible, so that no one needs the operator's database to know a code. Mixed geocodes, which combine a place name with a local grid, are particularly prone to the **black-box problem**: if the correspondence between names and reference points is not published, the code can only be resolved by the provider's service. This is the case of the short version of Plus Codes, whose Name Resolver is not public [26].

&nbsp; <img width="424" alt="Name resolution in the short version of Plus Codes" src="https://github.com/user-attachments/assets/665f6160-4413-49c1-b289-ca052968e8fb" /><br/>*Figure 5. Name resolution in the short version of Plus Codes: the central step is a black box.*

Even state-run, free-to-use systems can fail this requirement. Panama's new postal code, launched in 2026, can be looked up free of charge on an official portal [25], but its specification has not been published: the only technical description available, a four-level hierarchical grid anchored at 10°N, 83.5°W, with a base-30 alphabet and final cells of about 3 m, results from reverse engineering of the portal's own code by an independent developer [27]. A code that can only be reliably computed by the official service reproduces the black-box problem at national scale.

Sovereignty, in turn, requires that the country be able to adjust the system’s parameters (projection, extent, alphabet, prefixes) without depending on third parties. International standards such as ISO 19170 provide reference conventions that facilitate interoperability, but adoption and parameterisation remain national decisions. An open national system meets both requirements; a global service run by a private company, such as the one adopted in Mongolia [28], meets neither.

> **Note: grid culture in postal codes.** Once a country adopts a grid as an official spatial reference, the grid tends to become a shared language across sectors, and this, more than any single application, is what lowers the cost of later technological transitions. China illustrates the point. The GeoSOT model [29], developed from 2009 onwards and made a national standard in 2021, was reused, in its BeiDou variant, by the postal sector: the 2022 national standard for delivery addresses encodes each delivery point as a grid cell with height or floor, in order to unify the incompatible sorting codes of different couriers, while the six-digit postal code remains in use [30], [31]. Neither grid is equal-area, so neither meets the requirement of Section 3.3. However, data already indexed by cells can later be translated cell to cell instead of being geocoded again from text addresses. The lesson is that a country need not wait for global consensus: a national grid adopted early, anchored in legacy data and tied to at least one mandatory use, creates the culture in which the move to a more efficient grid becomes a translation rather than a rupture.

## 4. Conclusion

DGGS-4N seems a good solution, its geocodes as a replacement for the *classical postal code* and its framework as postal code infrastructure, that meets the demand for more efficient, multipurpose postal codes, particularly in developing nations.

# References

[1] POSTAL CODE. Wikipedia. <https://en.wikipedia.org/wiki/Postal_code>

[2] IBGE. Censo 2022: Brasil tem 106,8 milhões de endereços e 22,8% deles não têm número. IBGE News Agency, 2024 (in Portuguese). <https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/40393-noticia-cnefe>

[3] POSTAL CODES IN SOUTH KOREA. Wikipedia. <https://en.wikipedia.org/wiki/Postal_codes_in_South_Korea>

[4] UNIVERSAL POSTAL UNION. Addressing the world: An address for everyone (white paper). Bern: UPU, 2012. <https://www.upu.int/UPU/media/upu/publications/whitePaperAddressingTheWorldEn.pdf>

[5] TECHPOINT AFRICA. Nigeria sets October date for a digital postcode plan first proposed in 2009, 2026. <https://techpoint.africa/news/nigeria-digital-postcode-pilot/>

[6] U.S. CENSUS BUREAU. ZIP Code Tabulation Areas (ZCTAs). <https://www.census.gov/programs-surveys/geography/guidance/geo-areas/zctas.html>

[7] POSTAL CODES IN ARGENTINA. Wikipedia. <https://en.wikipedia.org/wiki/Postal_codes_in_Argentina>

[8] DAVIS, K.; PEABODY, B.; LEACH, P. RFC 9562: Universally Unique IDentifiers (UUIDs). IETF, 2024. <https://www.rfc-editor.org/rfc/rfc9562.html>

[9] GEOHASH. Wikipedia. <https://en.wikipedia.org/wiki/Geohash>

[10] OPEN DATA'S IMPACT (GovLab). Denmark's Open Address Data Set, 2016. <https://odimpact.org/case-denmarks-open-address-data-set.html>

[11] POST & PARCEL. MPs: selling off UK's postcode database with Royal Mail was "a mistake", 18 Mar. 2014. <https://postandparcel.info/60440/news/mps-selling-off-uks-postcode-database-with-royal-mail-was-a-mistake/>

[12] CBC NEWS. Canada Post sues over postal-code data copyright, 2012. <https://www.cbc.ca/news/science/canada-post-sues-over-postal-code-data-copyright-1.1208723>

[13] GEOOBSERVER. PLZ-Postleitzahlen: eine neverending Story? Ein Aufruf!, 2 Aug. 2024 (in German). <https://geoobserver.de/2024/08/02/plz-postleitzahlen-eine-neverending-story-ein-aufruf/>

[14] GOOGLE. Open Location Code: specification and implementations. <https://github.com/google/open-location-code>

[15] MAYRHOFER, A.; SPANRING, C. RFC 5870: A Uniform Resource Identifier for Geographic Locations ("geo" URI). IETF, 2010. <https://www.rfc-editor.org/rfc/rfc5870>

[16] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 19170-1:2021: Geographic information, Discrete Global Grid Systems specifications, Part 1. <https://www.iso.org/standard/32588.html>

[17] Z-ORDER CURVE (Morton curve). Wikipedia. <https://en.wikipedia.org/wiki/Z-order_curve>

[18] STATISTICS BUREAU OF JAPAN. Grid Square Statistics: Historical Background (JIS X 0410). <https://www.stat.go.jp/english/data/mesh/04.html>

[19] INSPIRE. Data Specification on Geographical Grid Systems: Technical Guidelines. <https://inspire-mif.github.io/technical-guidelines/data/gg/dataspecification_gg.html>

[20] IBGE. IBGE explica: Grade Estatística (in Portuguese). <https://educa.ibge.gov.br/professores/educa-recursos/20579-ibge-explica-grade-estatistica.html>

[21] Equal-area projection on the rhombic triacontahedron (RTEA). International Journal of Digital Earth, 2022. DOI: [10.1080/17538947.2022.2130459](https://doi.org/10.1080/17538947.2022.2130459)

[22] H3: Hexagonal Hierarchical Spatial Index. <https://h3geo.org/>

[23] INDIA POST. Digital Postal Index Number (DIGIPIN): National Level Addressing Grid, technical document. <https://www.indiapost.gov.in/documents/offerings/intiatives/DIGIPIN_Technical_document.pdf>

[24] GHANA POST GPS. Wikipedia. <https://en.wikipedia.org/wiki/Ghana_Post_GPS>

[25] CORREOS PANAMÁ. Panamá da un paso firme hacia la modernización con el nuevo sistema de códigos postales, 7 May 2026 (in Spanish). <https://www.correospanama.gob.pa/panama-da-un-paso-firme-hacia-la-modernizacion-con-el-nuevo-sistema-de-codigos-postales/>

[26] Where is the algorithm or table that "resolves" the OLC short code? Stack Overflow. <https://stackoverflow.com/q/58489357/287948>

[27] KASS507. panama-postal: unofficial, reverse-engineered implementation of the Panamanian postal code algorithm (MIT licence). GitHub, 2026. <https://github.com/kass507/panama-postal>

[28] GIM INTERNATIONAL. Mongolian Postal Service adopts what3words as national addressing system, 2016. <https://www.gim-international.com/content/news/mongolian-post-adopts-what3words-as-national-addressing-system>

[29] CHENG, C.; TONG, X.; CHEN, B.; ZHAI, W. A subdivision method to unify the existing latitude and longitude grids. *ISPRS International Journal of Geo-Information*, v. 5, n. 9, 161, 2016. <https://www.mdpi.com/2220-9964/5/9/161>

[30] SAMR; SAC. GB/T 41832-2022: Universal delivery address coding rule (in Chinese). <https://std.samr.gov.cn/gb/search/gbDetailed?id=EB58F4DA9027B2A2E05397BE0A0A7D33>

[31] STATE POST BUREAU OF CHINA. Reply to proposal no. 3654 of the 3rd session of the 14th National People's Congress, 2025 (in Chinese). <https://www.spb.gov.cn/gjyzj/c200041/202510/745c2008e015403eb27fd9726f6bea07.shtml>
