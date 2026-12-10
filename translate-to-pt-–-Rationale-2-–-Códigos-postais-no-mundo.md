**Códigos postais no mundo: limites dos códigos postais clássicos e requisitos para os modernos**

<p class="subtitle">O DGGS-4N como solução que atende à demanda por códigos postais mais eficientes e multipropósito, em particular nos países em desenvolvimento.</p>

<p class="meta">Peter Krauss, AddressForAll. Tradução para o português do Brasil do original em inglês publicado na wiki do projeto DGGS-4N (<a href="https://github.com/AddressForAll/DGGS-4N/wiki/Rationale-2-%E2%80%90-Postal-Codes-Worldwide">github.com/AddressForAll/DGGS-4N/wiki</a>). A versão em inglês é a oficial.</p>

**Resumo**

Os códigos postais clássicos, em sua maioria concebidos entre as décadas de 1960 e 1980 para organizar a triagem de correspondências segundo o modelo do ZIP code norte-americano, atravessam uma crise simultânea de capacidade, de propósito, de transparência e de tecnologia. Este artigo sustenta que a crise é estrutural: as decisões de projeto que sustentaram o modelo clássico, como as hierarquias de faixas reservadas a partir de projeções demográficas e a autoridade central que atribui os códigos, passaram de vantagens a limitações. Em seguida, deduz sete requisitos que um código postal moderno e eficiente deveria atender: uso multipropósito, reúso da grade como sistema de informação, células de áreas iguais alinhadas à grade estatística oficial, células quadriláteras, domínio nacional, brevidade, e abertura com soberania nacional.

**Palavras-chave**: código postal; códigos postais clássicos; geocódigo; grade geográfica discreta; dados abertos; endereçamento universal.

# 1. O modelo clássico de código postal

Um **código postal** é um geocódigo incluído em um endereço postal com a finalidade de classificar logisticamente as correspondências [1] e de conferir alguma integridade à informação do endereço completo por extenso. Por ser um serviço de abrangência nacional que requer regulamentação, um sistema de códigos postais é necessariamente um sistema oficial do país, e cada país é soberano para escolher o sistema de geocódigos que adota.

<figure class="fig"><img src="img1.png" style="width:56%" alt="Ilustração postal"/><figcaption>Figura 0. O CEP brasileiro como exemplo de código postal.</figcaption></figure>

A maioria dos códigos postais em uso, que este artigo chama coletivamente de “códigos postais clássicos” (o ZIP code, o CEP do Brasil e seus equivalentes), foi introduzida entre as décadas de 1960 e 1980 e segue o modelo popularizado pelo *ZIP code* norte-americano (1963): uma sequência de 3 a 10 caracteres, geralmente dígitos, lida da esquerda para a direita como uma hierarquia de zonas postais, às vezes com dígitos finais que identificam logradouros ou zonas menores sem hierarquia [1]. Como modelo geral, os códigos postais típicos seguem a sintaxe **DD...D-DDD**, em que “D” é um dígito decimal ou alfanumérico, “...” representa dígitos adicionais conforme a convenção nacional e “-” é um separador opcional que facilita a leitura e a memorização.

Esse **modelo clássico de código postal** tem os propósitos e as decisões de projeto resumidos na Tabela 1.

<table class="t2col">
<thead><tr><th>Propósitos (requisitos)</th><th>Decisões gerais</th></tr></thead>
<tbody>
<tr><td><strong>f1. Garantir a integridade do endereço</strong>: o código postal carrega informação redundante, mas confirmatória, sobre o endereço postal escrito na forma &lt;nome da cidade, nome do logradouro, número da casa&gt;.</td><td><strong>d1. Identificar entidades geográficas do endereço</strong>, como municípios, zonas administrativas, logradouros, trechos de logradouro e faces de quadra: entidades mencionadas direta ou indiretamente no endereço completo. Justificativa: atender f1 de modo legível pelos carteiros (f3) e pelos cidadãos (f4).</td></tr>
<tr><td><strong>f2. Ser estável</strong>: permanecer inalterado por décadas ou, se necessário, mudar por extensão sem afetar os códigos existentes (por exemplo, acrescentando dígitos).</td><td><strong>d2. Formar uma hierarquia sintática</strong>, em que os prefixos já carregam alguma informação para o encaminhamento (f3) e para a confirmação do endereço (f1), isto é, já indicam alguma entidade geográfica (d1).</td></tr>
<tr><td><strong>f3. Apoiar o encaminhamento postal</strong>: nos centros de triagem, as correspondências são organizadas e agrupadas por código postal; graças à hierarquia, os prefixos identificam etapas da triagem.</td><td><strong>d3. Ser fácil de lembrar</strong> pelos cidadãos (f4), que devem memorizar o código da própria residência por anos (f2): um código curto (poucos dígitos) e/ou mnemônico (associado a nomes).</td></tr>
<tr><td><strong>f4. Apoiar os cidadãos em operações logísticas em geral</strong>: uso do código postal para descrever o endereço de uma entrega ou de um ponto de encontro.</td><td><strong>d4. Limitar a precisão</strong> das entidades identificadas, a fim de reduzir os custos de criação e manutenção, assegurar maior estabilidade (f2) e menor comprimento (d3).</td></tr>
</tbody>
</table>

<p class="caption">Tabela 1. Propósitos (f1, f2, ...) e decisões de projeto (d1, d2, ...) do modelo clássico. Observe-se que os números “f” e “d” não guardam relação entre si.</p>

