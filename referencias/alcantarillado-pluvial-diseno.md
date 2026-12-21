# Alcantarillado pluvial: criterios de diseño (Norma Técnica CEA 2023, Capítulo III)

Fuente: *Norma Técnica para el diseño de la infraestructura de Agua Potable, Agua Tratada, Alcantarillado Sanitario y Pluvial del Estado de Querétaro*, Comisión Estatal de Aguas (CEA). Publicada en *La Sombra de Arteaga* el 15/11/2023 (vigente). Reemplaza a las Normas CEA 2013. Capítulo III, pp. 71 a 110.

> Las páginas se citan con el folio "Página | N" del pie, que coincide con la página N del PDF.
> Aplica a fraccionamientos, condominios y obras complementarias individuales en zonas urbanas del Estado de Querétaro (p. 71). Dimensiones y refuerzos de rejillas, tapas y materiales: Capítulo V.

---

## 1. Datos de partida y periodos de retorno (§III.3, §III.3.1, pp. 72-73)

Para diseñar redes, colectores, emisores (abiertos o cerrados), rejillas, pozos o cajas y obras de regulación (a gravedad o con bombeo) se necesita un gasto o volumen de diseño, que depende de: periodo de retorno, cauce principal, tiempo de concentración, C ponderado, hidrogramas de entrada/salida y tránsito de avenidas (p. 72).

- `Tr = 1 / P(x)` — Tr en años; P(x) = probabilidad de un evento ≥ x. Es un promedio, no un intervalo fijo.
- Weibull (la más usada): `T = (n + 1) / m` — n = número de datos; m = número de orden de mayor a menor (máximos anuales).

### >>> Periodos de retorno que fija la CEA (p. 72)

| Obra | Tr |
|---|---|
| **Redes** (captación y conducción) | **10 años** |
| **Colectores, emisores o canales** | **25 años** |
| **Obras de regulación** | **50 años** |

Otros usos de Tr en el capítulo: escurrimiento en vialidad con Tr = 10 (p. 81); bordo libre de canales y descargas a canal sobre el tirante de Tr = 25 (p. 82); descargas a drenes federales sobre el tirante de Tr = 50 o a 2/3 de la altura (p. 82); vertedor de regulación con Q urbanizado Tr = 50 (p. 96); estudio hidrológico con Tr = 5, 10, 25, 50, 100, 500, 1000 y 10,000 según CONAGUA (p. 110).

## 2. Cauce principal y pendiente (§III.3.2, pp. 73-74)

- **Cauce principal:** franja de mayor longitud que recoge la mayor parte de los escurrimientos del desarrollo.
- **Pendiente media:** `Scauce = ΔHcauce / Lcauce` (desnivel entre extremos / longitud en planta).
- **Taylor-Schwarz (el más recomendado, p. 74):**

  `Scauce = [ Lcauce / Σ(i=1..n) ( li / √Si ) ]²`

| Símbolo | Significado | Unidad |
|---|---|---|
| Scauce | Pendiente media del cauce | adimensional |
| Lcauce | Longitud del cauce | m |
| li | Longitud del tramo i (entre curvas de nivel) | m |
| Si | Pendiente del tramo i | adimensional |
| n | Número de tramos | — |

## 3. Tiempo de concentración (§III.3.3, pp. 74-75)

`tc = tcs + tcol` (h) y `tcol = Lcol / V`

| Símbolo | Significado | Unidad |
|---|---|---|
| tc | Tiempo de concentración | h |
| tcs | Tiempo sobre la superficie del terreno | h |
| tcol | Tiempo de traslado en colectores o canales | h (⚠️ con Lcol en m y V en m/s sale en s; dividir entre 3600) |
| Lcol | Longitud del tramo de colectores | m |
| V | Velocidad media | m/s |

### >>> tc mínimo: **10 minutos** para cuencas urbanas (p. 75) y para gastos y volúmenes a regular en fraccionamientos (p. 76).

| Método | Fórmula (tcs en h) | Variables | Rango / uso |
|---|---|---|---|
| **Kirpich** (p. 75) | `tcs = 0.0003245 × (L / √S)^0.77` | L = longitud del cauce (m); S = pendiente media del colector principal (h/L) | Pendientes de **3 % a 10 %**, cuencas urbanas y naturales |
| **Rowe** (p. 75) | `tcs = [0.86 L³ / Dcauce]^0.385` o `tcs = [0.86 L² / Slcm]^0.385` | L en km; Dcauce = desnivel entre extremos (el texto dice km); Slcm = pendiente al millar | ⚠️ En el ejemplo de p. 104 el desnivel se usa en **m** (con km no da 0.123 h). Usar L en km y D en m |
| **SCS** (p. 75) | `tcs = L^1.15 / (3085 × Dcauce^0.38)` | L (m); Dcauce = desnivel máximo sobre el cauce (m) | Cuencas totalmente pavimentadas, flujo sobre terreno, **≤ 8.1 km²** |
| **FAA** (p. 75) | `tcs = 0.7035 × [(1.1 − Ce) × L^0.50 / S^0.333]` | Ce = C del Racional; L = longitud del flujo superficial (m); S (m/m) | Aeropuertos; cuencas urbanas pequeñas con flujo superficial |

### Tiempo de retraso y tiempo pico (§III.3.4-III.3.5, p. 76)

- `tr = 0.00505 × (L / √S)^0.64` — tr (h); L = longitud del cauce (m); S = pendiente media del cauce **en %**. Para cuencas no aforadas.
- `tp = (de / 2) + tr` — tp (h); de = duración en exceso (h); tr (h).

## 4. Intensidad de lluvia, curvas i-d-T y mapa de zonas (§III.3.6-III.3.7, pp. 76-77)

- Intensidad en mm/h; duración en minutos.
- La CEA analizó registros de precipitación máxima diaria de estaciones de la zona metropolitana y **estimó intensidades de diseño para distintos tiempos de concentración**, para usarse con el Método Racional.
- **Los valores de intensidad NO se publican en la norma: la CEA los indica en el oficio / esquema de puntos de conexión** de cada desarrollo (p. 77).

