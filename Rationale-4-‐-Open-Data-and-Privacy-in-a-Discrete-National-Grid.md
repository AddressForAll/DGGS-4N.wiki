&nbsp; Open by Design and Privacy by Design in the DNGS family and the DGGS-4N proposal

**Abstract**

A national grid is, among other things, an instrument for publishing data. The same zone identifier that serves as a statistical unit, a postal geocode and a common key across public databases also determines how much a published dataset reveals about the people and properties it describes. This article argues that openness and privacy should not be treated as opposing forces to be balanced case by case, but as two properties designed into the grid from the start. The refinement level of a zone is a natural measure of aggregation, and because zones of the same level have the same area in every country of the DNGS family, a disclosure rule stated in levels has the same meaning everywhere. Building on this, the article proposes four mechanisms: a minimum level per access profile, enforced in the database behind the API; adaptive roll-up of small counts to the parent zone; protection against differencing between levels, by complementary suppression or differential privacy; and normative metadata that declare, for each data layer, the level at which it is open.

**Keywords**: open data; privacy by design; open by design; statistical disclosure control; differential privacy; discrete national grid; DGGS.

## Purpose

Rationale 1 showed that a national grid can raise the openness of key datasets, such as locations, land ownership and national statistics, which international audits consistently rank among the least open [1]. That argument concerned what the grid makes possible. This article concerns the conditions under which it can be done responsibly. Much of the data that a country would most like to publish on its grid, such as population, health, income or property, is personal data at its finest resolution and becomes anonymous only once it is sufficiently aggregated. A grid that serves as the primary information system of a country must therefore say, as part of its design, at which level each kind of data may be opened and to whom.

The question is not new. It was implicit in the Digital Earth vision of 1998, and it remains open in the current DGGS standards. The next section traces this lineage briefly, before the article turns to the two design principles and to the mechanisms that implement them.

## From the Digital Earth vision to the DGGS standards

In his speech at the California Science Center on 31 January 1998, Al Gore described a Digital Earth: a three-dimensional, georeferenced representation of the planet, linked to the world's digital knowledge and accessible to schoolchildren and citizens alike [2]. The vision was explicitly open. Most of the knowledge it would gather was to be freely available over the Internet, alongside a commercial market of derived products and services that would help to finance the infrastructure [2], [3]. It was, however, a vision rather than a specification. It made no technical decision about grids, and it said nothing about privacy.

The technical lineage came later. Foresman's Digital Earth Reference Model reduced the vision to four principles of a digital system: the discrete partitioning of the Earth into zones, the sampling and quantization of data into those zones, the ordering and indexing of zones for addressing, and algebraic operations over the indexes [2]. These principles pass almost unchanged into the DGGS standards, ISO 19170-1 and OGC Topic 21, and into the OGC API that implements them, OGC 21-038r1 [4], [5]. The standards fix the whole globe as the domain, the hierarchy of discrete global grids (DGGH), the zone identifier (zone_id) and the operations, and leave open the shape of the zone, the projection and the refinement ratio.

Openness and privacy, by contrast, did not become part of the standards. The interoperability that the Digital Earth expected from open data reappears as interoperability of interfaces: a client can query any conforming DGGRS through the same API, but nothing in the standard says which data may be served at which resolution. OGC 21-038r1 addresses privacy only in its security considerations, in two passages. It allows deployments to assign different roles to different users, with access to different collections or geographical areas, and it warns that the requests themselves can reveal sensitive places, such as a user's home or workplace [5]. It defines no rule of statistical disclosure control, no minimum level of publication and no metadata to declare one. Goodchild and co-authors, reviewing the Digital Earth fourteen years after Gore's speech, made the same observation in more general terms: the growing concerns over fine-resolution geographic information had not yet produced any principle of locational privacy [6].

The DNGS family keeps the four principles of the reference model, replaces the global domain by the national one, and recovers global interoperability by another route: zones of the same level have the same area in every country, in powers of 2, and the aggregation and disaggregation algorithms are independent of the country. This article argues that the same two properties allow the family to recover what the Digital Earth promised and the standards left out, namely open data with built-in privacy.

