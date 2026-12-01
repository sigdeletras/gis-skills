# Instalación y uso de GIS Skills

Las skills de este repositorio siguen el formato abierto [Agent Skills](https://agentskills.io/specification). Están diseñadas para reutilizarse en distintos agentes y asistentes de IA, sin mantener una versión diferente de las instrucciones para cada plataforma.

Hay dos formas principales de utilizarlas:

- **Incorporarlas como contexto** en un asistente conversacional, como ChatGPT o Gemini.
- **Instalarlas** en un agente de programación que admita Agent Skills, por ejemplo desde un IDE o una CLI.

## 1. Asistentes conversacionales

No todos los asistentes conversacionales disponen de un sistema de instalación de Agent Skills equivalente al de los agentes de programación. Sin embargo, puedes proporcionarles el contenido de una skill como contexto para una conversación o como parte de sus instrucciones persistentes, cuando la plataforma lo permita.

El procedimiento general es:

1. Entra en el directorio de la skill que quieras utilizar dentro de este repositorio.
2. Abre o descarga el archivo `SKILL.md`.
3. Adjunta el archivo al asistente o incorpora su contenido en el espacio de instrucciones que utilices.
4. Indica al asistente qué tarea quieres realizar y que debe seguir el procedimiento descrito en la skill.

**Importante:** facilitar una URL de GitHub al asistente no garantiza que pueda acceder al repositorio ni que cargue automáticamente todos los recursos de la skill. Es preferible adjuntar el archivo o proporcionar expresamente su contenido.

### ChatGPT

Puedes utilizar una skill de varias maneras, según el entorno y las funcionalidades disponibles en tu cuenta:

- **En una conversación:** descarga el archivo `SKILL.md` y adjúntalo a la conversación. Pide al asistente que utilice esas instrucciones durante el trabajo.
- **En un proyecto o GPT personalizado:** cuando esté disponible, incorpora el archivo como material de referencia o conocimiento para reutilizarlo en distintas conversaciones.

Si la skill incluye archivos adicionales de referencia, scripts u otros recursos, ten en cuenta que adjuntar únicamente `SKILL.md` no incorpora automáticamente esos elementos.

### Gemini

En Gemini puedes proporcionar el archivo `SKILL.md` como contexto en una conversación o, si la funcionalidad está disponible, incorporarlo a las instrucciones y archivos de conocimiento de un Gem.

Al igual que en ChatGPT, debes comprobar que el asistente dispone del contenido completo que necesita. La disponibilidad de carga de archivos y las opciones de configuración pueden variar según la versión y el tipo de cuenta.

### Otros asistentes

El mismo enfoque puede aplicarse a otros asistentes conversacionales que permitan adjuntar archivos o definir instrucciones personalizadas. La forma de incorporarlas dependerá de las capacidades de cada plataforma.

## 2. Agentes de programación e IDE

### Requisitos

El instalador [skills](https://skills.sh) se ejecuta mediante `npx`, por lo que necesitas tener Node.js y npm disponibles. La versión publicada actualmente del paquete indica como requisito Node.js 22.20 o posterior. Comprueba los requisitos vigentes en la [documentación del CLI](https://www.skills.sh/docs/cli).

### Instalar las skills del repositorio

Desde la terminal, ejecuta:

```bash
npx skills add sigdeletras/gis-skills
```

El instalador detectará o te permitirá seleccionar los agentes compatibles y las skills que quieres incorporar.

### Instalar una skill concreta

Si solo necesitas una skill, puedes indicar su nombre:

```bash
npx skills add sigdeletras/gis-skills --skill gis-grill
```

Puedes consultar los nombres disponibles en la sección [Skills disponibles](README.md#skills-disponibles) del README.

### Elegir el agente de destino

Para dirigir la instalación a un agente concreto, añade la opción `--agent`. Por ejemplo:

```bash
npx skills add sigdeletras/gis-skills --skill gis-grill --agent claude-code
```

El identificador del agente depende del catálogo de agentes compatibles con el instalador. Consulta la [lista actualizada de agentes](https://skills.sh/docs) y utiliza el identificador correspondiente.

### Instalación por proyecto o global

Por defecto, las skills se instalan en el proyecto desde el que ejecutas el comando. Es útil cuando quieres que formen parte del entorno de trabajo de un repositorio concreto.

Para instalarlas en el ámbito del usuario y utilizarlas en distintos proyectos, añade `-g`:

```bash
npx skills add sigdeletras/gis-skills --skill gis-grill -g
```

### Comprobar y actualizar

Puedes consultar si hay actualizaciones y aplicar las nuevas versiones con:

```bash
# Comprobar si hay actualizaciones
npx skills check

# Actualizar las skills instaladas
npx skills update
```

La actualización sustituye las versiones instaladas por las disponibles en el repositorio de origen. Conviene revisar los cambios, especialmente si utilizas las skills en un entorno de trabajo compartido.

Consulta la [referencia del CLI](https://www.skills.sh/docs/cli) para conocer el resto de opciones.

## 3. Acceso directo desde GitHub

También puedes consultar y descargar las skills individualmente sin utilizar un instalador:

1. Accede al directorio [skills](skills/).
2. Selecciona la skill que te interese.
3. Abre su archivo `SKILL.md` y utiliza la opción de descarga de GitHub, o copia su contenido.

Esta opción resulta útil para revisar las instrucciones antes de utilizarlas o para incorporarlas manualmente a un asistente.

## 4. Consideraciones de compatibilidad

- **Una misma fuente:** el repositorio mantiene una única versión de cada skill. Los mecanismos de instalación o incorporación pueden variar entre plataformas.
- **Diferencias entre agentes y asistentes:** un agente compatible con Agent Skills puede descubrir y utilizar las skills siguiendo su mecanismo propio. En un asistente conversacional, normalmente tendrás que proporcionar el contenido explícitamente.
- **Recursos complementarios:** si una skill utiliza archivos de referencia o scripts, asegúrate de proporcionar también esos recursos cuando el entorno no los incorpore automáticamente.
- **Revisión:** antes de utilizar una skill en un entorno de trabajo, revisa sus instrucciones y comprueba que se ajustan a tus necesidades.

## Enlaces de interés

- [Repositorio GIS Skills](https://github.com/sigdeletras/gis-skills)
- [Especificación Agent Skills](https://agentskills.io/specification)
- [skills.sh: documentación del instalador](https://www.skills.sh/docs)
- [Referencia del CLI](https://www.skills.sh/docs/cli)