**Condiciones para que la CEA autorice usar sus intensidades (p. 77):**
1. Desarrollos de **2 ha o menos** (la CEA puede exceptuar predios mayores).
2. Sin cruce o incidencia de algún cauce externo.
3. Sin colindancia con cauce o bordo.
4. Fuera de zonas inundables del atlas de riesgo.

Si no se cumplen, hace falta **estudio hidrológico** con sus propias curvas i-d-T (ver §11).

### Figura III.4 – Mapa de zonas con cobertura de estaciones analizadas (p. 77)

Título del mapa: "Delimitación de zonas analizadas, en función de los registros históricos de precipitación de las estaciones meteorológicas del estado de Querétaro". Fuente: elaboración propia CEA.

- **Simbología:** Delegaciones; Est. Meteorológicas Analizadas; División Municipal de Qro; Áreas con datos de Intensidad estimada por la CEA (círculos sombreados de cobertura); Límite de la Zona de Estudio; Zona urbana de Querétaro. Escala gráfica 0-10-20 km.
- **Cobertura:** municipio de Querétaro y alrededores (limita al poniente con Guanajuato). Rótulos legibles: delegaciones Santa Rosa Jáuregui, Felipe Carrillo Puerto, Félix Osores, Epigmenio González, Centro Histórico, Cayetano Rubio, Josefa Vergara, y referencias a El Marqués, Colón, Huimilpan, Pedro Escobedo, San Juan del Río y Amealco de Bonfil.
- **El mapa NO trae parámetros numéricos** (ni k, m, n, ni intensidades por zona o estación). Los nombres de las estaciones son ilegibles en la imagen (resolución 572 × 322 px). ⚠️ verificar en PDF p. 77; si se requieren valores, pedirlos a la CEA en el oficio de puntos de conexión.

**Intensidades que aparecen en los ejemplos (no son normativas):**

| Ejemplo | Tr | i (mm/h) | Página |
|---|---|---|---|
| Rejillas, condominio de 14,050 m² | No se indica (red → Tr 10) | **72** | pp. 91-92 |
| Cárcamo, plaza comercial | 50 | **95** | pp. 103-104 |
| Cárcamo (implícito en los picos de los hidrogramas: Q / (C·A·0.2777)) | 10 / 25 / 50 | ≈ 72 / ≈ 85 / ≈ 95 | p. 105 (deducido, no escrito) |

## 5. Coeficiente de escurrimiento C (§III.3.8, pp. 77-78)

**Tabla de C (p. 78; fuente: Libro 19, Drenaje pluvial urbano, MAPAS CONAGUA)**

| Tipo de área | C |
|---|---|
| Asfalto | **0.88** |
| Azoteas y concreto | **0.83** |
| Áreas con pasto (el pasto cubre menos de 50 % del área) | **0.43** |
| Áreas con pasto (el pasto cubre del 50 % al 75 % del área) | **0.38** |
| Áreas con pasto (el pasto cubre más del 75 % del área) | **0.35** |

**Ponderación (p. 78):** `C = Σ(i=1..n) (Ais × Cei) / ATotal`

| Símbolo | Significado | Unidad |
|---|---|---|
| C | Coeficiente ponderado | adimensional |
| Ais | Área por tipo de suelo | m² |
| Cei | Coeficiente por tipo de suelo | adimensional |
| ATotal | Área total de la microcuenca | m² |
| n | Número de tipos de suelo | — |

- Las áreas salen del **resumen de áreas de los planos con Vo. Bo. municipal**. Si solo hay macrolotes, se estima C con los **coeficientes de ocupación y absorción del suelo** municipales (p. 78).
- ⚠️ Contradicción: los ejemplos no usan esta tabla. Rejillas (p. 91): 0.88 techo y patio, **0.86** calles, **0.39** áreas verdes. Cárcamo (pp. 103-104): breña **0.22** (terreno con pendiente < 7 %), azoteas **0.95**, vialidades **0.90**, áreas verdes **0.15**, todos atribuidos a "Tabla III.3.8". Ninguno de esos valores está en la tabla. Para expedientes usar la tabla de p. 78; para C de breña la norma no da valor ⚠️.

## 6. Método Racional Americano (§III.4, pp. 78-80)

Base de cálculo para fraccionamientos; se puede usar otro método si lo determina el hidrólogo (p. 78). **Válido para cuencas ≤ 2.0 km²** (pp. 79 y 109).

`Q = C × i × A × 0.27777`

| Símbolo | Significado | Unidad |
|---|---|---|
| Q | Gasto pico | m³/s |
| C | Coeficiente ponderado del área tributaria (§III.3.8) | adimensional |
| i | Intensidad media (tabla Tr-duración-intensidad) | mm/h |
| A | Área tributaria | **km²** |
| 0.27777 | Factor de conversión (= 1/3.6) | — |

(El factor aparece como 0.27777, 0.2777, 0.27778 y 0.2778 según la página; en p. 104 hay una errata "0.2277".)

**Hipótesis (resumen):** intensidad uniforme en espacio y tiempo; la duración que produce el pico = tc; en tc contribuye toda la cuenca; humedad y almacenamiento previos despreciables; C constante.

**Procedimiento (§III.4.1, pp. 79-80):**
a) Verificar subcuenca **< 2.0 km²**.
b) Medir m² de cada superficie (pavimentos, azoteas, áreas verdes, rampas, banquetas, arroyos), que deben **coincidir con la superficie validada por el Municipio** (lotificación, matematización, uso de suelo o proyecto arquitectónico).
c) Calcular C ponderado actual (breña) y futuro.
d) Dividir el terreno en áreas de aportación.
e) Elegir i: la de la CEA según zona/estación, o la curva i-d-T del estudio hidrológico.
f) Calcular Q actual y futuro.
g) Definir puntos de concentración y sus gastos según rasantes.
h) Dimensionar las obras de encauzamiento.

