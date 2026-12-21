# Alcantarillado pluvial: criterios de diseño (Capítulo 3, CEA Querétaro 2013)

Fuente: *Normas y Lineamientos Técnicos para las Instalaciones de Agua Potable, Agua Tratada, Alcantarillado Sanitario y Pluvial de los Fraccionamientos y Condominios de las Zonas Urbanas del Estado de Querétaro*, CEA, versión 0.0, enero 2013. Capítulo 3 "Alcantarillado Pluvial", páginas III-1 a III-30.

> Las páginas se citan con el folio del pie de página del PDF (p. III-n). El índice del capítulo tiene folios que no coinciden; manda el pie de página.

---

## 1. Información de partida (§3.1, pp. III-2 y III-3)

- **Planos** (§3.1.1): desde la ubicación general de la cuenca hasta el detalle, con un levantamiento topográfico que permita delimitar la cuenca de aporte.
- **Levantamiento topográfico** (§3.1.2): nivelación geométrica en **todas las esquinas** de la zona, y si es posible de las cuencas vecinas.
  - Con pavimento: acotar los puntos de la Figura 3.1.1.a y cualquier particularidad.
  - Sin pavimento: cotas en esquinas, centros de calle y veredas, y sobre todo **cotas de umbrales de las viviendas**, porque condicionan los niveles del proyecto.
- **Infraestructura existente** (§3.1.3): trazo y ubicación planimétrica y altimétrica de agua potable, telefonía, electricidad, TV por cable y otras redes.
- **Catastro y urbanización** (§3.1.4): distribución catastral de las manzanas, tipo de ocupación (Código de Desarrollo Urbano) y porcentaje de ocupación de los lotes.

**Tabla 3.1.4.a – Datos para el diseño de alcantarillado pluvial (p. III-3)**

| # | Dato | Característica / unidad |
|---|---|---|
| 1 | Tipo de desarrollo | Habitacional, Comercial, Industrial, Mixto |
| 2 | Tabla de áreas de usos del suelo (m²) | Terreno; Vendible (habitacional, comercial, etc.); Vialidad; Donaciones; Verde; Otros |
| 3 | Número de lotes | Cantidad (habitacional, comercial, etc.) |
| 4 | Densidad de población autorizada | hab/ha o hab/lote |
| 5 | Población de proyecto | Habitantes (total del desarrollo) |
| 6 | Intensidad de la lluvia | mm/hr |
| 7 | Coeficiente(s) de escurrimiento | C |
| 8 | Área de la cuenca | km², m², ha |
| 9 | Lluvia de proyecto | mm/hr |
| 10 | Tipo de alcantarillado pluvial | Superficial, Tubería, Canal o mixto |
| 11 | Tipo de tubería a emplear | Material, características |
| 12 | Coeficiente de rugosidad de la tubería | Depende del material |
| 13 | Tipo de canal | Material y características |
| 14 | Coeficiente de rugosidad del canal | Depende del material |
| 15 | Cuerpo o estructura receptora definida por la CEA | Ubicación, características, diámetro, sección del canal, cota de rasante, cota de arrastre hidráulico |
| 16 | Cruce de escurrimientos adicionales a la cuenca del fraccionamiento | Describir con características |

## 2. Condiciones obligatorias que fija la CEA (§3.2.2, pp. III-5 y III-6)

- **Nunca** se permite que las vialidades del nuevo desarrollo descarguen directo hacia una zona de viviendas.
- Evitar en lo posible las descargas directas a vialidades.
- Presentar un análisis (proporcional al tamaño del desarrollo) de la red pluvial existente en la zona de influencia y una propuesta de disposición final: descarga a dren abierto o cerrado demostrando que tiene capacidad para el gasto adicional, o una mejora de la obra pluvial del entorno.
- Si por su posición topográfica el desarrollo recibe agua de aguas arriba, las obras internas y externas se diseñan con el **gasto acumulado**.

