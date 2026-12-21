# Alcantarillado sanitario: criterios de diseño (Norma Técnica CEA 2023, Capítulo II)

Fuente: *Norma Técnica para el diseño de la infraestructura de Agua Potable, Agua Tratada, Alcantarillado Sanitario y Pluvial del Estado de Querétaro*, Comisión Estatal de Aguas (CEA). Publicada en *La Sombra de Arteaga* el 15/11/2023 (vigente). Reemplaza a las Normas CEA 2013. Capítulo II, pp. 50 a 70.

> Las páginas se citan con el folio "Página | N" del pie, que coincide con la página N del PDF.
> Materiales de tubería, tapas, registros, zanjas y separaciones entre redes están en el Capítulo V (Lineamientos Técnicos); aquí solo se mencionan.

El sistema debe cumplir la **NOM-001-CONAGUA-2011** y las normas de los materiales (p. 50). Las descargas a cuerpo receptor o a alcantarillado deben cumplir la **NOM-001-SEMARNAT-2021** o la **NOM-002-SEMARNAT-1996** cuando la CEA no permita conectarlas a una atarjea o colector existente (§II.2, p. 57).

---

## 1. Datos que debe reunir el proyecto (Tabla II.1.a, p. 51)

| # | Dato | Característica / unidad |
|---|---|---|
| 1 | Tipo de desarrollo | Habitacional, Comercial, Industrial, Mixto / Fraccionamiento, Condominio, Unidad Condominal |
| 2 | Tabla de áreas de usos del suelo (m²) | Terreno; Vendible (habitacional, comercial, etc.); Vialidad; Donaciones; Verde; Otros |
| 3 | Número de lotes | Cantidad (habitacional, comercial, etc.) |
| 4 | Densidad de población autorizada | hab/ha o hab/lote |
| 5 | Población de proyecto | Habitantes (total del desarrollo) |
| 6 | Gasto de consumo (Dotación) | l.p.s. |
| 7 | % de Dotación | % |
| 8 | Gasto de aportación de aguas negras | l.p.s. |
| 9 | Gasto medio diario | l.p.s. |
| 10 | Gasto mínimo | l.p.s. |
| 11 | No. de Harmon | M |
| 12 | Coeficiente de seguridad | **1.5** |
| 13 | Gasto máximo instantáneo | l.p.s. |
| 14 | Gasto máximo extraordinario | l.p.s. |
| 15 | Velocidad máxima | m/s |
| 16 | Velocidad mínima | m/s |
| 17 | Tipo de tubería a emplear | Material, características |
| 18 | Coeficiente de rugosidad de la tubería | Función del material |
| 19 | Punto de descarga definido por la CEA | Ubicación, diámetro, cota de rasante, cota de arrastre hidráulico |

## 2. Población de proyecto (§II.1.1, pp. 51-52)

- Se calcula con el desarrollo **al 100 % de su capacidad**, aunque se construya por etapas.
- **Habitacional:** `No. de viviendas × 5 hab/vivienda = habitantes totales` (zonas urbanas del Estado de Querétaro: **5 habitantes por vivienda**).
- **Comercial / industrial:** se presenta un estudio (Tabla II.1.b, p. 52):

| No. | Concepto | Característica |
|---|---|---|
| 1 | Número de lotes | Industrial, comercial |
| 1 | Densidad autorizada | "Habitante / Hab." (así viene; ⚠️ errata, en 2013 decía hab/ha) |
| 2 | Número estimado de obreros y empleados | Habitante / turno |
| 3 | Número de turnos que se permitirá trabajar | Uno, dos, tres |
| 4 | Dotación de la población | Ver Capítulo I, Tabla I.1.c |

  `No. de lotes × (No. de obreros y empleados por lote) × No. de turnos = habitantes totales`

- **Límite:** población de proyecto ≤ densidad de población autorizada por el uso de suelo (p. 52). (En el .txt se perdió el signo; en el contexto es "menor o igual".)

## 3. Dotación y aportación (§II.1.2 y §II.1.3, pp. 52-53)

- **Dotación:** agua asignada por habitante (consumos + pérdidas físicas), en l/hab/día. Los valores de la CEA están en el **Capítulo I (§I.1.2)**, sin considerar reúso ni tratamiento. Los gastos de consumo están en el Capítulo I (agua potable).
- **Aportación = 80 % de la dotación de agua potable** (el 20 % se consume o se pierde en riego de áreas verdes y fugas). Sistemas separados: no se mezcla lluvia con aguas residuales.

  `QAN = 80 % Qmed APOT (l/hab/día)` — QAN = gasto medio de aguas residuales; Qmed APOT = gasto medio de agua potable (p. 53).

