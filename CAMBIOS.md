# Historial de cambios

## 1.0 · 20 dic 2026 · borrador
- Creación de la skill a partir del Manual CEA Querétaro 2013 (capítulos 0–5, 7, 8 y
  Reglamento de descargas).
- Pendiente: capítulo 6 (Supervisión y entrega-recepción), no venía en los archivos.
- Verificación: valores clave revisados contra el texto original (5 hab/viv, CVd 1.2, CVh 1.5,
  aportación 80 %, Harmon con √P, Vmín 0.30 m/s, atarjea mín. 30 cm).
- Prueba con caso (250 viviendas + generador de 60 m de atarjea): los gastos coincidieron con
  el cálculo de control. Mejoras aplicadas: Qmin = 0.5 Qmed en la tabla rápida, regla de N+1 pozos,
  supuestos por omisión para presupuesto y lista de valores contradictorios de la norma.

## 1.0.1 · 20 dic 2026
- Aviso de vigencia: la CEA publicó la Norma Técnica 2023 (Sombra de Arteaga, 15/11/2023) y guías
  de presentación de proyectos (jul 2024). La skill sigue en 2013 hasta integrar la nueva (v2.0).
- Búsqueda en internet: el capítulo 6 de 2013 no está publicado; el capítulo 1 aparece
  en el sitio oficial de la CEA (I-Agua-Potable-2013.pdf); falta descargarlo y ver si viene completo.

## 2.0 · 20 dic 2026 · borrador
- Se integra la **Norma Técnica CEA 2023** (519 pp., vigente) como norma principal: 12 referencias
  nuevas, cada una con sección "Cambios respecto a 2013".
- Las referencias 2013 pasan a `referencias/2013/` para proyectos aprobados con esa versión.
- Se cubren los huecos de 2013: redes de distribución, válvulas, bombeo secundario, sectorización,
  agua tratada, regulación pluvial y capítulo VI (supervisión, entrega-recepción, pruebas).
- `SKILL.md` reescrito: selector de versión, tabla rápida 2023, flujos E (supervisión y pruebas).
- Valores clave verificados contra el texto de la norma: Harmon con topes 3.8/2.0, Qmin = 0.5 Qmed,
  pendiente mín. 0.4 %, atarjea 30 cm, separación de pozos 60/125 m, fianza 15 % + IVA,
  pruebas válidas 2 años, excavación sin abundamientos.
- Pendiente: guías de presentación de proyectos 2024 y lineamientos de descargas 2024/2026.
- Prueba con caso (v2.0): gastos idénticos al cálculo de control (Qmh 5.208, Qmext 12.97 l/s);
  respondió bien qué cambió frente a 2013. Mejoras aplicadas: contradicciones de colchón
  (0.80/0.90 m) y longitud de descarga (12/10 m) en la tabla rápida, aclaración de Harmon por rango
  de población, aviso sobre prueba de hermeticidad, regla para no duplicar excavación de pozos.

## 2.1 · 20 dic 2026 · ronda de mejora con agentes (Protocolo, Fase 10)
Revisión con 4 agentes independientes (auditor, usuario de prueba, revisor de estructura, investigador web).
Cada hallazgo se verificó contra el texto de la norma antes de corregirlo.

- **Auditoría:** 57 valores revisados contra la norma, 57 correctos. Se corrigieron 4 citas de sección
  (diámetros §I.6/§I.7.2/§I.9; llenado §II.1.5; separación AP-alcantarillado §V.3.9; fianza §VI.2.1/§VI.5/§VI.11)
  y la separación de 125 m se acotó a tubos de 76–122 cm.
- **Contradicción nueva avisada:** presión de prueba del PEAD RD 11, 21.0 (§V.5.1.1) vs. 16.8 kg/cm² (§VI.7).
- **Prueba con 2 casos** (condominio de 120 viviendas; generador de 3 pozos con cotas): resultados iguales al
  cálculo de control; el agente detectó el tramo de 70 m fuera de norma y el pozo caja.
- **Correcciones de método:** profundidad de zanja incluye el espesor de pared del tubo; zanja máx. 4.00 m
  (más, estudio de cargas); revisión del diseño antes de cuantificar; pozo caja a partir de > 3.50 m.
- **Hermeticidad del alcantarillado:** sí es exigible por la NOM-001-CONAGUA-2011 (obligatoria por §V.5).
- ⚠️ marcados en referencias: longitud de descarga 12/10 m, colchón 0.80/0.90 m, red primaria 3"/4".
- **Estructura:** índice de referencias 2013, descripción de activación acotada a Querétaro/CEA, criterio
  "más conservador", qué hacer si no se sabe la versión.
- **Nuevo `referencias/complementos-web.md` (fuente web):** vigencia (sin reforma), Lineamientos de descargas
  2024 que sustituyen al reglamento de 1996, métodos de la NOM-001-CONAGUA-2011, De de PVC serie métrica
  (Wavin/NMX-E-215), intensidades de lluvia académicas solo de referencia.
- **Preparación para publicar:** se quitaron datos personales y rutas locales; aviso de documento no oficial;
  `README.md` con tabla de uso y casos reales.
- Pendiente: guías 2024 de la CEA (el sitio bloquea la lectura automática), licencia.
