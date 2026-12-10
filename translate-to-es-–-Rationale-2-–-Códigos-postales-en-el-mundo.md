**Códigos postales en el mundo: límites de los códigos postales clásicos y requisitos para los modernos**

<p class="subtitle">El DGGS-4N como solución que responde a la demanda de códigos postales más eficientes y multipropósito, en particular en los países en desarrollo.</p>

<p class="meta">Peter Krauss, AddressForAll. Traducción al español del original en inglés publicado en la wiki del proyecto DGGS-4N (<a href="https://github.com/AddressForAll/DGGS-4N/wiki/Rationale-2-%E2%80%90-Postal-Codes-Worldwide">github.com/AddressForAll/DGGS-4N/wiki</a>). La versión en inglés es la oficial.</p>

**Resumen**

Los códigos postales clásicos, diseñados en su mayoría entre las décadas de 1960 y 1980 para organizar la clasificación de la correspondencia según el modelo del ZIP code estadounidense, atraviesan una crisis simultánea de capacidad, de propósito, de transparencia y de tecnología. Este artículo sostiene que la crisis es estructural: las decisiones de diseño que sustentaron el modelo clásico, como las jerarquías de rangos reservados a partir de proyecciones demográficas y la autoridad central que asigna los códigos, han pasado de ser ventajas a ser limitaciones. A continuación, deduce siete requisitos que un código postal moderno y eficiente debería cumplir: uso multipropósito, reutilización de la grilla como sistema de información, celdas de igual área alineadas con la grilla estadística oficial, celdas cuadriláteras, dominio nacional, brevedad, y apertura con soberanía nacional.

**Palabras clave**: código postal; códigos postales clásicos; geocódigo; grilla geográfica discreta; datos abiertos; direccionamiento universal.

# 1. El modelo clásico de código postal

Un **código postal** es un geocódigo incluido en una dirección postal con el fin de clasificar logísticamente la correspondencia [1] y de conferir cierta integridad a la información de la dirección completa escrita. Por tratarse de un servicio de alcance nacional que requiere regulación, un sistema de códigos postales es necesariamente un sistema oficial del país, y cada país es soberano para elegir el sistema de geocódigos que adopta.

<figure class="fig"><img src="img1.png" style="width:56%" alt="Ilustración postal"/><figcaption>Figura 0. El CEP brasileño como ejemplo de código postal.</figcaption></figure>

La mayoría de los códigos postales en uso, que este artículo denomina colectivamente «códigos postales clásicos» (el ZIP code, el CEP de Brasil y sus equivalentes), se introdujeron entre las décadas de 1960 y 1980 y siguen el modelo popularizado por el *ZIP code* estadounidense (1963): una secuencia de 3 a 10 caracteres, generalmente dígitos, que se lee de izquierda a derecha como una jerarquía de zonas postales, a veces con dígitos finales que identifican calles o zonas menores sin jerarquía [1]. Como modelo general, los códigos postales típicos siguen la sintaxis **DD...D-DDD**, donde «D» es un dígito decimal o alfanumérico, «...» representa dígitos adicionales según la convención nacional y «-» es un separador opcional que facilita la lectura y la memorización.

Este **modelo clásico de código postal** tiene los propósitos y las decisiones de diseño resumidos en la Tabla 1.

<table class="t2col">
<thead><tr><th>Propósitos (requisitos)</th><th>Decisiones generales</th></tr></thead>
<tbody>
<tr><td><strong>f1. Garantizar la integridad de la dirección</strong>: el código postal transporta información redundante pero confirmatoria sobre la dirección postal escrita en la forma &lt;nombre de la ciudad, nombre de la calle, número de puerta&gt;.</td><td><strong>d1. Identificar entidades geográficas de la dirección</strong>, como municipios, zonas administrativas, calles, tramos de calle y frentes de manzana: entidades mencionadas directa o indirectamente en la dirección completa. Justificación: satisfacer f1 de un modo legible para los carteros (f3) y para los ciudadanos (f4).</td></tr>
<tr><td><strong>f2. Ser estable</strong>: permanecer inalterado durante décadas o, si fuera necesario, cambiar por extensión sin afectar a los códigos existentes (por ejemplo, añadiendo dígitos).</td><td><strong>d2. Formar una jerarquía sintáctica</strong>, en la que los prefijos ya transportan cierta información para el encaminamiento (f3) y para la confirmación de la dirección (f1), es decir, ya indican alguna entidad geográfica (d1).</td></tr>
<tr><td><strong>f3. Apoyar el encaminamiento postal</strong>: en los centros de clasificación, la correspondencia se organiza y agrupa por código postal; gracias a la jerarquía, los prefijos identifican etapas de clasificación.</td><td><strong>d3. Ser fácil de recordar</strong> para los ciudadanos (f4), que deben memorizar el código de su propio domicilio durante años (f2): un código corto (pocos dígitos) y/o mnemotécnico (asociado a nombres).</td></tr>
<tr><td><strong>f4. Apoyar a los ciudadanos en las operaciones logísticas en general</strong>: uso del código postal para describir la dirección de una entrega o de un punto de encuentro.</td><td><strong>d4. Limitar la precisión</strong> de las entidades identificadas, a fin de reducir los costos de creación y mantenimiento, asegurar mayor estabilidad (f2) y menor longitud (d3).</td></tr>
</tbody>
</table>

<p class="caption">Tabla 1. Propósitos (f1, f2, ...) y decisiones de diseño (d1, d2, ...) del modelo clásico. Obsérvese que los números «f» y «d» no están relacionados entre sí.</p>