## Two design principles

### Privacy by Design

Privacy by Design was formulated by Ann Cavoukian, then Information and Privacy Commissioner of Ontario, as seven foundational principles: proactive rather than reactive, preventative rather than remedial; privacy as the default setting; privacy embedded into design; full functionality, positive-sum rather than zero-sum; end-to-end security with full lifecycle protection; visibility and transparency; and respect for user privacy [7]. The principle has since become law. Article 25 of the European Union's General Data Protection Regulation (GDPR) requires the controller to implement, both when determining the means of processing and during the processing itself, appropriate technical and organisational measures designed to implement the data-protection principles, and to ensure that, by default, only the personal data necessary for each specific purpose are processed [8]. The Brazilian LGPD imposes the equivalent duty in Article 46, §2, which requires security and protection measures to be observed from the conception phase of the product or service [9]. China's Personal Information Protection Law (PIPL) requires personal information handlers to adopt technical security measures such as encryption and de-identification [18].

The GDPR, the LGPD and the PIPL are examples of a broader class, which this article calls national personal data protection laws. These laws differ in scope, terminology and enforcement, and some countries have no general national law at all: in the United States, the closest equivalent is state legislation such as the California Consumer Privacy Act (CCPA) [19]. What matters for a national grid is a feature they share, which is that they draw the boundary that makes open data possible. Under GDPR Recital 26, the principles of data protection do not apply to anonymous information, that is, information that does not relate to an identified or identifiable person, or personal data rendered anonymous in such a way that the person is no longer identifiable; identifiability is judged by all the means reasonably likely to be used, taking into account cost, time and the technology available [8]. Under LGPD Article 12, anonymized data are not considered personal data, unless the anonymization can be reversed by reasonable efforts, judged by objective factors such as cost, time and the technology available [9]. The PIPL excludes from personal information any information that has been anonymized, and defines anonymization as processing after which specific natural persons can no longer be identified and the information cannot be restored (Articles 4 and 73) [18]. The CCPA excludes from personal information both deidentified consumer information and aggregate consumer information, the latter being information that relates to a group or category of consumers and is not linked or reasonably linkable to any consumer or household (§ 1798.140) [19]. Aggregation is therefore not only a statistical convenience: properly done, it moves a dataset out of the scope of national personal data protection laws. The qualification "properly done" matters, and the mechanisms below are designed to satisfy it.

### Open by Design

The European Open Data Directive asks public sector bodies to produce and make available documents in accordance with the principle of "open by design and by default" [10]. Read alongside Privacy by Design, the principle has a precise meaning for a national grid. Openness is not a later decision taken dataset by dataset, after the systems that hold the data have been built. It is a property of the system, which should publish by default everything that can be published, at the finest level at which it is anonymous, in a format and under rules that anyone can reproduce.

### A positive-sum design

Cavoukian's fourth principle asks for full functionality in a positive-sum rather than a zero-sum design [7]. In a national grid, the two principles meet in a single parameter, the refinement level, which acts as a dial between them. Coarse levels are open to everyone; finer levels are open to profiles with a legitimate purpose; the finest level remains with the data controller. Privacy by Design determines where the dial stops for each kind of data; Open by Design requires that everything above that point be published. Neither principle is weakened by the other, because they apply to different ranges of the same hierarchy.

## The refinement level as a measure of aggregation

In the DNGS family, each refinement level halves the area of the zone, and every zone partitions exactly into two sub-zones of the next level. Moving up one level is equivalent to truncating the zone identifier, as Rationale 1 and Rationale 2 explain [1], [11]. Two consequences follow for disclosure control.

The first is that aggregation is exact and cheap. Any count published at level L*n* can be obtained from the counts at level L*n*+1 by summing pairs of sub-zones, and the counts of a zone at relative depth *d* are the sum of 2^*d* sub-zones. No boundary harmonisation, areal interpolation or re-geocoding is involved, so a disclosure rule can be applied by the database itself, at query time or in materialized views.