## 7. Consideraciones previas y obras pluviales (§III.5-III.6, pp. 80-84)

- La red lleva el agua **hasta la obra receptora que defina la CEA**, aunque esté fuera del desarrollo; los puntos de descarga se definen en los **esquemas de planeación** (p. 80).
- Consultar antes a la CEA la solución más conveniente.
- **Aportaciones externas:** el desarrollador les da continuidad dentro de su proyecto, definida con la CEA (p. 80).
- **Prohibido combinar pluvial con sanitario**, en la urbanización y dentro de las viviendas (p. 80).
- **No se autoriza** que el escurrimiento superficial o por vialidad pase de una unidad privada a otra: debe ir **por tubería** en **servidumbres** identificadas en planos aprobados y protocolizadas (p. 80).

### Escurrimiento por vialidad (§III.6.1, p. 81)

| Criterio | Valor |
|---|---|
| Pendiente transversal (bombeo) | **≤ 2 %** recomendado; longitudinal según topografía |
| Periodo de retorno | **Tr = 10 años**, condiciones urbanizadas |
| Tirante máximo en vialidad | **1/3 de la altura de la guarnición** |
| Si el tirante > 1/3 | Captar y conducir por la red hasta el punto de descarga |
| Velocidad máxima en vialidad | **1.80 m/s** (erosión de la carpeta) |
| Vialidad con bombeo a dos lados | Analizar rejilla en ambos lados |
| En planos | Gastos parciales y acumulados; nivel de arrastre al centro y en extremos; pendientes longitudinal y transversal; desalojo de rejilla por tubería a pozo pluvial u obra de regulación |

### Escurrimiento por tubería (§III.6.2, p. 81)

Se usa cuando la vialidad causaría daños, cuando la vialidad tiene **pendiente < 0.5 %**, o para pasar de una unidad privada a otra por servidumbre.
- Tubería en zanjas **dentro de vialidades**.
- **Diámetro mínimo 0.30 m.**
- **Pendiente mínima 0.4 %**, aunque el cálculo dé menos.
- En proyecto: gasto de descarga de cada red con características, dimensiones, rasante y arrastre; obra receptora (sentido de flujo, rasante, arrastre); obras complementarias (rejillas, bocas de tormenta, cajas receptoras, lavaderos).

### Escurrimiento por canal (§III.6.3, p. 82)

| Criterio | Valor |
|---|---|
| Ubicación | Camellones, vialidades o pasillos de servicio |
| Sección mínima (sin importar el cálculo) | **0.60 m de ancho interior libre × 0.60 m de altura** |
| Protección | Muro de **≥ 0.80 m** sobre nivel de piso terminado + señalamiento |
| Bordo libre | Sobre el tirante del gasto de **Tr = 25 años** |
| Tipo | Preferentemente **abierto** |
| Exceso de velocidad | Estructuras disipadoras |
| Tuberías o lavaderos que descargan al canal | Por arriba del tirante de **Tr = 25 años** |
| Descarga a **drenes federales** | Por arriba del tirante de **Tr = 50 años**, o mínimo a **2/3 de la altura total** (del arrastre a los hombros) |
| Canal de mampostería | **Aplanado pulido** del perímetro mojado del gasto de Tr ≥ 25 años |
| Prohibido | Descargar a un canal de modo que la estructura que llega quede **ahogada** |

### Bordo libre (§III.6.4, pp. 82-83)

`Lb = 0.30 + 0.25 y` — Lb = bordo libre (m); y = tirante (m). **Bordo libre máximo 1.20 m** con esta fórmula (fuente: Sotelo Ávila, *Hidráulica de Canales*). Alternativa: gráfica del U.S. Bureau of Reclamation (Figura III.5, p. 83), con curvas de altura de banqueta, de revestimiento duro y de revestimiento de tierra sobre el agua contra gasto (0.1 a 1000 m³/s).

### Estructuras complementarias (§III.6.5, pp. 83-84)

| Estructura | Regla |
|---|---|
| **Pozos de visita** | Uniones y cambios de diámetro, dirección y pendiente; **mismas especificaciones que los sanitarios**; para tubos **hasta 0.60 m** |
| **Cajas de visita** | Tuberías de **0.76 m o más**; caídas libres > 0.60 m se resuelven con escalones de **peralte ≤ 0.50 m y huella ≥ 1.00 m** |
| **Rejillas de piso** | Sobre registro rectangular conectado a la tubería |
| **Bocas de tormenta / rejillas pluviales** | Registro rectangular de **más de 1.00 m** de largo, en la parte baja de la vialidad, con rejilla, conectado al pluvial; se colocan donde la cuneta llega a **1/3 de la guarnición** con el gasto de diseño; cada una es un punto de concentración del área aguas arriba |
| **Alcantarillas** | Canal cubierto con losa: vehículos arriba, agua abajo |
| **Lavaderos** | Sección abierta de poca altura (rotondas, calles cerradas, áreas verdes, entrega a drenes); cumplir bordo libre; **peralte mínimo 0.30 m** |
| **Cárcamos de regulación** | Retienen el excedente que produce la urbanización |

## 8. Cálculo hidráulico de tuberías y canales (§III.7, pp. 84-88)

### Diámetro (§III.7.1, p. 84) — redondear al comercial más cercano

- En m: `D = (3.208 × Q × n / S^(1/2))^(3/8)` — D interior (m); Q (m³/s); n (Tabla III.7.c); S pendiente de fricción.
- En cm: `D = (691000 × Q × n / S^(1/2))^(3/8)` — D interior (cm); Q (m³/s); S pérdida de energía por metro (h/L).

### Velocidad (§III.7.2, pp. 84-85)

- Tubo lleno: `V = 0.397 × D^(2/3) × S^(1/2) / n` — V (m/s); D interior (m); S adimensional.
- Tubo parcialmente lleno o canal: `V = Rh^(2/3) × S^(1/2) / n` — Rh (m).
- Se revisan con los gastos de diseño de cada tipo de obra (red, colector, obra de cabeza).

