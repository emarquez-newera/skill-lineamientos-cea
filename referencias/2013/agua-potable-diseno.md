# Agua potable — Criterios de diseño (Capítulo 1, Normas CEA Querétaro 2013)

Fuente: Normas y Lineamientos Técnicos CEA Querétaro, Versión 0.0, enero 2013, Capítulo 1 "Agua Potable". Las páginas citadas son las del índice del capítulo 1 (p. 1 a p. 14).

> ⚠️ **HUECO IMPORTANTE EN LA FUENTE.** La versión consultada del capítulo 1 (15 hojas) **termina en la p. 14**, justo después de anunciar "el ejemplo de cálculo para un periodo de bombeo de 24 hrs. y de 12 hrs.". **No vienen** (aunque el índice las anuncia):
> - Tabla 1.3.1.b "Valor de F para distintos horarios de bombeo" (p. 15) y Tabla 1.3.1.c (ejemplo)
> - 1.3.2 Cisterna y tinaco (p. 17)
> - 1.4 Redes de distribución: 1.4.1 Formas de distribución (p. 18), 1.4.2 Criterio del cálculo hidráulico (p. 19) — **presiones mínimas y máximas, diámetros mínimos** —, 1.4.3 Consideraciones adicionales (p. 21)
> - 1.5 Válvulas (p. 22)
> - 1.6 Sistema de bombeo secundario (p. 25)
>
> No se inventan esos valores aquí. Para completarlos hay que conseguir el capítulo 1 completo (portal de la CEA o copia física). Mientras tanto, parte de la información relacionada está en el Capítulo 5 (p. ej. 5.2.22 Sistema de bombeo secundario, 5.2.13 válvulas de seccionamiento, 5.2.14 válvulas de control y de admisión/expulsión de aire) — ver los archivos de lineamientos técnicos de esta skill.

---

## 1. Datos de proyecto (§1.1, p. 2)

Tabla 1.1.a — Datos que debe definir todo proyecto de agua potable:

| No | Dato | Característica |
|---|---|---|
| 1 | Tipo de desarrollo | Habitacional, comercial, industrial, mixto / Fraccionamiento, condominio, unidad condominal |
| 2 | Tabla de áreas de usos del suelo (m²) | Terreno, vendible (habitacional, comercial, etc.), vialidad, donaciones, verde, otros |
| 3 | Número de lotes | Cantidad (habitacional, comercial, etc.) |
| 4 | Densidad de población autorizada | hab/ha o hab/lote |
| 5 | Población de proyecto | Habitantes (total del desarrollo) |
| 6 | Gasto medio diario | l.p.s. |
| 7 | Gasto máximo diario | l.p.s. |
| 8 | Gasto máximo horario | l.p.s. |
| 9 | Coeficiente de variación diaria | 1.2 a 1.5 |
| 10 | Coeficiente de variación horaria | 1.5 a 2.0 |
| 11 | Tipo de tubería a emplear | Material, características |
| 12 | Coeficiente de rugosidad de la tubería | f (material de la tubería) |
| 13 | Punto de conexión definido por la C.E.A. | Ubicación del crucero de conexión |
| 14 | Presión disponible en el punto de conexión definido por la C.E.A. | Carga que proporcionará el punto de conexión |
| 15 | Tipo de conducción | Gravedad, bombeo, combinada |
| 16 | Regularización | Tanque superficial, tanque elevado |
| 17 | Capacidad de la regularización | m³ |
| 18 | Rebombeo | Tanque superficial |
| 19 | Capacidad de rebombeo | m³ |
| 20 | Tipo de distribución | Gravedad, bombeo, combinada |
| 21 | ¿Habrá reúso de aguas negras o grises? | Describir |
| 22 | Sistema de Distribución Celular | Nombre y número |

## 2. Población de proyecto (§1.1.1, p. 3)

- Se diseña para el **100 % de la capacidad final** del desarrollo, aunque se construya por etapas.
- **Habitacional:** `Población = No. de viviendas × 5 hab/vivienda` (Querétaro y zonas urbanas del estado).
- **Industrial o comercial:** se presenta un estudio (Tabla 1.1.1.a) con: número de lotes (industrial, comercial), densidad autorizada (hab/ha), número estimado de obreros y empleados (hab/turno), número de turnos permitidos (uno, dos, tres) y dotación (Tabla 1.1.2.a).
  `Población = No. de lotes × (No. obreros y empleados por lote) × No. de turnos`