The second is that a rule stated in levels is portable. Because zones of the same level have the same area in every country, a rule such as "household income is open at level L*n* and above" has the same spatial meaning in Brazil, in Portugal or in Ghana. The density of population still varies, which is why the threshold mechanism below is adaptive, but the reference against which it adapts is common. This is the sense in which the global interoperability of the DNGS family extends to data policy: countries can compare, exchange and audit their disclosure rules without converting between incompatible units of area.

## Four mechanisms

### Minimum level per access profile

The first mechanism places the policy in the database, behind a single API. PostgREST, which exposes a PostgreSQL database as a REST API, illustrates the approach. A request without a token runs under an anonymous database role. A request with a JSON Web Token (JWT) runs under the role named in its role claim, and the other claims of the token are available to SQL code through the transaction setting request.jwt.claims [12]. Row-level security policies can then restrict the rows visible to each request according to those claims [13]. A claim such as min_level, issued by the identity provider, lets a single policy express the whole rule: the anonymous role sees only the coarse levels, an accredited researcher sees finer levels, and the data controller sees everything.

Two details of implementation matter. Views in PostgreSQL run by default with the privileges of their owner, and a view owned by a superuser bypasses row-level security; from PostgreSQL 15 onwards, the security_invoker option makes the view respect the policies of the caller [13]. And OGC 21-038r1 lets a client request the data of a zone at a chosen relative depth through the zone-depth query parameter [5]. A server that enforces a minimum level must therefore cap the effective level of every response, whatever path, representation or query parameter is used. OGC 21-038r1 itself asks servers to manage access consistently across all resources, representations and query parameters [5]; in a grid with a disclosure policy, zone-depth is the parameter where that requirement is most easily broken.

The advantage of this mechanism is that the policy becomes data rather than code. Changing who may see which level is a change to the claims issued or to one policy, not to the application, and the same rule applies to every client.

### Adaptive roll-up with a threshold

A minimum level alone is too rigid, because population density varies by several orders of magnitude within a country. A level that protects a rural area may be needlessly coarse in a city, and a level suited to a city exposes isolated households in the countryside. The second mechanism therefore adapts the level to the data: a zone is published only if its count reaches a threshold *k*, and otherwise its value is rolled up to the parent zone, and further up if necessary, until the threshold is met.

This is the threshold rule of statistical disclosure control [14], and it is closely related to *k*-anonymity, under which each published record must be indistinguishable from at least *k*-1 others [15]. The hierarchy of the grid makes the roll-up deterministic: the parent of a zone is obtained by truncating its identifier, and the same algorithm applies in every country. In SQL, each level can be materialized as an aggregate view with a condition of the form HAVING count(\*) >= *k*, and the published layer is the union of the finest qualifying zones. The result is a multiresolution map, fine where people are many and coarse where they are few, in which every published zone satisfies the same threshold.

The intuition that personal data become open when aggregated over millions of people is correct at the top of the hierarchy, but the useful range of a national grid lies much lower, where counts are in the tens or hundreds. The threshold rule makes that range usable. It does not, by itself, make it safe, for the reason discussed next.

### Protection against differencing between levels

Hierarchical publication has a characteristic weakness. If a parent zone is published with its total and all but one of its sub-zones are published with theirs, the suppressed sub-zone is recovered by subtraction. In a binary hierarchy this is especially direct: a parent has exactly two sub-zones, so publishing the parent and one sub-zone discloses the other. The same attack works across any two overlapping publications, such as grid counts and counts by administrative area, which is a further reason to keep the grid as the single reference for disclosure control.

Two families of defence are available. The classical one is complementary, or secondary, suppression: whenever a zone is suppressed, enough related zones are also suppressed to prevent its recovery by subtraction [14]. In the DNGS hierarchy the rule is simple to state. A sub-zone below the threshold is never published together with both its sibling and its parent; either the sibling is suppressed as well and both are reported only through the parent, or the parent total is withheld at that level. Because nesting is exact, the auditing of a suppression pattern reduces to checking sums along the tree.