- Industrial y comercial: el desarrollador analiza qué porcentaje de la dotación llega al drenaje, considerando el reúso en el proceso y en áreas verdes.
- **Un registro de albañal por cada domicilio o descarga**, para mantenimiento y para monitorear lo que se vierte (p. 53).
- **Diámetro mínimo de atarjea: 30 cm** (p. 53).

## 4. Gastos de diseño (§II.1.4, pp. 53-55)

**No se suman infiltraciones** al gasto medio: la red debe ser hermética y en Querétaro no hay aguas freáticas (p. 53).

| Gasto | Fórmula | Uso |
|---|---|---|
| Medio | `Qmed AN = (AP × P) / 86,400` | Base de los demás (p. 53) |
| Mínimo | `Qmin = 0.5 × Qmed AN` | Revisar la velocidad mínima (p. 54) |
| Coeficiente de Harmon | `M = 1 + 14 / (4 + √Pm)` | (p. 54, raíz verificada en PDF) |
| Máximo instantáneo | `Qminst = M × Qmed AN` | Base del extraordinario (p. 54) |
| Máximo extraordinario | `Qmext = 1.5 × Qminst` | **Dimensionar el diámetro** y revisar la velocidad máxima (p. 55) |

| Símbolo | Significado | Unidad |
|---|---|---|
| Qmed AN | Gasto medio de aguas residuales (aguas negras) | l/s |
| AP | Aportación de aguas residuales (% del consumo de agua) | l/hab/día |
| P | Población | habitantes |
| 86,400 | Segundos en un día | s |
| Qmin | Gasto mínimo | l/s |
| M | Coeficiente de Harmon o de variación instantánea | adimensional |
| Pm | Población en **miles** de habitantes | miles de hab |
| Qminst | Gasto máximo instantáneo | l/s |
| 1.5 | Coeficiente de seguridad (zonas urbanas de Querétaro) | — |
| Qmext | Gasto máximo extraordinario | l/s |

**Límites de M (p. 54):**

| Caso | Valor de M |
|---|---|
| Población acumulada **menor a 1,000** hab | **3.8** constante |
| Población acumulada **mayor a 100,000** hab | **2.0** constante |
| Zonas **industriales o comerciales** sin análisis de variación real | **1.5** |

- El gasto máximo extraordinario cubre aportaciones fuera de lo normal: bajadas pluviales de azoteas y patios, o un crecimiento demográfico explosivo no previsto (p. 54).

### Reparto por tramo (§II.3, p. 60)

Se usan **Qmin** y **QMext** por vivienda, multiplicados por el número de descargas entre pozo y pozo, acumulando hacia aguas abajo:

- `Qmin/vivienda = 0.5 Qmed / No. viviendas`
- `QMext/vivienda = 1.5 × Qmax instantáneo / No. viviendas`

## 5. Velocidades, pendiente y llenado (§II.1.5, pp. 55-56)

- **Velocidad mínima:** `Vmin = 0.30 m/s` con `Qmin = 0.5 Qmed AN`, para evitar sedimentos (p. 55).
- **Velocidad máxima:** la que resulte con Qmext, sin rebasar la tabla, para evitar erosión (p. 55).

**Tabla II.1.c – Velocidad máxima y mínima permisible en tuberías (p. 55)**

| Material de la tubería | Mínima (m/s) | Máxima (m/s) |
|---|---|---|
| Concreto simple hasta 45 cm de diámetro | 0.30 | 3.00 |
| Concreto reforzado a partir de 60 cm de diámetro | 0.30 | 3.50 |
| Acero con revestimiento | 0.30 | 5.00 |
| Acero sin revestimiento | 0.30 | 5.00 |
| Acero galvanizado | 0.30 | 5.00 |
| Asbesto cemento | 0.30 | 5.00 |
| Fierro fundido | 0.30 | 5.00 |
| Hierro dúctil | 0.30 | 5.00 |
| PEAD (Polietileno de Alta Densidad) | 0.30 | 5.00 |
| PVC (Policloruro de Vinilo) | 0.30 | 5.00 |

(En el PDF los ocho materiales de abajo comparten una celda combinada con 0.30 / 5.00.)

- **Pendientes fuertes:** si no se puede seguir el terreno, se escalona el perfil y se usan tuberías **no** afectadas por el sulfuro de hidrógeno de las caídas libres (p. 55).
- **Pendiente mínima: 4 mm/m (S = 0.004 = 0.40 %)**, por constructibilidad, aunque el cálculo permita menos; evita tubos horizontales o en contrapendiente (p. 56; repetido en §II.6, p. 70).
- **Capacidad:** para tubo parcialmente lleno la CEA considera el **llenado máximo al 80 %** (p. 56).