- **Límite:** Población de proyecto **≤** densidad de población autorizada por el uso de suelo (aplica a ambos casos).

## 3. Dotaciones (§1.1.2, pp. 4-5)

La dotación incluye todos los consumos y las **pérdidas físicas** del sistema (l/hab/día). Los valores de la CEA son **sin considerar reúso ni tratamiento** del agua residual.

**Tabla 1.1.2.a — Parámetros en el cálculo del gasto para el cobro de los derechos de infraestructura en el Estado de Querétaro**

| Giro | Tipo | Dotación |
|---|---|---|
| Habitacional ** | Doméstico | 200 lts/hab/día |
| Habitacional ** | Doméstico (Administraciones) | 150 lts/hab/día |
| Oficinas | Cualquier género | 6 lts/m²/día |
| Comercios | Comercios secos — si cuentan con baño en cada local (cualquier superficie) | 6 lts/m²/día |
| Comercios | Comercios secos — con superficie menor a 500 m² | 6 lts/m²/día |
| Comercios | Comercios secos — de 501 m² a 1,000 m² | 3 lts/m²/día |
| Comercios | Comercios secos — de 1,001 m² a 1,500 m² | 1.5 lts/m²/día |
| Comercios | Comercios secos — de 1,501 m² o más | 1 lts/m²/día |
| Comercios | Restaurante | 12 lts/persona/día |
| Comercios | Cocina económica | 12 lts/m²/día |
| Comercios | Lavado de autos | 60 lts/auto |
| Comercios | Lavanderías | 40 lts/kg/ropa |
| Comercios | Mercados | 100 lts/puesto/día |
| Comercios | Baños públicos | 300 lts/uso/reg/día |
| Salud | Hospitales y clínicas con hospitalización | 500-800 lts/cama/día |
| Salud | Centros de salud | 350 lts/cama/día |
| Salud | Orfanatos y asilos | 150 lts/cama/día |
| Educación / Cultural | Guarderías (incl. personal) | 60 lts/persona/día |
| Educación / Cultural | Educación elemental | 20 lts/alumno/turno |
| Educación / Cultural | Personal docente | 20 lts/personal/turno |
| Educación / Cultural | Media superior | 25 lts/alumno/turno |
| Educación / Cultural | Exposición temporal | 10 lts/asistente/día |
| Recreación | Alimentos y bebidas | 12 lts/comida/día |
| Recreación | Entretenimiento | 6 lts/asiento/día |
| Recreación | Recreación social | 25 lts/asistente/día |
| Recreación | Deporte / aire libre / baños / vestidor | 150 lts/asiento/día |
| Recreación | Estadios, circos y ferias | 10 lts/asiento/día |
| Recreación | Dotación animales | 25 lts/animales/día |
| Seguridad | Reclusorios | 150 lts/interno/día |
| Seguridad | Cuarteles | 150 lts/persona/día |
| Industria | Con regaderas + sup. adicional | 100 lts/trabajador/día |
| Industria | Industrias secas — con superficie menor a 500 m² | 6 lts/m²/día |
| Industria | Industrias secas — de 501 m² a 1,000 m² | 3 lts/m²/día |
| Industria | Industrias secas — de 1,001 m² a 1,500 m² | 1.5 lts/m²/día |
| Industria | Industrias secas — de 1,501 m² o más | 1 lts/m²/día |
| Industria | Otras industrias | 30 lts/trabajador/día |
| Comunicación y transporte | Estación de transporte | 10 lts/pasajero/día |
| Comunicación y transporte | Estacionamiento — con superficie menor a 500 m² | 2 lts/m²/día |
| Comunicación y transporte | Estacionamiento — de 501 m² a 1,000 m² | 1 lts/m²/día |
| Comunicación y transporte | Estacionamiento — de 1,001 m² a 1,500 m² | 0.5 lts/m²/día |
| Espacios abiertos | Jardines | 5 lts/m²/día |
| Espacios abiertos | Parques | 5 lts/m²/día |
| Ganadero | Caprino y ovino | 20 lts/cabeza/día |
| Ganadero | Bovino y equino | 40 lts/cabeza/día |
| Ganadero | Avícola | 0.4 lts/cabeza/día |
| Gasolinero | Gasolinera | 6 lts/m²/día |
| Hoteles | Moteles, casa de huéspedes | 200 lts/cuarto/día |
| Hoteles | Gran turismo | 1,000 lts/cuarto/día |
| Hoteles | 4 y 5 estrellas | 750 lts/cuarto/día |
| Hoteles | 1 a 3 estrellas | 400 lts/cuarto/día |
| Otros | Baños públicos | 20 lts/uso/sanitario/día |
| Otros | Tortillería (procesa harina) | 40 lts/bulto/día |
| Otros | Tortillería (procesa maíz) | 60 lts/bulto/día |
| Otros | Molino de nixtamal | 0.5 lts/kg/día |
| Otros | Hidrante para riego | 5 lts/m²/día |
| Otros | Tabiquería | 0.8 lts/pza |
| Otros | Panteón con área verde | 6 lts/m²/día |
| Otros | Panteón comunitario seco — con superficie menor a 500 m² | 2 lts/m²/día |
| Otros | Panteón comunitario seco — de 501 m² a 1,000 m² | 1 lts/m²/día |
| Otros | Panteón comunitario seco — de 1,001 m² a 1,500 m² | 0.5 lts/m²/día |
| Otros | Iglesia | 2 lts/m²/día |
| Otros | Industrias, centros comerciales, hoteles y otros de usos múltiples | Con base en la memoria de diseño hidráulico presentada por el cliente, previa aprobación de la C.E.A. |