Convém destacar também algumas decisões específicas típicas desse modelo:

- Ao código hierárquico (d2) é dada uma **ordenação lexicográfica**, dentro da qual se reservam *faixas* em que o código se comporta como um identificador serial.
- A **numeração predial** também é submetida, quando possível, à integridade (f1) e ao encaminhamento (f3), pela atribuição de códigos diferentes a diferentes faixas de numeração e/ou paridades (“lado par” e “lado ímpar” do logradouro).
- Em razão de f2, f4 e d3, o código postal passa a **fazer parte da cultura do país**: um elemento de linguagem para se referir a endereços e um elemento de cidadania, ao garantir que os cidadãos tenham um domicílio válido.

Países pequenos e estáveis, como os Países Baixos, atingem a precisão desejada com poucos caracteres (seis, nesse caso), identificando um trecho de logradouro. Países grandes e/ou demograficamente instáveis, como Estados Unidos, Canadá, Brasil ou Índia, precisam de mais dígitos e, ainda assim, não alcançam a mesma precisão em toda parte. O projeto inicial recorre então a uma decisão arriscada: **priorizar as áreas mais povoadas**. A hierarquia identifica com mais precisão as áreas de alta densidade e deixa sem identificação os detalhes das áreas de baixa densidade. Dada a vida útil esperada do código (f2), faz-se uma estimativa grosseira da distribuição futura da população, e as regiões mais densas são “premiadas” com *faixas* de código maiores. No Brasil, por exemplo, o projeto da década de 1970 reservou à Grande São Paulo uma faixa cem vezes maior que a de outras zonas do país; erros de estimativa de crescimento penalizaram depois regiões como o estado de Roraima e cidades médias que cresceram mais do que o previsto. Como a capacidade de um código é limitada, quando uns ganham, outros perdem.

<figure class="fig"><img src="img2.png" style="width:62%" alt="Picos de densidade populacional na Colômbia"/><figcaption>Figura 1. Picos de densidade populacional na Colômbia: a distribuição desigual que o projeto clássico tenta antecipar.</figcaption></figure>

Apesar desses problemas, nas primeiras décadas os objetivos dos códigos postais clássicos foram alcançados nos países que os implantaram plenamente. Ao longo do caminho, eles exibiram três **características culturais** que ainda podemos exigir dos futuros códigos postais:

1. **Todo cidadão** sabe que o código postal existe, como usá-lo, e memoriza os códigos e/ou prefixos mais importantes, como o da própria residência.
2. O código postal é um **padrão nacional de longo prazo**. Ele padroniza não apenas a maneira de escrever um endereço na correspondência, mas uma forma de **comunicação**: o modo como as pessoas e os agentes logísticos “falam” sobre endereços em geral.
3. Por ser um **bem cultural**, o código postal deve ser acessível a todos e, portanto, **livre** de royalties ou licenças.

Como mostra a Seção 2, a terceira característica é justamente a mais negligenciada.

# 2. Por que o modelo clássico está esgotado

O mundo mudou profundamente entre as décadas de 1960 e 2020. A carta em papel foi substituída pelo e-mail; as entregas passaram a depender muito mais de GPS, mapas digitais e software de roteirização do que de códigos postais; e as populações urbanas cresceram e se redistribuíram de maneiras que nenhuma projeção da década de 1970 antecipou. Essas mudanças dão origem a quatro crises sobrepostas: de capacidade, de propósito, de tecnologia e de transparência.

## 2.1 Crise de capacidade

Há mais pessoas e mais endereços, e cidades antes pouco povoadas tornaram-se densas. As projeções que orientaram a alocação de faixas não foram suficientemente precisas: sobram identificadores em zonas que não precisam deles e faltam códigos em zonas que cresceram além do esperado. A resposta histórica foi a *extensão de capacidade*, isto é, acrescentar dígitos ou mudar o alfabeto: o ZIP+4 nos Estados Unidos (1983), a passagem de cinco para oito dígitos no Brasil (1992), o CPA da Argentina (1998), o código de sete dígitos do Japão (1998) e as sucessivas reformas coreanas.

O esgotamento pode ser quantificado onde existe um cadastro completo de endereços. O CEP do Brasil, com oito dígitos decimais, tem capacidade nominal de 10⁸ = 100 milhões de códigos, inferior aos 106,8 milhões de endereços registrados no Censo de 2022 [2]: mesmo com eficiência perfeita, o formato não comporta a granularidade de endereço. A eficiência real é, além disso, muito inferior à nominal, porque uma hierarquia baseada em faixas (d2) impõe **reservas**. Se em cada um de *k* níveis hierárquicos apenas uma fração *u* das faixas reservadas chega a ser efetivamente usada, a fração útil do espaço de códigos é aproximadamente *u*ᵏ; com *u* = 0,5 e cinco níveis, apenas cerca de 3 % dos códigos possíveis são utilizados. Esse desperdício não é uma falha de implementação de um país específico: é consequência direta de alocar capacidade segundo estimativas demográficas, e se repete em qualquer código baseado em faixas.

Enquanto a lógica de faixas for mantida, a extensão apenas **adia** o esgotamento, porque as novas faixas voltam a ser alocadas segundo novas projeções. A trajetória coreana ilustra o custo desse ciclo: cada reforma obrigou toda a sociedade a reaprender o código, e a última teve de redefinir a própria unidade identificada [3].

## 2.2 Crise de propósito