Conviene señalar también algunas decisiones específicas típicas de este modelo:

- Al código jerárquico (d2) se le da un **orden lexicográfico**, dentro del cual se reservan *rangos* en los que el código se comporta como un identificador serial.
- La **numeración de puertas** también se somete, cuando es posible, a la integridad (f1) y al encaminamiento (f3), mediante la asignación de códigos distintos a distintos rangos de números y/o paridades («lado par» y «lado impar» de la calle).
- Debido a f2, f4 y d3, el código postal pasa a **formar parte de la cultura del país**: un elemento del lenguaje para referirse a las direcciones y un elemento de ciudadanía, al garantizar que los ciudadanos tengan un domicilio válido.

Los países pequeños y estables, como los Países Bajos, alcanzan la precisión deseada con pocos caracteres (seis, en ese caso), identificando un tramo de calle. Los países grandes y/o demográficamente inestables, como Estados Unidos, Canadá, Brasil o la India, necesitan más dígitos y aun así no logran la misma precisión en todas partes. El diseño inicial recurre entonces a una decisión arriesgada: **priorizar las zonas más pobladas**. La jerarquía identifica con mayor precisión las zonas de alta densidad y deja sin identificar los detalles de las zonas de baja densidad. Dada la vida útil esperada del código (f2), se hace una estimación aproximada de la distribución futura de la población, y las regiones más densas son «premiadas» con *rangos* de código más amplios. En Brasil, por ejemplo, el diseño de la década de 1970 reservó para el Gran São Paulo un rango cien veces mayor que para otras zonas del país; los errores en la estimación del crecimiento penalizaron después a regiones como el estado de Roraima y a ciudades medianas que crecieron más de lo previsto. Como la capacidad de un código es limitada, cuando unos ganan, otros pierden.

<figure class="fig"><img src="img2.png" style="width:62%" alt="Picos de densidad de población en Colombia"/><figcaption>Figura 1. Picos de densidad de población en Colombia: la distribución desigual que el diseño clásico intenta anticipar.</figcaption></figure>

Pese a estos problemas, durante las primeras décadas los objetivos de los códigos postales clásicos se cumplieron en los países que los implantaron plenamente. En el camino, mostraron tres **características culturales** que todavía podemos exigir a los futuros códigos postales:

1. **Todo ciudadano** sabe que el código postal existe, cómo usarlo, y memoriza los códigos y/o prefijos más importantes, como el de su propio domicilio.
2. El código postal es un **estándar nacional de largo plazo**. Normaliza no solo la manera de escribir una dirección en la correspondencia, sino una forma de **comunicación**: el modo en que las personas y los agentes logísticos «hablan» de direcciones en general.
3. Por ser un **bien cultural**, el código postal debe ser accesible a todos y, por lo tanto, **libre** de regalías o licencias.

Como muestra la Sección 2, la tercera característica es precisamente la más descuidada.

# 2. Por qué el modelo clásico está agotado

El mundo cambió profundamente entre las décadas de 1960 y 2020. La correspondencia en papel fue sustituida por el correo electrónico; las entregas pasaron a depender mucho más del GPS, de los mapas digitales y del software de ruteo que de los códigos postales; y las poblaciones urbanas crecieron y se redistribuyeron de maneras que ninguna proyección de la década de 1970 anticipó. Estos cambios dan origen a cuatro crisis superpuestas: de capacidad, de propósito, de tecnología y de transparencia.

## 2.1 Crisis de capacidad

Hay más personas y más direcciones, y ciudades antes poco pobladas se han vuelto densas. Las proyecciones que orientaron la asignación de rangos no fueron lo bastante precisas: sobran identificadores en zonas que no los necesitan y faltan códigos en zonas que crecieron más allá de lo esperado. La respuesta histórica fue la *extensión de capacidad*, es decir, añadir dígitos o cambiar el alfabeto: el ZIP+4 en Estados Unidos (1983), el paso de cinco a ocho dígitos en Brasil (1992), el CPA de Argentina (1998), el código de siete dígitos de Japón (1998) y las sucesivas reformas coreanas.

El agotamiento puede cuantificarse allí donde existe un registro completo de direcciones. El CEP de Brasil, con ocho dígitos decimales, tiene una capacidad nominal de 10⁸ = 100 millones de códigos, inferior a los 106,8 millones de direcciones registradas en el Censo de 2022 [2]: aun con una eficiencia perfecta, el formato no puede albergar una granularidad a nivel de dirección. La eficiencia real es, además, muy inferior a la nominal, porque una jerarquía basada en rangos (d2) impone **reservas**. Si en cada uno de *k* niveles jerárquicos solo se llega a usar efectivamente una fracción *u* de los rangos reservados, la fracción útil del espacio de códigos es aproximadamente *u*ᵏ; con *u* = 0,5 y cinco niveles, solo se utiliza alrededor del 3 % de los códigos posibles. Este desperdicio no es un defecto de implementación de un país en particular: es la consecuencia directa de asignar capacidad según estimaciones demográficas, y se repite en cualquier código basado en rangos.

Mientras se mantenga la lógica de los rangos, la extensión solo **pospone** el agotamiento, porque los nuevos rangos vuelven a asignarse según nuevas proyecciones. La trayectoria coreana ilustra el costo de este ciclo: cada reforma obligó a toda la sociedad a reaprender el código, y la última tuvo que redefinir la propia unidad identificada [3].

## 2.2 Crisis de propósito