Notas:
- La fila de hospitales y clínicas fue corregida en 2013 (aparece resaltada en el PDF).
- ⚠️ verificar en PDF p. 4: "Habitacional**" lleva doble asterisco pero el capítulo no trae la nota correspondiente.
- Estacionamientos y panteón comunitario seco **no tienen renglón para > 1,500 m²** en la tabla (los comercios e industrias secas sí). Para superficies mayores, consultar con la CEA.
- El título de la tabla indica que también se usa para calcular el gasto con el que se **cobran los derechos de infraestructura** — impacta el costo del desarrollo.

## 4. Gastos de diseño (§1.1.3, p. 6)

| Gasto | Fórmula | Variables y unidades | Se usa para diseñar |
|---|---|---|---|
| Gasto medio diario | **Qmed = P × D / 86 400** | Qmed: l/s · P: número de habitantes · D: dotación (l/hab/día) · 86 400: s/día | Base de los demás gastos |
| Gasto máximo diario | **Qmd = CVd × Qmed** | Qmd: l/s · CVd: coef. de variación diaria, 1.2 a 1.5 — **la CEA acepta 1.2** | Obra de captación, equipos de bombeo, línea de conducción antes del tanque, tanque de regulación y almacenamiento |
| Gasto máximo horario | **Qmh = CVh × Qmd** | Qmh: l/s · CVh: coef. de variación horaria, 1.5 a 2.0 — **la CEA acepta 1.5** | Línea de alimentación a la red (después del tanque) y redes de distribución |

Con los coeficientes que acepta la CEA: **Qmh = 1.5 × 1.2 × Qmed = 1.8 × Qmed**.

Ejemplo rápido (cálculo propio, no viene en la norma): 500 viviendas → 2,500 hab; D = 200 l/hab/día → Qmed = 2,500 × 200 / 86,400 = 5.79 l/s; Qmd = 6.94 l/s; Qmh = 10.42 l/s.

## 5. Componentes de un sistema de agua potable (§1.1.4, Tabla 1.1.4.a, p. 7)

La norma presenta un croquis tipo (fraccionamiento con zona a gravedad, zona a presión y macrolotes en condominio). Componentes numerados:

| No | Componente | Nota de la norma |
|---|---|---|
| 1 | Fuente de abastecimiento (estación de bombeo primario) | Arreglo de fontanería en Cap. 5 |
| 2 | Línea de conducción * | |
| 3 | By-pass | Arreglo de fontanería en Cap. 5 |
| 4 | Tanque de regulación y/o almacenamiento (superficial o elevado) | Arreglo de tanque en Cap. 5 |
| 5 | Línea de alimentación | |
| 6 | Sistema de bombeo secundario | Ver inciso 1.6 |
| 7 | Red de distribución * — 7a primaria *, 7b secundaria * | |
| 8 | Válvula de seccionamiento | En caja de válvulas o registro telescópico según diámetro y diseño (Cap. 5) |
| 9 | Toma domiciliaria | |
| 10 | Macromedidor * | En caja de válvulas en el fraccionamiento, o en banqueta fuera del área del condominio |
| 11 | Válvula de desfogue | En caja de válvulas, con desfogue a dren pluvial o vialidad |