## 3. Teoría de hidrología (resumen, §3.2 a §3.5, pp. III-4 a III-15)

- **Cuenca:** zona que drena a una sola salida, delimitada por el **parteaguas** (puntos más altos que la separan de las cuencas vecinas). Los desarrollos forman parte de una microcuenca.
- **Clasificación por área (Campos, 1992):**

| Clase | Área |
|---|---|
| Muy pequeña | A < 25 km² |
| Pequeña | 25 < A < 250 km² |
| Intermedia pequeña | 250 < A < 500 km² |
| Intermedia grande | 500 < A < 2500 km² |
| Grande | 2500 < A < 5000 km² |
| Muy grande | A > 5000 km² |

- **Precipitación:** se mide con pluviómetro (acumulado, normalmente en 24 h) o con pluviógrafo (registro en el tiempo). El pluviógrafo es más útil porque da intensidades máximas por duración. Intensidad en mm/h; duración en minutos.
- **Escurrimiento:** si la intensidad i es mayor que la capacidad de infiltración f, escurre el "exceso de lluvia" (i − f).
- **Urbanización:** reduce infiltración y tiempo de retardo, y produce picos mayores, más rápidos y con más volumen. La cuenca se vuelve sensible a lluvias intensas y cortas.
- **Modelos:** concentrado (Método Racional) o distribuido (Método Gráfico Alemán: subcuencas por tramo, Racional en cada una y suma de hidrogramas de colectores concurrentes y consecutivos).
- **Ámbito de aplicación:** Método Racional para cuencas urbanas **menores de 3 km²**; métodos de Hidrograma Unitario para cuencas mayores (p. III-15).

### Estadística y periodo de retorno (§3.4, pp. III-11 a III-13)

| Expresión | Fórmula |
|---|---|
| Periodo de retorno | `T = 1 / P(x)` (T en años; P(x) = probabilidad de un evento ≥ x) |
| Probabilidad de excedencia | `P(x) = 1/T` |
| Probabilidad de no excedencia | `Q(x) = 1 − P(x) = 1 − 1/T` |
| No ocurrencia en n años | `[Q(x)]^n = (1 − 1/T)^n` |
| Riesgo en la vida útil n | `R = 1 − [Q(x)]^n = 1 − (1 − 1/T)^n` |
| Weibull | `T = (n + 1) / m` (n = número de datos; m = número de orden, de mayor a menor) |
| No excedencia (Weibull) | `Q(x) = 1 − m/(n + 1)` |

**Tabla 3.4.a – Periodo de retorno (años) según riesgo y vida útil de la obra (p. III-13)**

| Riesgo (%) | 2 | 5 | 10 | 15 | 20 | 25 | 50 | 100 |
|---|---|---|---|---|---|---|---|---|
| 100 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| 90 | 1.46 | 2.71 | 4.86 | 7.03 | 9.20 | 11.37 | 22.22 | 43.93 |
| 80 | 1.81 | 3.63 | 6.73 | 9.83 | 12.93 | 16.04 | 31.57 | 62.93 |
| 75 | 2.00 | 4.13 | 7.73 | 11.33 | 14.93 | 18.54 | 36.57 | 72.64 |
| 70 | 2.21 | 4.67 | 8.82 | 12.97 | 17.12 | 21.27 | 42.03 | 83.56 |
| 60 | 2.72 | 5.97 | 11.42 | 16.88 | 22.33 | 27.79 | 55.07 | 109.64 |
| 50 | 3.41 | 7.73 | 14.93 | 22.14 | 29.36 | 36.57 | 72.64 | 144.77 |
| 40 | 4.44 | 10.30 | 20.08 | 29.87 | 39.65 | 49.44 | 98.38 | 196.26 |
| 30 | 6.12 | 14.52 | 28.54 | 42.56 | 56.57 | 70.59 | 140.68 | 280.87 |
| 25 | 7.46 | 17.89 | 35.26 | 52.64 | 70.02 | 87.40 | 174.30 | 348.11 |
| 20 | 9.47 | 22.91 | 45.32 | 67.72 | 90.13 | 112.54 | 224.57 | 448.64 |
| 15 | 12.81 | 31.27 | 62.03 | 92.80 | 123.56 | 154.33 | 308.16 | 615.81 |
| 10 | 19.49 | 47.96 | 95.41 | 142.87 | 190.32 | 237.78 | 475.06 | 949.62 |
| 5 | 39.49 | 97.98 | 195.46 | 292.94 | 390.41 | 487.89 | 975.29 | 1950.07 |
| 2 | 99.50 | 247.99 | 495.48 | 742.97 | 990.47 | 1237.96 | 2475.42 | 4950.33 |
| 1 | 199.50 | 498.00 | 995.49 | 1492.99 | 1990.48 | 2487.98 | 4975.46 | 9950.42 |

