# Alcantarillado sanitario: criterios de diseño (Capítulo 2, CEA Querétaro 2013)

Fuente: *Normas y Lineamientos Técnicos para las Instalaciones de Agua Potable, Agua Tratada, Alcantarillado Sanitario y Pluvial de los Fraccionamientos y Condominios de las Zonas Urbanas del Estado de Querétaro*, CEA, versión 0.0, enero 2013. Capítulo 2 "Alcantarillado Sanitario", páginas II-1 a II-14.

> Las páginas se citan con el folio del pie de página del PDF (p. II-n).

---

## 1. Datos que debe reunir el proyecto (Tabla 2.1.a, p. II-2)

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
| 18 | Coeficiente de rugosidad de la tubería | Depende del material |
| 19 | Punto de descarga definido por la C.E.A. | Ubicación, diámetro, cota de rasante, cota de arrastre hidráulico |

## 2. Población de proyecto (§2.1.1, p. II-3)

- Se calcula con el desarrollo **al 100 % de su capacidad**, aunque se construya por etapas.
- **Habitacional:** `No. de viviendas × 5 hab/vivienda = habitantes totales`. En zonas urbanas de Querétaro se usan **5 habitantes por vivienda**.
- **Comercial / industrial:** se presenta un estudio (Tabla 2.1.1.a):

| Concepto | Característica |
|---|---|
| Número de lotes | Industrial, comercial |
| Densidad autorizada | habitante/ha |
| Número estimado de obreros y empleados | habitante/turno |
| Número de turnos que se permitirá trabajar | Uno, dos, tres |
| Dotación de la población | Ver Tabla 1.1.2.a (capítulo de agua potable) |

  `No. de lotes × (No. de obreros y empleados por lote) × No. de turnos = habitantes totales`

- **Límite:** población de proyecto ≤ densidad de población autorizada por el uso de suelo.

## 3. Dotación y aportación (§2.1.2 y §2.1.3, p. II-4)

- **Dotación:** agua asignada por habitante (consumos + pérdidas físicas), en l/hab/día. Los valores de la CEA están en la **Tabla 1.1.2.a** (capítulo 1, agua potable), sin considerar reúso ni tratamiento.
- **Aportación:** se toma como porcentaje del consumo de agua potable.
  - Desarrollos de Querétaro: **80 % de la dotación** (el 20 % restante se consume o se pierde en riego y fugas).
  - `QAN = 80 % Qmed APOT (l/hab/día)`
  - Industrial y comercial: el desarrollador analiza qué porcentaje llega al drenaje, considerando reúso en el proceso y áreas verdes.

## 4. Gastos de diseño (§2.1.4, pp. II-4 a II-6)

**No se suman infiltraciones** al gasto medio: la red debe ser hermética y en Querétaro no hay aguas freáticas (p. II-4).

| Gasto | Fórmula | Uso |
|---|---|---|
| Medio | `Qmed AN = QAN = (AP × P) / 86,400` | Base para los demás |
| Mínimo | `Qmin = 0.5 × Qmed AN` | Revisar la velocidad mínima |
| Máximo instantáneo | `Qminst = M × Qmed AN` | Base del extraordinario |
| Coeficiente de Harmon | `M = 1 + 14 / (4 + √Pm)` | — |
| Máximo extraordinario | `Qmext = 1.5 × Qminst` | **Dimensionar el diámetro** y revisar la velocidad máxima |

Variables:

| Símbolo | Significado | Unidad |
|---|---|---|
| Qmed AN | Gasto medio de aguas negras | l/s |
| AP | Aportación de aguas negras (% del consumo de agua) | l/hab/día |
| P | Población | habitantes |
| 86,400 | Segundos del día | s |
| Qmin | Gasto mínimo | l/s |
| M | Coeficiente de Harmon o de variación instantánea | adimensional |
| Pm | Población en **miles** de habitantes | miles de hab |
| Qminst | Gasto máximo instantáneo | l/s |
| 1.5 | Coeficiente de seguridad (zonas urbanas de Querétaro) | — |
| Qmext | Gasto máximo extraordinario | l/s |

Notas:
- **Gasto mínimo al inicio de atarjea = 1.0 l/s**, que equivale a la descarga de un excusado de 6 litros (p. II-5). Con él se revisa la velocidad mínima (≥ 0.30 m/s), empezando con el diámetro mínimo de 30 cm.
- El gasto máximo extraordinario cubre aportaciones fuera de lo normal, como bajadas pluviales de azoteas y patios o un crecimiento de población no previsto (p. II-5).
- Harmon lleva **raíz cuadrada** de Pm (verificado en el PDF, p. II-5). En el .txt extraído la raíz no aparece; no copiar desde ahí.
- La norma no fija valores tope ni mínimo para M.