### Manning, tubo parcialmente lleno (p. 56; también §II.3.1, p. 60)

`V = (rh^(2/3) × S^(1/2)) / n`

| Símbolo | Significado | Unidad |
|---|---|---|
| V | Velocidad media del flujo | m/s |
| rh | Radio hidráulico de la sección parcial = A / Pm | m |
| A | Área transversal del flujo | m² |
| Pm | Perímetro mojado | m |
| S | Pendiente h/l | adimensional |
| n | Coeficiente de fricción (Tabla II.1.d) | — |

(El texto dice "la fórmula anterior se convierte en…", pero la de tubo lleno no aparece en el capítulo II. La de tubo lleno está en §III.7.2 del pluvial.)

**Tabla II.1.d – Coeficiente de fricción n de Manning (p. 56)**

| Material | n |
|---|---|
| PVC pared sólida | 0.009 |
| Fibrocemento | 0.011 a 0.015 |
| PVC estructurado (en diámetros de 45 cm en adelante) | 0.009 |
| PEAD corrugado, pared interior lisa | 0.010 a 0.013 (más usado **0.012**) |
| PEAD corrugado, pared interior corrugada | **0.120** ⚠️ (así en el PDF; probable errata por 0.020) |
| Poliéster reforzado con fibra de vidrio (PRFV) | 0.009 |
| Hierro fundido nuevo | 0.013 |
| Hierro fundido usado | 0.017 |
| Concreto liso | **0.012 a 0.14** ⚠️ (así en el PDF; probable errata por 0.014) |
| Concreto rugoso | 0.016 |
| Mampostería con mortero de cemento | 0.020 |
| Acero soldado con revestimiento interior a base de epoxi | 0.011 |
| Acero sin revestimiento | 0.014 |
| Acero galvanizado nuevo o usado | 0.014 |

> ⚠️ Contradicción interna: para tuberías pluviales la Tabla III.7.c (p. 86) da **PVC y PEAD = 0.009** y asbesto cemento = 0.010, sin distinguir PEAD corrugado.

## 6. Componentes del sistema (§II.2, pp. 57-58)

Integran el sistema: albañales, atarjeas, colectores, interceptores, emisores, plantas de tratamiento, estaciones de bombeo, descarga final o cuerpo receptor y estructuras complementarias (pozos de visita, registros, cajas).

- La red debe ser **autolimpiante, autoventilante e hidráulicamente hermética** (p. 57).
- Se proyecta con el total de servicios y población aunque se construya por etapas, y **separada del pluvial** (p. 57).

Tabla II.2.a (p. 58): 1 Albañal, 2 Atarjea, 3 Colector, 4 Interceptor, 5 Emisor, 6 Planta de tratamiento de aguas negras, 7 Cuerpo receptor, y símbolo de pozo de visita. El esquema muestra trazos de atarjeas **en peine**, **en bayoneta** y **combinado**.

## 7. Criterio de cálculo paso a paso (§II.3, pp. 59-61)

1. Tener el proyecto de rasantes, el perfil de vialidades y la lotificación.
2. **Antes de presentar**, contar con los puntos de descarga fijados por la **Dirección técnica de la CEA** encargada de la planeación de la zona.
3. Conocer ubicación y profundidad de los demás servicios para prever interferencias.
4. Definir material de tubería y hacer un primer trazo de atarjeas.
5. Fijar profundidades: sanitario, pluvial y agua tratada son las redes **más profundas**.
6. Fijar pendientes según topografía, otros servicios, colchones mínimos y tipo de terreno de la zanja.
7. Ubicar y numerar consecutivamente los **pozos de visita** en:
   - inicio de atarjea;
   - cada intersección de tuberías;
   - cada cambio de pendiente, de diámetro y de dirección;
   - tramos rectos a **no más de 60.0 m** (ver Tabla II.4.a para Ø ≥ 76 cm).
8. Calcular gastos totales (sección 4) y repartirlos por tramo acumulando aguas abajo, con Qmin y QMext por vivienda × descargas del tramo.
9. Revisar con Manning, empezando con **Ø 30 cm**: con Qmin, V ≥ mínima; con QMext, V ≤ máxima (Tabla II.1.c).
10. Si no cumple, **primero se cambia la pendiente** y, si hace falta, el diámetro.
11. Obtener cotas de rasante y arrastre hidráulico de cada pozo, registro sanitario y caja, la longitud del tramo y la pendiente en milésimas.
12. Indicar en plano la ubicación de los albañales, su conexión a la atarjea y su conexión al interior de la edificación.
13. Colectores e interceptores se calculan igual que las atarjeas. En el Capítulo IV hay una tabla ejemplo de cálculo de red sanitaria (p. 61).