**Tabla III.7.a – Velocidades en tuberías (p. 85)**

| Material | Máxima (m/s) | Mínima (m/s) |
|---|---|---|
| Acero con revestimiento | 5.00 | 0.30 |
| Acero sin revestimiento | 5.00 | 0.30 |
| Acero galvanizado | 5.00 | 0.30 |
| Asbesto cemento | 5.00 | 0.30 |
| Hierro fundido | 5.00 | 0.30 |
| Hierro dúctil | 5.00 | 0.30 |
| PVC (Policloruro de Vinilo) | 5.00 | 0.30 |
| Concreto simple hasta 45 cm | 3.00 | 0.30 |
| Concreto reforzado a partir de 60 cm | 3.50 | 0.30 |

(No incluye PEAD, a diferencia de la Tabla II.1.c sanitaria.)

**Tabla III.7.b – Velocidades en canales (p. 85)**

| Material | Máxima (m/s) | Mínima (m/s) |
|---|---|---|
| Concreto liso | 3.00 | 0.30 |
| Concreto rugoso | 3.50 | 0.30 |
| Mampostería de piedra braza con mortero de cemento | 3.50 | 0.30 |

**Tabla III.7.c – n de Manning (p. 86)**

| En tubería | n |
|---|---|
| PVC y Polietileno de alta densidad | 0.009 |
| Asbesto cemento | 0.010 |
| Hierro fundido nuevo | 0.013 |
| Hierro fundido usado | 0.017 |
| Acero soldado con revestimiento interior epoxy | 0.011 |
| Acero sin revestimiento | 0.014 |
| Acero galvanizado nuevo o usado | 0.014 |
| Concreto liso | 0.012 |
| Concreto rugoso | 0.016 |

| Canales revestidos | n |
|---|---|
| Concreto liso | 0.012 |
| Concreto rugoso / pavimento asfáltico | 0.016 |
| Mampostería de piedra braza con mortero de cemento | 0.025 |

| Canales en estado natural (Ven Te Chow) | n |
|---|---|
| Tierra excavada en marga arcillosa | 0.018 |
| Canal de irrigación recto en arena suave muy densa | 0.020 |
| Excavado en marga arcillosa y limosa (lecho duro y resbaladizo) | 0.024 |
| Zanja o cuneta revestida en lados y fondo con piedra partida | 0.024 |
| Excavado a media ladera, lado superior con raíces, inferior con muro de concreto bien terminado, fondo de grava gruesa | 0.026 |
| Fondo en cantos rodados | 0.028 |
| Tierra en limo aluvial con arena y pasto en el fondo | 0.029 |
| Lecho de cantos rodados grandes | 0.030 |
| Canal natural, taludes algo irregulares, fondo nivelado, limpio y regular, en arcilla limosa gris claro o marga limosa marrón claro, poca variación de sección | 0.035 |

> ⚠️ Contradicción con la Tabla II.1.d sanitaria (p. 56): mampostería 0.020 ahí vs 0.025 aquí (canal); PEAD corrugado 0.010-0.013 ahí vs 0.009 aquí.

### Geometría hidráulica (§III.7.3, pp. 87-88)

Círculo parcialmente lleno (d0 = diámetro, y = tirante, θ = ángulo central en rad):

| Elemento | Fórmula |
|---|---|
| Área A | (1/8)(θ − sen θ) d0² |
| Perímetro mojado P | ½ θ d0 |
| Radio hidráulico r | ¼ (1 − sen θ / θ) d0 |
| Ancho superficial T | (sen ½θ) d0, o 2√(y(d0 − y)) |
| Profundidad hidráulica D | (1/8) [(θ − sen θ) / sen ½θ] d0 |
| Factor de sección z | (√2/32) (θ − sen θ)^1.5 / (sen ½θ)^0.5 × d0^2.5 |

Canales (b = plantilla, y = tirante, z = talud z:1):

| Sección | A | P | r | T | D | Factor z |
|---|---|---|---|---|---|---|
| Rectángulo | b·y | b + 2y | b·y / (b + 2y) | b | y | b·y^1.5 |
| Trapecio | (b + zy)y | b + 2y√(1 + z²) | (b + zy)y / (b + 2y√(1 + z²)) | b + 2zy | (b + zy)y / (b + 2zy) | [(b + zy)y]^1.5 / √(b + 2zy) |
| Triángulo | z·y² | 2y√(1 + z²) | z·y / (2√(1 + z²)) | 2zy | ½ y | (√2/2) z·y^2.5 |

## 9. Rejillas pluviales (§III.8, pp. 89-94)

### Cuándo y dónde (p. 89)

- Cuando el tirante en la cuneta es **≥ 1/3 de la altura de la guarnición**.
- Sin guarnición: la lámina no debe superar 1/3 del encauzamiento vial, medido del punto más bajo de la vialidad al límite del predio (el texto dice "1/3 cm" ⚠️).
- En **vados**; en la **intersección** de una vialidad que descarga a otra; en puntos importantes que defina el proyecto.
- En la **parte baja del bombeo transversal** (cuneta junto a la guarnición), transversal o longitudinal, de modo que **capte la mayor parte del gasto** y el agua no siga a otro punto. La rejilla debe **llegar hasta la guarnición del lado bajo** (Figura III.6: correcta la que cubre la franja mojada; incorrecta la que deja pasar el flujo junto a la guarnición). **La supervisión de la CEA lo verifica en obra.**
- **Las rejillas no sirven como conexión entre tuberías:** usar pozos de visita o injertos mecánicos (Figura III.6.1, p. 90).
- Dimensiones mínimas y refuerzos: Capítulo V. Si se quiere una rejilla menor, presentar **sin excepción** el análisis, respetando material y espesores (p. 94).
- **Longitud de la rejilla > ancho de encharcamiento T** (p. 94).
- **Descarga de la rejilla: Ø mínimo 30 cm** (p. 110).

