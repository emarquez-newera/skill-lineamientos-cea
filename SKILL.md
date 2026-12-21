---
name: normas-cea-queretaro
description: Aplica la Norma Técnica de la Comisión Estatal de Aguas (CEA) de Querétaro para agua potable, agua tratada y alcantarillado sanitario y pluvial (vigente 2023; también la de 2013 para proyectos aprobados con ella). Úsala para calcular gastos, dotaciones, diámetros y presiones; revisar si un proyecto cumple; armar presupuestos, generadores y catálogos de conceptos (zanjas, rellenos, pozos de visita, cajas de válvulas, tomas y descargas, tuberías, tanques, bombeo, regulación pluvial); preparar el expediente para la CEA; supervisión, entrega-recepción y pruebas hidrostáticas. Actívala cuando un tema hidráulico (red de agua, drenaje, atarjea, pozo, toma, zanja, colchón, Harmon, dotación, tinaco, memoria de cálculo, factibilidad, puntos de conexión) aparezca junto con CEA o Querétaro y sus municipios. No aplica a otros estados ni a MAPAS/NOM de CONAGUA en general.
---

# Norma Técnica CEA Querétaro (v2.1)

Norma de la Comisión Estatal de Aguas para el diseño y construcción de infraestructura de
agua potable, agua tratada, alcantarillado sanitario y pluvial en Querétaro. Pensada para
proyectistas, constructores, supervisores y áreas de **costos y presupuestos**. Responde en **español**.

> **Aviso:** esta skill es un resumen **no oficial** de la norma, hecho para trabajar más rápido.
> Puede tener errores de transcripción y la propia norma tiene contradicciones (marcadas con ⚠️).
> Manda siempre el texto oficial publicado en *La Sombra de Arteaga* y lo que indique la CEA en la
> factibilidad u oficio de cada proyecto. No sustituye el criterio del responsable del proyecto.

## ¿Qué versión aplica?

| Caso | Norma | Referencias |
|---|---|---|
| Proyecto **nuevo** o por aprobarse | **Norma Técnica 2023** (Sombra de Arteaga, 15/11/2023) — vigente | `referencias/*.md` |
| Proyecto **aprobado con la norma 2013** | Normas y Lineamientos CEA 2013 (se termina con la norma con que se aprobó) | `referencias/2013/*.md` |

Si no sabes la versión, **pregunta**; si el usuario tampoco lo sabe, usa 2023 y avísalo. Nunca mezcles valores de las dos.
Cada referencia 2023 termina con **"Cambios respecto a 2013"**: úsala para explicar diferencias.

## Reglas de oro

1. **Cita la sección** de la norma en cada valor (p. ej. "§II.1.4, p. 53").
2. **Nunca inventes un valor.** Si no está o está marcado con ⚠️, dilo y sugiere verificar en el PDF oficial:
   https://www.ceaqueretaro.gob.mx/wp-content/uploads/2024/06/35.-Norma-Tecnica.pdf
   (la página del PDF = la "Página | N" de la norma). Si el usuario tiene una copia local, úsala.
5. Antes de construir o cerrar un presupuesto en firme, recuerda confirmar con la CEA lo marcado con ⚠️.
3. Muestra los cálculos **paso a paso**: fórmula, valores, unidades.
4. Si la norma se contradice, **avisa** y usa el valor **más conservador** (el que da más seguridad
   o más obra), salvo que el usuario indique otro. Los casos conocidos ya están resueltos en la tabla rápida.

## Valores que se usan en casi todo (2023)