\* Diámetros conforme a cálculo hidráulico; materiales según Cap. 5 (Lineamientos Técnicos). Simbología conforme a la tabla 4.6.1.

## 6. Línea de conducción (§1.2, pp. 8-12)

Conjunto de tuberías, estaciones de bombeo y dispositivos de control que llevan el agua de la fuente al sitio de regulación. Con dos o más fuentes se llama **red de conducción**.

### 6.1 Tipos (§1.2.1, p. 8)
- **Por bombeo:** la fuente tiene altura piezométrica menor a la requerida en la entrega (está más abajo que el tanque o la red).
- **Por gravedad:** la fuente tiene altura piezométrica mayor a la requerida.
- **Mixta:** bombeo en un primer tramo y gravedad en el segundo.

### 6.2 Requisitos de trazo (§1.2.2, p. 8)
El capítulo trata solo la conducción **a presión** entre la fuente y el tanque de regulación del propio desarrollo:
- Contar con **perfil y trazo** del terreno.
- **No cruzar terrenos particulares.**
- Dejar **pasillos de servicio de 4.00 m de ancho mínimo (2.00 m a cada lado)**, con acceso libre; **no se permite ninguna construcción** en ellos.
- Buscar el **recorrido más corto** entre la fuente y el tanque.
- Instalar en zanja según las secciones de excavación del capítulo de Lineamientos Técnicos.
- **Zanja separada** de las redes de distribución.
- **Nunca conectar tomas domiciliarias** a la conducción.
- **Válvulas de admisión y expulsión de aire (combinadas)** en los puntos más altos del perfil y, en zonas sensiblemente planas, **a cada 400 a 800 m**.
- **Válvulas de desagüe** en los puntos bajos del perfil.
- **Tren de descarga** que une la fuente con la línea de conducción.

### 6.3 Gasto de diseño (§1.2.2, p. 9)
**Qe = Qd / No. horas de bombeo por día**, con **Qd = Qmd × 24 h** (gasto demandado por día). Ver también §1.3: **Qe = Qd / tb = 24 h × Qmd / tb**.

### 6.4 Pérdidas por fricción (§1.2.2, p. 9)

**Darcy-Weisbach:**  hf = f · (L / D) · V² / 2g

| Variable | Significado | Unidad |
|---|---|---|
| hf | Pérdida de energía por fricción | m columna de agua |
| f | Coeficiente de pérdidas por rozamiento | adimensional |
| L | Longitud de tubería | m |
| V | Velocidad media del flujo | m/s |
| D | Diámetro interior | m |
| g | Aceleración de la gravedad = 9.81 | m/s² |

**Manning (en función de n):**  hf = K · L · Q² = **10.3 · n² · L · Q² / D^(16/3)**

| Variable | Significado | Unidad |
|---|---|---|
| hf | Pérdida por fricción | m columna de agua |
| L | Longitud | m |
| Q | Gasto | m³/s |
| n | Coeficiente de rugosidad (Tabla 1.2.2.b) | — |
| D | Diámetro | m |

### 6.5 Pérdidas secundarias (§1.2.2, pp. 9-10)
Por ensanchamientos, contracciones, cambios de dirección, entradas, salidas, válvulas y accesorios. Normalmente se ignoran salvo que el proyectista las considere necesarias:  **h = k · V² / 2g** (h en m c.a.; k según accesorio; V en m/s; g = 9.81 m/s²).

**Tabla 1.2.2.a — Valores de k (p. 10)**

| No | Accesorio | k |
|---|---|---|
| 1 | Entrada a un depósito — conexión a ras de la pared | 0.50 |
| 1 | Entrada a un depósito — tubería entrante | 1.00 |
| 1 | Entrada a un depósito — conexión abocinada | 0.05 |
| 2 | Salida de un depósito | 1.00 |
| 3 | Ensanchamiento brusco | (V1 − V2)² / 2g |
| 4 | Codos de 45° | 0.35 a 0.45 |
| 5 | Codos de 90° | 0.50 a 0.75 |
| 6 | Tes | 1.50 a 2.00 |
| 7 | Válvula de compuerta (abierta) | 0.25 |
| 8 | Contracción brusca, D1/D2 = 1.20 | 0.08 |
| 8 | Contracción brusca, D1/D2 = 1.40 | 0.17 |
| 8 | Contracción brusca, D1/D2 = 1.60 | 0.26 |
| 8 | Contracción brusca, D1/D2 = 1.80 | 0.34 |
| 8 | Contracción brusca, D1/D2 = 2.00 | 0.37 |
| 8 | Contracción brusca, D1/D2 = 2.50 | 0.41 |
| 8 | Contracción brusca, D1/D2 = 3.00 | 0.43 |
| 8 | Contracción brusca, D1/D2 = 4.00 | 0.45 |
| 8 | Contracción brusca, D1/D2 = 5.00 | 0.46 |