### Notación de tramos en planos (p. 61)

| Elemento del ejemplo | Significado |
|---|---|
| 25, 26 | Pozo de visita y número |
| 58.15 | Longitud del tramo (m) |
| 7.5 | Pendiente del tramo (milésimas) |
| 30 | Diámetro de la tubería (cm) |
| 1819.50 / 1819.40 | Cotas de rasante (m s.n.m.) |
| 1818.00 / 1817.56 | Cotas de arrastre hidráulico (m s.n.m.) |
| 1.50 / 1.84 | Altura del pozo de visita (m) |
| Flecha | Sentido del escurrimiento |

Formato en plano: `58.15 - 7.5 - 30`. (La leyenda dice "1819.50 y 1919.40"; es errata de 1819.40, igual que en 2013.)

## 8. Pozos de visita: tipos y cuándo se usan (§II.4, pp. 61-63)

Permiten inspección y limpieza. Van en uniones, cambios de diámetro, dirección y pendiente, y en tramos rectos ≤ 60 m (Ø 30 a 61 cm) o ≤ 125 m (Ø 76 cm o más). Llevan **media caña** en el piso, **escalones empotrados** y **tapa en la chimenea** que permita ventilar y entrar (p. 61).

Clasificación: pozos comunes, pozos-caja, pozos con caída (libre o adosada) y pozos-caja escalonados; además prefabricados.

| Tipo | Profundidad | Geometría | Se usa cuando |
|---|---|---|---|
| **Pozo común** (§II.4.2) | 1.00 a 3.50 m | Ø interior 0.60 m arriba y **1.20 m** abajo; cilindro de 1.00 m abajo + cono truncado arriba de **2.50 m máx.** | Tuberías de **hasta 61 cm** |
| **Pozo caja** hasta 3.50 m (§II.4.3) | ≤ 3.50 m | Sección rectangular o poligonal de concreto, con chimenea como la del pozo común | Uniones de **dos o más conductos de 76 cm o más** |
| **Pozo caja** mayor a 3.51 m (§II.4.4) | > 3.51 m | Muros de concreto en toda la altura y **dos tapas** a nivel de rasante (tabla abajo) | Pozos profundos |
| **Caída libre** (§II.4.5) | — | Pozo común sin estructura especial | Desnivel entre plantillas **≤ 60 cm** |
| **Caída adosada** (§II.4.6) | — | Pozo común o caja con tubo adosado lateral | Desnivel **0.60 a 2.00 m** con tubería **hasta 45 cm** |
| **Pozo caja con caída escalonada** (§II.4.7) | — | Dos accesos y escalonamiento interior (caídas parciales) | Tubería **> 45 cm (60 a 122 cm)** con caída **> 60 cm** |
| **Prefabricado** (§II.4.8) | — | Concreto, entrada excéntrica o concéntrica; común, especial o caja | Debe cumplir **NMX-C-413-ONNCCE-2016** (el texto dice "MNX") |

**Pozo-caja de más de 3.51 m – medidas a paños interiores en toda la altura (p. 62)**

| Ø de tubos | Caja de concreto armado |
|---|---|
| ≤ 61 cm | **1.80 × 1.80 × h m**, dos tapas a nivel de rasante |
| 76 cm a 1.07 m | **2.20 × 2.20 × h m**, dos tapas a nivel de rasante |
| ≥ 1.22 m | **2.40 × 2.40 × h m**, dos tapas a nivel de rasante |

(La columna dice "Øs tubos (cm)" pero mezcla cm y m: "76 a 1.07" y ">= 1.22".)

Reglas de caídas:
- Desnivel > 60 cm sin estructura: agregar pozos hasta cumplir, o usar caída adosada (p. 62).
- Desnivel > 2.00 m en caída adosada: agregar pozos para que cada caída sea ≤ 2.00 m (p. 62).
- Ø > 45 cm con caída: **pozo caja con caída escalonada** (p. 62).

**Pozo prefabricado, elementos (p. 63):** a) base con campanas de entrada, espigas de salida, medias cañas y banqueta; b) cuerpo monolítico o con extensiones; c) cono de acceso concéntrico o excéntrico; d) brocal y tapa (**no se permiten de concreto**); e) escalones; f) elementos de sellado.

**Tapa y brocal (§II.4.9, p. 63):** Ø **60 cm**; materiales en el Capítulo V.

### Registro de albañal (§II.4.10, pp. 63-64)

