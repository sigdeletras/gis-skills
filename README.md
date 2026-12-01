# GIS Skills

**Skills especializadas para trabajar con inteligencia artificial en el ámbito de los Sistemas de Información Geográfica (SIG) y las tecnologías geoespaciales.**

`gis-skills` es una colección abierta de skills diseñadas para incorporar conocimiento, metodologías y criterios técnicos del ámbito GIS al trabajo con asistentes y agentes de inteligencia artificial.

El objetivo es que estos agentes puedan abordar tareas geoespaciales con mayor contexto y rigor: comprender los problemas, identificar requisitos, investigar alternativas, aplicar metodologías adecuadas y producir resultados técnicamente fundamentados.

## Origen e inspiración

La idea de este proyecto parte del trabajo de [Matt Pocock](https://github.com/mattpocock/skills) y, especialmente, de su enfoque de *grilling*: utilizar entrevistas estructuradas y árboles de decisiones para profundizar en un problema antes de empezar a resolverlo.

Sus skills plantean una idea interesante: en lugar de precipitarse a ejecutar una tarea, el agente debe ayudar a comprender qué se necesita realmente, identificar las decisiones relevantes y reducir las ambigüedades.

`gis-skills` toma esa filosofía como punto de partida y la traslada al contexto geoespacial, incorporando las particularidades técnicas y metodológicas de los proyectos GIS.

No pretende ser una adaptación exclusiva de esas skills, sino un proyecto abierto que desarrolla sus propios procedimientos y herramientas especializados.

## Filosofía

Las skills de este repositorio buscan que los agentes de IA trabajen con criterio geoespacial, no que se limiten a generar código o responder preguntas técnicas.

Algunos principios que orientan su desarrollo:

- **Primero comprender, después ejecutar.** Identificar el problema, los objetivos y las restricciones antes de proponer una solución.
- **Rigor geoespacial.** Considerar los sistemas de referencia de coordenadas, la calidad de los datos, las escalas, las metodologías de análisis y la validez de los resultados.
- **Decisiones fundamentadas.** Investigar alternativas y explicar sus implicaciones técnicas y operativas.
- **Contexto y continuidad.** Aprovechar la documentación, los modelos de datos y las decisiones existentes en cada proyecto.
- **Resultados verificables.** Favorecer procesos reproducibles, criterios de aceptación y trazabilidad.

## Ámbitos de aplicación

El repositorio está concebido para crecer mediante skills especializadas en diferentes áreas del ecosistema geoespacial:

- Análisis y geoprocesamiento.
- Gestión, transformación y calidad de datos espaciales.
- Bases de datos espaciales y PostGIS.
- Desarrollo GIS y automatización con Python y PyQGIS.
- Servicios y estándares OGC.
- Cartografía, visualización y aplicaciones web GIS.
- Infraestructuras de datos espaciales e interoperabilidad.
- Planificación y análisis territorial.

## Skills disponibles

| Skill | Descripción |
| --- | --- |
| [gis-grill](skills/gis-grill/SKILL.md) | Entrevista estructurada para definir y validar los requisitos de un trabajo geoespacial antes de ejecutarlo. |

## Formato y compatibilidad

Las skills siguen la especificación abierta [Agent Skills](https://agentskills.io/specification), que define una estructura común para describir, organizar y distribuir instrucciones especializadas para agentes de IA.

Cada skill dispone de su propio directorio y un archivo `SKILL.md` con los metadatos y las instrucciones necesarias. Puede incorporar también documentación de referencia, scripts y otros recursos complementarios.

El objetivo es facilitar su reutilización en diferentes asistentes y entornos compatibles con este formato.

## Instalación y uso

Las skills pueden utilizarse desde agentes de programación integrados en IDE o CLI, y también desde asistentes conversacionales como ChatGPT o Gemini.

**Asistentes conversacionales**

También puedes utilizar una skill sin instalar herramientas adicionales. Descarga su archivo `SKILL.md` desde el repositorio e incorpóralo como archivo de contexto o instrucciones en el asistente que utilices, como ChatGPT o Gemini. La disponibilidad y el procedimiento dependen de cada plataforma.

**Agentes de programación e IDE**

Si utilizas un agente de programación desde un IDE o una CLI, puedes instalar las skills mediante [skills](https://skills.sh), el instalador de skills para agentes:

```bash
# Instalar las skills del repositorio
npx skills add sigdeletras/gis-skills

# Instalar una skill concreta
npx skills add sigdeletras/gis-skills --skill gis-grill
```

El instalador permite seleccionar el agente de destino y elegir entre una instalación para el proyecto actual o una instalación global.

Consulta la [guía de instalación y uso](INSTALLATION.md) para instrucciones detalladas, opciones y requisitos.

## Estado del proyecto

Este repositorio está en evolución. Las skills se incorporarán progresivamente, revisando su utilidad, alcance y comportamiento en escenarios reales de trabajo GIS.

Las aportaciones, sugerencias y mejoras son bienvenidas.