**Tabla 1.2.2.b — Coeficiente n de Manning (p. 10)**

| Material | n |
|---|---|
| PVC, polietileno de alta densidad (PEAD) y poliéster reforzado con fibra de vidrio (PRFV) | 0.009 |
| Asbesto cemento | 0.010 |
| Hierro fundido dúctil (nuevo) | 0.013 |
| Hierro fundido dúctil (usado) | 0.017 |
| Concreto liso | 0.012 |
| Concreto rugoso | 0.016 |
| Mampostería con mortero de cemento | 0.020 |
| Acero soldado con revestimiento interior epóxico / hierro fundido dúctil con recubrimiento interno de mortero acabado fino | 0.011 |
| Acero sin revestimiento | 0.014 |
| Acero galvanizado nuevo o usado | 0.014 |

### 6.6 Velocidad (§1.2.2, pp. 10-11)
Manning, tubo lleno:  **V = 0.397 · D^(2/3) · S^(1/2) / n**
(V en m/s; D diámetro interior en m; S pérdida de carga unitaria h/L en m/m; n según Tabla 1.2.2.b).

**Tabla 1.2.2.c — Velocidades permisibles (p. 11)**

| Material de la tubería | V máx (m/s) | V mín (m/s) |
|---|---|---|
| Concreto simple hasta 45 cm de diámetro | 3.00 | 0.30 |
| Concreto reforzado a partir de 60 cm de diámetro | 3.50 | 0.30 |
| Acero con revestimiento, acero sin revestimiento, acero galvanizado, asbesto cemento, hierro fundido, hierro dúctil, PEAD, PVC, PRFV | 5.00 | 0.30 |

### 6.7 Cálculo del diámetro (§1.2.3, p. 11)
Las fórmulas dan un valor teórico; se elige el **diámetro comercial más cercano por encima**. El diámetro queda entre los valores de:

| Fórmula | Expresión | Unidades |
|---|---|---|
| Bresse (diámetro más económico) | **D0 = 1.2 · Q^(1/2)** | D0 diámetro interior en m; Q en m³/s |
| Manning, en cm | **Dcm = (691,000 · Q · n / S^(1/2))^(3/8)** | Dcm en cm; Q en m³/s; n Tabla 1.2.2.b; S = h/L (m/m) |
| Manning, en m | **D = (3.208 · Q · n / S^(1/2))^(3/8)** | D en m; Q en m³/s; n; S = h/L |

### 6.8 Procedimiento — conducción por bombeo (§1.2.3 [índice: 1.2.4], p. 12)
1. Con el trazo y perfil, definir longitudes por tramo y desniveles → **carga total a vencer**.
2. Determinar el gasto que aporta la fuente.
3. Gasto demandado por día: **Qd = Qmd × 24 h**.
4. Gasto de entrada al tanque: **Qe = Qd / No. horas de bombeo por día**.
5. Diámetro con Qe por Manning (Dcm o D) o Bresse (D0 = 1.2 Qe^(1/2)).
6. Pérdidas por fricción (Darcy o Manning) y, si se requiere, secundarias.
7. Probar **alternativas con diámetros comerciales menores y mayores**, recalcular pérdidas y elegir el más conveniente.
8. Revisar que la velocidad esté en los límites permitidos (V = 0.397 D^(2/3) S^(1/2) / n).

⚠️ El texto remite a la "tabla 1.6.c" para velocidades; esa tabla no existe en lo disponible — lo correcto parece ser la **Tabla 1.2.2.c** (verificar en PDF p. 12).

## 7. Tanque de regulación (§1.3, pp. 13-14)