Las columnas son la vida útil de diseño de la obra, en años. Ejemplo de la norma: vida útil de 50 años con riesgo máximo de 10 % da T = 475 años.

### >>> Periodo de retorno que exige la CEA (p. III-13)

| Tipo de obra | Periodo de retorno |
|---|---|
| Obras pluviales de **captación y conducción** de los desarrollos | **T = 10 años** |
| **Obras de cabeza** | **T = 25 a 50 años** |

## 4. Método Racional (§3.6, pp. III-16 a III-21)

Es el método obligatorio para estructuras menores como los desarrollos, donde no hay almacenamiento ni retención de agua pluvial (p. III-16).

**Hipótesis** (resumen): humedad y almacenamiento previos despreciables; el pico es proporcional a la intensidad cuando la lluvia dura al menos el tiempo de concentración; el pico tiene la misma frecuencia que la lluvia de diseño; lluvia uniforme sobre la cuenca; C constante para todas las tormentas.

### Fórmula (p. III-17)

`Q = C × id × A × 0.27777`

| Símbolo | Significado | Unidad |
|---|---|---|
| Q | Gasto de escurrimiento superficial | m³/s |
| C | Coeficiente de escurrimiento **ponderado** del área tributaria (Tabla 3.6.a) | adimensional |
| id | Intensidad media de la lluvia para una duración igual al tiempo de concentración | mm/hr |
| A | Área tributaria | **km²** |
| 0.27777 | Factor de conversión de unidades (= 1/3.6) | — |

(En la lista de variables el factor aparece como "0.2777"; en la fórmula, como 0.27777.)

> Atención a las unidades: el área va en **km²**. Si se usa en hectáreas, A(km²) = A(ha)/100.

### Tabla 3.6.a – Coeficiente de escurrimiento "C" (p. III-17)

| Tipo de área | C |
|---|---|
| **Residencial** | |
| Áreas unifamiliares | 0.30 – 0.50 |
| Unidades múltiples separadas | 0.40 – 0.60 |
| Unidades múltiples conectadas | 0.60 – 0.75 |
| Áreas departamentales | 0.50 – 0.70 |
| Techos | 0.75 – 0.95 |
| Casa habitación | 0.50 – 0.70 |
| **Comercial** | |
| Centro de la ciudad | 0.70 – 0.95 |
| Fuera del centro de la ciudad | 0.50 – 0.70 |
| Techos | 0.75 – 0.95 |
| **Industrial** | |
| Ligera | 0.50 – 0.80 |
| Pesada | 0.60 – 0.90 |
| Techos | 0.75 – 0.95 |
| **Calles** | |
| Asfalto | 0.70 – 0.95 |
| Concreto | 0.80 – 0.95 |
| Adoquín | 0.70 – 0.85 |
| Aceras y andadores | 0.75 – 0.85 |
| Terracerías | 0.25 – 0.60 |
| **Parques, jardines, prados** | |
| Suelo arenoso plano ≤ 2 % | 0.05 – 0.10 |
| Suelo arenoso con pendiente de 2 a 7 % | 0.10 – 0.15 |
| Suelo arenoso con pendiente de 7 % o mayor | 0.15 – 0.20 |
| Suelo arcilloso plano ≤ 2 % | 0.13 – 0.17 |
| Suelo arcilloso con pendiente de 2 a 7 % | 0.18 – 0.22 |
| Suelo arcilloso con pendiente de 7 % o mayor | 0.25 – 0.35 |
| Áreas no urbanizadas | 0.10 – 0.30 |
| Áreas de monte o bosque, según pendiente y suelo | 0.01 – 0.20 |