- Es donde inicia la red; recibe la descarga de cada construcción.
- **No sustituye pozos de visita**, salvo casos ampliamente justificados y con autorización de la CEA.
- Altura **no mayor de 2.00 m** (recomendación por mantenimiento); **profundidad mínima 0.90 m**.
- Tapa estructurada para paso vehicular. En banqueta: armado **#3 @ 10 cm**; en camellones o zonas ajardinadas: **#3 @ 20 cm** (según §V.3.10).
- Tapa con orificios solo si sustituye un pozo en atarjea; dentro de predios particulares, **tapa ciega**.
- **Longitud máxima entre el registro domiciliario y la atarjea: 12.00 m** (p. 64). ⚠️ (la norma dice 12.00 m en §II.4.10 y 10.00 m en §V.3.9: diseñar con 10 m).

### Separación máxima entre pozos (Tabla II.4.a, p. 64)

| Diámetro de la tubería | Separación máxima |
|---|---|
| De 30 cm a 61 cm | **60.0 m** |
| De 76 cm a 122 cm | **125.0 m** |

## 9. Medición de descargas y canal Parshall (§II.4.12 y §II.4.13, pp. 64-69)

### Obligaciones (§II.4.12, p. 64)

- Usuarios **no domésticos** que descarguen **más de 200 m³/mes** (con el gasto medio), a solicitud de la CEA: **medidor totalizador de registro continuo** e instalaciones de muestreo en cada descarga.
- **Todos los inmuebles sin excepción:** un **registro en el límite del predio sobre banqueta** para aforos e inspección de calidad.
- Comida rápida, restaurantes e industrias: **trampa de grasas obligatoria** dentro del predio, operada por el propietario.

### Canal Parshall (§II.4.13, pp. 64-68)

- Puede construirse en sitio o comprarse prefabricado. Es enunciativo: se aceptan otros dispositivos más precisos. Canal y medidor ultrasónico deben cumplir **NMX-AA-179-SCFI-2018** (o la vigente). En **bombeo**, medidor **electromagnético o ultrasónico** apto para agua residual, a tubo lleno (pp. 64, 69).
- Partes: transición de entrada, sección convergente, garganta y sección divergente.
- Descarga libre: **`Q = C × (Ha)^n`** (p. 65).
- Sumergencia: **`S = Hb / Ha`** (Ha = tirante aguas arriba de la cresta; Hb = tirante aguas abajo) (p. 67).
- Si la sumergencia rebasa la permitida: **`Qs = Q − Qe`** (Qs = gasto bajo sumergencia; Q = gasto con la ecuación; Qe = gasto de corrección) (p. 68). La norma no da cómo calcular Qe.

**Selección del ancho de garganta (p. 65)**

| W (cm) | W (in) | Q mín (l/s) | Q máx (l/s) |
|---|---|---|---|
| 2.54 | 1 | 0.09 | 5.38 |
| 5.09 | 2 | 0.18 | 13.21 |
| 7.62 | 3 | 0.77 | 31.76 |
| 15.24 | 6 | 1.50 | 107.96 |
| 22.86 | 9 | 2.50 | 251.33 |
| 30.48 | 12 | 3.34 | 454.66 |
| 45.72 | 18 | 4.79 | 694.64 |
| 60.96 | 24 | 12.10 | 934.54 |
| 91.44 | 36 | 17.34 | 1416.88 |
| 121.92 | 48 | 34.62 | 1912.09 |
| 152.40 | 60 | 42.56 | 2411.03 |
| 182.88 | 72 | 73.19 | 2913.67 |
| 213.36 | 84 | 85.98 | 3422.92 |
| 243.84 | 96 | 96.42 | 3927.82 |
| 304.80 | 120 | 158.32 | 8312.91 |

**Valores de C y n (p. 67)**

| W | C | n |
|---|---|---|
| *W y Ha en mm, Q en l/s* | | |
| 25.40 | 0.001352 | 1.55 |
| 50.90 | 0.002702 | 1.55 |
| 76.20 | 0.003965 | 1.55 |
| 152.40 | 0.006937 | 1.58 |
| 228.60 | 0.013762 | 1.53 |
| *W y Ha en m, Q en m³/s* | | |
| 0.3048 | 0.69 | 1.52 |
| 0.4572 | 1.06 | 1.54 |
| 0.6096 | 1.43 | 1.55 |
| 0.9144 | 2.18 | 1.57 |
| 1.2192 | 2.95 | 1.58 |
| 1.5240 | 3.73 | 1.59 |
| 1.8288 | 4.52 | 1.6 |
| 2.1336 | 5.31 | 1.6 |
| 2.4384 | 6.11 | 1.61 |
| 3.0480 a 15.2400 (3.0480, 3.6590, 4.5720, 6.0960, 7.6200, 9.1440, 12.1920, 15.2400) | 7.46, 8.86, 10.96, 14.45, 17.94, 21.44, 28.43, 35.41 | 1.6 |