### Criterio de cálculo (§III.8.1, pp. 90-91)

1-6) Q total con Racional (o estudio hidrológico), C ponderado con la tabla §III.3.8 y áreas del plano de lotificación autorizado, i de la CEA o del estudio, áreas en km².
7) Dividir en áreas tributarias según rasantes, con sentidos de flujo y punto de concentración; calcular Q de cada una.
8-10) Comparar el tirante de la cuneta contra **1/3 de la guarnición**: si lo supera, rejilla; si no, no hace falta.
11) Altura de guarnición medida desde el arroyo vehicular, según planos con Vo. Bo. municipal o la normatividad aplicable.
12) Si hace falta rejilla, ajustar el área tributaria hasta igualar su gasto con la capacidad de la cuneta.

### Fórmulas de la cuneta triangular (pp. 93-94; fuente: MAPAS CONAGUA, Libro 19, pp. 305-346)

- Ancho de encharcamiento: `T = [ Q·n / (ku × Sx^1.67 × SL^0.5) ]^0.375`, con **ku = 0.376**
- Tirante: `y = T × Sx`
- Velocidad: `V = (ku / n) × SL^0.5 × Sx^0.67 × T^0.67`, con **ku = 0.752**; **V ≤ 1.8 m/s**

| Símbolo | Significado | Unidad |
|---|---|---|
| Q | Gasto | m³/s |
| n | Manning (ejemplo: 0.016) | — |
| T | Ancho de encharcamiento | m |
| Sx | Pendiente transversal | m/m |
| SL | Pendiente longitudinal | m/m |
| y | Tirante en la guarnición | m |

### Ejemplo (pp. 91-94): condominio de 14,050 m², 74 viviendas

| Cobertura | Área (m²) | % | C | C ponderado |
|---|---|---|---|---|
| Área urbana desarrollada (techo y patio trasero) | 8,959.00 | 63.77 | 0.88 | 0.56 |
| Calles y caminos pavimentados y banqueta | 4,230.00 | 30.11 | 0.86 | 0.26 |
| Áreas verdes | 861.00 | 6.13 | 0.39 | 0.02 |
| **Total** | **14,050.00** | | | **0.84395089** |

(La columna dice "km²" pero los valores son m².)

| Área | m² | km² | C | i (mm/h) | Factor | Q (m³/s) |
|---|---|---|---|---|---|---|
| A1 | 2,315.00 | 0.002315 | 0.8439 | 72.00 | 0.2778 | 0.0391 |
| A2 | 4,958.00 | 0.004958 | 0.8439 | 72.00 | 0.2778 | 0.0837 |
| A3 | 6,777.00 | 0.006777 | 0.8439 | 72.00 | 0.2778 | 0.1144 |
| Suma | 14,050.00 | 0.01405 | 0.8439 | 72.00 | 0.2778 | 0.2372 |

Revisión de cunetas (un solo lado, Sx = 2 %, n = 0.016, guarnición de 16 cm → **ymáx = 0.0533 m**). Se recomienda analizar tramos iniciales de **60 a 100 m**.

| Área | Q (m³/s) | SL (m/m) | T (m) | y (m) | ¿Rejilla? |
|---|---|---|---|---|---|
| A1 (60 m; 1,986.40 → 1,983.59) | 0.0391 | 0.04683 | 1.858 | 0.037 | **No** (0.037 < 0.0533) |
| A3 | 0.1144 | 0.02858 | 3.021 | 0.0604 | **Sí** (0.0604 > 0.0533) |

## 10. Obras de regulación pluvial (§III.9, pp. 95-102)

Objetivo: que el gasto máximo después de urbanizar se reduzca **como mínimo al que había antes** (breña).

### Gasto máximo de descarga permitido (§III.9.1, p. 95)

| Gasto autorizado | Factibilidades individuales | Desarrollos con estudio hidrológico validado por CONAGUA o CEI y que descargan en drenes con capacidad comprobada | Desarrollos sin estudio hidrológico (la CEA especifica el gasto) |
|---|---|---|---|
| Q breña Tr = 10 años | x | | x |
| Q breña Tr = 50 años | | x | x |

Si hay duda de la capacidad del dren, la CEA puede pedir el estudio hidrológico.

### Volumen a regular (§III.9.2, p. 95)

- Habitacionales: el volumen **generado por el desarrollo** (no por toda la cuenca), para **Tr = 50 años**.
- **Factibilidades individuales con predio < 1,000.00 m²: 1.00 m³ por cada 150 m² de área impermeable.**
- Condominios/desarrollos: se puede repartir entre un cárcamo general y retención por vivienda para reúso doméstico (prefabricada o en sitio). El desarrollador debe **promover el reúso** del agua de lluvia (riego, etc.).
- **Volumen validado:** se mide **del arrastre hidráulico del tubo o canal de llegada más bajo hacia el fondo**; el tránsito del vaso debe mostrar que no hay desbordamientos en la red.

### Funcionamiento (§III.9.3-III.9.5, pp. 95-96)

- Preferir operación **a gravedad** (bombas: vandalismo y costo).
- Tránsito con el gasto de entrada del estudio validado o con las intensidades de la CEA para **Tr = 10 y 50 años**; la salida por la obra de toma es como máximo el **gasto de breña** de esos periodos.
- **Figura III.9 (p. 96):** orificio **A** desaloja el gasto de breña de Tr 10; **A + B** desalojan el de breña de Tr 50; **Qt** = capacidad del vertedor + gasto de breña de Tr 50. Niveles NAMO 10 y NAMO 50 años; captación con cajón de concreto; acceso de limpieza.
- **Aportaciones externas:** no se mitigan; se les da paso libre por la red o por el vertedor.
- **Vertedor obligatorio** en todas las obras, con capacidad mínima del **gasto urbanizado de Tr = 50 años**.
- **Control de contaminantes:** rejillas separadoras de basura, **desarenadores**, accesos de limpieza (rampas o escaleras).
- El estudio debe proponer **mínimo 2 salidas**: obra de toma baja + vertedor de excedencias (p. 110).