Al elegir C dentro del rango se toman en cuenta la humedad antecedente, la compactación, la porosidad, la vegetación, la pendiente, el almacenamiento en depresiones y la intensidad de la lluvia (p. III-18). Si hay varias superficies, C se **pondera por área**: habitacional, jardinada, vialidad, etc. (p. III-21).

### Tiempo de concentración (pp. III-18 a III-20)

`tc = tcs + tt` y la duración de la lluvia debe cumplir `d > Tcs`.

| Símbolo | Significado | Unidad |
|---|---|---|
| tc | Tiempo de concentración (= duración de diseño) | min |
| tcs | Tiempo de concentración sobre la superficie | min |
| tt | Tiempo de traslado en colectores | s (convertir a min) |
| d | Duración de la lluvia | min |

Al elegir el modelo de tc hay que **justificarlo** (p. III-21): en qué condiciones se obtuvo la ecuación, dónde y cuándo se aplicó, qué parámetros usa, en qué unidades y en qué rango de L y S es válida.

Área máxima de cuenca para el Método Racional, según autores (p. III-19): Yevjevich (1992) 0.64 km²; Singh (1988) 12.95 km²; Viessman (1989) 2.59 km².

**a) Kirpich** (p. III-19). Desarrollado en cuencas rurales de Tennessee con pendientes de 3 a 10 % y áreas de 0.004 a 4.5 km². Muy usado en zonas urbanas y en cuencas agrícolas de hasta 0.8 km².

- Unidades inglesas: `Tcs = 0.0078 × (L / S^0.5)^0.77`
- Unidades métricas: `Tcs = 0.0078 × (3.2808·L / S^0.5)^0.77`

Tcs en minutos; L = longitud del cauce principal en pies (en metros en la versión métrica); S = pendiente.

**b) Kerby** (p. III-19). Para cursos de agua menores de 365 m, pendientes menores de 1 % y áreas menores de 0.04 km² (4 ha).

- Unidades inglesas: `Tcs = 0.83 × (N·L / S^0.5)^0.467`
- Unidades métricas: `Tcs = 0.83 × (3.2808·N·L / S^0.5)^0.467`

Tcs en minutos; L en pies o metros; S = pendiente; N = coeficiente de retardo:

| Superficie | N |
|---|---|
| Suave impermeable | 0.02 |
| Suave libre de piedras | 0.10 |
| Con poco pasto o cultivos | 0.20 |
| Cubierta por pasto | 0.40 |
| Con árboles | 0.60 |
| Con árboles y gran densidad de pasto | 0.80 |

**Tiempo de traslado** (p. III-20): `tt = l / V`, donde tt está en s, l es la longitud del tramo en m y V la velocidad media en m/s. V se obtiene con Manning: `V = (rh^(2/3) × S^(1/2)) / n`, con rh = A/Pm en m y S = pendiente hidráulica h/l.

### Curvas i-d-T (pp. III-19 y III-20)

`i = k·T^l / d^r` (Aparicio, 1997)

i en mm/hr, T en años, d en minutos. Los parámetros k, l y r se obtienen por correlación lineal múltiple.