(n viene en celdas combinadas: 1.55 para 25.4-76.2 mm; 1.6 para 1.8288-2.1336 m y para 3.048-15.24 m.)

**Tabla II.4.b – Sumergencia máxima permitida (p. 68)**

| W | S máx |
|---|---|
| 25.4, 50.8, 76.2 mm | 50 % |
| 152.4, 228.6 mm | 60 % |
| 0.3048 a 2.4384 m | 70 % |
| 3.0480 a 15.2400 m | 80 % |

**Medidas estándar (Tabla 1, p. 66)** — dimensiones A, a, B, C, D, E, T, G, K, M, N, P, R, X, Y por ancho W, en mm (W ≤ 228.6 mm) y en m (W ≥ 0.3048 m). Ejemplos legibles:

| W (mm) | A | a | B | C | D | E | T | G | K | M | N | P | R | X | Y |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 25.4 | 363 | 242 | 356 | 93 | 167 | 229 | 76 | 203 | 19 | — | 29 | — | — | 8 | 13 |
| 50.8 | 414 | 276 | 406 | 135 | 214 | 254 | 114 | 254 | 22 | — | 43 | — | — | 16 | 25 |
| 76.2 | 467 | 311 | 457 | 178 | 259 | 457 | 152 | 305 | 25 | — | 57 | — | — | 25 | 38 |
| 152.4 | 621 | 414 | 610 | 394 | 397 | 610 | 305 | 610 | 76 | 305 | 114 | 902 | 406 | 51 | 76 |
| 228.6 | 879 | 587 | 864 | 381 | 575 | 762 | 305 | 457 | 76 | 305 | 114 | 1080 | 406 | 51 | 76 |

⚠️ La tabla está escaneada en baja resolución; para W ≥ 0.3048 m verificar en PDF p. 66 antes de construir.

Nomenclatura: W ancho de garganta; A longitud de paredes de la sección convergente; a ubicación del punto de medición Ha; B longitud de la sección convergente; C ancho de salida; D ancho de entrada de la sección convergente; E profundidad total; T longitud de garganta; G longitud de la sección divergente; H longitud de paredes de la sección divergente; K diferencia de elevación entre salida y cresta; M longitud de la transición de entrada; N profundidad de la cubeta; P ancho de entrada de la transición; R radio de curvatura; X abscisa del punto de medición Hb; Y ordenada del punto de medición (p. 66).

### Sensor de nivel para canal abierto, mínimos (§II.4.13.4, p. 68)

| Requisito | Valor |
|---|---|
| Tipo | Ultrasónico o de área-velocidad |
| Gabinete | Resistente a rayos UV; NEMA 4 mínimo |
| Almacenamiento de datos | Mínimo cada 1 minuto |
| Alimentación | Eléctrica o baterías |
| Comunicación | Recuperación remota, SMS, telemetría compatible con la CEA |
| Protección | IP65; sensores IP68; protección contra descargas eléctricas |
| Material de sensores | Tefzel, PVC, o PVC y teflón |
| Compensación | Temperatura (agua y/o aire) incluida |
| Exactitud | Mejor que ±3 mm o ±0.1 % de escala completa |
| Repetibilidad | Máx. ±0.05 % de escala completa |
| Resolución | ≤ 3 mm |
| Temperatura de operación | −20 °C a 60 °C |
| Voltaje | 120-240 VAC o 12-40 VDC |

Instalación: en **caseta o nicho con herrería** antivandálica, dentro del predio, con acceso fácil para la CEA; resguardo y mantenimiento **permanente a cargo del propietario o desarrollador** (p. 69).

## 10. Seguridad para entrar a pozos en operación (§II.5, pp. 69-70)

| Medida | Requisito |
|---|---|
| Monitorear atmósfera antes y durante | Oxígeno **19.5 % a 21 %**; CO **≤ 35 ppm**; H₂S **≤ 10 ppm**; límite inferior de explosividad (metano) **< 10 %** |
| Ventilación | Abrir un pozo adicional cercano; extraer aire antes y durante |
| Equipo | Botas, casco, arnés con argollas a la altura de los hombros (extracción vertical), cable de extracción, traje protector desechable |
| Otros | Iluminación adecuada; **siempre al menos un trabajador afuera** mientras otro trabaja dentro |

## 11. Consideraciones básicas (§II.6, p. 70)