Dos propósitos da Tabela 1, o único que permaneceu plenamente relevante é a **integridade** (f1). O **encaminhamento** (f3) migrou para sistemas de informação que operam sobre coordenadas: a triagem automatizada lê o endereço completo e o geocodifica. A decisão d4, limitar a precisão para reduzir custos, perdeu sua justificativa: quando o código é calculado algoritmicamente, o custo marginal de um dígito adicional de precisão é praticamente nulo.

Mesmo a integridade fica comprometida onde faltam números prediais ou nomes de logradouro, situação que afeta desde assentamentos informais em países em desenvolvimento até quase um quarto dos endereços de um país de renda média como o Brasil, onde 22,8 % dos endereços registrados no Censo de 2022 não têm número [4], [2], [5]. E onde o código não designa uma área, como nos Estados Unidos, ele não pode sequer ser reutilizado diretamente como unidade estatística [6]. Quando a posição geográfica do ponto de entrega passa a fazer parte do endereço, ela oferece integridade mais forte que o código clássico e pode torná-lo redundante.

Por fim, seria hoje inviável repetir o investimento de décadas que levou a população a adotar o código postal apenas para fins postais; o fracasso do CPA argentino em obter aceitação é eloquente [7]. O custo de implantação de um padrão amplamente adotado precisa ser **compartilhado com outros propósitos**, como fez a seu modo a reforma coreana de 2015 [3] (Seção 3.1).

## 2.3 Obsolescência tecnológica: identificadores e autoridade central

Nomes de logradouros e placas de veículos identificam seus objetos. O que têm em comum é que uma autoridade central é responsável por nomear o objeto: a câmara municipal nomeia os logradouros, o órgão de trânsito nomeia os veículos. Em contraste, nomear objetos como condomínios e empresas é livre; não requer autoridade central, apenas um registro centralizado ou federado que oficialize o nome.