- Convierte el régimen **constante** de la conducción en el régimen **variable** de la demanda. Debe ser higiénico, seguro y de mínimo costo de inversión y mantenimiento.
- Volumen adicional para emergencias (incendios, fallas en captación o conducción) = **volumen de almacenamiento**; debe justificarse técnica y financieramente. Si se incluye, el tanque es "de regulación y almacenamiento".
- La capacidad depende de **Qmd** y de la **ley de demandas**: se usan los porcentajes de variación horaria del **IMTA** (Tablas 1.3.a y 1.3.b).
- Se debe considerar el **número de horas** y el **horario** de bombeo. Si se bombea menos de 24 h/día, se incrementa el gasto de fuente y conducción: **Qe = Qd / tb = 24 h × Qmd / tb** (Qe, Qd, Qmd en l/s; tb = tiempo de bombeo en h/día).

**Tabla 1.3.b — Régimen de demandas (IMTA) (p. 14)**

| Hora | Variación del gasto horario (%) | Hora | Variación del gasto horario (%) |
|---|---|---|---|
| 0-1 | 60.6 | 12-13 | 128.8 |
| 1-2 | 61.6 | 13-14 | 126.6 |
| 2-3 | 63.3 | 14-15 | 121.6 |
| 3-4 | 63.7 | 15-16 | 120.1 |
| 4-5 | 65.1 | 16-17 | 119.6 |
| 5-6 | 82.8 | 17-18 | 115.1 |
| 6-7 | 93.8 | 18-19 | 112.1 |
| 7-8 | 119.9 | 19-20 | 105.6 |
| 8-9 | 130.7 | 20-21 | 90.1 |
| 9-10 | 137.2 | 21-22 | 78.4 |
| 10-11 | 134.3 | 22-23 | 71.0 |
| 11-12 | 132.9 | 23-24 | 65.1 |

(La Tabla 1.3.a, p. 13, es la gráfica de estos mismos valores. Suman 2,400 % → promedio 100 %.)

### 7.1 Volumen útil del tanque (§1.3.1, p. 14)

**Vtanque = Qmd × 3600 × F**

| Variable | Significado | Unidad |
|---|---|---|
| Vtanque | Volumen útil del tanque | m³ |
| Qmd | Gasto máximo diario | **m³/s** (ojo: no l/s) |
| 3600 | Conversión de m³/s a m³ (por hora) | s/h |
| F | (│Máximo déficit│ + Máximo superávit) / 100 | — |

**Tabla 1.3.1.a — Procedimiento de cálculo (columnas):**

| Col. | Explicación | Cálculo |
|---|---|---|
| 1 | Horario de bombeo | |
| 2 | Gasto suministrado (entrada) en % | |
| 3 | Gasto demandado (salida) en % | Régimen de demandas, Tabla 1.3.b |
| 4 | Diferencia entrada − salida | (2 − 3) |
| 5 | Diferencias acumuladas | |

Se suman el máximo déficit y el máximo superávit (en valor absoluto) de la columna 5, se dividen entre 100 y ese factor F se aplica a Qmd convertido a m³ → volumen útil en m³. La norma hace ejemplos para bombeo de 24 h y de 12 h (Tablas 1.3.1.b y 1.3.1.c), **que no están en el PDF disponible** ⚠️ verificar en PDF p. 15.

**Cálculo propio de referencia (no es valor de la norma):** con bombeo continuo de 24 h (entrada constante 100 %) y la Tabla 1.3.b, el acumulado máximo es +209.1 % (a las 7 h) y el mínimo −95.4 % (a las 20 h) → **F ≈ 3.045**, es decir Vtanque ≈ 10.96 m³ por cada l/s de Qmd. Para otros horarios de bombeo, repetir el procedimiento con entrada = 2400 % / tb en las horas de bombeo y 0 en las demás. Confirmar contra la Tabla 1.3.1.b cuando se tenga el PDF completo.

## 8. Cisterna y tinaco, redes de distribución, válvulas y bombeo secundario (§1.3.2 a §1.6, pp. 17-25)