- **Atarjea mínima: 30 cm.**
- **Descarga domiciliaria mínima: 15 cm; 20 cm para edificios.**
- **Pendiente mínima del arrastre hidráulico: S = 0.40 % (0.004)**, aunque el cálculo permita menos.
- **Una sola descarga por lote**, unifamiliar o condominal, indicada en plano.
- Casos distintos: aprobación de la **Dirección Divisional de Proyectos de Infraestructura** de la CEA.
- Análisis de niveles entre instalaciones subterráneas:
  - separaciones horizontal y vertical según Capítulo V ("Ubicación de Instalaciones y Dimensionamiento de Zanjas");
  - **no se permite** que sanitario, pluvial o agua tratada crucen **por encima del agua potable**; casos imposibles se concilian con la Dirección Divisional de Proyectos de Infraestructura;
  - **dentro de los pozos de visita no se permite ninguna otra instalación**;
  - tubería de red y descargas, y tapas: Capítulo V;
  - el sanitario **se proyecta primero** y se profundiza lo necesario para respetar colchones y separaciones con el agua potable;
  - las redes sanitarias de un condominio **no deben cruzar terrenos de otra propiedad privada** (p. ej. otro condominio).

---

## Para presupuesto y generadores

| Concepto | Unidad | Cómo se cuantifica según la norma |
|---|---|---|
| Tubería de atarjea Ø ≥ 30 cm (material según Cap. V) | m | Longitud por tramo y diámetro del plano (`58.15 - 7.5 - 30`) |
| Colector / interceptor / emisor | m | Ídem por diámetro |
| Descarga domiciliaria Ø 15 cm (Ø 20 cm en edificios), una por lote | pza + m | No. de lotes; longitud de albañal ≤ 10.00 m hasta la atarjea ⚠️ (la norma dice 12.00 m en §II.4.10 y 10.00 m en §V.3.9: diseñar con 10 m) |
| Registro de albañal (prof. mín. 0.90 m, máx. recomendado 2.00 m) | pza | Uno por domicilio/descarga; tapa #3@10 cm en banqueta o #3@20 cm en jardín |
| Registro de inspección en límite de predio sobre banqueta | pza | Uno por inmueble (todos sin excepción) |
| Pozo de visita común (Ø 1.20 m / 0.60 m, prof. 1.00-3.50 m) | pza, con altura en m | Inicio de atarjea, intersecciones, cambios de pendiente/diámetro/dirección y cada ≤ 60 m; altura = rasante − arrastre |
| Pozo caja ≤ 3.50 m | pza | Uniones de dos o más conductos ≥ 76 cm |
| Pozo caja > 3.51 m (1.80×1.80, 2.20×2.20 o 2.40×2.40 m × h) | pza / m³ de concreto armado | Según Ø de tubos; dos tapas |
| Estructura de caída adosada | pza | Desniveles 0.60-2.00 m con Ø ≤ 45 cm |
| Pozo caja con caída escalonada | pza | Ø 60-122 cm con caída > 60 cm |
| Pozo prefabricado (NMX-C-413-ONNCCE-2016) | pza | Alternativa al colado; brocal y tapa no de concreto |
| Brocal y tapa Ø 60 cm | pza | Uno por pozo (dos en pozo caja > 3.51 m) |
| Escalones empotrados, media caña | pza / lote | Por pozo |
| Trampa de grasas | pza | Restaurantes, comida rápida e industrias |
| Canal Parshall + medidor (NMX-AA-179-SCFI-2018) y caseta con herrería | lote | No domésticos > 200 m³/mes a solicitud de la CEA |
| Medidor electromagnético/ultrasónico en bombeo | pza | Descargas por bombeo |
| Excavación, plantilla, relleno, acarreos | m³ | Longitud × sección de zanja (Cap. V) × profundidad media del tramo (de cotas de arrastre y rasante) |
| Conexión al punto de descarga fijado por la CEA | pza | Uno por punto |
| Prueba de hermeticidad | m / tramo | Toda la red (red hermética, §II.2). La norma CEA no da el método: se hace según la NOM-001-CONAGUA-2011, obligatoria por §V.5, con criterio de la supervisión CEA. Aparte va la prueba de circulación (§VI.10) |

## Errores comunes / puntos que revisa la CEA

