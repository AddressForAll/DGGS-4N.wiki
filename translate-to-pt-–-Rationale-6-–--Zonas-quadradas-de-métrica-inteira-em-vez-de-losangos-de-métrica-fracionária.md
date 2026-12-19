&nbsp; *Por que, na Opção 2 do DGGS-4N, são recomendadas zonas quadradas de área inteira, em potências exatas de dois metros quadrados, enquanto na Opção 1 as zonas rômbicas alinhadas às faces da IVEA são mantidas apenas como caminho de compatibilidade com DGGRSs globais.*

&nbsp; <small>Tradução para o português da versão oficial em inglês, publicada em [github.com/AddressForAll/DGGS-4N/wiki](https://github.com/AddressForAll/DGGS-4N/wiki/Rationale%C2%A06-%E2%80%90-Square-zones-with-integer-metrics-instead-of-rhombi-with-fractional-metrics)

## Resumo

&nbsp; <img width="800" alt="fig_options_pt" src="https://github.com/user-attachments/assets/528a59f6-6255-43ca-8cdf-8157506bf13a" /><br/><!--&nbsp; *Figura&nbsp;1. As duas opções de cobertura nacional do DGGS-4N sobre o mesmo plano IVEA: zonas rômbicas alinhadas às faces porém com  área fracionária (Opção&nbsp;1) e zonas quadradas de área inteira (Opção&nbsp;2).* -->

A escolha entre as duas opções é decidida pelas aplicações que uma grade nacional deve atender, e quase todas elas já trabalham com células quadradas em metros.

| Aplicação | O que já usa | Por que a Opção 2 a atende e a Opção 1 não |
|---|---|---|
| Observação da Terra e cubos de dados | Pixels quadrados em planos projetados: Sentinel-2 (UTM, 10/20/60 m), Landsat ARD (Albers, 30 m), MODIS (sinusoidal), EASE-Grid 2.0 e Equi7Grid (planos de área igual ou continentais), Brazil Data Cube (Albers do IBGE) | Zonas quadradas recebem e entregam pixels sem reamostragem; zonas rômbicas exigem reamostragem nos dois sentidos, misturando valores vizinhos |
| Análise de imagens e inteligência artificial | Núcleos de convolução, operadores morfológicos, medidas de textura e redes neurais convolucionais, todos definidos sobre reticulados ortogonais | Num reticulado rômbico, todo operador fica cisalhado em 30° no terreno e se torna anisotrópico |
| Estatística oficial | Grades estatísticas quadradas: censo de 2021 da UE na grade de 1 km² Grid_ETRS89-LAEA, grade do IBGE de 200 m a 500 km, quadrículas do Japão | Mesma forma de célula, e áreas que se convertem exatamente em km² |
| Cadastro e administração territorial | Coberturas interna e externa certificadas por aritmética intervalar, que opera sobre caixas alinhadas aos eixos | As zonas da Opção 2 são caixas do CRS projetado; na Opção 1, as caixas só existem em coordenadas oblíquas, que nenhum outro conjunto de dados usa |
| Códigos postais e geocódigos com efeito legal | Atribuição determinística de cada endereço a um único código | A quantização por potências de dois é exata em qualquer plataforma; com √3 e lados irracionais, duas implementações conformes podem divergir perto das bordas das zonas |
| Mapas, ladrilhamento e trabalho de campo | WMTS, Cloud Optimized GeoTIFF, medição ao longo de duas direções ortogonais | Um "quadrado de 32 m" pode ser conferido no terreno; um losango de 29,28 m de lado, não |

Sempre que a comunidade de observação da Terra precisou de uma grade de área igual ou de baixa distorção, escolheu pixels quadrados num plano projetado, que é o desenho da Opção 2. O próprio OGC reconhece essa geometria no rHEALPix. Além das aplicações, as zonas da Opção 2 são melhores quantizadores (de 15% a 73% menos zonas para o mesmo erro de posição), suas áreas são definidas pelo metro e não por um modelo da Terra, sua tabela de níveis vale em qualquer projeção de área igual, e elas sobrevivem a mudanças futuras de orientação ou de projeção sem quebrar séries históricas. As seções seguintes fundamentam cada afirmação.

## Propósito

O [DGGS-4N](https://git.AddressForAll.org/DGGS-4N) permite que cada país escolha entre duas coberturas nacionais sobre o mesmo plano IVEA. A Opção 1 toma zonas de uma hierarquia rômbica global, formada por pares de faces do icosaedro, com áreas nominais *A*<sub>R</sub> · 2<sup>−<i>d</i></sup>, onde *A*<sub>R</sub> é um décimo da área da esfera autálica. A Opção 2 toma quadrados e retângulos 1:2 alinhados aos eixos do plano, com áreas nominais de exatamente 2<sup><i>k</i></sup> m². As duas opções compartilham a hierarquia binária, o identificador de zona, o geocódigo e todas as operações, de modo que a escolha é estreita. Ainda assim, é ela que decide se uma grade nacional pode receber os dados que os países já têm, e se seus números ainda significarão a mesma coisa daqui a trinta anos.

À primeira vista, os argumentos a favor da Opção 2 parecem questão de gosto: quadrados são familiares e números redondos são agradáveis. Esta página mostra que cada um deles se apoia numa propriedade mensurável. O argumento é feito em quatro partes: a geometria da zona, o estatuto metrológico de sua área, a independência da convenção em relação à projeção que a realiza, e sua resiliência à evolução futura dessa projeção. As afirmações que são juízos, e não medidas, estão indicadas como tal.

## 1. Geometria: o losango é um quantizador pior que o quadrado

Uma zona da grade é uma célula de quantização. Toda posição registrada como identificador de zona é substituída pela zona, e o erro dessa substituição depende apenas da forma da zona, uma vez fixada sua área. A teoria da quantização por reticulados (Conway & Sloane, 1999) mede esse erro pelo segundo momento normalizado *G*, e a literatura sobre grades globais (Kimerling et al., 1999) usa a mesma família de medidas invariantes à escala. A tabela compara as quatro formas de zona do DGGS-4N com área igual *A*, calculadas no plano.

| Medida (área igual *A*) | Quadrado | Retângulo 1:2 | Losango 60°/120° | Paralelogramo rômbico 1:2 |
|---|---|---|---|---|
| Distância RMS ao centroide, em √*A* | 0,408 | 0,456 | 0,439 | 0,491 |
| Distância máxima ao centroide, em √*A* | 0,707 | 0,791 | 0,931 | 1,005 |
| Diâmetro (maior corda), em √*A* | 1,414 | 1,581 | 1,861 | 2,010 |
| Perímetro, em √*A* | 4,000 | 4,243 | 4,298 | 4,559 |
| Segundo momento normalizado *G* | 0,0833 | 0,104 | 0,0962 | 0,120 |
| Fator de anisotropia | 1 | 4 | 3 | 6,2 |

Lidos como custos, esses números não são pequenos. Para o mesmo erro RMS de posição, uma grade rômbica precisa de 15,5% mais zonas que uma grade quadrada, e para o mesmo erro máximo, que rege qualquer garantia do tipo "a posição verdadeira está dentro da zona", precisa de 73% mais zonas. O perímetro, que rege o número de zonas de borda nas coberturas interna e externa de um polígono, é 7,5% maior. A comparação entre os níveis ímpares, retângulo contra paralelogramo, dá o mesmo quadro. Nenhum nível da Opção 1 é isotrópico, enquanto um nível sim, um nível não, da Opção 2 o é.

O losango carrega ainda uma distorção própria que o quadrado não tem. As duas opções vivem no mesmo plano IVEA, de modo que ambas herdam sua distorção angular sobre o elipsoide, que num teste sobre o Equador continental atingiu deformação angular máxima *ω* entre 5,6° e 7,6°. Uma zona quadrada nesse plano é, portanto, um quadrilátero cujos ângulos se afastam de 90° por poucos graus. Uma zona rômbica se afasta de 90° por 30° por construção, antes de qualquer efeito da projeção. Na Opção 1, o erro de forma é dominado pela definição da zona, não pela projeção.

### Quais aplicações se beneficiam

A consequência prática é a compatibilidade com quase todos os dados em grade existentes. A observação da Terra é o caso mais claro. Os produtos Sentinel-2 são entregues em ladrilhos de 110 km nos planos UTM do Military Grid Reference System, com pixels quadrados de 10, 20 e 60 m. Os U.S. Landsat Analysis Ready Data são ladrilhados num plano Albers de área igual, com pixels quadrados de 30 m (USGS, 2018). Os produtos terrestres do MODIS usam pixels quadrados num plano sinusoidal. A EASE-Grid 2.0, grade de área igual do NSIDC para dados de micro-ondas passivas e umidade do solo, usa células quadradas de tamanhos aninhados em planos azimutais de Lambert e cilíndricos de área igual (Brodzik et al., 2012). A Equi7Grid, construída pela TU Wien para o Sentinel-1, divide a Terra em sete planos continentais e ladrilha cada um com pixels quadrados (Bauer-Marschallinger et al., 2014). O Brazil Data Cube processa imagens Sentinel-2, Landsat e CBERS no plano Albers oficial do IBGE. Sempre que a comunidade de observação da Terra precisou de uma grade de área igual ou de baixa distorção, escolheu pixels quadrados num plano projetado, muitas vezes um plano por continente, que é o desenho da Opção 2 e do encaixe global (Rationale 5).

Uma zona rômbica não pode receber esses pixels sem reamostragem, nos dois sentidos: na ingestão, do pixel quadrado para o losango, e na entrega, do losango de volta ao pixel quadrado esperado por todas as ferramentas a jusante. Cada reamostragem mistura os valores de pixels vizinhos e degrada a exatidão radiométrica e temática que os dados prontos para análise foram feitos para preservar. Zonas rômbicas podem ser armazenadas como matrizes ao longo de seus eixos oblíquos, mas no terreno toda operação matricial fica então cisalhada em 30°: núcleos de convolução, operadores morfológicos, medidas de textura e as redes neurais convolucionais hoje usadas na classificação de cobertura do solo pressupõem um reticulado ortogonal, e tornam-se anisotrópicos num reticulado rômbico.

O mesmo vale para a estatística oficial e a administração territorial. O censo de 2021 da UE foi divulgado na grade de 1 km² Grid_ETRS89-LAEA (Regulamento de Execução (UE) 2018/1799 da Comissão). O IBGE publica sua grade estatística em células quadradas de 200 m a 500 km no seu plano Albers. As estatísticas por quadrícula do Japão se refinam por subdivisão 2 × 2. A aritmética intervalar, que certifica a cobertura interna de uma parcela (Rationale 1, propriedade P7), opera nativamente sobre caixas, isto é, retângulos alinhados aos eixos. O ladrilhamento de mapas (WMTS, Cloud Optimized GeoTIFF) e a medição de uma zona em campo, com trena ou receptor GNSS ao longo de duas direções ortogonais, completam a lista. O Rationale 1 avaliou essas aplicações comparando com triângulos e hexágonos. O losango se comporta como o triângulo naquela avaliação: aninha exatamente, mas perde o alinhamento com raster, a subpavimentação intervalar e o legado cartográfico.

A própria comunidade DGGS não contesta isso. A DGGRS rHEALPix, listada no OGC 21-038r1, tem zonas quadradas num plano projetado de área igual, que é a geometria da Opção 2 com razão de refinamento 9 em vez de 2. No esquema ISEA3H do mesmo documento, os losangos raiz servem de andaime de indexação para zonas hexagonais e pentagonais, e não são oferecidos ao usuário como células de análise. A Opção 1 entregaria aos usuários nacionais, como zona final, uma forma que as grades globais usam principalmente como estrutura interna.

## 2. Áreas em potências de dois metros quadrados

### Ancoragem metrológica

Na Opção 2, a área de uma zona é uma grandeza definida em unidades do SI: uma zona de nível *L* tem exatamente 2<sup><i>k</i>₀−<i>L</i></sup> m², por definição, em todos os países. Na Opção 1, a área de uma zona é uma grandeza derivada, *A*<sub>R</sub> · 2<sup>−<i>d</i></sup>, onde *A*<sub>R</sub> = 51 006 562,172 km² decorre do raio autálico do elipsoide WGS 84. A zona da Opção 1 é, portanto, dimensionada por um modelo da Terra, enquanto a zona da Opção 2 é dimensionada por uma unidade. A diferença de magnitude entre elipsoides é desprezível (o GRS 80 altera *A*<sub>R</sub> em cerca de 560 m² em 51 milhões de km²), e não é essa a questão. A questão é a mesma que levou a revisão de 2019 do SI a definir todas as unidades por constantes fixas, e não por artefatos (BIPM, 2019): uma grandeza definida por uma unidade é estável por construção, enquanto uma grandeza derivada de um modelo só é estável enquanto o modelo o for.

### Aritmética exata e reprodutível

Potências de dois são representáveis exatamente em ponto flutuante binário (IEEE 754) e em aritmética inteira. Na Opção 2, quantizar uma coordenada projetada reduz-se a floor((*x* − *x*₀) / Δ*x*), com Δ*x* igual a uma potência de dois metros, o que é uma operação exata, um deslocamento de bits (`shift`, `x >> m`) sobre coordenadas inteiras, e dá o mesmo resultado em qualquer plataforma. Na Opção 1, a quantização passa por coordenadas oblíquas com fatores √3 e um lado de zona irracional, de modo que um ponto perto da borda de uma zona pode ser atribuído a zonas diferentes por duas implementações conformes que diferem apenas no arredondamento. Para um código postal ou qualquer geocódigo com efeito legal, em que o mesmo endereço deve receber o mesmo código, seja quem for que o calcule, isso é um defeito da especificação, não das implementações. O mesmo vale para as áreas: a área total de *n* zonas da Opção 2 é o inteiro exato *n* · 2<sup><i>k</i></sup> m², enquanto na Opção 1 é o produto arredondado de um inteiro por uma constante irracional.

As conversões para unidades usuais também são exatas. Uma zona de 2<sup>20</sup> m² mede exatamente 1,048576 km², de modo que uma densidade por zona se converte em densidade por km² por um fator racional exato. Na Opção 1, o fator correspondente é um número irracional que depende do elipsoide de referência adotado pela norma.

As densidades, os indicadores mais comuns calculados sobre uma grade, e longe de serem os únicos (estão na base das conversões entre grandezas [intensivas e extensivas](https://en.wikipedia.org/wiki/Intensive_and_extensive_properties) e entre [geo-campos e geo-objetos](https://www.researchgate.net/publication/2379029_Fields_and_Objects_Algebras_for_GIS_Operations), onipresentes na modelagem de dados orientada a grades), ganham da mesma forma. A densidade de uma zona de nível *L* é sua contagem *p* dividida por sua área, e na Opção 2 essa divisão é por uma potência de dois: em inteiros, é um deslocamento de *k* bits à direita (`p >> k`), e em ponto flutuante só altera o expoente, de modo que o resultado *p* · 2<sup>−<i>k</i></sup> é exato e idêntico em qualquer plataforma. De modo equivalente, a própria contagem inteira é a densidade em ponto fixo, com o nível como escala implícita, de modo que densidades de zonas do mesmo nível se comparam comparando inteiros, e a densidade de uma zona-mãe, (*p*₁ + *p*₂) · 2<sup>−(<i>k</i>+1)</sup>, é obtida sem nenhum arredondamento. Na Opção 1, toda densidade é um quociente por uma área irracional, arredondado uma vez em cada cálculo e possivelmente de modo diferente em cada implementação. Essas divisões se repetem milhões de vezes por indicador e em centenas de aplicações, de modo que a economia de processamento é real; o ganho em exatidão e reprodutibilidade importa ainda mais.

### Legibilidade

O argumento da legibilidade é real, mas secundário, e é apresentado aqui como juízo. Em todo nível quadrado da Opção 2, a partir do nível unitário, o lado da zona é um número inteiro de metros, 1, 2, 4, … 1 024 m. Abaixo do metro, a noção de zona geográfica perde o propósito, e um identificador de 64 bits praticamente se esgota perto desse nível, de modo que a faixa relevante é toda inteira. Em níveis comparáveis, os lados da Opção 1 são 29,28 m e 936,8 m. Uma zona que pode ser descrita como "um quadrado de 32 m" pode ser conferida no terreno, desenhada num croqui, explicada a um carteiro ou escrita num regulamento. Um losango de 29,28 m de lado com ângulos de 60° e 120° não pode. A pesquisa psicológica sobre cognição numérica mostra que números redondos funcionam como pontos de referência (Rosch, 1975). Potências de dois são redondas em binário, e não em decimal, mas a cultura digital já absorveu a aproximação 2<sup>10</sup> ≈ 10<sup>3</sup> por meio dos prefixos binários da IEC 80000-13 (kibi, mebi), de modo que um lado de 1 024 m se lê naturalmente como "cerca de um quilômetro".

Uma grade decimal não é alternativa. Uma hierarquia com razão de refinamento 2 não consegue manter tamanhos decimais além de um único nível: as grades do INSPIRE saltam de 1 km para 10 km, um fator de 100 em área. Potências de dois metros quadrados são a única forma de combinar razão de refinamento 2, aninhamento exato e ancoragem no metro em todos os níveis.

## 3. Uma convenção independente da projeção que a realiza

A tabela de níveis da Opção 2 (Anexo C1 do DGGS-4N) é uma convenção sobre áreas, não sobre uma projeção particular. Qualquer projeção de área igual sobre o mesmo elipsoide a realiza exatamente: uma zona de 2<sup>20</sup> m² desenhada no plano IVEA, no plano ETRS89-LAEA adotado pelo perfil DNGS-EU, ou no plano Albers que o IBGE já usa para sua grade estatística e que o Brazil Data Cube usa para seus cubos de imagens, contém exatamente a mesma área da Terra. As zonas de realizações diferentes não estão alinhadas entre si, mas suas medidas são comensuráveis, de modo que estatísticas expressas por zona podem ser comparadas, agregadas e convertidas entre elas sem os fatores irracionais da seção 2.

Isso importa para a adoção. Um país com infraestrutura madura de área igual, como o Brasil com seu plano Albers, pode adotar a família DNGS nesse plano sem descartar a base instalada de grades estatísticas, cubos de dados e software cadastral construída sobre ele, e permanecer metricamente interoperável com os países que adotarem a IVEA. Se migrar depois para a IVEA, sua tabela de níveis, seus identificadores e seus indicadores históricos continuam válidos. A Opção 1 não oferece esse caminho: seus tamanhos de zona só existem sobre o icosaedro, de modo que um país só pode aderir a ela abandonando seu próprio plano.

## 4. Resiliência à evolução da projeção

Projeções e suas implementações evoluem, e a história recente oferece vários exemplos. A IVEA só entrou no PROJ na versão 9.9.0 (PROJ, pull request #4817). O PROJ 9.7.0 substituiu o cálculo da latitude autálica nas suas projeções Albers, azimutal de Lambert, cilíndrica de área igual, Equal Earth, HEALPix e rHEALPix (pull request #4441), seguindo Karney (2023). Durante a preparação do DGGS-4N, a própria orientação do icosaedro foi alterada, da orientação ISEA convencional, que divide a Europa entre faces, para uma orientação escolhida para manter inteiras as massas de terra (Rationale 5). O DGGS-4N também prevê que a RTEA, baseada no triacontaedro rômbico, possa um dia substituir a IVEA.

Na Opção 1, cada uma dessas mudanças atinge as próprias zonas. Uma nova orientação desloca todas as zonas sobre a Terra. A substituição da IVEA pela RTEA muda a área raiz de *S*/10 para *S*/30, um fator 3, que não é potência de dois, de modo que nenhum nível da hierarquia antiga coincide em área com algum nível da nova: toda série histórica indexada por zona se quebraria de forma irreparável, e os identificadores, enraizados na numeração dos losangos globais, teriam de ser reemitidos. Na Opção 2, a tabela de níveis, a estrutura do identificador e todo indicador por zona são invariantes. Só a pegada das zonas sobre a Terra se desloca, e a conversão dos dados históricos é uma reamostragem entre zonas de área igual e de tamanho idêntico, que preserva os totais.

A geodésia faz a mesma distinção entre um sistema de referência e suas realizações: o International Terrestrial Reference System é uma definição, e seus sucessivos referenciais, entre eles o ITRF2014 e o ITRF2020, são realizações que melhoram sem mudar a definição. A Opção 2 coloca a definição da grade no metro, que não muda, e trata a projeção como sua realização atual. A Opção 1 coloca a definição na própria projeção, de modo que qualquer melhoria da projeção é uma redefinição da grade.

## Objeções previstas

**"Um losango é só um quadrado em coordenadas oblíquas."** Topologicamente, sim, e é por isso que a Opção 1 pode compartilhar o identificador e as operações da Opção 2. Metricamente, não: o erro de quantização, o erro de posição no pior caso, o perímetro e a reamostragem de dados raster são todos medidos no terreno, onde o losango está cisalhado em 30° (seção 1).

**"A Opção 2 não é um DGGS."** Não é, e o DGGS-4N o diz: a Opção 2 é um perfil DNGS que adota a terminologia do OGC 21-038r1 sem declarar conformidade com a ISO 19170-1. Sua geometria, zonas quadradas num plano de área igual, é porém a geometria do rHEALPix, que o OGC já reconhece. O alinhamento global entre os países da Opção 2 é dado pelo encaixe global (Rationale 5).

**"Quadrados no plano IVEA não são quadrados no elipsoide."** É verdade, e vale para toda zona de toda DGGRS baseada numa projeção poliédrica. Numa extensão nacional, a deformação angular do plano IVEA é de poucos graus; o losango acrescenta 30° a ela.

**"Potências de dois não são amigáveis para as pessoas."** Não são decimais, mas são exatas, mantêm lados inteiros em metros e são os únicos tamanhos compatíveis com razão de refinamento 2 e com o metro em todos os níveis (seção 2).

**"Então por que manter a Opção 1?"** Porque um país que valorize a pertença exata a uma hierarquia rômbica global acima das propriedades descritas aqui deve poder aderir. A Opção 1 é um caminho de compatibilidade; a Opção 2 é a opção recomendada.

## Conclusão

A Opção 2 não se apoia em preferência. Suas zonas são melhores quantizadores, de 15% a 73% conforme a medida de erro; recebem os pixels quadrados da observação da Terra e as células quadradas da estatística oficial sem reamostragem; suas áreas são definidas no SI, e não derivadas de um modelo da Terra, o que torna a quantização exata e reprodutível entre implementações; sua tabela de níveis é compartilhada por toda projeção de área igual, o que permite aos países adotar a grade no plano que já usam; e sobrevivem a qualquer mudança futura de orientação ou de projeção sem quebrar uma única série histórica. A Opção 1 compra a pertença exata a uma hierarquia global ao custo de todas essas cinco propriedades.

## Referências

- AddressForAll. Proposta DGGS-4N (DGGS for Nations). https://git.AddressForAll.org/DGGS-4N
- Bauer-Marschallinger, B.; Sabel, D.; Wagner, W. (2014). Optimisation of global grids for high-resolution remote sensing data. *Computers & Geosciences*, 72, 84–93.
- BIPM (2019). *The International System of Units (SI)*, 9th edition. Bureau International des Poids et Mesures.
- Brodzik, M. J.; Billingsley, B.; Haran, T.; Raup, B.; Savoie, M. H. (2012). EASE-Grid 2.0: Incremental but significant improvements for Earth-gridded data sets. *ISPRS International Journal of Geo-Information*, 1(1), 32–45. https://www.mdpi.com/2220-9964/1/1/32
- Câmara, G.; Freitas, U. M.; Casanova, M. A. (1995). Fields and objects algebras for GIS operations. *Simpósio Brasileiro de Geoprocessamento (SBG)*. https://www.researchgate.net/publication/2379029_Fields_and_Objects_Algebras_for_GIS_Operations
- Conway, J. H.; Sloane, N. J. A. (1999). *Sphere Packings, Lattices and Groups*, 3rd edition. Springer. Chapter 21, on quantizers.
- European Commission (2018). Commission Implementing Regulation (EU) 2018/1799 on the dissemination of selected topics of the 2021 population and housing census geocoded to a 1 km² grid.
- Gibb, R. G. (2016). The rHEALPix Discrete Global Grid System. *IOP Conference Series: Earth and Environmental Science*, 34, 012012.
- IBGE. Grades de referência estatística (Albers equal-area plane, SIRGAS 2000, square cells from 200 m to 500 km). https://www.ibge.gov.br/apps/quadrogeografico/pdf/35_Grades%20de%20Referencia%20Estatistica.pdf
- IEC 80000-13:2008. Quantities and units, Part 13: Information science and technology (binary prefixes).
- Karney, C. F. F. (2023). On auxiliary latitudes. *Survey Review*. arXiv:2212.05818.
- Kimerling, A. J.; Sahr, K.; White, D.; Song, L. (1999). Comparing geometrical properties of global grids. *Cartography and Geographic Information Science*, 26(4), 271–288.
- OGC 21-038r1. OGC API – Discrete Global Grid Systems – Part 1: Core.
- PROJ release notes, versions 9.7.0 and 9.9.0. https://github.com/OSGeo/PROJ/blob/master/NEWS.md
- Rosch, E. (1975). Cognitive reference points. *Cognitive Psychology*, 7(4), 532–547.
- USGS (2018). *U.S. Landsat Analysis Ready Data (ARD) Data Format Control Book*.
- Brazil Data Cube. BDC projection (Albers equal-area, IBGE parameters). https://brazil-data-cube.github.io/specifications/bdc-projection.html
- DGGS-4N, Rationale 1 (forma da zona) e Rationale 5 (encaixe global). https://git.AddressForAll.org/DGGS-4N/wiki
