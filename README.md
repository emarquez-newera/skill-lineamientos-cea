# Skill: Norma Técnica CEA Querétaro

**Autor:** Erick Marquez · **Licencia:** [CC BY 4.0](LICENSE)

Skill para Claude que aplica la **Norma Técnica de la Comisión Estatal de Aguas (CEA) de
Querétaro** a proyectos de agua potable, agua tratada, alcantarillado sanitario y pluvial:
cálculo, revisión de proyectos, presupuestos, generadores de obra, expediente y entrega-recepción.

- **Norma vigente:** Norma Técnica CEA 2023 (*La Sombra de Arteaga*, 15/11/2023).
- **Norma anterior:** Normas y Lineamientos CEA 2013, para proyectos aprobados con ella.
- **Versión de la skill:** 2.1 · última verificación de la fuente: 20 dic 2026.

> **Aviso:** resumen **no oficial**. Manda siempre el texto oficial de la norma y lo que indique
> la CEA en la factibilidad u oficio de cada proyecto. No sustituye el criterio del responsable
> del proyecto. Norma oficial:
> https://www.ceaqueretaro.gob.mx/wp-content/uploads/2024/06/35.-Norma-Tecnica.pdf

## Cómo funciona

| Paso | Qué hace la skill |
|---|---|
| 1. Se activa sola | Cuando hablas de un tema hidráulico (red de agua, drenaje, pozos, zanjas, tomas, presupuesto…) junto con **CEA o Querétaro** |
| 2. Elige la norma | Proyecto nuevo → 2023. Aprobado con la de 2013 → 2013. Si no lo dices, te pregunta. **Nunca mezcla** las dos |
| 3. Elige el flujo | Cálculo, revisión, presupuesto/generadores, expediente, supervisión/pruebas o consulta puntual |
| 4. Abre solo lo necesario | Tiene una tabla rápida con los valores más usados y 13 archivos de detalle por tema; abre solo los que tu caso necesita |
| 5. Responde con respaldo | Cada valor con su **sección y página** de la norma, cálculos paso a paso y avisos ⚠️ donde la norma se contradice |
| 6. Entrega | En pantalla, o en Excel / Word / PDF si lo pides |

## Casos de uso reales

| # | Lo que necesitas | Cómo pedirlo (ejemplo) | Lo que te entrega |
|---|---|---|---|
| 1 | **Gastos de diseño** de un desarrollo | "Calcula los gastos de agua y drenaje para un condominio de 120 viviendas en Querétaro, norma CEA" | Población, gasto medio, máximo diario y horario; aportación, Harmon, gasto mínimo, máximo instantáneo y extraordinario, con secciones citadas |
| 2 | **Revisar un proyecto** antes de ingresarlo | "Revisa esta memoria/estos planos contra la norma CEA 2023" | Tabla punto por punto: cumple / no cumple / falta información, con la sección y la corrección |
| 3 | **Revisar un tramo de drenaje** | "Pozo 1 rasante 100.00 arrastre 98.40, pozo 2…, PVC 30 cm. ¿Cumple?" | Pendientes, separación entre pozos, colchón, tipo de pozo (común o caja) y qué corregir (p. ej. falta un pozo intermedio) |
| 4 | **Generador de obra** | "Hazme el generador de excavación, plantilla y relleno de estos tramos" | Profundidad media por tramo, volúmenes en banco por rango de profundidad, plantilla, relleno, número y tipo de pozos, en Excel |
| 5 | **Catálogo de conceptos** | "Arma el catálogo de conceptos para la red sanitaria de este fraccionamiento" | Conceptos con unidad y forma de pago según la norma, y lo que **no** incluye cada precio unitario |
| 6 | **Dudas de presupuesto** | "¿Se pagan abundamientos?", "¿Con qué material se rellena?", "¿Qué lleva la toma domiciliaria?" | Respuesta corta con sección (p. ej. excavación en banco sin abundamientos, relleno con tepetate de banco) |
| 7 | **Expediente para la CEA** | "¿Qué tengo que entregar para aprobar el proyecto de agua y drenaje?" | Lista de memorias, planos y archivos que pide la CEA, y qué te falta |
| 8 | **Entrega-recepción y pruebas** | "¿Qué piden para la entrega-recepción?", "¿A qué presión se prueba una línea de PEAD?" | Documentos, fianza (15 % del presupuesto con IVA, por 1 año), vigencia de pruebas (2 años), presiones y tiempos de prueba |
| 9 | **Norma vieja contra nueva** | "Este proyecto se aprobó con la norma 2013, ¿qué cambia si lo actualizo a 2023?" | Diferencias que pegan en diseño y costo (gasto mínimo, pozos caja, tomas, rellenos, periodos de retorno) |
| 10 | **Consulta rápida** | "¿Diámetro mínimo de atarjea?", "¿Separación máxima entre pozos?" | El valor, la sección y cualquier advertencia |

## Qué tienes que darle

- **Siempre:** ubicación (Querétaro) y si el proyecto es nuevo o aprobado con la norma 2013.
- **Para cálculo:** número de viviendas o áreas por uso.
- **Para pluvial:** la **intensidad de lluvia** que da la CEA en el oficio de puntos de conexión (la norma no la publica).
- **Para generadores:** cotas de rasante y arrastre de cada pozo, longitudes, diámetro y material, y si va en vialidad, banqueta o camellón.
- **Dato de fabricante:** diámetro exterior del tubo (la norma no lo da).

## Limitaciones conocidas

- La norma tiene **contradicciones internas** (colchón 0.80 vs. 0.90 m, descarga 12 vs. 10 m, red primaria 3" vs. 4", presión de prueba del PEAD, entre otras). La skill te avisa y usa el valor más conservador.
- No incluye el texto de las **guías de presentación de proyectos 2024** de la CEA ni de los **Lineamientos de descargas** (solo un resumen de vigencia).
- Lo obtenido de internet (hermeticidad NOM-001, diámetros de PVC, intensidades de referencia) está en `referencias/complementos-web.md`, marcado como fuente web.
- La prueba de **hermeticidad** del alcantarillado se rige por la NOM-001-CONAGUA-2011; la norma CEA no detalla el método (resumen de la NOM incluido, como fuente web).
- El capítulo 1 de la norma 2013 consultado venía incompleto.

## Instalación

Copia la carpeta `normas-cea-queretaro` en la carpeta de skills de Claude Code (`~/.claude/skills/`)
o súbela como skill en Claude. Contenido:

```
normas-cea-queretaro/
├── SKILL.md          ← instrucciones, tabla rápida y flujos
├── README.md         ← este archivo
├── referencias/      ← 12 temas de la norma 2023, complementos-web.md y referencias/2013/ con la anterior
├── fuentes.md        ← documentos de origen
└── CAMBIOS.md        ← historial de versiones
```

## Licencia y créditos

© 2026 Erick Marquez. Publicada bajo [Creative Commons Atribución 4.0](https://creativecommons.org/licenses/by/4.0/deed.es):
puedes usarla, modificarla y compartirla, incluso con fines comerciales, dando crédito al autor.
La norma pertenece a la Comisión Estatal de Aguas de Querétaro y se cita como fuente.

¿Encontraste un error o la norma cambió? Abre un *issue* en este repositorio.