- Población distinta de **5 hab/vivienda** o mayor que la **densidad autorizada**; no calcular al **100 %** del desarrollo.
- Sumar infiltración al gasto medio.
- Usar M fuera de límites: **3.8** con < 1,000 hab, **2.0** con > 100,000 hab, **1.5** en industrial/comercial sin estudio.
- Dimensionar con Qminst en lugar de **Qmext = 1.5 × Qminst**.
- Revisar velocidad mínima con 1 l/s (criterio 2013); ahora es con **Qmin = 0.5 Qmed**.
- Pendiente menor de **0.004** o tubo a más del **80 %** de llenado.
- Atarjea < 30 cm; descarga < 15 cm (o < 20 cm en edificio); más de una descarga por lote.
- Albañal de más de **12 m** de largo; registro de menos de **0.90 m** o más de 2.00 m; registros sustituyendo pozos sin autorización.
- Pozos a más de 60 m (Ø 30-61 cm) o 125 m (Ø 76-122 cm); caída libre > 60 cm; caída adosada > 2.00 m o con Ø > 45 cm.
- Brocal o tapa de concreto en pozo prefabricado.
- Sanitario, pluvial o agua tratada por encima del agua potable; otras instalaciones dentro de pozos; red de un condominio cruzando otro predio.
- Presentar sin el punto de descarga de la CEA; no indicar cotas, longitud, pendiente en milésimas, diámetro y sentido de flujo.
- Omitir trampa de grasas o registro de inspección en banqueta.

## Cambios respecto a 2013

| Tema | 2013 | 2023 |
|---|---|---|
| Velocidad mínima | Con **gasto mínimo de 1.0 l/s** al inicio de atarjea (excusado de 6 l) | Con **Qmin = 0.5 Qmed AN**; se eliminó el 1.0 l/s |
| Límites de Harmon | No fijaba tope ni mínimo | **M = 3.8** si P < 1,000; **M = 2.0** si P > 100,000; **M = 1.5** industrial/comercial |
| Pendiente mínima | No fijaba valor numérico | **4 mm/m (0.40 %)** obligatoria |
| Llenado máximo | No fijaba relación tirante/diámetro | **80 %** en tubo parcialmente lleno |
| Descarga domiciliaria | Ø 15 cm | Ø 15 cm, **Ø 20 cm en edificios** |
| Registro de albañal | Sin requisitos en el capítulo | Prof. mín. **0.90 m**, altura máx. recomendada 2.00 m, tapa #3@10 / #3@20 cm, albañal ≤ **12.00 m** ⚠️ (la norma dice 12.00 m en §II.4.10 y 10.00 m en §V.3.9: diseñar con 10 m), uno por domicilio |
| Pozos | Común, **especial** (Ø 1.50 m y 2.0 m abajo) y caja | Se **elimina el pozo especial**; entran pozo caja > 3.51 m (1.80/2.20/2.40 m), **caída escalonada** y **prefabricados NMX-C-413-ONNCCE-2016** (sin brocal/tapa de concreto) |
| Pozo común | Ø 0.60/1.20 m | Igual, más profundidad **1.00-3.50 m** y cono de 2.50 m máx. |
| Caída adosada | Tubería de 30 cm, hasta 2.0 m | Tubería **hasta 45 cm**, desnivel **0.60-2.00 m** |
| Pozo caja | Uniones de ≥ 76 cm que reciben ≥ 38 cm | Uniones de dos o más conductos de ≥ 76 cm |
| Rugosidad n | PVC y PEAD 0.009; asbesto 0.010 | Lista nueva: PVC sólido/estructurado 0.009, **fibrocemento 0.011-0.015**, **PEAD corrugado 0.010-0.013 (0.012)**, **PRFV 0.009**; asbesto cemento ya no aparece |
| Tubería sugerida | PVC ≥ 2.5 kg/cm² o PEAD RD-32.5 en el capítulo | Remite al Capítulo V |
| NOM de descargas | NOM-002-SEMARNAT-1996 | Se agrega **NOM-001-SEMARNAT-2021** y **NOM-001-CONAGUA-2011** |
| Medición | No existía | **Nuevo**: medidor en no domésticos > 200 m³/mes, registro en banqueta para todos, **trampa de grasas**, canal Parshall y sensor |
| Seguridad en pozos | No existía | **Nuevo** §II.5 (O₂, CO, H₂S, LEL, ventilación, arnés) |
| Reparto de gasto por tramo | Por longitud o por descargas acumuladas | Por **descargas × gasto por vivienda** |
| Cruces | Sanitario y tratada no sobre agua potable | Se agrega el **pluvial**; prohibido cruzar predios de otro condominio |
| Autoridad | Dirección de Planeación Hidráulica / Dirección de Proyectos de Infraestructura | Dirección técnica de planeación / **Dirección Divisional de Proyectos de Infraestructura** |
| Sin cambio | 5 hab/viv, 80 % de aportación, Qmin = 0.5 Qmed (la fórmula no cambió; lo que se eliminó fue el mínimo de 1 l/s), coef. 1.5, Tabla de velocidades, separación 60/125 m, caída libre 60 cm, atarjea 30 cm |