## 5. Velocidades permisibles (§2.1.5, pp. II-6 y II-7)

- **Velocidad mínima:** `Vmin = 0.30 m/s` con el gasto mínimo de 1 l/s, para evitar sedimentos. (El texto remite a un "capítulo 2.1.6 Gasto mínimo" que no existe; el gasto mínimo está en §2.1.4.)
- **Velocidad máxima:** la que resulte con Qmext, sin pasar los valores de la tabla, para evitar erosión.

**Tabla 2.1.5.a – Velocidad máxima y mínima permisible en tuberías (p. II-6)**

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

- **Pendientes fuertes:** si no se puede seguir la pendiente del terreno, el perfil se **escalona**, y se usan tuberías que **no** se dañen con el sulfuro de hidrógeno que producen las caídas libres (p. II-6).

### Fórmula de Manning (p. II-7)

- Tubo lleno: `V = (r^(2/3) × S^(1/2)) / n`
- Tubo parcialmente lleno: `V = (rh^(2/3) × S^(1/2)) / n`, con `rh = A / Pm`

| Símbolo | Significado | Unidad |
|---|---|---|
| V | Velocidad media del flujo | m/s |
| r | Radio hidráulico total de la tubería | m |
| rh | Radio hidráulico de la sección parcial = A / Pm | m |
| A | Área transversal del flujo | m² |
| Pm | Perímetro mojado | m |
| S | Pendiente (h/l) | adimensional |
| n | Coeficiente de fricción (Tabla 2.1.5.b) | — |

**Tabla 2.1.5.b – Coeficiente de fricción n de Manning (p. II-7)**

| Material | n |
|---|---|
| PVC y Polietileno de alta densidad | 0.009 |
| Asbesto cemento | 0.010 |
| Hierro fundido nuevo | 0.013 |
| Hierro fundido usado | 0.017 |
| Concreto liso | 0.012 |
| Concreto rugoso | 0.016 |
| Mampostería con mortero de cemento | 0.020 |
| Acero soldado con revestimiento interior a base de epoxy | 0.011 |
| Acero sin revestimiento | 0.014 |
| Acero galvanizado nuevo o usado | 0.014 |

> **Pendientes y tirantes:** el capítulo **no fija** pendiente mínima ni máxima numérica ni una relación tirante/diámetro. La pendiente se define por la topografía, las profundidades de otros servicios, los colchones mínimos y el tipo de terreno, y se acepta si cumple las velocidades mínima y máxima (§2.3, p. II-10). Colchones y separaciones están en el capítulo de Lineamientos Técnicos.

## 6. Componentes del sistema (§2.2, pp. II-8 y II-9)

- Los gastos se van acumulando a lo largo de la red, por eso los diámetros aumentan aguas abajo. **No se permite reducir el diámetro** (p. II-8).
- La red debe ser **autolimpiante, autoventilante e hidráulicamente hermética**.
- El sanitario se calcula **separado del pluvial**, con la población y los servicios totales aunque la obra se haga por etapas.
- Los límites de contaminantes que se descargan al alcantarillado los fija la NOM-002-SEMARNAT-1996 (ver también `reglamento-descargas.md`).

| Elemento | Definición resumida |
|---|---|
| Albañal | Tubería que, con su registro, forma la descarga domiciliaria y conecta la edificación con la atarjea |
| Atarjea | Recibe los albañales y los lleva a colectores o emisores |
| Colector | Recibe atarjeas y conduce a un interceptor, un emisor o la planta |
| Interceptor | Recibe solo colectores o interceptores y termina en un emisor o la planta |
| Emisor | Conduce sin recibir más aportaciones hacia la planta y de ahí al cuerpo receptor |
| Otros | Plantas de tratamiento, estaciones de bombeo, descarga final o cuerpo receptor, estructuras complementarias (pozos de visita, registros, cajas) |

Tabla 2.2.a (p. II-9): 1 Albañal, 2 Atarjea, 3 Colector, 4 Interceptor, 5 Emisor, 6 Planta de tratamiento de aguas negras, 7 Cuerpo receptor, y pozo de visita. El esquema muestra los trazos de atarjeas **en peine**, **en bayoneta** y **combinado**.

## 7. Criterio de cálculo, paso a paso (§2.3, pp. II-10 a II-13)