De los propósitos de la Tabla 1, el único que ha mantenido plena vigencia es la **integridad** (f1). El **encaminamiento** (f3) se ha trasladado a sistemas de información que operan sobre coordenadas: la clasificación automatizada lee la dirección completa y la geocodifica. La decisión d4, limitar la precisión para reducir costos, ha perdido su justificación: cuando el código se calcula algorítmicamente, el costo marginal de un dígito adicional de precisión es prácticamente nulo.

Incluso la integridad se ve comprometida allí donde faltan números de puerta o nombres de calle, una situación que afecta desde los asentamientos informales de los países en desarrollo hasta casi una cuarta parte de las direcciones de un país de ingreso medio como Brasil, donde el 22,8 % de las direcciones registradas en el Censo de 2022 no tienen número de puerta [4], [2], [5]. Y donde el código no designa un área, como en Estados Unidos, ni siquiera puede reutilizarse directamente como unidad estadística [6]. Cuando la posición geográfica del punto de entrega pasa a formar parte de la dirección, ofrece una integridad más sólida que el código clásico y puede volverlo redundante.

Por último, hoy sería inviable repetir la inversión de décadas que llevó a la población a adoptar el código postal con fines exclusivamente postales; el fracaso del CPA argentino en obtener aceptación es elocuente [7]. El costo de implantación de un estándar ampliamente adoptado debe **compartirse con otros propósitos**, como hizo a su manera la reforma coreana de 2015 [3] (Sección 3.1).

## 2.3 Obsolescencia tecnológica: identificadores y autoridad central

Los nombres de calles y las placas de matrícula de los vehículos identifican sus objetos. Lo que tienen en común es que una autoridad central es responsable de nombrar el objeto: el concejo municipal nombra las calles y la autoridad de registro vehicular nombra los vehículos. En cambio, nombrar objetos como condominios y empresas es libre; no requiere una autoridad central, sino solo un registro centralizado o federado que oficialice el nombre.