### Proyecto estructural y electromecánico (§III.9.6, pp. 96-97)

Siempre se presenta el cálculo hidráulico; el tránsito para CONAGUA o CEI se hace con Q urbanizado Tr 50 contra la salida.

| Régimen | Giro | Clasificación | ¿Proyecto estructural y electromecánico? |
|---|---|---|---|
| Fraccionamiento | Habitacional, Comercial, Industrial, Mixto | Horizontal/Vertical | * (solo si la operará una entidad de gobierno) |
| Condominio | **Habitacional** | Horizontal y Vertical | **√ Sí**, con estudios complementarios (mecánica de suelos) |
| Condominio | Comercial, Industrial, Mixto | Horizontal y Vertical | * (solo si la operará una entidad de gobierno) |

\* = presentar en planta trayectoria de la red, ubicación de la estructura, especificaciones y capacidad de bombas, y geometría con capacidad y niveles de operación, atendiendo las recomendaciones de la CEA. Estaciones de bombeo **sanitario** entregadas a un organismo operador: proyecto de **telemetría y comunicación**. La CEA puede definir casos especiales.

### Hidrogramas (§III.9.7, pp. 98-102)

- Partes: punto de levantamiento, pico, punto de inflexión, final del escurrimiento directo; Tp (levantamiento a pico); Tb (tiempo base). Volumen total = ∫Q dt; volumen directo = ∫(Q − Qb) dt.
- **Hidrograma unitario:** sin límite de tamaño de cuenca; hipótesis de tiempo base constante, linealidad y superposición.

**Hidrograma unitario triangular (Mockus), recomendado para cuencas < 250 km² (pp. 100-101):**

| Parámetro | Fórmula | Unidades |
|---|---|---|
| Gasto pico unitario | `qp = 0.555 AT / tp` | qp en m³/s/mm; AT en km²; tp en h |
| Tiempo base | `tb = 2.67 tp` | h |
| Tiempo pico | `tp = (de/2) + tr` | h |
| Tiempo de retraso | `tr = 0.60 tc` | h |
| Duración en exceso | `de = 2√tc` (cuencas grandes); `de = tc` (cuencas pequeñas) | h |
| Gasto pico (forma usada) | `qp = 0.208 AT / tp` | m³/s; AT en km² |
| Tiempo pico (forma usada) | `tp = √tc + 0.6 tc` | h |

(En el .txt se pierden las raíces; verificadas en PDF p. 101. El ejemplo de p. 105 usa `tp = tc/2 + 0.6 tc`, la forma de cuenca pequeña.)

**Hidrograma adimensional SCS (Figura III.13, p. 102)** — se multiplican abscisas por tp y ordenadas por Qp:

| t/tp | q/qp | t/tp | q/qp |
|---|---|---|---|
| 0.00 | 0.000 | 1.40 | 0.750 |
| 0.10 | 0.015 | 1.50 | 0.650 |
| 0.20 | 0.075 | 1.60 | 0.570 |
| 0.30 | 0.160 | 1.80 | 0.430 |
| 0.40 | 0.280 | 2.00 | 0.320 |
| 0.50 | 0.430 | 2.20 | 0.240 |
| 0.60 | 0.600 | 2.40 | 0.180 |
| 0.70 | 0.770 | 2.60 | 0.130 |
| 0.80 | 0.890 | 2.80 | 0.098 |
| 0.90 | 0.970 | 3.00 | 0.075 |
| 1.00 | 1.000 | 3.5 | 0.036 |
| 1.10 | 0.980 | 4.0 | 0.018 |
| 1.20 | 0.920 | 4.5 | 0.009 |
| 1.30 | 0.840 | 5.0 | 0.004 |

## 11. Volumen de un cárcamo pluvial: ejemplo resumido (§III.10.1, pp. 102-108)

**Datos:** plaza comercial de **32,100 m²** (0.0321 km²), desnivel **3.00 m**, cauce de **247.00 m**; 40 % techos de lámina, 60 % vialidades y banquetas. Pendiente 1.2146 %.

| Paso | Resultado |
|---|---|
| C breña (terreno con pendiente < 7 %) | 0.22 |
| Q actual Tr 50 (i = 95 mm/h) | 0.0321 × 95 × 0.22 × 0.2777 = **0.186 m³/s** |
| C futuro (azoteas 12,840 m² × 0.95 = 0.38; vialidades 19,260 m² × 0.90 = 0.54) | **0.92** |
| Q futuro Tr 50 | 0.0321 × 95 × 0.92 × 0.2777 = **0.7793 m³/s** |
| tc Rowe / Kirpich / Chow (= tr) / SCS | 0.123 h (7.376 min) / 0.123 h (7.400 min) / 0.161 h (9.677 min) / 0.121 h (7.231 min) |
| tc adoptado | **0.13 h** |
| tp = tc/2 + 0.6 tc | (0.13/2) + 0.60 × 0.13 = **0.145 h** |
| Picos del hidrograma actual Tr 10 / 25 / 50 | 0.141 / 0.167 / 0.186 m³/s |
| Picos del hidrograma futuro Tr 10 / 25 / 50 | 0.591 / 0.697 / 0.779 m³/s |

Volumen acumulado (regla del trapecio): `V = Σ 3600 × [(Ti+1 − Ti) × (Qi+1 + Qi)] / 2` (T en h, Q en m³/s, V en m³).

| Volumen (m³) | Tr 10 | Tr 25 | Tr 50 |
|---|---|---|---|
| Condición actual (breña) | **99.41** | 117.36 | 131.17 |
| Condición futura (urbanizada) | 415.71 | 490.77 | **548.51** |