Nomes, números de placa, códigos de barras e muitos outros elementos de comunicação e de registro formal são considerados *identificadores*. Do ponto de vista matemático e computacional, a definição é mais rigorosa. Para um dado conjunto de objetos, a atribuição dos respectivos [identificadores únicos](https://en.wikipedia.org/wiki/Unique_identifier) (IDs) deve estabelecer uma [relação injetiva](https://en.wikipedia.org/wiki/Injective_function) dos objetos para os IDs: objetos distintos devem receber identificadores distintos dentro do contexto em que são usados. IDs típicos são nomes, códigos, números de série ou números gerados aleatoriamente, desde que sua unicidade seja garantida. Em um [banco de dados relacional](https://en.wikipedia.org/wiki/Relational_database), uma coluna candidata a ID deve ser validada como chave única. Por razões de economia e desempenho, costumam-se preferir inteiros de 32, 64 ou 128 bits, e é comum a **representação dual**: inteiros dentro do banco de dados (*representação interna*) e nomes ou códigos alfanuméricos para a comunicação humana (*representação mnemônica*).

O mecanismo mais popular desde cerca de 1980 é o ID inteiro serial autoincrementado: para obter o ID de um novo objeto é preciso consultar a **autoridade central** encarregada do contador. A partir da década de 1990 popularizaram-se os identificadores de 128 bits gerados aleatoriamente, de forma **descentralizada**; o padrão UUID versão 4 [8] foi particularmente importante. Ao mesmo tempo, generalizou-se o uso de funções hash, sobretudo hashes criptográficos, que convertem deterministicamente nomes ou arquivos em números com probabilidade de colisão desprezível. Por fim, na década de 2010 popularizou-se um tipo especial de hash, o Geohash [9], que transforma latitude e longitude em um identificador cujo comprimento é proporcional à precisão desejada e que, ao contrário de um hash criptográfico, **não tem colisões**, pois é uma bijeção entre células da grade e códigos.

| Tipo de ID / exemplos | Autoridade central? | Requer metadados? | Representação interna |
|:------------------------|:--------------|:---------------------|:-------------|
| *Inteiro serial* / 1, 2, 3, 4 | sim | não | int32 ou int64 |
| *Abreviatura controlada* / FR-75, IN-MH, CM-LT | sim (ou federada) | sim (p. ex., nome) | texto |
| *Código aleatório* / 99, 2, 41, 25 | não | não | int64 ou int128 |
| *Hash criptográfico* / 959ef6db3501a2bc, ... | não | sim (p. ex., nome) | int64 ou int128 |
| *Hash geográfico* / 75c25, 75cm2txp6, ... | não | sim (p. ex., latitude e longitude) | cadeia de bits |

<p class="caption">Tabela 2. Tipos de identificador e sua dependência de uma autoridade central.</p>

A abreviatura controlada, exemplificada pela norma ISO 3166-2, lembra que abreviaturas são comumente adotadas, ao menos como prefixos, nos códigos postais. O serial hierárquico, uma hierarquia de autoincrementos ou “contadores de faixa”, é justamente o mecanismo do código postal clássico e herda as perdas de capacidade descritas na Seção 2.1. No hash geográfico, ao contrário, a hierarquia é **nativa**: cada célula filha é obtida por subdivisão regular da célula mãe, sem reservas nem perdas quando o objetivo é a cobertura territorial completa.

Existem, portanto, alternativas maduras aos mecanismos que exigem autoridade central. A pergunta *“por que continuar usando IDs que dependem de uma autoridade central?”* não tem boa resposta técnica, e os casos da Seção 2.4 sugerem que tampouco tem boa resposta institucional. São preferíveis as soluções descentralizadas ou semidescentralizadas, sobretudo as **federadas**, em que uma autoridade central apenas valida e/ou ajusta um código previamente escolhido por uma autoridade local (ou pelos próprios usuários).

O argumento de que soluções centralizadas podem ser compensadas por políticas de participação **não se aplica** à gestão de códigos postais: o próprio mecanismo tecnológico já limita a participação, e há forte pressão contra tais políticas, em razão do **monopólio lucrativo** criado para o agente centralizador, seja um operador postal nacional ou uma plataforma global, e do custo dos mecanismos de participação.

## 2.4 Crise de transparência

Endereços precisos são necessários a todos os cidadãos e a toda a cadeia de suprimentos. Quando um endereço é mal definido, cartas e encomendas deixam de ser entregues, causando prejuízos tanto aos remetentes quanto aos destinatários. A disponibilidade das informações de endereçamento em bases de dados abertas e atualizadas é, portanto, um recurso estratégico, como demonstra a relação benefício-custo de 31 para 1 observada na Dinamarca [10].

No entanto, onde o código só pode ser conhecido mediante consulta ao cadastro do operador, quem controla o cadastro controla o acesso. Reino Unido, Canadá e Alemanha ilustram o mesmo conflito sob três arranjos institucionais diferentes: um operador privatizado, um estatal e um privatizado sob regulação federal [11], [12], [13]. Com o surgimento de **tecnologias abertas e descentralizadas**, como o Geohash e o Open Location Code (OLC) [14], que não dependem de uma autoridade central para definir o geocódigo, os fundamentos desse modelo de negócio foram postos em xeque.

## 2.5 Diagnóstico: o esgotamento é estrutural

As quatro crises têm uma raiz comum. Cada decisão de projeto do modelo clássico foi uma solução razoável para as restrições tecnológicas de sua época e tornou-se um obstáculo nas condições atuais, independentemente do tamanho, da renda ou do modelo institucional do país. A Tabela 3 resume o diagnóstico.

| Decisão clássica | Por que falha hoje | O que a substitui |
|:----------------------|:---------------------------|:---------------------------|
| **c1.** Identificar entidades administrativas (logradouros, faces de quadra, agências postais) | As entidades mudam de nome e de limites; onde faltam nomes e números, não há o que identificar. | Identificar **zonas do espaço** (células), estáveis por definição. |
| **c2.** Hierarquia de faixas reservadas segundo projeções | As projeções erram; as reservas desperdiçam a maior parte da capacidade; reformas sucessivas. | Hierarquia **por subdivisão regular** da grade, sem reservas. |
| **c3.** Código curto e memorizável | Continua válido, mas é incompatível com d4 quando se exige precisão. | Brevidade obtida pela **extensão nacional** e por um alfabeto maior (Seção 3.6). |
| **c4.** Limitar a precisão para reduzir custo | O custo da precisão é nulo quando o código é calculado. | Precisão **variável**: o comprimento do código é proporcional à resolução. |
| **c5.** Autoridade central que atribui e vende o código | Cria monopólio, opacidade e exclusão dos não atendidos. | Código **computável** por qualquer pessoa; a autoridade apenas valida. |

<p class="caption">Tabela 3. Por que as decisões clássicas não funcionam mais.</p>

Segue-se que os códigos postais clássicos estão **esgotados**, porque sua capacidade não comporta a granularidade de endereço sem mudança de formato e as extensões apenas adiam o problema, e são **tecnologicamente obsoletos**, porque sua arquitetura de faixas e de autoridade central foi superada por identificadores hierárquicos computáveis. Remendos não resolvem nem a crise de propósito nem a de transparência, e não oferecem caminho para o endereçamento universal. É necessário um novo código, e a próxima seção expõe o que ele deve atender.

# 3. Requisitos para um código postal moderno

Governos de vários países estão considerando substituir ou complementar seus códigos clássicos por códigos de granularidade fina, enquanto outros estão implantando o endereçamento universal pela primeira vez.

<figure class="fig"><img src="img3.png" style="width:100%" alt="Resolução máxima exigida para um código postal"/><figcaption>Figura 2. Códigos postais de granularidade fina e a resolução necessária para ambientes urbanos (~3 m) e rurais (~15 m).</figcaption></figure>

Trata-se de uma decisão delicada: o sistema precisa permanecer estável por décadas, e uma escolha inadequada pode levar muito tempo para ser revertida. Os sete requisitos a seguir devem orientar a escolha. Eles se apoiam em um princípio de projeto: o código deve ser **gerado pela grade, não por um cadastro**. Um geocódigo baseado em grade é uma função das coordenadas. Dado um ponto, qualquer pessoa de posse de um algoritmo público obtém o código; dado o código, obtém-se a célula. O cadastro de endereços continua necessário, mas seu papel muda: ele não *gera* mais o código, e sim *valida* a associação entre endereço e célula. Essa inversão responde de uma só vez às crises da Seção 2: a capacidade deixa de depender de reservas; a integridade torna-se geométrica e independente de nomes de logradouro e de números prediais; a nomeação se descentraliza, de modo que um morador de um assentamento informal pode obter um código antes que a rua receba nome; e o código pode ser calculado off-line, sem consulta a um monopólio, seja público ou privado.

## 3.1 Uso multipropósito

Nos códigos clássicos, parte do investimento destinou-se a convencer cada cidadão a memorizar o código de sua residência. As gerações mais jovens, que não escrevem cartas, dificilmente se sentiriam motivadas a memorizar um novo código cheio de dígitos; o smartphone funciona como memória externa. Ainda assim, o hábito de memorizar o código postal produziu, em muitos países, externalidades positivas que foram além do correio: uma criança perdida que sabe o seu código consegue voltar para casa com a ajuda de um adulto; a defesa civil pode dirigir alertas de enchente a determinados prefixos; empresas usam prefixos para montar agrupamentos estatísticos de clientes. A reforma coreana de 2015 institucionalizou essa tendência ao definir o novo código a partir de zonas básicas usadas também para estatística, corpo de bombeiros, polícia, distritos escolares e eleições [3].

Ao mesmo tempo, com os mapas digitais e o GPS, passamos a usar localizações pontuais como referência: a porta de entrada, o ponto de entrega de encomendas, o local de encontro. Todos são pontos em um mapa, identificáveis por latitude e longitude, e o padrão Geo URI [15] oferece uma sintaxe simples e inequívoca para expressá-los: “geo:48.8584,2.2945”. Um código postal moderno e multipropósito se pareceria com um Geo URI **abreviado e discretizado**: um nome curto para uma porção do espaço, a serviço da integridade e de muitos outros propósitos.

O uso multipropósito é, antes de tudo, um **requisito econômico**. Como convencer uma comunidade a adotar um geocódigo é caro, o custo se dilui se o mesmo geocódigo servir a várias comunidades de usuários. O geocódigo ideal passa a fazer parte da cultura da nação: na linguagem, para expressar pontos e porções do território; e na visualização de dados, como as estatísticas nacionais ou a demarcação de terras. Três comunidades devem estar representadas em seu projeto:

- **Logística**: órgãos nacionais e representantes dos serviços postais e logísticos.
- **Administração territorial**: instituições responsáveis pelos limites administrativos, agrimensores, bases de dados fundiárias e registros de imóveis.
- **Ciência**: geografia econômica e estatística (censos), meio ambiente e outras análises científicas.

## 3.2 A grade como sistema de informação

O uso multipropósito também pode ser exigido computacionalmente. Talvez o requisito mais amplo de um sistema de grade geográfica seja seu **reúso como sistema de informação**. A norma ISO 19170-1 [16], consolidada em 2021, estabeleceu uma visão moderna de SIG em que a informação espacial é relacionada diretamente às células da grade: o *Discrete Global Grid System* (DGGS). Isso exige células de áreas iguais, refinadas segundo uma hierarquia de células filhas, mas não exige um sistema global. Uma especificação derivada menos ambiciosa substitui a cobertura global por uma cobertura nacional, resultando no que chamamos de *DGGS for Nations* (DGGS-4N).

> **Nota.** A norma ISO 19170-1 e a OGC API DGGS preferem o termo *zone* (zona) para a região identificada por um identificador de zona (*zone_id*), reservando *cell* (célula) para a sua geometria. Este artigo segue o uso das grades nacionais (INSPIRE, JIS X 0410, DIGIPIN) e de Geohash, S2 e H3, e emprega *célula* em todo o texto, como equivalente da *zone* do DGGS. Em uma hierarquia *quadtree* com aninhamento exato, como a adotada aqui, as duas noções coincidem, pois toda célula filha está inteiramente contida em sua célula mãe.

Em uma grade hierárquica, o identificador da célula mãe é prefixo dos de suas filhas, e as células mães agregam a informação de suas filhas. É possível então: (i) registrar informação nas menores células da hierarquia; (ii) compará-la estatisticamente, o que a igualdade de área permite; (iii) recuperá-la resumida nas células mães, na escala desejada; (iv) resumi-la em zonas de cobertura expressas como uma [quadtree](https://en.wikipedia.org/wiki/Quadtree) de células; e (v) fazer inferências por meio de [álgebra de mapas](https://en.wikipedia.org/wiki/Map_algebra). Como essas operações se reduzem a comparações de prefixos e a operações sobre cadeias de bits ordenadas por uma curva de preenchimento do espaço [17], esses sistemas são eficientes tanto em Big Data quanto em smartphones.

<figure class="fig"><img src="img4.png" style="width:100%" alt="A grade como sistema de informação"/><figcaption>Figura 3. As células como coleções de informação, e as células mães como sumarizadoras.</figcaption></figure>

Se o código postal for o próprio identificador da célula, todo endereço nasce indexado espacialmente, e o prefixo do código torna-se automaticamente uma unidade de agregação estatística. É essa coincidência que permite repartir o custo de implantação entre logística, cadastro e ciência. A China oferece o exemplo de maior escala dessa coincidência: o modelo GeoSOT [29], uma *quadtree* sobre latitude e longitude, tornou-se a base de suas normas nacionais de grade, e desde 2023 a norma nacional para endereços de entrega codifica cada local de entrega como uma célula da variante BeiDou dessa grade [30].

## 3.3 Igualdade de área e associação com a grade estatística oficial

Grades estatísticas nacionais não são novidade. O Japão padronizou suas quadrículas estatísticas em 1973, formalizadas em 1976 como JIS X 0410 e usadas desde então para publicar dados censitários por célula [18]. Os países europeus adotam o INSPIRE Tile System [19], e o Brasil formalizou sua Grade Estatística [20]. A característica-chave das grades mais recentes é a adoção de uma [projeção equivalente](https://en.wikipedia.org/wiki/Equal-area_projection) (de áreas iguais), que falta às grades baseadas diretamente em latitude e longitude, como a grade japonesa, o Geohash ou o OLC: suas células variam de área com a latitude. Se o código postal adotar a mesma projeção equivalente da grade estatística, seu propósito se amplia: além do uso postal, ele pode servir a aplicações estatísticas. O país investe uma única vez em padronização e colhe benefícios em todos os propósitos.

> **Nota.** O requisito é a igualdade de área, não uma projeção em particular. Cada país continua livre para adotar sua projeção equivalente oficial, como a [cônica de Albers](https://proj.org/en/stable/operations/projections/aea.html) no Brasil ou a projeção [azimutal de Lambert](https://proj.org/en/stable/operations/projections/laea.html) usada em toda a Europa no âmbito do INSPIRE, o que também preserva a continuidade com sua grade estatística e sua cartografia existentes. Alternativamente, um país pode adotar uma projeção equivalente global compartilhada, como a [IVEA](https://proj.org/en/stable/operations/projections/ivea.html), que coloca as grades nacionais em um plano comum e favorece a comparação transfronteiriça. Projeções conformes como a UTM continuam úteis para levantamentos e engenharia, mas não para uma grade multipropósito cujas zonas devem ter áreas iguais.

## 3.4 Células quadriláteras

Sistemas de grade geográfica como o INSPIRE e a ISO 19170-1 exigem uma tesselação regular, isto é, células que funcionem como ladrilhos, preenchendo o espaço sem mudar de forma ou de área. Isso só é geometricamente possível com [polígonos regulares](https://en.wikipedia.org/wiki/Euclidean_tilings_by_convex_regular_polygons) de três, quatro ou seis lados: triângulos, quadriláteros ou hexágonos.

O uso multipropósito, sobretudo em sistemas de informação, exige coberturas e uma associação inequívoca entre cada ponto do espaço e sua célula, em todos os níveis. Hexágonos não podem ser subdivididos exatamente em hexágonos menores: no sistema H3, por exemplo, as células filhas apenas aproximam a célula mãe [22]. Em consequência, a agregação hierárquica deixa de ser exata. Células quadriláteras, ao contrário, funcionam bem em coberturas, em uma hierarquia *quadtree*.

Ao considerar as aplicações postais e logísticas, bem como todo o espectro de aplicações relevantes para a gestão governamental, conforme examinado na avaliação da “forma da célula para as aplicações de uma grade nacional” no [**Rationale 1**](https://github.com/AddressForAll/DGGS-4N/wiki/Rationale-1-%E2%80%90-cell-shape-for-the-applications-of-a-national-grid#step-2-relevance-of-the-properties-and-score-per-application), a conclusão final, apresentada na seção “Step 2”, mostra preferência de 93 % pelas tesselações quadriláteras, de 62 % pelas triangulares e de 31 % pelas hexagonais.

Não é por acaso que as grades nacionais aqui mencionadas, INSPIRE, JIS X 0410, as grades chinesas GeoSOT e BeiDou [29], [30], DIGIPIN [23], GhanaPostGPS [24] e o novo código panamenho [25], são todas quadriláteras. A grade do código postal deve ser, portanto, **quadrilátera**, com hierarquia de refinamento 2 (uma *quadtree* com níveis intermediários retangulares).

## 3.5 Domínio nacional

Os poucos geocódigos postais de granularidade fina já oficiais ou em vias de sê-lo, como DIGIPIN, GhanaPostGPS e o código panamenho, evidenciam um ponto importante: o geocódigo deve aproveitar a extensão geográfica do país, cuja área é dezenas a milhares de vezes menor que a superfície da Terra. Geocódigos globais como Geohash, OLC, H3 e S2 não precisam ser descartados, mas devem ser **adaptados à extensão local**, como sugere o INSPIRE Tile System [19]. A cobertura nacional da Alemanha no INSPIRE e a da Índia no DIGIPIN, que usa seu próprio retângulo envolvente [23], são exemplos dessa adaptação.

<figure class="fig"><img src="img5.png" style="width:44%" alt="Alemanha na grade INSPIRE"/>&nbsp;&nbsp;<img src="img6.png" style="width:44%" alt="Índia no DIGIPIN"/><figcaption>Figura 4. Coberturas nacionais: a Alemanha no padrão INSPIRE (à esquerda) e a Índia no DIGIPIN (à direita).</figcaption></figure>

> **Nota.** A adaptação à extensão nacional envolve também a escolha da projeção, o que implica um compromisso. A projeção equivalente oficial de um país minimiza a distorção sobre seu próprio território e preserva a continuidade com sua grade estatística e sua cartografia existentes. Uma projeção compartilhada por vários países, ao contrário, coloca suas grades em um plano comum, de modo que as zonas dos dois lados de uma fronteira se alinham e as estatísticas transfronteiriças podem ser comparadas diretamente. Qualquer das escolhas preserva a interoperabilidade básica: como todo identificador de zona começa pelo identificador do país, zonas de grades nacionais diferentes nunca colidem e podem coexistir no mesmo banco de dados.

## 3.6 Brevidade

A brevidade (d3) continua sendo um requisito legítimo: o código postal também é linguagem. A extensão nacional é justamente o que a torna compatível com alta resolução. Em base 32, cada dígito carrega 5 bits, e o número de dígitos necessários para identificar células de área *a* em um domínio de área *A* é aproximadamente log₃₂(*A*/*a*). A Tabela 4 aplica essa relação a países de diferentes tamanhos.

| Domínio | Área aproximada | Célula urbana, 16 m² (4 × 4 m) | Célula rural, ~300 m² |
|:--------------------------|:-----------------------|:-----------------|:-------------|
| Global (superfície da Terra) | 510 milhões de km² | 9 dígitos | 9 dígitos |
| Canadá / Brasil | 10,0 / 8,5 milhões de km² | **8 dígitos** | 7 dígitos |
| Índia | 3,3 milhões de km² | **8 dígitos** | 7 dígitos |
| Colômbia / Nigéria | 1,1 / 0,9 milhão de km² | **8 dígitos** | 7 dígitos |
| Irlanda / Países Baixos | 70 / 42 mil km² | **7 dígitos** | 6 dígitos |
| Município de ~1500 km² | 1500 km² | **6 dígitos** + prefixo | 5 dígitos + prefixo |

<p class="caption">Tabela 4. Dígitos em base 32 necessários por domínio e resolução (estimativa de limite inferior, arredondada para cima; coberturas reais podem exigir uma margem adicional).</p>

Mesmo nos maiores países do mundo, um código nacional de oito caracteres basta para identificar uma célula de 4 × 4 m, comprimento igual ou menor que o de muitos códigos clássicos que identificam apenas um logradouro ou uma agência postal. Em países pequenos bastam sete caracteres, e com um prefixo municipal mnemônico o sufixo cai para cerca de seis. Nenhum sistema global consegue isso: a economia vem exclusivamente do domínio restrito. O alfabeto em base 32 deve excluir caracteres ambíguos (como “a”, “i”, “l” e “o”, excluídos do alfabeto do Geohash [9]) para reduzir erros de transcrição e evitar a formação acidental de palavras.

## 3.7 Abertura, soberania e transparência

O código postal é um bem cultural e deve ser **livre** de royalties. Isso exige mais do que uma licença permissiva: exige que **todo o algoritmo** (codificação, decodificação e qualquer resolução de nomes) seja publicado e reprodutível, de modo que ninguém precise do banco de dados do operador para conhecer um código. Geocódigos mistos, que combinam um topônimo com uma grade local, são particularmente propensos ao **problema da caixa-preta**: se a correspondência entre nomes e pontos de referência não for publicada, o código só pode ser resolvido pelo serviço do provedor. É o caso da versão curta dos Plus Codes, cujo Name Resolver não é público [26].

<figure class="fig"><img src="img7.png" style="width:52%" alt="Resolução de nomes na versão curta dos Plus Codes"/><figcaption>Figura 5. Resolução de nomes na versão curta dos Plus Codes: a etapa central é uma caixa-preta.</figcaption></figure>

Mesmo sistemas estatais e de uso gratuito podem deixar de atender a esse requisito. O novo código postal do Panamá, lançado em 2026, pode ser consultado gratuitamente em um portal oficial [25], mas sua especificação não foi publicada: a única descrição técnica disponível, uma grade hierárquica de quatro níveis ancorada em 10°N, 83,5°O, com alfabeto em base 30 e células finais de cerca de 3 m, resulta da engenharia reversa do próprio código do portal feita por um desenvolvedor independente [27]. Um código que só pode ser calculado de forma confiável pelo serviço oficial reproduz o problema da caixa-preta em escala nacional.

A soberania, por sua vez, exige que o país possa ajustar os parâmetros do sistema (projeção, extensão, alfabeto, prefixos) sem depender de terceiros. Normas internacionais como a ISO 19170 fornecem convenções de referência que facilitam a interoperabilidade, mas a adoção e a parametrização continuam sendo decisões nacionais. Um sistema nacional aberto atende a ambos os requisitos; um serviço global operado por uma empresa privada, como o adotado na Mongólia [28], não atende a nenhum.

> **Nota: a cultura de grade nos códigos postais.** Uma vez que um país adota uma grade como referência espacial oficial, a grade tende a tornar-se uma linguagem comum entre setores, e é isso, mais do que qualquer aplicação isolada, que reduz o custo das transições tecnológicas posteriores. A China ilustra esse ponto. O modelo GeoSOT [29], desenvolvido a partir de 2009 e tornado norma nacional em 2021, foi reutilizado, em sua variante BeiDou, pelo setor postal: a norma nacional de 2022 para endereços de entrega codifica cada ponto de entrega como uma célula da grade com altura ou andar, a fim de unificar os códigos de triagem incompatíveis das diferentes transportadoras, enquanto o código postal de seis dígitos continua em uso [30], [31]. Nenhuma das duas grades é de áreas iguais, de modo que nenhuma atende ao requisito da Seção 3.3. No entanto, dados já indexados por células podem depois ser traduzidos célula a célula, em vez de geocodificados novamente a partir de endereços em texto. A lição é que um país não precisa esperar um consenso global: uma grade nacional adotada cedo, ancorada em dados legados e vinculada a pelo menos um uso obrigatório, cria a cultura na qual a passagem para uma grade mais eficiente se torna uma tradução, e não uma ruptura.

# 4. Conclusão

O DGGS-4N parece uma boa solução, com seus geocódigos como substitutos do *código postal clássico* e seu arcabouço como infraestrutura de código postal, que atende à demanda por códigos postais mais eficientes e multipropósito, em particular nos países em desenvolvimento.

# Referências {.refs}

<div class="refs">

[1] POSTAL CODE. Wikipedia. <https://en.wikipedia.org/wiki/Postal_code>

[2] IBGE. Censo 2022: Brasil tem 106,8 milhões de endereços e 22,8% deles não têm número. Agência de Notícias do IBGE, 2024. <https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/40393-noticia-cnefe>

[3] POSTAL CODES IN SOUTH KOREA. Wikipedia. <https://en.wikipedia.org/wiki/Postal_codes_in_South_Korea>

[4] UNIVERSAL POSTAL UNION. Addressing the world: An address for everyone (livro branco). Berna: UPU, 2012. <https://www.upu.int/UPU/media/upu/publications/whitePaperAddressingTheWorldEn.pdf>

[5] TECHPOINT AFRICA. Nigeria sets October date for a digital postcode plan first proposed in 2009, 2026. <https://techpoint.africa/news/nigeria-digital-postcode-pilot/>

[6] U.S. CENSUS BUREAU. ZIP Code Tabulation Areas (ZCTAs). <https://www.census.gov/programs-surveys/geography/guidance/geo-areas/zctas.html>

[7] POSTAL CODES IN ARGENTINA. Wikipedia. <https://en.wikipedia.org/wiki/Postal_codes_in_Argentina>

[8] DAVIS, K.; PEABODY, B.; LEACH, P. RFC 9562: Universally Unique IDentifiers (UUIDs). IETF, 2024. <https://www.rfc-editor.org/rfc/rfc9562.html>

[9] GEOHASH. Wikipedia. <https://en.wikipedia.org/wiki/Geohash>

[10] OPEN DATA'S IMPACT (GovLab). Denmark's Open Address Data Set, 2016. <https://odimpact.org/case-denmarks-open-address-data-set.html>

[11] POST & PARCEL. MPs: selling off UK's postcode database with Royal Mail was "a mistake", 18 mar. 2014. <https://postandparcel.info/60440/news/mps-selling-off-uks-postcode-database-with-royal-mail-was-a-mistake/>

[12] CBC NEWS. Canada Post sues over postal-code data copyright, 2012. <https://www.cbc.ca/news/science/canada-post-sues-over-postal-code-data-copyright-1.1208723>

[13] GEOOBSERVER. PLZ-Postleitzahlen: eine neverending Story? Ein Aufruf!, 2 ago. 2024 (em alemão). <https://geoobserver.de/2024/08/02/plz-postleitzahlen-eine-neverending-story-ein-aufruf/>

[14] GOOGLE. Open Location Code: specification and implementations. <https://github.com/google/open-location-code>

[15] MAYRHOFER, A.; SPANRING, C. RFC 5870: A Uniform Resource Identifier for Geographic Locations ("geo" URI). IETF, 2010. <https://www.rfc-editor.org/rfc/rfc5870>

[16] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 19170-1:2021: Geographic information, Discrete Global Grid Systems specifications, Part 1. <https://www.iso.org/standard/32588.html>

[17] Z-ORDER CURVE (curva de Morton). Wikipedia. <https://en.wikipedia.org/wiki/Z-order_curve>

[18] STATISTICS BUREAU OF JAPAN. Grid Square Statistics: Historical Background (JIS X 0410). <https://www.stat.go.jp/english/data/mesh/04.html>

[19] INSPIRE. Data Specification on Geographical Grid Systems: Technical Guidelines. <https://inspire-mif.github.io/technical-guidelines/data/gg/dataspecification_gg.html>

[20] IBGE. IBGE explica: Grade Estatística. <https://educa.ibge.gov.br/professores/educa-recursos/20579-ibge-explica-grade-estatistica.html>

[21] Equal-area projection on the rhombic triacontahedron (RTEA). International Journal of Digital Earth, 2022. DOI: [10.1080/17538947.2022.2130459](https://doi.org/10.1080/17538947.2022.2130459)

[22] H3: Hexagonal Hierarchical Spatial Index. <https://h3geo.org/>

[23] INDIA POST. Digital Postal Index Number (DIGIPIN): National Level Addressing Grid, documento técnico. <https://www.indiapost.gov.in/documents/offerings/intiatives/DIGIPIN_Technical_document.pdf>

[24] GHANA POST GPS. Wikipedia. <https://en.wikipedia.org/wiki/Ghana_Post_GPS>

[25] CORREOS PANAMÁ. Panamá da un paso firme hacia la modernización con el nuevo sistema de códigos postales, 7 maio 2026 (em espanhol). <https://www.correospanama.gob.pa/panama-da-un-paso-firme-hacia-la-modernizacion-con-el-nuevo-sistema-de-codigos-postales/>

[26] Where is the algorithm or table that "resolves" the OLC short code? Stack Overflow. <https://stackoverflow.com/q/58489357/287948>

[27] KASS507. panama-postal: unofficial, reverse-engineered implementation of the Panamanian postal code algorithm (licença MIT). GitHub, 2026. <https://github.com/kass507/panama-postal>

[28] GIM INTERNATIONAL. Mongolian Postal Service adopts what3words as national addressing system, 2016. <https://www.gim-international.com/content/news/mongolian-post-adopts-what3words-as-national-addressing-system>

[29] CHENG, C.; TONG, X.; CHEN, B.; ZHAI, W. A subdivision method to unify the existing latitude and longitude grids. *ISPRS International Journal of Geo-Information*, v. 5, n. 9, 161, 2016. <https://www.mdpi.com/2220-9964/5/9/161>

[30] SAMR; SAC. GB/T 41832-2022: Universal delivery address coding rule (em chinês). <https://std.samr.gov.cn/gb/search/gbDetailed?id=EB58F4DA9027B2A2E05397BE0A0A7D33>

[31] STATE POST BUREAU OF CHINA. Reply to proposal no. 3654 of the 3rd session of the 14th National People's Congress, 2025 (em chinês). <https://www.spb.gov.cn/gjyzj/c200041/202510/745c2008e015403eb27fd9726f6bea07.shtml>

</div>