1. Reunir el proyecto de rasantes, el perfil de vialidades y la lotificación.
2. Obtener de la **Dirección de Planeación Hidráulica de la CEA** el punto de conexión y sus características.
3. Conocer la ubicación y profundidad de los demás servicios.
4. Definir el material de la tubería y hacer un primer trazo de atarjeas.
5. Fijar profundidades. Sanitario, pluvial y agua tratada son las redes **más profundas**.
6. Fijar pendientes según la topografía, los otros servicios, los colchones mínimos y el terreno de la zanja.
7. Ubicar y numerar consecutivamente los **pozos de visita**:
   - al inicio de cada atarjea;
   - en cada intersección de tuberías;
   - en cada cambio de pendiente, de diámetro y de dirección;
   - en tramos rectos, a **no más de 60.0 m**.
8. Calcular los gastos totales del desarrollo (sección 4).
9. Repartir los gastos por tramo y acumularlos hacia aguas abajo (p. II-11). Se usan **Qmin** y **QMext**:
   - Por longitud: `Q del tramo 1-2 = Q total × (longitud propia del tramo 1-2 + longitud acumulada) / longitud total de la red del desarrollo`
   - Por descargas: `Q del tramo 1-2 = Q total × (No. de descargas del tramo 1-2 + descargas acumuladas) / No. total de descargas del desarrollo`
   - ⚠️ En el PDF (p. II-11) el numerador está escrito como "Qmin x longitud propia tramo 1-2 + long. acumulada", sin paréntesis. La lectura lógica es la de arriba (Q × (propia + acumulada)). Verificar en PDF p. II-11.
10. Revisar cada tramo con Manning, empezando con el diámetro mínimo de 30 cm:
    - con Qmin → V ≥ mínima de la Tabla 2.1.5.a;
    - con QMext → V ≤ máxima de la Tabla 2.1.5.a.
11. Si no cumple, **primero se cambia la pendiente** y, si hace falta, el diámetro.
12. Calcular las cotas de rasante y de arrastre hidráulico de cada pozo, registro y caja, la longitud del tramo y la pendiente en milésimas.
13. Indicar en el plano la ubicación de los albañales, cómo se conectan a la atarjea y cómo se conectan al interior de la edificación.
14. Colectores e interceptores se calculan igual que las atarjeas.

### Notación de tramos en planos (p. II-12)

| Elemento del ejemplo | Significado |
|---|---|
| 25, 26 | Número del pozo de visita |
| 58.15 | Longitud del tramo (m) |
| 7.5 | Pendiente del tramo (milésimas) |
| 30 | Diámetro de la tubería (cm) |
| 1819.50 / 1819.40 | Cotas de rasante (m s.n.m.) |
| 1818.00 / 1817.56 | Cotas de arrastre hidráulico (m s.n.m.) |
| 1.50 / 1.84 | Altura del pozo de visita (m) |
| Flecha | Sentido del escurrimiento |

(La leyenda del PDF dice "1819.50 y 1919.40"; parece errata de 1819.40.)

## 8. Requisitos adicionales (pp. II-12 y II-13)

- **Diámetro mínimo de atarjea: 30 cm.**
- **Diámetro mínimo de descarga domiciliaria: 15 cm.**
- **Una sola descarga por lote**, sea unifamiliar o condominal, con su ubicación indicada en el plano.
- Cualquier caso distinto lo aprueba la **Dirección de Proyectos de Infraestructura de la CEA**.
- Revisar los niveles contra las otras instalaciones subterráneas:
  - respetar las separaciones horizontal y vertical (capítulo de Lineamientos Técnicos, "Ubicación de Instalaciones y Dimensionamiento de Zanjas");
  - **no se permite** que el sanitario o el agua tratada pasen o crucen **por encima del agua potable**.
- **Dentro de los pozos de visita no se permite ninguna otra instalación.**
- **Tubería sugerida** para red y descargas:
  - PVC con unión espiga-campana, pared sólida con empaque fijo en la campana, o estructurada con **rigidez mínima de 2.5 kg/cm² al aplastamiento**;
  - **PEAD pared sólida RD-32.5**.
- El sanitario **se proyecta primero**, profundizándolo lo necesario para respetar colchones, profundidades y separaciones con el agua potable.

## 9. Obras complementarias: pozos (§2.4, pp. II-13 y II-14)

Los pozos permiten inspeccionar y limpiar la red. Van en uniones y en cambios de diámetro, dirección y pendiente. Hay pozos **comunes, especiales y de caja**.