The modern defence is differential privacy, which adds calibrated random noise to every published value and bounds, mathematically, what any combination of releases can reveal about one individual. The United States Census Bureau adopted it for the 2020 Census after a simulated attack on its own 2010 publications showed that the exact counts published for all geographies, about 49 people per occupied block on average, allowed the microdata to be reconstructed, with between 52 and 179 million people re-identifiable depending on the external data available to the attacker [16]. The resulting TopDown Algorithm takes noisy measurements at each level of the geographic hierarchy, from the nation down to the block, and then estimates the counts from the top down, constraining the children of each unit to sum to the estimate of their parent [17]. The privacy-loss budget is divided among the levels; for the redistricting data it was set at ρ = 2.63 under zero-concentrated differential privacy [17]. The Bureau also notes that each count published without noise, which it calls an invariant, works like a pre-filled clue that makes matching with external data easier [16].

The TopDown Algorithm is, in effect, an algorithm over a hierarchy of nested units. A DNGS hierarchy is a cleaner instance of the same structure, with exact nesting, a fixed refinement ratio of 2 and units of equal area, so the method transfers without the irregular geography that the Census Bureau had to handle. The choice between suppression and noise is a national decision. Suppression is simpler and preserves exact values where it publishes them; differential privacy publishes more zones and gives a formal guarantee, at the cost of noise that users must understand. What the grid should require is that one of them be applied whenever a layer is published at more than one level, and that the choice be declared.

### Normative metadata

The fourth mechanism makes the first three auditable. For each data layer, the publisher should declare in machine-readable metadata the minimum open level for each access profile, the threshold *k*, the method of protection against differencing (complementary suppression or differential privacy), and, for differential privacy, the privacy-loss budget and its allocation by level. OGC 21-038r1 defines no such fields [5], so the DNGS family would define them as an extension of the collection metadata, attached to the DGGRS in which the layer is published.

Declared metadata serve the sixth of Cavoukian's principles, visibility and transparency [7], and they give regulators what national personal data protection laws require in order to accept that a dataset is anonymous: a documented, reproducible procedure whose risk of re-identification can be assessed against the means reasonably available [8], [9], [18], [19]. Because the levels mean the same thing in every country, such metadata can also be compared internationally, which allows countries to learn from each other's thresholds and budgets instead of negotiating them in the abstract.

## Towards normative text

The four mechanisms suggest a short normative clause for the DGGS-4N proposal and the DNGS profiles. In informal terms, it would state that every data layer published on a national DGGRS shall declare its disclosure-control metadata; that a layer containing personal data shall not be served to a profile at a level finer than the minimum open level declared for that profile, whatever the resource path or the value of zone-depth; that a zone whose count falls below the declared threshold shall be rolled up to its parent zone; and that a layer published at more than one level shall apply either complementary suppression or a declared differentially private mechanism. The clause would leave to each country the values of the minimum levels, the threshold and the budget, and fix only their meaning and their declaration. This division follows the pattern of the proposal as a whole: the algorithm is common to the family, and the parameters are national.

## Limits and open questions

Three questions remain open. The first is calibration: suitable values of *k* and of the privacy-loss budget depend on the kind of data and on national law, and should be set with national statistical offices rather than derived from first principles. The second is that the threshold rule protects counts, not attributes: a zone of fifty households in which every household has the same sensitive attribute discloses that attribute to anyone who knows that a person lives there, a weakness that refinements of *k*-anonymity, such as *l*-diversity, were designed to address. The third concerns combinations of releases over time; differential privacy accounts for them by composing budgets, whereas suppression must be re-audited at each new release.

The legal citations in this article were checked against the official texts of the GDPR, the LGPD, the CCPA and Directive (EU) 2019/1024, and the PIPL against a published English translation of the official Chinese text, and the technical ones against the PostgREST documentation, the Census Bureau publications and OGC 21-038r1. The description of the DGGS lineage relies on secondary sources [2], [6] and was not rechecked against the full text of ISO 19170-1. The text of Gore's 1998 speech was not consulted directly; the statements attributed to it rely on the summaries cited.

## References