| Concepto | Valor | Sección |
|---|---|---|
| Población habitacional | viviendas × **5 hab/vivienda** | §I.1.1, §II.1.1 |
| Dotación doméstica | **200 l/hab/día** (tabla completa por uso en `agua-potable-diseno.md`) | §I.1.2 |
| Coef. variación diaria / horaria | **CVd = 1.2**, **CVh = 1.5** | §I.1.3 |
| Presión en red | mín. **10 mca** por gravedad (máx. **3.5 kg/cm²** ≈ 35 mca); con bombeo secundario diseñar en **2.0–3.5 kg/cm²** (≈ 20–35 mca) | §I.6, §I.7, §I.9 |
| Diámetro mín. red AP | primaria **4"** (⚠️ §I.9 dice 3") · secundaria **3"** · condominios **2"** (§I.9 también permite 2" si la línea no crecerá) | §I.6, §I.7.2, §I.9 |
| Sectorización | ~**750 viviendas** por sector | §I.7 |
| Tinaco | **1,000 L** mín. por unidad privativa (obligatorio) | §I.3.2 |
| Aportación sanitaria | **80 %** de la dotación; sin infiltración | §II.1.3 |
| Harmon | M = 1 + 14/(4 + √P), P en miles, entre 1,000 y 100,000 hab; **M = 3.8** si P < 1,000; **2.0** si P > 100,000; **1.5** industrial/comercial | §II.1.4 |
| Gasto mínimo sanitario | Qmin = **0.5 × Qmed** (ya no existe el mínimo de 1 l/s) | §II.1.4 |
| Gasto máx. extraordinario | **1.5** × Qmáx instantáneo → con este se dimensiona | §II.1.4 |
| Llenado máx. / pendiente mín. | **80 %** del tubo / **0.4 %** (sanitario y pluvial) | §II.1.5, §II.6, §III.6.2 |
| Diámetro mín. atarjea / descarga | **30 cm** / **15 cm** (20 cm en edificios) | §II.6 |
| Pozo común in situ | altura **1.00–3.50 m**; más de 3.50 m → **pozo caja** (también por diámetro/uniones grandes: ver tabla de tipos) | §II.4, §V.3 |
| Colchón mín. atarjea PVC 30 cm en vialidad | ⚠️ **0.80 m** (§V.1.2.2) vs. **0.90 m** (§V.3.9) → presupuestar con 0.90 m | §V.1.2, §V.3.9 |
| Longitud máx. de descarga (registro → atarjea) | ⚠️ **12.00 m** (§II.4.10) vs. **10.00 m** (§V.3.9) → diseñar con 10 m | §II.4.10, §V.3.9 |
| Separación máx. de pozos | 60 m (tubo 30–61 cm) · 125 m (76–122 cm; la norma no da valor para más de 122 cm) | §II.4.11 |
| Periodo de retorno pluvial | **10** años redes · **25** colectores, emisores y canales · **50** regulación | §III.3.1 |
| Método racional | cuencas ≤ **2 km²**; Tc mín. **10 min**; intensidad la da la CEA en el oficio de puntos de conexión | §III.3, §III.4 |
| Pluvial tubería | diámetro mín. **30 cm** | §III.6.2 |
| AP vs. alcantarillado | AP siempre arriba; **20 cm vertical, 40 cm horizontal** | §V.3.9 (croquis en §V.6) |
| Excavación | se paga **en banco, sin abundamientos** | §V.1.1 |
| Entrega-recepción | fianza de vicios ocultos del **15 % del presupuesto total con IVA**, por **1 año**; pruebas válidas **2 años** | §VI.2.1, §VI.5, §VI.11 |

## Flujos de trabajo

### A. Calcular gastos y dimensionar
1. Pide: versión de norma, tipo de desarrollo, número de viviendas o áreas por uso, punto de
   conexión/descarga (y la intensidad de lluvia del oficio de la CEA si hay pluvial).
2. Población → dotación → gastos (`agua-potable-diseno.md`, `alcantarillado-sanitario-diseno.md`,
   `alcantarillado-pluvial-diseno.md`).
3. Diámetro y revisión de velocidades, presiones, pendiente y llenado.
4. Entrega la memoria de cálculo con las columnas que pide la CEA (`presentacion-de-proyectos.md`).
   Si son muchos tramos, en Excel (skill `xlsx`).

### B. Revisar si un proyecto cumple
1. Lee el proyecto (planos, memoria, tablas).
2. Revisa contra la lista de verificación de `presentacion-de-proyectos.md` (§IV.9) y las secciones
   "Errores comunes / puntos que revisa la CEA" de cada referencia.
3. Entrega una tabla: punto revisado · cumple / no cumple / falta información · sección · corrección.

### C. Presupuesto, generadores y catálogo de conceptos
1. Identifica las partidas: obra civil (zanjas, plantilla, relleno), tuberías, piezas especiales,
   cajas, pozos, tomas, descargas, tanques, bombeo, regulación pluvial, pruebas.
2. Para cada partida usa la sección **"Para presupuesto y generadores"** de la referencia:
   concepto, unidad y forma de cuantificar. Zanjas: `especificaciones-obra-civil.md`.
3. Ojo con lo que la norma deja **fuera del precio unitario** (revisa "alcances" en cada concepto,
   p. ej. pozos de visita en `especificaciones-alcantarillado.md`).
4. Antes de cuantificar, revisa el diseño: pendiente ≥ 0.4 %, separación entre pozos (60 m en
   tubo de 30–61 cm), colchón, velocidades. Si algo no cumple, avísalo primero (p. ej. un tramo de
   70 m pide un pozo intermedio).
5. Pozos: N tramos llevan **N + 1 pozos**; la altura de cada pozo sale de sus cotas y define el
   tipo (común hasta 3.50 m, caja si mide más de 3.50 m).
6. Zanja por tramo: profundidad en cada pozo = rasante − arrastre hidráulico + **espesor de pared
   del tubo** + plantilla (equivale a colchón + De + plantilla); profundidad media = promedio de los
   dos pozos. Altura máxima de zanja **4.00 m**; más alta exige estudio de cargas (§V.1.2).
   Si el volumen se separa por rangos de profundidad (0–2 m, 2–4 m), cubicar por capas y declararlo.
   No dupliques volumen: la excavación del pozo se cubica aparte y se descuenta del tramo de zanja
   que ocupa.
7. Entrega en Excel (skill `xlsx`): clave · concepto · unidad · cantidad · sección · notas.

**Supuestos por omisión** (la norma no los fija; úsalos solo si el usuario no da otros y
**decláralos siempre como supuestos**):
- Plantilla: 0.10 m (la norma da un rango; ver `especificaciones-obra-civil.md`).
- Diámetro exterior del tubo: dato del fabricante. PVC sanitario serie métrica: De = diámetro nominal
  (30 cm → 315 mm), ver `complementos-web.md` §3; otras series, pedir ficha o marcar pendiente.
- Espesor de base bajo pavimento: según proyecto de pavimentos; si no hay, marcar pendiente.

### D. Expediente para la CEA
Sigue `presentacion-de-proyectos.md`: memoria técnica-descriptiva, memorias de cálculo, planos por
serie, archivos digitales (DWG no posterior a 2021), pago contra pre-factura, vigencia de 1 año.
Entrega la lista de lo que hay y lo que falta.

### E. Supervisión, entrega-recepción y pruebas
- Proceso, documentos y cambios de proyecto permitidos: `supervision-entrega-recepcion.md`.
- Presiones y duración de pruebas hidrostáticas por material, prueba de circulación y formatos:
  `pruebas-hidrostatica-y-circulacion.md`.

### F. Consulta puntual
Busca primero en la tabla rápida; si no está, abre la referencia que indica el índice. Responde con el valor, la sección y cualquier ⚠️ que aplique.

## Índice de referencias (2023)

| Archivo | Contenido |
|---|---|
| `glosario-y-alcance.md` | Objetivos, ámbito, definiciones, normas citadas |
| `agua-potable-diseno.md` | Dotaciones por uso, gastos, conducción, tanque (factor F), cisterna/tinaco, redes, válvulas, bombeo secundario, sectorización, agua tratada |
| `alcantarillado-sanitario-diseno.md` | Aportación, Harmon, velocidades, Manning, pozos, separación, Parshall, seguridad |
| `alcantarillado-pluvial-diseno.md` | Periodos de retorno, Tc, coeficientes C, método racional, rejillas, canales, regulación pluvial, cárcamos |
| `presentacion-de-proyectos.md` | Expediente, memorias de cálculo, bombeo sanitario y regulación, planos, simbología, cajas de válvulas, lista IV.9 |
| `especificaciones-obra-civil.md` | Excavación, tablas de zanjas, plantilla, relleno, cinta (con fórmulas de generador) |
| `especificaciones-agua-potable.md` | Atraques, cajas I–XII, registro de presiones, tomas, tanques, eléctrico, trenes, cercado, medidores |
| `especificaciones-piezas-y-bombeo.md` | Válvulas, filtro Y, carretes, coples, marcos y tapas, hidrantes, bombeo secundario, sectorización |
| `especificaciones-alcantarillado.md` | Pozos (in situ, caja, escalonados, prefabricados), tapas, descargas, registros, Parshall, rejillas, canales, lavaderos |
| `materiales-tuberias-y-ubicacion.md` | Tuberías aceptadas (PEAD PE4710, PVC, PVC-O, PRFV, acero, concreto), servidumbre, ubicación de instalaciones |
| `supervision-entrega-recepcion.md` | Supervisión, bitácora, cambios de proyecto, entrega-recepción, documentos, fianzas y garantías |
| `complementos-web.md` | **(fuente web)** Vigencia, lineamientos de descargas 2024, hermeticidad NOM-001-CONAGUA-2011, De de PVC serie métrica, intensidades de lluvia de referencia |
| `pruebas-hidrostatica-y-circulacion.md` | Presiones y tiempos de prueba, tolerancias, prueba de circulación, formatos |

## Índice de referencias (2013, solo para proyectos aprobados con esa norma)

| Archivo en `referencias/2013/` | Contenido |
|---|---|
| `glosario-y-alcance.md` | Cap. 0: objetivo, alcance, glosario |
| `agua-potable-diseno.md` | Cap. 1: dotaciones y gastos (⚠️ el capítulo consultado venía incompleto) |
| `alcantarillado-sanitario-diseno.md` | Cap. 2: aportación, Harmon, Qmin con mínimo de 1 l/s |
| `alcantarillado-pluvial-diseno.md` | Cap. 3: método racional, periodos de retorno 2013 |
| `presentacion-de-proyectos.md` | Cap. 4: expediente y lista de verificación |
| `especificaciones-obra-civil.md` | §5.1: zanjas, plantilla, relleno, cinta |
| `especificaciones-agua-potable.md` | §5.2.1–5.2.14: cajas, tomas, tanques |
| `especificaciones-piezas-y-bombeo.md` | §5.2.15–5.2.22: piezas, hidrantes, bombeo |
| `especificaciones-alcantarillado.md` | §5.3–5.4: pozos, descargas, pluvial |
| `materiales-y-pruebas.md` | §5.5–5.8: materiales, ubicación, pruebas (no tiene archivo equivalente en 2023) |
| `dispositivos-ahorradores.md` | Cap. 7: dispositivos ahorradores (no tiene archivo equivalente en 2023) |
| `reglamento-descargas.md` | Reglamento de descargas de 1996. ⚠️ Sustituido por los Lineamientos de descargas 2024 (ver `complementos-web.md` §1) |

## Huecos y contradicciones conocidas (avisar si el caso los toca)

- **Intensidades de lluvia:** la norma no publica valores por zona; la CEA los da en el oficio de
  puntos de conexión. Pedirlo siempre. Valores académicos de referencia (no de diseño) en `complementos-web.md` §4.
- Contradicciones en presión mínima de red, diámetro mínimo de red primaria (3" vs. 4"), tabla n
  de Manning sanitaria vs. pluvial, compactación Proctor vs. AASHTO, radiografía de juntas de acero
  (2 de 10 vs. todas) y varias cotas de croquis. Cada una está marcada con ⚠️ en su referencia.
- **Presión de prueba del PEAD** RD 11: 21.0 kg/cm² (§V.5.1.1) vs. 16.8 kg/cm² (§VI.7) → cotizar con la mayor y confirmar con la CEA.
- **Colchón** de atarjea (0.80 vs. 0.90 m) y **longitud de descarga** (12 vs. 10 m): ver tabla rápida.
- **Prueba de hermeticidad de alcantarillado:** sí es exigible. La red debe ser "hidráulicamente
  hermética" (§II.2) y la norma hace **obligatoria la NOM-001-CONAGUA-2011** (§V.5), que fija los
  métodos de prueba de hermeticidad (resumen en `complementos-web.md` §2); la supervisión lleva control de las pruebas de presión,
  circulación y hermeticidad (§VI). Pero la norma CEA **solo describe el procedimiento** de la
  **prueba de circulación** (§VI.10) y de la hermeticidad de **tanques** (§V.2.7). Para presupuesto:
  incluir circulación (obligatoria para entregar) y hermeticidad como concepto aparte según la
  NOM-001-CONAGUA-2011, con el método acordado con la supervisión de la CEA.
- **Diámetro exterior** de tuberías de PVC sanitario: la norma no lo da; serie métrica en `complementos-web.md` §3.
- Contradicciones menores en pozos (media caña 0.60 vs. 0.75 del diámetro; aplanado 1:5 vs. 1:2:8) y en el
  colchón de PEAD corrugado (texto > 40/70 cm vs. tabla de materiales): marcadas con ⚠️ en su referencia.
- Faltan las **guías de presentación de proyectos 2024** de la CEA (complemento, no indispensables).

## Conexiones

- Memorias de cálculo, generadores, catálogos de conceptos → Excel (skill `xlsx` si está disponible).
- Memoria técnica-descriptiva o reporte de revisión → skills `docs` / `docx` / `pdf`.
- Reporte visual para dirección o cliente → `dataviz`.
- Para pasar de cantidades a importes → combinar con tu propio catálogo de precios unitarios.