> ⚠️ La norma **no publica** valores de k, l, r ni curvas i-d-T para Querétaro. Hay que obtenerlos de estaciones pluviográficas o de las isoyetas oficiales (por ejemplo SCT o CONAGUA) y justificarlos ante la CEA.

### Metodología de aplicación (§3.6.1, pp. III-20 y III-21)

1. Calcular las características fisiográficas: área, longitud del cauce principal, elevaciones máxima y mínima, pendientes. Las áreas tributarias pluviales **no son las mismas** que las del sanitario y el agua potable: dependen de la topografía, la pendiente de las vialidades, el uso de cada zona y el cuerpo receptor que define la CEA.
2. Elegir C con tablas o calcularlo, ponderando por tipo de área.
3. Calcular Tc = Tcs + tt para cada área tributaria, justificando el modelo.
4. Fijar el periodo de retorno (CEA: T = 10 años en conducción; 25 a 50 años en obras de cabeza).
5. Obtener la lluvia de proyecto con las curvas i-d-T.
6. Aplicar la fórmula racional.

## 5. Diámetro de tubería (§3.7.1, p. III-22)

El diámetro teórico se redondea al **diámetro comercial** más cercano que funcione.

- En metros: `D = (3.208 × Q × n / S^(1/2))^(3/8)`. D es el diámetro interior en m, Q en m³/s, n la rugosidad y S la pendiente de fricción.
- En centímetros: `D = (691000 × Q × n / S^(1/2))^(3/8)`. Dcm es el diámetro interior en cm, Q en m³/s y S la pérdida de energía por metro (h/L). (El texto remite a una "tabla 3.1.7.a" que no existe; es la 3.7.2.a.)