- **Volumen a regular Tr 50:** 548.51 m³.
- **Factibilidad individual** (salida = breña Tr 10): `V = Vfut − Vact` = 548.51 − 99.41 = **449.10 m³** (aproximado).
- Todo volumen se **verifica con tránsito de avenidas** en el vaso según entradas y salidas (obra de toma baja y vertedor). Puede cambiar con la bomba o la obra de toma; restar hidrogramas no reproduce el hidrograma original a la salida.
- La salida puede ser menor que el gasto natural por costo del bombeo, distancia al receptor, falta de capacidad aguas abajo o estrategia de planeación.

⚠️ Inconsistencias del ejemplo: tc adoptado 0.13 h = **7.8 min < 10 min mínimo** que exige la norma (pp. 75-76); C usados no coinciden con la tabla §III.3.8; tabla del hidrograma omite t/tp = 0.70 y usa q/qp 0.560 y 0.420 en t/tp 1.60 y 1.80 (la Figura III.13 dice 0.570 y 0.430); "247.00 m2" y "0.2277" son erratas.

## 12. Análisis pluvial y estudio hidrológico (§III.10.2, pp. 108-110)

- **Análisis pluvial** = Método Racional, subcuencas **hasta 2.0 km²**.
- **Estudio hidrológico** (no lo hace la CEA; lo validan CONAGUA o CEI). Contenido mínimo para la CEA:
  1. Polígono con lotificación/matematización validada por el Municipio (misma superficie que el proyecto de redes).
  2. Coberturas actuales y futuras con tabla resumen (azoteas, pavimentos, áreas verdes).
  3. C ponderado con los valores de §III.3.8.
  4. tc exclusivo del desarrollo.
  5. Escurrimientos para varios Tr con Racional e hidrogramas actual y futuro, en tabla.
  6. Gastos que inciden al predio.
  7. Volumen a regular para **Tr = 50 años**.
  8. Si falta algo o cambia la lotificación, **el estudio puede invalidarse**.
- Adicionales (enunciativos, según la dependencia): avenidas máximas, análisis de lluvias, distribución de probabilidad, modelo de escurrimiento, gastos y volúmenes para Tr = 5, 10, 25, 50, 100, 500, 1000 y 10,000 años, **curvas i-d-T**, infraestructura existente, gastos de drenes y cauces (secciones y servidumbres), propuesta de obras, tránsito en vasos con mínimo 2 salidas, tabla final.

## 13. Recomendaciones básicas (§III.10.3, p. 110)