| Tipo | Diámetro interior superior | Diámetro interior inferior | Tubería que recibe |
|---|---|---|---|
| Pozo común | 60 cm | 1.20 m | Hasta 61 cm |
| Pozo especial | 60 cm | 1.50 m | De 0.76 m a 1.07 m |
| Pozo especial | 60 cm | 2.0 m | 1.22 m y mayores |
| Pozo caja | Rectangular o poligonal de concreto, con chimenea | — | Uniones de conductos de 76 cm o más a los que llegan tuberías de 38 cm o más |

- **Pozos comunes y especiales:** parte inferior cilíndrica y superior troncocónica. En el piso llevan **media caña** con **mesetas laterales**, escalones empotrados y tapa en la chimenea que permita ventilar y entrar.
- **Caída adosada:** estructura lateral que permite caídas en tubería de **30 cm** con un desnivel de **hasta 2.0 m**.
- **Caída libre:** se permite **hasta 60 cm** sin estructura especial. Si el desnivel entre plantillas es mayor, se agregan pozos hasta cumplir.
- Detalles constructivos y materiales autorizados: capítulo de Lineamientos Técnicos.

**Tabla 2.4.a – Separación máxima entre pozos de visita en tramos rectos (p. II-14)**

| Diámetro de la tubería | Separación máxima |
|---|---|
| De 30 cm a 61 cm | 60.0 m |
| De 76 cm a 122 cm | 125.0 m |

---

## Para presupuesto y generadores

| Concepto de obra | Unidad típica | De dónde sale la cantidad |
|---|---|---|
| Tubería de atarjea PVC sanitario (pared sólida o estructurada, ≥ 2.5 kg/cm²) o PEAD RD-32.5, Ø ≥ 30 cm | m | Longitud por tramo y diámetro (plano de notación) |
| Colectores, interceptores y emisores (si aplica) | m | Ídem, por diámetro |
| Descarga domiciliaria Ø 15 cm (albañal + registro), una por lote | pza / m | No. de lotes; longitud de cada albañal |
| Silleta o conexión del albañal a la atarjea | pza | No. de descargas |
| Pozo de visita común (Ø 1.20 m abajo, Ø 0.60 m arriba) | pza, con altura en m | Cada pozo; altura = rasante − arrastre (p. ej. 1.50, 1.84 m) |
| Pozo especial (Ø 1.50 m o 2.0 m) | pza | Tuberías de 0.76 m o más |
| Pozo caja | pza | Uniones de 76 cm o más |
| Estructura de caída adosada | pza | Caídas de más de 0.60 m y hasta 2.0 m en tubería de 30 cm |
| Media caña y mesetas, escalones, brocal y tapa | pza | Por pozo |
| Excavación de zanja | m³ | Longitud × ancho de zanja × profundidad (sale de cotas de rasante y arrastre; anchos en Lineamientos Técnicos) |
| Plantilla, acostillado, relleno compactado | m³ | Según sección de zanja de Lineamientos Técnicos |
| Retiro de material sobrante | m³ | Excavación − relleno (con abundamiento) |
| Conexión a la red existente en el punto que fija la CEA | lote / pza | Uno por punto de descarga |
| Pruebas de hermeticidad | m o tramo | Toda la red (la norma pide red hermética) |

Datos del cálculo que alimentan el generador: número de pozos (≥ 1 cada 60 m en Ø 30 a 61 cm), diámetros por tramo, alturas de pozo y profundidad promedio por tramo.

## Errores comunes / puntos que revisa la CEA

- Calcular la población con un número distinto de **5 hab/vivienda**, o dar una población mayor que la **densidad autorizada**.
- Calcular solo la etapa actual en lugar del desarrollo al **100 %**.
- Sumar infiltración al gasto medio (en Querétaro no se suma).
- Dimensionar con Qminst en lugar de **Qmext = 1.5 × Qminst**.
- Usar menos de **30 cm** en atarjea o menos de **15 cm** en descarga domiciliaria.
- Poner más de una descarga por lote.
- **Reducir el diámetro** aguas abajo.
- Pasar sanitario o agua tratada **por encima del agua potable**.
- Meter otras instalaciones dentro de los pozos de visita.
- Separar pozos más de 60 m (Ø 30 a 61 cm) o más de 125 m (Ø 76 a 122 cm).
- Caídas libres de más de 60 cm sin estructura de caída.
- Combinar sanitario con pluvial (debe ser independiente).
- No indicar en el plano las cotas de rasante y arrastre, la longitud, la pendiente en milésimas, el diámetro y el sentido de flujo de cada tramo.
- No llevar el punto de conexión definido por la Dirección de Planeación Hidráulica de la CEA.