[1] KRAUSS, P. Rationale 1: cell shape for the applications of a national grid. DGGS-4N wiki, AddressForAll. <https://github.com/AddressForAll/DGGS-4N/wiki>

[2] DIGITAL EARTH. Wikipedia. <https://en.wikipedia.org/wiki/Digital_Earth>

[3] ESRI. Vice President Gore discusses the Digital Earth. *ArcNews*, Fall 2000. <https://www.esri.com/news/arcnews/fall00articles/avision.html>

[4] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 19170-1:2021: Geographic information, Discrete Global Grid Systems specifications, Part 1: Core reference system and operations, and equal area earth reference system. <https://www.iso.org/standard/32588.html>

[5] OPEN GEOSPATIAL CONSORTIUM. OGC 21-038r1: OGC API, Discrete Global Grid Systems, Part 1: Core. Sections IV (Security considerations) and 10.2 (zone-depth query parameter). <https://docs.ogc.org/is/21-038r1/21-038r1.html>

[6] GOODCHILD, M. F. et al. Next-generation Digital Earth. *Proceedings of the National Academy of Sciences*, v. 109, n. 28, pp. 11088–11094, 2012. <https://doi.org/10.1073/pnas.1202383109>

[7] CAVOUKIAN, A. *Operationalizing Privacy by Design: A Guide to Implementing Strong Privacy Practices*. Information and Privacy Commissioner of Ontario, December 2012. <https://www.ipc.on.ca/en/media/1769/download>

[8] EUROPEAN UNION. Regulation (EU) 2016/679 (General Data Protection Regulation), Article 25 and Recital 26. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>

[9] BRAZIL. Lei nº 13.709, de 14 de agosto de 2018 (Lei Geral de Proteção de Dados Pessoais), Articles 5, 12 and 46 (in Portuguese). <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/L13709.htm>

[10] EUROPEAN UNION. Directive (EU) 2019/1024 on open data and the re-use of public sector information, Article 5(2). <https://eur-lex.europa.eu/eli/dir/2019/1024/oj>

[11] KRAUSS, P. Rationale 2: Postal Codes Worldwide. DGGS-4N wiki, AddressForAll. <https://github.com/AddressForAll/DGGS-4N/wiki>

[12] POSTGREST. Authentication. PostgREST documentation, v12. <https://docs.postgrest.org/en/v12/references/auth.html>

[13] POSTGREST. Database Authorization. PostgREST documentation, v12. <https://docs.postgrest.org/en/v12/explanations/db_authz.html>

[14] HUNDEPOOL, A.; DOMINGO-FERRER, J.; FRANCONI, L.; GIESSING, S.; SCHULTE NORDHOLT, E.; SPICER, K.; DE WOLF, P.-P. *Statistical Disclosure Control*. Chichester: Wiley, 2012.

[15] SWEENEY, L. k-anonymity: a model for protecting privacy. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, v. 10, n. 5, pp. 557–570, 2002.

[16] U.S. CENSUS BUREAU. Protecting the Confidentiality of the 2020 Census Redistricting Data. Fact sheet, 2021. <https://www.census.gov/content/dam/Census/library/factsheets/2021/protecting-the-confidentiality-of-the-2020-census-redistricting-data.pdf>

[17] ABOWD, J. M. et al. The 2020 Census Disclosure Avoidance System TopDown Algorithm. *Harvard Data Science Review*, Special Issue 2, 2022. Preprint: <https://arxiv.org/abs/2204.08986>

[18] PEOPLE'S REPUBLIC OF CHINA. Personal Information Protection Law (PIPL), adopted 20 August 2021, in force 1 November 2021, Articles 4, 51 and 73. English translation by DigiChina, Stanford University. <https://digichina.stanford.edu/work/translation-personal-information-protection-law-of-the-peoples-republic-of-china-effective-nov-1-2021/>

[19] STATE OF CALIFORNIA. California Consumer Privacy Act (CCPA), Civil Code § 1798.140, subdivisions (b), (m) and (v)(3). <https://california.public.law/codes/civil_code_section_1798.140>