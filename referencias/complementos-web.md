# Complementos de internet (fuente web)

Información que **no está en la Norma Técnica CEA 2023**. Se obtuvo de internet para llenar huecos.
**No sustituye a la norma**: la complementa. Cítala siempre como "(fuente web)" con su origen.
Consulta: 20 dic 2026.

## 1. Vigencia

- El marco jurídico de la CEA lista la Norma Técnica con fecha 15/11/2023 y **sin reforma**. No se
  encontró fe de erratas ni modificación hasta dic 2026. (Oficial: https://www.ceaqueretaro.gob.mx/marco-juridico/)
- **Lineamientos para el Control de las Descargas de Aguas Residuales** de la CEA (marco jurídico:
  31/01/2024): sustituyen al **Reglamento de descargas de 1996** (`referencias/2013/reglamento-descargas.md`).
  Según prensa, tuvieron una reforma a fines de nov. 2026: registro de generadores y prestadores
  de servicios ambientales y medidor obligatorio para descargas no domésticas > 200 m³/mes.
  ⚠️ Texto oficial no revisado: si el caso trata de descargas no domésticas, pedirlo.

## 2. Prueba de hermeticidad del alcantarillado — NOM-001-CONAGUA-2011

Obligatoria por §V.5 de la norma CEA. DOF 17/02/2012, vigente. Texto oficial:
https://platiica.economia.gob.mx/wp-content/uploads/sites/2/PDF_Normas_Publicas/001conagua2012.pdf

Resumen de los métodos (⚠️ confirmar con el texto oficial antes de cotizar en firme):

| Elemento | Prueba | Criterio |
|---|---|---|
| Tubería (hidrostática) | Prellenado: 1 h plástico/PVC, 24 h concreto, 2 h acero. Presión **0.05 MPa (0.5 bar) por 15 min** en el punto bajo del tramo | Agua agregada máx. (L/m² de superficie mojada): plástico 0.02; concreto simple 0.15; concreto reforzado 0.10 |
| Pozos y cajas | Saturar 24 h hasta el brocal; probar 15 min | Pérdida admisible V = 4·h·Φ (L/h; h carga en m, Φ diámetro de la base en m) |
| Descargas domiciliarias | 0.05 MPa por 15 min | — |
| Neumática (opcional) | Hasta DN 1500; plástico máx. 0.06 MPa | Caída de 0.007 MPa en más tiempo que la tabla A1 |
| Muestreo | Red en 10 sectores: el 1.º al 100 %; los siguientes al 50 % si el rechazo fue < 5 %, si no al 100 % | — |

**Para presupuesto:** prueba de circulación (CEA §VI.10) + prueba de hermeticidad (NOM-001), conceptos
separados, por metro de tubería y por pozo. Método final: el que acuerde la supervisión de la CEA.

## 3. Diámetros exteriores de PVC sanitario, serie métrica

Fuente: ficha técnica Amanco Wavin México (19/07/2024), basada en NMX-E-215/1 y /2-CNCP-2012
(https://mediahub.wavin.com/m/450a1569031e08f6/original/Ficha-Te-cnica-Descargas-alcantarillados.pdf).
Tipo: fabricante.

| DN (mm) | De (mm) | Espesor serie 25 | Serie 20 | Serie 16.5 |
|---|---|---|---|---|
| 110 | 110.0 | — | 3.2–3.8 | — |
| 160 | 160.0 | 3.2–3.8 | 4.0–4.6 | 4.7–5.4 |
| 200 | 200.0 | 3.9–4.5 | 4.9–5.6 | 5.9–6.7 |
| 250 | 250.0 | 4.9–5.6 | 6.2–7.1 | 7.3–8.3 |
| 315 | 315.0 | 6.2–7.1 | 7.7–8.7 | 9.2–10.4 |

- En serie métrica el **De = diámetro nominal**: atarjea de "30 cm" → **De 315 mm**; ancho de zanja
  b = 0.315 + 2 × 0.25 = **0.815 m**.
- **Serie inglesa** (NMX-E-211): diámetros exteriores no confirmados; pedir ficha del fabricante.
- Si el proyecto indica otra marca o serie, manda la ficha de ese fabricante.

## 4. Intensidades de lluvia (solo orden de magnitud)

**El valor de diseño lo da la CEA en el oficio de puntos de conexión.** Lo de abajo sirve solo para
revisar si el dato del oficio es razonable o para un anteproyecto, declarándolo como supuesto.

- Tesis UAQ, Ledezma Velázquez (2012), estación 22045 Juriquilla, Gumbel: Tr 10 años → **40.0 mm/h**
  (10 min), 17.0 mm/h (60 min); Tr 25 → 47.7 / 20.3; Tr 50 → 53.5 / 22.8 mm/h.
  https://ri-ng.uaq.mx/bitstream/123456789/6212/1/RI000329.pdf (académica)
- Gutiérrez-López y Barragán-Regalado (2019), *Tecnología y Ciencias del Agua* 10(6), red RedCIAQ,
  estación Centro Histórico, 10 min: Tr 10 → 32.5 a 51.6 mm/h según el ajuste.
  https://www.revistatyca.org.mx/index.php/tyca/article/download/1875/1648/7451 (académica)
- ⚠️ Los valores varían mucho según el método y la estación; los propios autores recomiendan revisar
  las curvas existentes. **Nunca usarlos como valor de diseño definitivo.**

## 5. Pendientes de revisar (no se pudieron leer)

- Las 15 **guías de presentación de proyectos 2024** de la CEA (el sitio bloquea la lectura automática).
- La "Norma Técnica Integrada última versión 13.10.2023" (posible versión previa a la publicación).
- El **Acuerdo de precios** de la CEA (31/01/2025) para cobro de supervisión.