- Pedir a la **Dirección Divisional de Hidráulica y Construcción** de la CEA la definición del cuerpo o estructura receptora.
- Identificar y calcular aportaciones externas; identificar infraestructura existente de cualquier dependencia.
- Red general por **vialidades públicas**, no por predios particulares.
- Predios propios para regulación: **no se autoriza invadir donaciones ni áreas verdes**.
- **Tubería pluvial mínima Ø 30 cm (12")**; **descarga de rejilla mínima Ø 30 cm**.
- **Pendiente mínima del arrastre 0.40 % (0.004)**.
- **Separación mínima entre tuberías: 0.20 m vertical y 0.40 m horizontal.**
- Revisar velocidades máxima y mínima en canales y tuberías con el gasto máximo de diseño; respetar los Tr fijados.

---

## Para presupuesto y generadores

| Concepto | Unidad | Cómo se cuantifica según la norma |
|---|---|---|
| Tubería pluvial Ø ≥ 30 cm, pendiente ≥ 0.4 % | m | Longitud por tramo y diámetro del cálculo (Tr 10 redes; Tr 25 colectores) |
| Pozo de visita pluvial (igual al sanitario; tubos ≤ 0.60 m) | pza, altura en m | Uniones y cambios; separación como Tabla II.4.a |
| Caja de visita (tubos ≥ 0.76 m), con escalones peralte ≤ 0.50 / huella ≥ 1.00 m | pza / m³ concreto | Por caída > 0.60 m |
| Boca de tormenta / rejilla pluvial (> 1.00 m de largo; longitud > T) | pza o m | Cada punto donde y ≥ 1/3 de guarnición; ambos lados si hay doble bombeo; vados e intersecciones |
| Rejilla de piso con registro | pza | Por proyecto |
| Descarga de rejilla Ø ≥ 30 cm a pozo u obra de regulación | m | Longitud rejilla-pozo |
| Canal pluvial (mín. 0.60 × 0.60 m + bordo libre `0.30 + 0.25y`, máx. 1.20 m) | m; m³ concreto o mampostería; m² aplanado pulido | Longitud × sección; aplanado en perímetro mojado de Tr 25 si es mampostería |
| Muro de protección del canal ≥ 0.80 m + señalamiento | m / pza | Longitud del canal |
| Alcantarilla | pza / m | Cruces vehiculares |
| Lavadero (peralte ≥ 0.30 m) | m / pza | Rotondas, cerradas, áreas verdes, entregas a drenes |
| Estructura disipadora | pza | Donde V > máxima |
| Cárcamo / estanque de regulación | m³ de volumen útil; m³ de concreto, acero, excavación | Volumen Tr 50 (o 1 m³ por 150 m² impermeables en predios < 1,000 m²), medido bajo el arrastre del tubo de llegada más bajo |
| Obra de toma (orificios A y B) y vertedor (Q urbanizado Tr 50) | pza | Mínimo 2 salidas |
| Rejilla separadora de basura, desarenador, acceso de limpieza (rampa o escalera) | pza | Por obra de regulación |
| Equipo de bombeo pluvial (si no hay gravedad) + proyecto electromecánico | lote | Proyecto estructural/electromecánico obligatorio en condominio habitacional o si lo opera gobierno |
| Retención por vivienda para reúso (cisterna prefabricada o en sitio) | pza | Si se reparte el volumen |
| Obra fuera del predio hasta el receptor que fija la CEA | lote / m | A cargo del desarrollador |
| Tubería en servidumbre entre unidades privadas | m | Obligatoria para pasar de un predio a otro |
| Estudio hidrológico validado (CONAGUA/CEI) y análisis pluvial | lote | Si el predio > 2 ha, con cauces, colindancia con bordo o zona inundable |
| Excavación, plantilla, relleno, acarreos | m³ | Sección de zanja (Cap. V) × longitud |

## Errores comunes / puntos que revisa la CEA

- Usar Tr distinto: **10** redes, **25** colectores/emisores/canales, **50** regulación.
- tc menor de **10 min** (incluso el ejemplo de la norma lo hace).
- C fuera de la tabla de p. 78 o áreas que no coinciden con el plano autorizado por el Municipio.
- Usar intensidades de la CEA sin cumplir las condiciones (≤ 2 ha, sin cauces, sin bordos, fuera de zona inundable) o sin el oficio de puntos de conexión.
- Racional en cuencas **> 2.0 km²**; área en m² o ha en lugar de km².
- Tirante en cuneta > **1/3 de guarnición** o V > **1.80 m/s** sin rejilla; rejilla que no llega a la guarnición del lado bajo; rejilla más corta que T.
- Usar rejillas como conexión entre tuberías.
- Pluvial < 30 cm, pendiente < 0.4 %, separación < 0.20 m vertical / 0.40 m horizontal.
- Canal < 0.60 × 0.60 m, sin muro de 0.80 m, sin bordo libre, descargas ahogadas o bajo el tirante de Tr 25 (Tr 50 en drenes federales).
- Escurrimiento superficial de una unidad privada a otra; combinar pluvial con sanitario.
- Regulación sin vertedor de Tr 50, sin desarenador o rejilla de basura, en donaciones o áreas verdes, o con volumen medido arriba del tubo de llegada.
- Descargar más que el gasto de breña autorizado (Tr 10 o Tr 50 según el caso).
- Estudio hidrológico sin los 8 puntos o con lotificación distinta (se invalida).

## Cambios respecto a 2013

| Tema | 2013 | 2023 |
|---|---|---|
| Periodos de retorno | Conducción **10**; obras de cabeza **25 a 50** | Redes **10**; colectores, emisores y canales **25**; regulación **50** |
| Coeficientes C | Tabla amplia por uso (residencial, comercial, industrial, calles, parques) con **rangos** (p. ej. techos 0.75-0.95) | Tabla corta de **valores únicos**: asfalto 0.88, azoteas y concreto 0.83, pasto 0.43 / 0.38 / 0.35 |
| Límite del Racional | Cuencas **< 3 km²** | Cuencas **≤ 2.0 km²** |
| Tiempo de concentración | Kirpich (en min, con 0.0078) y Kerby; sin mínimo | Kirpich (en h, 0.0003245), **Rowe, SCS, FAA**, tr; **Kerby eliminado**; **tc mínimo 10 min**; pendiente del cauce por Taylor-Schwarz |
| Intensidades | Fórmula `i = k·T^l / d^r` sin valores; el proyectista los obtenía | La **CEA estima intensidades** por zona de estaciones (mapa Figura III.4) y las da en el oficio de puntos de conexión; se elimina la fórmula i-d-T genérica |
| Escurrimiento por vialidad | Pendiente mín. 0.5 %, bombeo 2 %, captación obligatoria con **≥ 300 l/s**, tirante 1/3 (≈ 6 cm) | Bombeo **≤ 2 %**, Tr 10, tirante 1/3, **V ≤ 1.80 m/s**; se elimina la regla de 300 l/s; tubería si pendiente < 0.5 % |
| Canal | Mín. **0.80 m** de ancho × 0.60 m | Mín. **0.60 × 0.60 m**, muro 0.80 m, bordo libre Tr 25, descargas sobre Tr 25 / Tr 50 en drenes federales, aplanado pulido en mampostería, preferentemente abierto |
| Bordo libre | Sin fórmula | **Lb = 0.30 + 0.25y, máx. 1.20 m** o gráfica USBR |
| Pendiente mínima de tubería | No fijada | **0.4 %** |
| Separación entre tuberías | No fijada | **0.20 m vertical, 0.40 m horizontal** |
| Rejillas | Solo definición de boca de tormenta | **Nuevo** criterio de ubicación, fórmulas de cuneta (T, y, V con ku 0.376 / 0.752), ejemplo, descarga Ø 30 cm, prohibición de usar rejillas como conexión |
| Cajas de visita | No existían en pluvial | Para Ø ≥ 0.76 m, escalones peralte ≤ 0.50 m y huella ≥ 1.00 m |
| Lavaderos | Sin dimensión | Peralte mínimo **0.30 m** |
| Regulación pluvial | No existía | **Nuevo** §III.9-III.10: gasto de breña Tr 10/50, volumen Tr 50, 1 m³/150 m² en predios < 1,000 m², vertedor Tr 50, desarenadores, tránsito, hidrogramas Mockus y SCS, ejemplo de cárcamo |
| Velocidades en canales | Tabla amplia de suelos con V máx. agua limpia/limosa | Solo concreto liso 3.00, concreto rugoso 3.50, mampostería 3.50 (mín. 0.30) |
| n de Manning | Mampostería 0.020 (en tubería) | Mampostería de canal **0.025**; nueva lista de canales naturales (Ven Te Chow, 0.018 a 0.035); asfalto 0.016 |
| Estadística | Tabla de riesgo-vida útil (Tabla 3.4.a), clasificación de cuencas por área | **Eliminadas**; solo Tr = 1/P(x) y Weibull |
| Servidumbres | No mencionado | Prohibido escurrir de una unidad privada a otra; tubería por servidumbre protocolizada |
| Estudio hidrológico | No detallado | **8 puntos mínimos** y lista adicional (Tr hasta 10,000 años) |
| Autoridad | Dirección de Planeación Hidráulica | **Dirección Divisional de Hidráulica y Construcción** |
| Sin cambio | Q = C·i·A·0.27777 (A en km²), D por Manning (3.208 / 691000), V tubo lleno 0.397, tabla de velocidades en tubería (sin PEAD), geometría de secciones, Ø mínimo 30 cm, pozos iguales al sanitario, prohibición de combinar pluvial y sanitario |