**Diámetro mínimo de tubería pluvial: 30 cm (12")** (pp. III-24 y III-28).

## 6. Velocidades permisibles (§3.7.2, pp. III-22 a III-25)

La velocidad mínima controla la sedimentación y la máxima, la erosión.

- Tubo lleno: `V = 0.397 × D^(2/3) × S^(1/2) / n`, con V en m/s, D (diámetro interior) en m, S = pendiente de fricción y n = rugosidad.
- Tubo parcialmente lleno o canal: `V = (Rh^(2/3) × S^(1/2)) / n`, con Rh (o r) en m.

**Tabla 3.7.2.a – Coeficiente n de Manning en tuberías (p. III-23)**

| Material | n |
|---|---|
| PVC y Polietileno de alta densidad | 0.009 |
| Asbesto cemento | 0.010 |
| Hierro fundido nuevo | 0.013 |
| Hierro fundido usado | 0.017 |
| Concreto liso | 0.012 |
| Concreto rugoso | 0.016 |
| Mampostería de piedra braza asentada con mortero de cemento | 0.020 |
| Acero soldado con revestimiento interior a base de epoxy | 0.011 |
| Acero sin revestimiento | 0.014 |
| Acero galvanizado nuevo o usado | 0.014 |

**Tabla 3.7.2.b – Velocidades en tuberías a tubo lleno (p. III-23)**

Son valores indicativos y el proyectista debe verificarlos.

| Material de la tubería | Máxima (m/s) | Mínima (m/s) |
|---|---|---|
| Concreto simple hasta 45 cm de diámetro | 3.00 | 0.30 |
| Concreto reforzado a partir de 60 cm de diámetro | 3.50 | 0.30 |
| Acero con revestimiento | 5.00 | 0.30 |
| Acero sin revestimiento | 5.00 | 0.30 |
| Acero galvanizado | 5.00 | 0.30 |
| Asbesto cemento | 5.00 | 0.30 |
| Hierro fundido | 5.00 | 0.30 |
| Hierro dúctil | 5.00 | 0.30 |
| PVC (Policloruro de Vinilo) | 5.00 | 0.30 |

(A diferencia de la tabla sanitaria, esta tabla **no menciona PEAD**.)

**Tabla 3.7.2.c – Geometría de tubo circular parcialmente lleno (p. III-24)**

d0 = diámetro, y = tirante, θ = ángulo central en radianes.

| Elemento | Fórmula |
|---|---|
| Área A | (1/8)(θ − sen θ) d0² |
| Perímetro mojado P | ½ θ d0 |
| Radio hidráulico r | ¼ (1 − sen θ / θ) d0 |
| Ancho superficial T | (sen ½θ) d0, o bien 2√(y(d0 − y)) |
| Profundidad hidráulica D | (1/8) [(θ − sen θ) / sen ½θ] d0 |
| Factor de sección z | (√2/32) × (θ − sen θ)^1.5 / (sen ½θ)^0.5 × d0^2.5 |

**Tabla 3.7.2.d – Velocidades para tubo parcialmente lleno o canal, según el material (p. III-25)**

Son valores indicativos. Aunque el título dice "tuberías", los materiales son de canales y cauces.

| Material | n | V máx. agua limpia (m/s) | V máx. agua con limos coloidales (m/s) | V mín. (m/s) |
|---|---|---|---|---|
| Arena fina coloidal | 0.020 | 0.45 | 0.75 | 0.30 |
| Marga arenosa no coloidal | 0.020 | 0.50 | 0.75 | 0.30 |
| Marga limosa no coloidal | 0.020 | 0.60 | 0.90 | 0.30 |
| Limos aluviales no coloidales | 0.020 | 0.60 | 1.05 | 0.30 |
| Marga firme ordinaria | 0.020 | 0.75 | 1.05 | 0.30 |
| Ceniza volcánica | 0.020 | 0.75 | 1.05 | 0.30 |
| Arcilla rígida muy coloidal | 0.025 | 1.15 | 1.50 | 0.30 |
| Limos aluviales coloidales | 0.025 | 1.15 | 1.50 | 0.30 |
| Esquistos y subsuelos de arcilla dura | 0.025 | 1.80 | 1.80 | 0.30 |
| Grava fina | 0.020 | 0.75 | 1.50 | 0.30 |
| Marga graduada a cantos rodados, no coloidales | 0.030 | 1.15 | 1.50 | 0.30 |
| Limos graduados a cantos rodados, coloidales | 0.030 | 1.20 | 1.65 | 0.30 |
| Grava gruesa no coloidal | 0.025 | 1.20 | 1.80 | 0.30 |
| Cantos rodados y ripio de cantera | 0.035 | 1.50 | 1.65 | 0.30 |
| Mampostería junteada | 0.018 a 0.025 | 2.50 | 3.00 | 0.30 |
| Concreto | 0.014 a 0.020 | 3.00 | 3.50 | 0.30 |

### Canales: `V = (r^(2/3) × S^(1/2)) / n` (p. III-25)

r = a/p; S = pérdida de carga unitaria h/L (m/m). Geometría (pp. III-26 y III-27), con b = plantilla, y = tirante, z = talud (z horizontal : 1 vertical):

| Sección | Área A | Perímetro P | Radio r | Ancho T | Prof. hidráulica D | Factor de sección z |
|---|---|---|---|---|---|---|
| Rectángulo | b·y | b + 2y | b·y / (b + 2y) | b | y | b·y^1.5 |
| Trapecio | (b + zy)·y | b + 2y√(1 + z²) | (b + zy)y / (b + 2y√(1 + z²)) | b + 2zy | (b + zy)y / (b + 2zy) | [(b + zy)y]^1.5 / √(b + 2zy) |
| Triángulo | z·y² | 2y√(1 + z²) | z·y / (2√(1 + z²)) | 2zy | ½ y | (√2/2)·z·y^2.5 |

## 7. Conformación de la red pluvial (§3.8, pp. III-27 a III-29)

La red lleva el agua desde el desarrollo hasta la **obra receptora que define la CEA**. Puede ser por vialidades, tuberías, canal, una combinación de las tres, más estructuras complementarias y el cuerpo receptor.

- **NO se acepta combinar el pluvial con el sanitario.** Las dos redes son totalmente independientes.
- **Antes de proyectar** se consulta a la CEA la solución, según la capacidad, ubicación, niveles de rasante y de arrastre del receptor.
- El desarrollador lleva el pluvial **hasta donde indique la CEA**, aunque esté fuera del predio, y esa obra es parte de su proyecto (p. III-28).
- Si una obra pluvial existente cruza el desarrollo, el desarrollador le da continuidad dentro de su proyecto, definida con la CEA y capaz de recibir también los gastos propios del fraccionamiento.

### 3.8.1 Escurrimiento por vialidades (p. III-28)

Se acepta si se cumple todo lo siguiente:

| Condición | Valor |
|---|---|
| Pendiente longitudinal mínima de la vialidad | **0.5 %** |
| Bombeo transversal | **2 %**, hacia uno o ambos lados |
| Gasto de descarga de cada vialidad | Indicarlo en el proyecto |
| Vialidad u obra receptora definida por la CEA | Indicar ubicación, dimensiones, rasante, arrastre, sentido del flujo y capacidad disponible |
| Gasto acumulado en una vialidad **≥ 300 l/s** | Obligatorio proyectar obras de captación y conducción hasta el punto de descarga que defina la CEA |
| Tirante máximo del agua en la vialidad | **1/3 de la altura de la guarnición (en promedio 6 cm)** |

### 3.8.2 Escurrimiento por tuberías (p. III-28)

- Se usa cuando el escurrimiento por la vialidad causa daños (al desarrollo o a la vialidad receptora) o cuando las vialidades tienen **pendiente menor de 0.5 %**.
- La tubería va en zanjas **dentro de las vialidades**.
- **Diámetro mínimo: 30 cm.**
- El proyecto indica el gasto de descarga de cada red (características, dimensiones, rasante y arrastre), la obra receptora (características, dimensiones, sentido del flujo, rasante y arrastre) y las obras complementarias (rejillas, bocas de tormenta, cajas receptoras, lavaderos, etc.).

### 3.8.3 Escurrimiento por canal (p. III-29)

- Se usa en los mismos casos que la tubería.
- Va en **camellones** o en **pasillos de servicio**.
- Sección mínima constructiva, sin importar lo que dé el cálculo: **ancho interior libre de 0.80 m y altura de 0.60 m**, más bordo libre y un muro de protección peatonal y vehicular de **altura mínima de 0.80 m**.
- El proyecto indica lo mismo que en tuberías, y además las alcantarillas.

### 3.8.4 Estructuras complementarias (p. III-29)

| Estructura | Descripción / regla |
|---|---|
| Pozos de visita | En uniones y en cambios de diámetro, dirección y pendiente. **Mismas especificaciones que los pozos sanitarios** (ver `alcantarillado-sanitario-diseno.md`, §9) |
| Coladeras de banqueta y rejillas de piso | Sobre un registro conectado a la tubería pluvial |
| Bocas de tormenta | Registro rectangular de **más de 1.00 m de largo**, normalmente perpendicular a la vialidad, con rejilla, conectado al pluvial |
| Alcantarillas | Canal cubierto con losa: pasan vehículos arriba y agua abajo |
| Lavaderos | Estructura abierta y baja para desalojar el agua en rotondas, calles cerradas y áreas verdes, y para entregarla a drenes o canales |

## 8. Pasos resumidos para el proyecto pluvial (§3.9, p. III-30)

1. Pedir a la **Dirección de Planeación Hidráulica de la CEA** que defina el cuerpo o estructura receptora y sus características. Si la CEA no las da, el proyectista las investiga y la CEA las autoriza.
2. Definir con la CEA el tipo de pluvial: superficial, con tubería o con canal.
3. Definir las áreas tributarias del desarrollo y la cuenca a la que pertenece (no son las del sanitario).
4. Calcular el gasto de proyecto (Método Racional).
5. Proyectar la conducción de cada área tributaria hasta el receptor.
6. Si hace falta, proyectar la obra que saca el agua del desarrollo hasta el receptor.
7. Si hace falta, proyectar el paso de cauces externos que cruzan el desarrollo.

Software comercial que menciona la norma (p. III-30): EPA-SWMM (gratuito), InfoWorks, MOUSE / MIKE URBAN y SOBEK (con costo).

---

## Para presupuesto y generadores

| Concepto de obra | Unidad típica | De dónde sale la cantidad |
|---|---|---|
| Tubería pluvial (PVC, PEAD, concreto simple o reforzado), Ø ≥ 30 cm | m | Longitud por tramo y diámetro |
| Pozo de visita pluvial (mismas especificaciones que el sanitario) | pza, con altura en m | Uniones y cambios; separación según la Tabla 2.4.a sanitaria |
| Boca de tormenta (registro de más de 1.00 m de largo con rejilla) | pza | Puntos de captación; obligatoria cuando el gasto en vialidad llega a 300 l/s |
| Coladera de banqueta o rejilla de piso con registro | pza | Puntos de captación |
| Caja receptora | pza | Por proyecto |
| Rejilla (fierro fundido o acero) | pza / m | Por boca de tormenta o rejilla corrida |
| Canal pluvial (mínimo 0.80 m de ancho × 0.60 m de alto, más bordo libre) | m, con m³ de concreto o mampostería | Longitud del canal × sección |
| Muro de protección del canal (altura mínima de 0.80 m) | m | Longitud del canal |
| Alcantarilla (canal con losa) | pza / m | Cruces vehiculares |
| Lavadero | pza / m | Rotondas, calles cerradas, áreas verdes |
| Excavación, plantilla, relleno y acarreos de zanja | m³ | Sección de zanja (Lineamientos Técnicos) × longitud |
| Obra exterior hasta el receptor que indique la CEA | lote / m | Va a cargo del desarrollador aunque esté fuera del predio |
| Continuidad de cauces externos que cruzan el desarrollo | lote | Según lo que se defina con la CEA |
| Levantamiento topográfico (esquinas, umbrales) y estudio hidrológico | lote | Requisito de proyecto |

Las cantidades salen de la delimitación de áreas tributarias, de C ponderado por superficie (azotea, vialidad, jardín) y de los diámetros que resulten del cálculo.

## Errores comunes / puntos que revisa la CEA

- Usar un periodo de retorno distinto de **T = 10 años** en conducción, o de 25 a 50 años en obras de cabeza.
- Meter el área en hectáreas o m² en la fórmula racional (va en **km²** con el factor 0.27777).
- No ponderar C por tipo de superficie, o elegir un C sin justificar dentro del rango.
- No justificar el modelo de tiempo de concentración, o aplicar Kirpich o Kerby fuera de su rango (Kerby solo para L < 365 m, S < 1 % y A < 4 ha).
- Aplicar el Método Racional a cuencas de **más de 3 km²**.
- Usar las mismas áreas tributarias del sanitario.
- Vialidades con pendiente **menor de 0.5 %** o bombeo distinto de **2 %** con escurrimiento superficial.
- Dejar correr por la calle **300 l/s o más** sin captación.
- Tirante en calle mayor de **1/3 de la guarnición (unos 6 cm)**.
- Tubería pluvial de menos de **30 cm**; canal de menos de **0.80 × 0.60 m** o sin muro de protección de 0.80 m.
- **Combinar pluvial con sanitario.**
- Vialidades que descargan directo a una zona de viviendas.
- No analizar la red existente ni su capacidad, o no considerar el gasto que viene de aguas arriba.
- No indicar gastos, cotas de rasante y arrastre, ni las características del receptor definido por la CEA.
- No incluir en el proyecto la obra pluvial fuera del predio que pide la CEA.