Los nombres, los números de matrícula, los códigos de barras y muchos otros elementos de comunicación y de registro formal se consideran *identificadores*. Desde el punto de vista matemático y computacional, la definición es más rigurosa. Para un conjunto dado de objetos, la asignación de los respectivos [identificadores únicos](https://en.wikipedia.org/wiki/Unique_identifier) (ID) debe establecer una [relación inyectiva](https://en.wikipedia.org/wiki/Injective_function) de los objetos a los ID: objetos distintos deben recibir identificadores distintos dentro del contexto en que se usan. Los ID típicos son nombres, códigos, números de serie o números generados aleatoriamente, siempre que se garantice su unicidad. En una [base de datos relacional](https://en.wikipedia.org/wiki/Relational_database), una columna candidata a ID debe validarse como clave única. Por razones de economía y rendimiento, suelen preferirse enteros de 32, 64 o 128 bits, y es común la **representación dual**: enteros dentro de la base de datos (*representación interna*) y nombres o códigos alfanuméricos para la comunicación humana (*representación mnemotécnica*).

El mecanismo más popular desde aproximadamente 1980 ha sido el ID entero serial autoincrementado: para obtener el ID de un nuevo objeto hay que consultar a la **autoridad central** a cargo del contador. A partir de la década de 1990 se popularizaron los identificadores de 128 bits generados aleatoriamente, de manera **descentralizada**; el estándar UUID versión 4 [8] fue particularmente importante. Al mismo tiempo, se generalizó el uso de funciones hash, en especial los hash criptográficos, que convierten de forma determinista nombres o archivos en números con una probabilidad de colisión despreciable. Por último, en la década de 2010 se popularizó un tipo especial de hash, el Geohash [9], que convierte la latitud y la longitud en un identificador cuya longitud es proporcional a la precisión deseada y que, a diferencia de un hash criptográfico, **no tiene colisiones**, pues es una biyección entre celdas de la grilla y códigos.

| Tipo de ID / ejemplos | ¿Autoridad central? | ¿Requiere metadatos? | Representación interna |
|:------------------------|:--------------|:---------------------|:-------------|
| *Entero serial* / 1, 2, 3, 4 | sí | no | int32 o int64 |
| *Abreviatura controlada* / FR-75, IN-MH, CM-LT | sí (o federada) | sí (p. ej., nombre) | texto |
| *Código aleatorio* / 99, 2, 41, 25 | no | no | int64 o int128 |
| *Hash criptográfico* / 959ef6db3501a2bc, ... | no | sí (p. ej., nombre) | int64 o int128 |
| *Hash geográfico* / 75c25, 75cm2txp6, ... | no | sí (p. ej., latitud y longitud) | cadena de bits |

<p class="caption">Tabla 2. Tipos de identificador y su dependencia de una autoridad central.</p>

La abreviatura controlada, ejemplificada por la norma ISO 3166-2, recuerda que las abreviaturas se adoptan comúnmente, al menos como prefijos, en los códigos postales. El serial jerárquico, una jerarquía de autoincrementos o «contadores de rango», es precisamente el mecanismo del código postal clásico y hereda las pérdidas de capacidad descritas en la Sección 2.1. En el hash geográfico, en cambio, la jerarquía es **nativa**: cada celda hija se obtiene por subdivisión regular de la celda madre, sin reservas ni pérdidas cuando el objetivo es la cobertura territorial completa.

Existen, por lo tanto, alternativas maduras a los mecanismos que requieren una autoridad central. La pregunta *«¿por qué seguir usando ID que dependen de una autoridad central?»* no tiene una buena respuesta técnica, y los casos de la Sección 2.4 sugieren que tampoco la tiene institucional. Son preferibles las soluciones descentralizadas o semidescentralizadas, en especial las **federadas**, en las que una autoridad central se limita a validar y/o ajustar un código elegido previamente por una autoridad local (o por los propios usuarios).

El argumento de que las soluciones centralizadas pueden compensarse con políticas de participación **no se aplica** a la gestión de códigos postales: el propio mecanismo tecnológico ya limita la participación, y existe una fuerte presión contra tales políticas, debido al **monopolio lucrativo** creado para el agente centralizador, sea un operador postal nacional o una plataforma global, y al costo de los mecanismos de participación.

## 2.4 Crisis de transparencia

Las direcciones precisas son necesarias para todos los ciudadanos y para toda la cadena de suministro. Cuando una dirección está mal definida, las cartas y los paquetes no se entregan, lo que causa pérdidas tanto a los remitentes como a los destinatarios. La disponibilidad de la información de direcciones en bases de datos abiertas y actualizadas es, por lo tanto, un recurso estratégico, como demuestra la relación beneficio-costo de 31 a 1 observada en Dinamarca [10].

Sin embargo, allí donde el código solo puede conocerse consultando el registro del operador, quien controla el registro controla el acceso. El Reino Unido, Canadá y Alemania ilustran el mismo conflicto bajo tres arreglos institucionales distintos: un operador privatizado, uno estatal y uno privatizado bajo regulación federal [11], [12], [13]. Con la aparición de **tecnologías abiertas y descentralizadas**, como el Geohash y el Open Location Code (OLC) [14], que no dependen de una autoridad central para definir el geocódigo, los fundamentos de este modelo de negocio han sido puestos en entredicho.

## 2.5 Diagnóstico: el agotamiento es estructural

Las cuatro crisis tienen una raíz común. Cada decisión de diseño del modelo clásico fue una solución razonable a las restricciones tecnológicas de su época y se ha convertido en un obstáculo en las condiciones actuales, con independencia del tamaño, del ingreso o del modelo institucional del país. La Tabla 3 resume el diagnóstico.

| Decisión clásica | Por qué falla hoy | Qué la sustituye |
|:----------------------|:---------------------------|:---------------------------|
| **c1.** Identificar entidades administrativas (calles, frentes de manzana, oficinas de correos) | Las entidades cambian de nombre y de límites; donde faltan nombres y números, no hay nada que identificar. | Identificar **zonas del espacio** (celdas), estables por definición. |
| **c2.** Jerarquía de rangos reservados según proyecciones | Las proyecciones fallan; las reservas desperdician la mayor parte de la capacidad; reformas sucesivas. | Jerarquía **por subdivisión regular** de la grilla, sin reservas. |
| **c3.** Código corto y memorable | Sigue siendo válido, pero es incompatible con d4 cuando se requiere precisión. | Brevedad lograda mediante la **extensión nacional** y un alfabeto mayor (Sección 3.6). |
| **c4.** Limitar la precisión para reducir costos | El costo de la precisión es nulo cuando el código se calcula. | Precisión **variable**: la longitud del código es proporcional a la resolución. |
| **c5.** Autoridad central que asigna y vende el código | Crea monopolio, opacidad y exclusión de quienes no reciben servicio. | Código **computable** por cualquiera; la autoridad se limita a validar. |

<p class="caption">Tabla 3. Por qué las decisiones clásicas ya no funcionan.</p>

De ello se sigue que los códigos postales clásicos están **agotados**, porque su capacidad no puede albergar una granularidad a nivel de dirección sin un cambio de formato y las extensiones solo posponen el problema, y son **tecnológicamente obsoletos**, porque su arquitectura de rangos y de autoridad central ha sido superada por identificadores jerárquicos computables. Los parches no resuelven ni la crisis de propósito ni la de transparencia, y no ofrecen un camino hacia el direccionamiento universal. Se necesita un nuevo código, y la sección siguiente expone lo que debe satisfacer.

# 3. Requisitos para un código postal moderno

Los gobiernos de varios países están considerando sustituir o complementar sus códigos clásicos con códigos de grano fino, mientras que otros están implantando el direccionamiento universal por primera vez.

<figure class="fig"><img src="img3.png" style="width:100%" alt="Resolución máxima requerida para un código postal"/><figcaption>Figura 2. Códigos postales de grano fino y la resolución necesaria para entornos urbanos (~3 m) y rurales (~15 m).</figcaption></figure>

Se trata de una decisión delicada: el sistema debe mantenerse estable durante décadas, y una elección inadecuada puede tardar mucho en revertirse. Los siete requisitos que siguen deberían orientar la elección. Se apoyan en un principio de diseño: el código debe ser **generado por la grilla, no por un registro**. Un geocódigo basado en una grilla es una función de las coordenadas. Dado un punto, cualquiera que disponga de un algoritmo público obtiene el código; dado el código, se obtiene la celda. El registro de direcciones sigue siendo necesario, pero su papel cambia: ya no *genera* el código, sino que *valida* la asociación entre dirección y celda. Esta inversión responde de una vez a las crisis de la Sección 2: la capacidad ya no depende de reservas; la integridad se vuelve geométrica e independiente de los nombres de calle y de los números de puerta; la asignación de nombres se descentraliza, de modo que un residente de un asentamiento informal puede obtener un código antes de que se dé nombre a la calle; y el código puede calcularse sin conexión, sin consultar a un monopolio, sea público o privado.

## 3.1 Uso multipropósito

En los códigos clásicos, parte de la inversión se destinó a persuadir a cada ciudadano de memorizar el código de su domicilio. Las generaciones más jóvenes, que no escriben cartas, difícilmente estarían motivadas a memorizar un nuevo código lleno de dígitos; el teléfono inteligente actúa como memoria externa. Aun así, el hábito de memorizar el código postal produjo, en muchos países, externalidades positivas que fueron más allá del correo: un niño perdido que conoce su código puede volver a casa con la ayuda de un adulto; la defensa civil puede dirigir alertas de inundación a determinados prefijos; las empresas usan prefijos para construir agrupaciones estadísticas de clientes. La reforma coreana de 2015 institucionalizó esta tendencia al definir el nuevo código a partir de zonas básicas utilizadas también para estadística, bomberos, policía, distritos escolares y elecciones [3].

Al mismo tiempo, con los mapas digitales y el GPS, hemos pasado a usar ubicaciones puntuales como referencias: la puerta de entrada, el punto de entrega de paquetes, el lugar de encuentro. Todos son puntos en un mapa, identificables por latitud y longitud, y el estándar Geo URI [15] ofrece una sintaxis simple e inequívoca para expresarlos: «geo:48.8584,2.2945». Un código postal moderno y multipropósito se parecería a un Geo URI **abreviado y discretizado**: un nombre corto para una porción del espacio, al servicio de la integridad y de muchos otros propósitos.

El uso multipropósito es, ante todo, un **requisito económico**. Como persuadir a una comunidad de adoptar un geocódigo es costoso, el costo se diluye si el mismo geocódigo sirve a varias comunidades de usuarios. El geocódigo ideal pasa a formar parte de la cultura de la nación: en el lenguaje, para expresar puntos y porciones del territorio; y en la visualización de datos, como las estadísticas nacionales o la demarcación de tierras. Tres comunidades deberían estar representadas en su diseño:

- **Logística**: organismos nacionales y representantes de los servicios postales y logísticos.
- **Administración de tierras**: instituciones responsables de los límites administrativos, agrimensores, bases de datos territoriales y registros de la propiedad.
- **Ciencia**: geografía económica y estadística (censos), medio ambiente y otros análisis científicos.

## 3.2 La grilla como sistema de información

El uso multipropósito también puede exigirse computacionalmente. Quizá el requisito más amplio de un sistema de grilla geográfica sea su **reutilización como sistema de información**. La norma ISO 19170-1 [16], consolidada en 2021, estableció una visión moderna de los SIG en la que la información espacial se relaciona directamente con las celdas de la grilla: el *Discrete Global Grid System* (DGGS). Esto exige celdas de igual área, refinadas según una jerarquía de celdas hijas, pero no exige un sistema global. Una especificación derivada menos ambiciosa sustituye la cobertura global por una cobertura nacional, lo que da lugar a lo que denominamos *DGGS for Nations* (DGGS-4N).

> **Nota.** La norma ISO 19170-1 y la OGC API DGGS prefieren el término *zone* (zona) para la región identificada por un identificador de zona (*zone_id*), y reservan *cell* (celda) para su geometría. Este artículo sigue el uso de las grillas nacionales (INSPIRE, JIS X 0410, DIGIPIN) y de Geohash, S2 y H3, y emplea *celda* en todo el texto, como equivalente de la *zone* del DGGS. En una jerarquía *quadtree* con anidamiento exacto, como la adoptada aquí, ambas nociones coinciden, ya que toda celda hija está enteramente contenida en su celda madre.

En una grilla jerárquica, el identificador de la celda madre es prefijo de los de sus hijas, y las celdas madre agregan la información de sus hijas. Es posible entonces: (i) registrar información en las celdas más pequeñas de la jerarquía; (ii) compararla estadísticamente, lo que la igualdad de área permite; (iii) recuperarla resumida en las celdas madre, a la escala deseada; (iv) resumirla en zonas de cobertura expresadas como un [quadtree](https://en.wikipedia.org/wiki/Quadtree) de celdas; y (v) realizar inferencias mediante [álgebra de mapas](https://en.wikipedia.org/wiki/Map_algebra). Como estas operaciones se reducen a comparaciones de prefijos y a operaciones sobre cadenas de bits ordenadas por una curva de relleno del espacio [17], estos sistemas son eficientes tanto en Big Data como en los teléfonos inteligentes.

<figure class="fig"><img src="img4.png" style="width:100%" alt="La grilla como sistema de información"/><figcaption>Figura 3. Las celdas como colecciones de información, y las celdas madre como resumidoras.</figcaption></figure>

Si el código postal es el propio identificador de la celda, toda dirección queda indexada espacialmente desde su nacimiento, y el prefijo del código se convierte automáticamente en una unidad de agregación estadística. Es esta coincidencia la que permite compartir el costo de implantación entre la logística, el catastro y la ciencia. China ofrece el ejemplo de mayor escala de esta coincidencia: el modelo GeoSOT [29], un *quadtree* sobre latitud y longitud, se convirtió en la base de sus normas nacionales de grilla, y desde 2023 la norma nacional para direcciones de entrega codifica cada lugar de entrega como una celda de la variante BeiDou de esa grilla [30].

## 3.3 Igualdad de área y asociación con la grilla estadística oficial

Las grillas estadísticas nacionales no son una novedad. Japón normalizó sus cuadrículas estadísticas en 1973, formalizadas en 1976 como JIS X 0410 y utilizadas desde entonces para publicar datos censales por celda [18]. Los países europeos adoptan el INSPIRE Tile System [19], y Brasil formalizó su Grade Estatística (grilla estadística) [20]. El rasgo clave de las grillas más recientes es la adopción de una [proyección equivalente](https://en.wikipedia.org/wiki/Equal-area_projection) (de igual área), de la que carecen las grillas basadas directamente en latitud y longitud, como la grilla japonesa, el Geohash o el OLC: sus celdas varían de área con la latitud. Si el código postal adopta la misma proyección equivalente que la grilla estadística, su propósito se amplía: además del uso postal, puede servir a aplicaciones estadísticas. El país invierte una sola vez en normalización y obtiene beneficios en todos los propósitos.

> **Nota.** El requisito es la igualdad de área, no una proyección en particular. Cada país sigue siendo libre de adoptar su proyección equivalente oficial, como la [cónica de Albers](https://proj.org/en/stable/operations/projections/aea.html) en Brasil o la proyección [azimutal de Lambert](https://proj.org/en/stable/operations/projections/laea.html) utilizada en toda Europa en el marco de INSPIRE, lo que además preserva la continuidad con su grilla estadística y su cartografía existentes. Alternativamente, un país puede adoptar una proyección equivalente global compartida, como [IVEA](https://proj.org/en/stable/operations/projections/ivea.html), que sitúa las grillas nacionales en un plano común y favorece la comparación transfronteriza. Las proyecciones conformes como la UTM siguen siendo útiles para la topografía y la ingeniería, pero no para una grilla multipropósito cuyas zonas deben tener igual área.

## 3.4 Celdas cuadriláteras

Los sistemas de grilla geográfica como INSPIRE e ISO 19170-1 exigen una teselación regular, es decir, celdas que actúen como baldosas, llenando el espacio sin cambiar de forma ni de área. Esto solo es geométricamente posible con [polígonos regulares](https://en.wikipedia.org/wiki/Euclidean_tilings_by_convex_regular_polygons) de tres, cuatro o seis lados: triángulos, cuadriláteros o hexágonos.

El uso multipropósito, en especial en los sistemas de información, exige coberturas y una asociación inequívoca entre cada punto del espacio y su celda, en todos los niveles. Los hexágonos no pueden subdividirse exactamente en hexágonos más pequeños: en el sistema H3, por ejemplo, las celdas hijas solo se aproximan a la celda madre [22]. En consecuencia, la agregación jerárquica deja de ser exacta. Las celdas cuadriláteras, en cambio, funcionan bien en coberturas, en una jerarquía *quadtree*.

Al considerar las aplicaciones postales y logísticas, así como todo el espectro de aplicaciones relevantes para la gestión gubernamental, tal como se examina en la evaluación de la «forma de la celda para las aplicaciones de una grilla nacional» en el [**Rationale 1**](https://github.com/AddressForAll/DGGS-4N/wiki/Rationale-1-%E2%80%90-cell-shape-for-the-applications-of-a-national-grid#step-2-relevance-of-the-properties-and-score-per-application), la conclusión final, presentada en la sección «Step 2», muestra una preferencia del 93 % por las teselaciones cuadriláteras, del 62 % por las triangulares y del 31 % por las hexagonales.

No es casualidad que las grillas nacionales aquí mencionadas, INSPIRE, JIS X 0410, las grillas chinas GeoSOT y BeiDou [29], [30], DIGIPIN [23], GhanaPostGPS [24] y el nuevo código panameño [25], sean todas cuadriláteras. La grilla del código postal debe ser, por lo tanto, **cuadrilátera**, con una jerarquía de refinamiento 2 (un *quadtree* con niveles intermedios rectangulares).

## 3.5 Dominio nacional

Los pocos geocódigos postales de grano fino ya oficiales o en vías de serlo, como DIGIPIN, GhanaPostGPS y el código panameño, ponen de relieve un punto importante: el geocódigo debe aprovechar la extensión geográfica del país, cuya área es decenas a miles de veces menor que la superficie de la Tierra. Los geocódigos globales como Geohash, OLC, H3 y S2 no necesitan descartarse, pero deberían **adaptarse a la extensión local**, como sugiere el INSPIRE Tile System [19]. La cobertura nacional de Alemania en INSPIRE y la de la India en DIGIPIN, que utiliza su propio rectángulo envolvente [23], son ejemplos de esta adaptación.

<figure class="fig"><img src="img5.png" style="width:44%" alt="Alemania en la grilla INSPIRE"/>&nbsp;&nbsp;<img src="img6.png" style="width:44%" alt="La India en DIGIPIN"/><figcaption>Figura 4. Coberturas nacionales: Alemania en la norma INSPIRE (izquierda) y la India en DIGIPIN (derecha).</figcaption></figure>

> **Nota.** La adaptación a la extensión nacional implica también la elección de la proyección, lo que supone un compromiso. La proyección equivalente oficial de un país minimiza la distorsión sobre su propio territorio y preserva la continuidad con su grilla estadística y su cartografía existentes. Una proyección compartida por varios países, en cambio, sitúa sus grillas en un plano común, de modo que las zonas a ambos lados de una frontera se alinean y las estadísticas transfronterizas pueden compararse directamente. Cualquiera de las dos opciones preserva la interoperabilidad básica: como todo identificador de zona comienza con el identificador del país, las zonas de grillas nacionales distintas nunca colisionan y pueden coexistir en la misma base de datos.

## 3.6 Brevedad

La brevedad (d3) sigue siendo un requisito legítimo: el código postal también es lenguaje. La extensión nacional es precisamente lo que la hace compatible con una alta resolución. En base 32, cada dígito transporta 5 bits, y el número de dígitos necesarios para identificar celdas de área *a* en un dominio de área *A* es aproximadamente log₃₂(*A*/*a*). La Tabla 4 aplica esta relación a países de distintos tamaños.

| Dominio | Área aproximada | Celda urbana, 16 m² (4 × 4 m) | Celda rural, ~300 m² |
|:--------------------------|:-----------------------|:-----------------|:-------------|
| Global (superficie de la Tierra) | 510 millones de km² | 9 dígitos | 9 dígitos |
| Canadá / Brasil | 10,0 / 8,5 millones de km² | **8 dígitos** | 7 dígitos |
| India | 3,3 millones de km² | **8 dígitos** | 7 dígitos |
| Colombia / Nigeria | 1,1 / 0,9 millones de km² | **8 dígitos** | 7 dígitos |
| Irlanda / Países Bajos | 70 / 42 mil km² | **7 dígitos** | 6 dígitos |
| Municipio de ~1500 km² | 1500 km² | **6 dígitos** + prefijo | 5 dígitos + prefijo |

<p class="caption">Tabla 4. Dígitos en base 32 necesarios según el dominio y la resolución (estimación de cota inferior, redondeada hacia arriba; las coberturas reales pueden requerir un margen adicional).</p>

Incluso en los países más grandes del mundo, un código nacional de ocho caracteres basta para identificar una celda de 4 × 4 m, una longitud igual o menor que la de muchos códigos clásicos que solo identifican una calle o una oficina de correos. En los países pequeños bastan siete caracteres, y con un prefijo municipal mnemotécnico el sufijo se reduce a unos seis. Ningún sistema global logra esto: el ahorro proviene únicamente del dominio restringido. El alfabeto en base 32 debería excluir los caracteres ambiguos (como «a», «i», «l» y «o», excluidos del alfabeto del Geohash [9]) para reducir los errores de transcripción y evitar la formación accidental de palabras.

## 3.7 Apertura, soberanía y transparencia

El código postal es un bien cultural y debe estar **libre** de regalías. Esto exige algo más que una licencia permisiva: exige que **todo el algoritmo** (codificación, decodificación y cualquier resolución de nombres) se publique y sea reproducible, de modo que nadie necesite la base de datos del operador para conocer un código. Los geocódigos mixtos, que combinan un topónimo con una grilla local, son particularmente propensos al **problema de la caja negra**: si no se publica la correspondencia entre los nombres y los puntos de referencia, el código solo puede resolverse mediante el servicio del proveedor. Es el caso de la versión corta de los Plus Codes, cuyo Name Resolver no es público [26].

<figure class="fig"><img src="img7.png" style="width:52%" alt="Resolución de nombres en la versión corta de los Plus Codes"/><figcaption>Figura 5. Resolución de nombres en la versión corta de los Plus Codes: el paso central es una caja negra.</figcaption></figure>

Incluso los sistemas estatales y de uso gratuito pueden incumplir este requisito. El nuevo código postal de Panamá, lanzado en 2026, puede consultarse gratuitamente en un portal oficial [25], pero su especificación no ha sido publicada: la única descripción técnica disponible, una grilla jerárquica de cuatro niveles anclada en 10°N, 83,5°O, con un alfabeto en base 30 y celdas finales de unos 3 m, proviene de la ingeniería inversa del propio código del portal realizada por un desarrollador independiente [27]. Un código que solo puede calcularse de forma fiable mediante el servicio oficial reproduce el problema de la caja negra a escala nacional.

La soberanía, a su vez, exige que el país pueda ajustar los parámetros del sistema (proyección, extensión, alfabeto, prefijos) sin depender de terceros. Las normas internacionales como la ISO 19170 proporcionan convenciones de referencia que facilitan la interoperabilidad, pero la adopción y la parametrización siguen siendo decisiones nacionales. Un sistema nacional abierto cumple ambos requisitos; un servicio global operado por una empresa privada, como el adoptado en Mongolia [28], no cumple ninguno.

> **Nota: la cultura de la grilla en los códigos postales.** Una vez que un país adopta una grilla como referencia espacial oficial, la grilla tiende a convertirse en un lenguaje compartido entre sectores, y es esto, más que cualquier aplicación aislada, lo que reduce el costo de las transiciones tecnológicas posteriores. China ilustra este punto. El modelo GeoSOT [29], desarrollado a partir de 2009 y convertido en norma nacional en 2021, fue reutilizado, en su variante BeiDou, por el sector postal: la norma nacional de 2022 para direcciones de entrega codifica cada punto de entrega como una celda de la grilla con altura o piso, a fin de unificar los códigos de clasificación incompatibles de las distintas empresas de mensajería, mientras el código postal de seis dígitos sigue en uso [30], [31]. Ninguna de las dos grillas es de igual área, por lo que ninguna cumple el requisito de la Sección 3.3. Sin embargo, los datos ya indexados por celdas pueden traducirse después celda a celda, en lugar de volver a geocodificarse a partir de direcciones en texto. La lección es que un país no necesita esperar un consenso global: una grilla nacional adoptada tempranamente, anclada en datos heredados y vinculada al menos a un uso obligatorio, crea la cultura en la que el paso a una grilla más eficiente se convierte en una traducción y no en una ruptura.

# 4. Conclusión

El DGGS-4N parece una buena solución, con sus geocódigos como sustitutos del *código postal clásico* y su marco como infraestructura de código postal, que responde a la demanda de códigos postales más eficientes y multipropósito, en particular en los países en desarrollo.

# Referencias {.refs}

<div class="refs">

[1] POSTAL CODE. Wikipedia. <https://en.wikipedia.org/wiki/Postal_code>

[2] IBGE. Censo 2022: Brasil tem 106,8 milhões de endereços e 22,8% deles não têm número. Agência de Notícias do IBGE, 2024 (en portugués). <https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/40393-noticia-cnefe>

[3] POSTAL CODES IN SOUTH KOREA. Wikipedia. <https://en.wikipedia.org/wiki/Postal_codes_in_South_Korea>

[4] UNIVERSAL POSTAL UNION. Addressing the world: An address for everyone (libro blanco). Berna: UPU, 2012. <https://www.upu.int/UPU/media/upu/publications/whitePaperAddressingTheWorldEn.pdf>

[5] TECHPOINT AFRICA. Nigeria sets October date for a digital postcode plan first proposed in 2009, 2026. <https://techpoint.africa/news/nigeria-digital-postcode-pilot/>

[6] U.S. CENSUS BUREAU. ZIP Code Tabulation Areas (ZCTAs). <https://www.census.gov/programs-surveys/geography/guidance/geo-areas/zctas.html>

[7] POSTAL CODES IN ARGENTINA. Wikipedia. <https://en.wikipedia.org/wiki/Postal_codes_in_Argentina>

[8] DAVIS, K.; PEABODY, B.; LEACH, P. RFC 9562: Universally Unique IDentifiers (UUIDs). IETF, 2024. <https://www.rfc-editor.org/rfc/rfc9562.html>

[9] GEOHASH. Wikipedia. <https://en.wikipedia.org/wiki/Geohash>

[10] OPEN DATA'S IMPACT (GovLab). Denmark's Open Address Data Set, 2016. <https://odimpact.org/case-denmarks-open-address-data-set.html>

[11] POST & PARCEL. MPs: selling off UK's postcode database with Royal Mail was "a mistake", 18 mar. 2014. <https://postandparcel.info/60440/news/mps-selling-off-uks-postcode-database-with-royal-mail-was-a-mistake/>

[12] CBC NEWS. Canada Post sues over postal-code data copyright, 2012. <https://www.cbc.ca/news/science/canada-post-sues-over-postal-code-data-copyright-1.1208723>

[13] GEOOBSERVER. PLZ-Postleitzahlen: eine neverending Story? Ein Aufruf!, 2 ago. 2024 (en alemán). <https://geoobserver.de/2024/08/02/plz-postleitzahlen-eine-neverending-story-ein-aufruf/>

[14] GOOGLE. Open Location Code: specification and implementations. <https://github.com/google/open-location-code>

[15] MAYRHOFER, A.; SPANRING, C. RFC 5870: A Uniform Resource Identifier for Geographic Locations ("geo" URI). IETF, 2010. <https://www.rfc-editor.org/rfc/rfc5870>

[16] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 19170-1:2021: Geographic information, Discrete Global Grid Systems specifications, Part 1. <https://www.iso.org/standard/32588.html>

[17] Z-ORDER CURVE (curva de Morton). Wikipedia. <https://en.wikipedia.org/wiki/Z-order_curve>

[18] STATISTICS BUREAU OF JAPAN. Grid Square Statistics: Historical Background (JIS X 0410). <https://www.stat.go.jp/english/data/mesh/04.html>

[19] INSPIRE. Data Specification on Geographical Grid Systems: Technical Guidelines. <https://inspire-mif.github.io/technical-guidelines/data/gg/dataspecification_gg.html>

[20] IBGE. IBGE explica: Grade Estatística (en portugués). <https://educa.ibge.gov.br/professores/educa-recursos/20579-ibge-explica-grade-estatistica.html>

[21] Equal-area projection on the rhombic triacontahedron (RTEA). International Journal of Digital Earth, 2022. DOI: [10.1080/17538947.2022.2130459](https://doi.org/10.1080/17538947.2022.2130459)

[22] H3: Hexagonal Hierarchical Spatial Index. <https://h3geo.org/>

[23] INDIA POST. Digital Postal Index Number (DIGIPIN): National Level Addressing Grid, documento técnico. <https://www.indiapost.gov.in/documents/offerings/intiatives/DIGIPIN_Technical_document.pdf>

[24] GHANA POST GPS. Wikipedia. <https://en.wikipedia.org/wiki/Ghana_Post_GPS>

[25] CORREOS PANAMÁ. Panamá da un paso firme hacia la modernización con el nuevo sistema de códigos postales, 7 may. 2026. <https://www.correospanama.gob.pa/panama-da-un-paso-firme-hacia-la-modernizacion-con-el-nuevo-sistema-de-codigos-postales/>

[26] Where is the algorithm or table that "resolves" the OLC short code? Stack Overflow. <https://stackoverflow.com/q/58489357/287948>

[27] KASS507. panama-postal: unofficial, reverse-engineered implementation of the Panamanian postal code algorithm (licencia MIT). GitHub, 2026. <https://github.com/kass507/panama-postal>

[28] GIM INTERNATIONAL. Mongolian Postal Service adopts what3words as national addressing system, 2016. <https://www.gim-international.com/content/news/mongolian-post-adopts-what3words-as-national-addressing-system>

[29] CHENG, C.; TONG, X.; CHEN, B.; ZHAI, W. A subdivision method to unify the existing latitude and longitude grids. *ISPRS International Journal of Geo-Information*, v. 5, n. 9, 161, 2016. <https://www.mdpi.com/2220-9964/5/9/161>

[30] SAMR; SAC. GB/T 41832-2022: Universal delivery address coding rule (en chino). <https://std.samr.gov.cn/gb/search/gbDetailed?id=EB58F4DA9027B2A2E05397BE0A0A7D33>

[31] STATE POST BUREAU OF CHINA. Reply to proposal no. 3654 of the 3rd session of the 14th National People's Congress, 2025 (en chino). <https://www.spb.gov.cn/gjyzj/c200041/202510/745c2008e015403eb27fd9726f6bea07.shtml>

</div>