⚠️ **No disponibles en la fuente actual** (ver aviso al inicio). Lo único que se sabe por otras partes del capítulo:
- La red de distribución y la línea de alimentación se diseñan con **Qmh** (§1.1.3).
- La red se divide en **primaria (7a)** y **secundaria (7b)**; diámetros por cálculo hidráulico (Tabla 1.1.4.a).
- Válvulas de seccionamiento en **caja de válvulas** o **registro telescópico** (este último para compuerta enterrada ≤ 8", §0.3); válvula de **desfogue** a dren pluvial o vialidad; **macromedidor** en caja de válvulas o en banqueta fuera del condominio (Tabla 1.1.4.a).
- Válvulas de compuerta de **2" a 8"** según el capítulo de agua potable (§0.4, actualización a 5.2.13).
- Presiones mínimas/máximas de servicio y diámetros mínimos de red: **pendiente de capturar** (p. 19 del capítulo 1).

---

## Para presupuesto y generadores

| Concepto de obra | Unidad | De dónde sale la cantidad / criterio |
|---|---|---|
| Tubería de conducción (por material y diámetro comercial) | m | Longitud del trazo y perfil; diámetro por Bresse/Manning redondeado al comercial superior (§1.2.3) |
| Tubería de alimentación y red de distribución (primaria/secundaria) | m | Diseñadas con Qmh (§1.1.3) |
| Excavación de zanja, plantilla, relleno compactado | m³ | Secciones del Cap. 5; **zanja de la conducción separada** de la red (§1.2.2) |
| Válvula de admisión y expulsión de aire (combinada) con caja | pza | Una por cada punto alto + una cada **400-800 m** en tramos planos (§1.2.2) |
| Válvula de desagüe con caja | pza | Una por cada punto bajo del perfil (§1.2.2) |
| Tren de descarga en la fuente (estación de bombeo primario) | lote | §1.2.2 y arreglo de fontanería Cap. 5 |
| By-pass | lote | Tabla 1.1.4.a / Cap. 5 |
| Piezas especiales (codos 45°/90°, tees, reducciones) | pza | Según planos; sus k sirven para pérdidas secundarias (Tabla 1.2.2.a) |
| Válvulas de seccionamiento (compuerta 2"-8", mariposa mayores) con caja o registro telescópico | pza | Tabla 1.1.4.a, Cap. 5 |
| Válvula de desfogue con caja | pza | Tabla 1.1.4.a |
| Macromedidor en caja de válvulas | pza | Tabla 1.1.4.a |
| Toma domiciliaria con micromedidor | pza | Una por vivienda/lote |
| Tanque de regulación (superficial o elevado) | m³ de capacidad → desglose en concreto, acero, cimbra, impermeabilización | Vtanque = Qmd × 3600 × F (§1.3.1) |
| Equipo de bombeo primario (dimensionado con Qe y carga total) | pza / lote | Qe = 24 × Qmd / tb (§1.3) |
| Sistema de bombeo secundario | lote | §1.6 (no disponible) y 5.2.22 |
| Pasillo de servicio de 4.00 m para la conducción | m² o m (afectación / servidumbre) | §1.2.2 |
| Derechos de infraestructura (trámite CEA) | l/s | Se cobran sobre el gasto calculado con la Tabla 1.1.2.a |

Cadena de cálculo útil para un generador rápido: viviendas × 5 = P → Qmed = P·D/86400 → Qmd = 1.2·Qmed → Qmh = 1.5·Qmd → (Qe = 24·Qmd/tb) → diámetros → Vtanque.

## Errores comunes / puntos que revisa la CEA

- Usar **5 hab por vivienda** (no por lote) y la población al **100 %** del desarrollo aunque sea por etapas (§1.1.1).
- La población de proyecto **no puede exceder la densidad autorizada** por el uso de suelo (§1.1.1).
- Coeficientes: la CEA acepta **CVd = 1.2** y **CVh = 1.5**; usar otros requiere justificación (§1.1.3).
- Diseñar conducción y tanque con **Qmd** (o Qe si se bombea < 24 h), y red/alimentación con **Qmh** — confundirlos es error típico (§1.1.3, §1.3).
- Si se reduce el horario de bombeo, **aumentar Qe** proporcionalmente; olvidarlo subdimensiona bomba y conducción (§1.3).
- En Vtanque, Qmd va en **m³/s** (no l/s) (§1.3.1).
- Conducción: no cruzar predios particulares, pasillo de 4.00 m libre, **sin tomas domiciliarias**, zanja propia, válvulas de aire y desagüe donde corresponde (§1.2.2).
- Elegir el diámetro **comercial inmediato superior** y revisar velocidades 0.30-5.00 m/s (o 3.00/3.50 en concreto) (§1.2.2, §1.2.3).
- Para usos múltiples, industrias o centros comerciales: presentar **memoria de diseño hidráulico** para aprobación de la CEA (Tabla 1.1.2.a).
- Definir con la CEA el **punto de conexión** y la **presión disponible** antes de diseñar (Tabla 1.1.a, datos 13 y 14).
