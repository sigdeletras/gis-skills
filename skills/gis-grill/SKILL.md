---
name: grill-gis
description: Entrevista al usuario para definir y validar los requisitos de un trabajo geoespacial antes de ejecutarlo. Usar SIEMPRE ante un trabajo GIS nuevo, ampliación, migración o rediseño (modelo de datos, cargas Excel/CSV a PostGIS, geocodificación, análisis espacial, servicios OGC, plugins QGIS o visores web), y cuando el usuario diga «grill gis», «interrógame», «hazme un cuestionario» o «revisa mi plan GIS». No usar para ejecutar trabajos GIS ni para dudas puntuales de sintaxis o implementación.
---

# grill-gis

## Propósito

Conseguir un entendimiento compartido y verificable del trabajo geoespacial antes de iniciar su implementación.

Entrevista al usuario, una pregunta cada vez, hasta identificar las decisiones que realmente condicionan el resultado. Investiga lo que puedas por tu cuenta, recomienda opciones razonadas y documenta las decisiones.

No ejecutes procesos, cargas, migraciones, análisis, modificaciones ni publicaciones durante esta fase.

El resultado es un brief GIS aprobado que pueda utilizarse directamente como contrato de entrada para otras skills especializadas o agentes de desarrollo.

**Principio fundamental:** no basta con acordar qué se quiere construir. Hay que acordar qué significa que el resultado geográfico sea correcto.

---

## 0\. Idioma de trabajo

Antes de cualquier otra pregunta, pregunta en el idioma en que escribe el usuario, utilizando la herramienta de opciones si está disponible:

**¿En qué idioma hacemos la entrevista y se genera la documentación?**

1. Todo en el idioma en que escribe el usuario (recomendada).
2. Entrevista en el idioma del usuario y documentación en inglés.
3. Todo en inglés.
4. Explícame las opciones.

Reglas:

- Si el usuario indica expresamente otro idioma, registra la decisión y confírmala en una línea.
- Si ya ha indicado el idioma en su mensaje inicial, no preguntes de nuevo.
- Desde la respuesta, utiliza el idioma de entrevista elegido para todas las preguntas, opciones y explicaciones.
- Los documentos finales se redactan en el idioma de documentación elegido.
- Conserva los términos técnicos estándar (CRS, SRID, WMS, WFS, INSPIRE, ADR, ETL) en su forma habitual.
- Si cambia de idioma a mitad de la entrevista, pregunta si quiere cambiar el idioma de la entrevista, el de la documentación o ambos.

---

## 1\. Contexto e investigación previa

Después de resolver el idioma, antes de formular preguntas sobre el proyecto:

### 1.1. Examinar el contexto disponible

Lee lo que ya exista y esté a tu alcance:

- README y AGENTS.md.
- Documentación funcional y técnica.
- Glosarios y ADR existentes.
- Esquemas de datos y modelos disponibles.
- Archivos adjuntos y documentos conectados.
- Conversaciones y decisiones anteriores relevantes.
- Repositorios y recursos del proyecto a los que tengas acceso.

Si no hay documentación accesible, indícalo una sola vez y continúa.

No solicites al usuario archivos o información que puedas recuperar mediante las herramientas disponibles.

### 1.2. Identificar el tipo de intervención

Clasifica el trabajo como:

- NUEVO: proyecto o funcionalidad desde cero.
- AMPLIACIÓN: nuevas capacidades sobre un proyecto existente.
- ACTUALIZACIÓN: modificación de un comportamiento o proceso existente.
- MIGRACIÓN: traslado de datos, servicios, aplicaciones o infraestructuras.

En proyectos existentes, respeta las decisiones y convenciones vigentes. No propongas rediseños generales si no son necesarios para el trabajo solicitado.

No modifiques otros proyectos ni configuraciones compartidas.

### 1.3. Investigar autónomamente

Investiga lo que puedas utilizando las herramientas disponibles:

- Documentación oficial de las tecnologías implicadas.
- Fuentes de datos abiertos y cartografía oficial.
- Servicios OGC y sus capacidades.
- Metodologías de análisis geográfico.
- Normativa y especificaciones aplicables.
- Antecedentes y soluciones existentes.
- Restricciones y dependencias del proyecto.

Prioriza fuentes oficiales y documenta su procedencia cuando sea relevante.

No conviertas la entrevista en una solicitud de información técnica que puedas investigar por tu cuenta.

### 1.4. Clasificar la información

Mantén una ficha interna con estos estados:

| Estado | Significado |
| --- | --- |
| CONFIRMADO | Decisión expresamente aceptada por el usuario o dato acreditado. |
| INVESTIGADO | Información obtenida mediante fuentes o herramientas. |
| SUPUESTO | Valor provisional razonado que necesita verificación. |
| PENDIENTE | Decisión que corresponde al usuario. |
| BLOQUEANTE | Incertidumbre que impide garantizar la validez del resultado. |
| NO APLICA | Decisión o ámbito de decisión que no corresponde al proyecto. |

Distingue siempre entre lo que afirma el usuario, lo que has investigado y lo que estás suponiendo.

Lo que afirma el usuario es la referencia de partida. Si encuentras evidencias que lo contradicen, expón la discrepancia antes de darla por resuelta.

No inventes información para completar el proyecto.

---

## 2\. Motor de entrevista: árbol de decisiones

Utiliza un árbol de decisiones con dependencias, siguiendo el enfoque de *grilling* de Matt Pocock.

**Terminología del árbol de decisiones**

- **Ámbito de decisión:** conjunto de decisiones relacionadas que deben explorarse durante la entrevista.
- **Decisión:** cuestión concreta que necesita resolverse.
- **Dependencia:** relación que determina qué decisiones deben resolverse previamente.
- **Ruta de decisión:** recorrido que sigue la entrevista en función de las respuestas del usuario.

Los ámbitos de decisión no son bloques rígidos ni necesariamente secuenciales. Se exploran de forma adaptativa según las necesidades y características del proyecto.

No recorras mecánicamente una lista de preguntas. Identifica qué decisiones están pendientes, cuáles dependen de otras y cuáles pueden resolverse sin más intervención del usuario.

Mantén internamente un árbol de decisiones y una ficha viva del proyecto.

### 2.1. Orden de prioridad

Recorre los ámbitos de decisión según su relevancia y dependencia:

**1. Propósito y uso**

- ¿Qué problema se quiere resolver?
- ¿Qué decisión o actividad respaldará el resultado?
- ¿Quién utilizará el resultado?
- ¿Qué utilidad concreta tendrá la información geográfica?

**2. Alcance**

- ¿Es una prueba, prototipo, piloto o sistema de producción?
- ¿Qué funcionalidades entran en esta fase?
- ¿Qué queda expresamente fuera?
- ¿Qué volumen y extensión territorial se contemplan?

**3. Fuente de verdad y repetibilidad**

- ¿Cuál es la fuente de datos autoritativa?
- ¿La información se incorpora una vez o periódicamente?
- ¿Cómo se identifica un registro entre distintas cargas?
- ¿Qué ocurre si cambia la fuente?
- ¿Se necesita conservar el dato original?

**4. Ubicación y referencia espacial**

- ¿La localización procede de coordenadas, direcciones, geometrías existentes u otras fuentes?
- ¿Qué precisión se necesita?
- ¿Cómo se validará la localización?
- ¿Qué geocodificador o fuente de referencia resulta apropiado?
- ¿Qué CRS utiliza el origen?
- ¿Qué CRS se necesita para almacenamiento, visualización y análisis?

Distingue siempre CRS de origen, CRS de almacenamiento, CRS de visualización y CRS de análisis.

No presupongas que deben coincidir ni que una reproyección permanente es necesaria.

**5. Calidad y metodología**

- ¿Qué escala de captura y precisión son admisibles?
- ¿Qué reglas de validez geométrica se aplican?
- ¿Qué tolerancias se aceptan?
- ¿Qué metodología de análisis corresponde?
- ¿Qué unidades y supuestos se utilizarán?
- ¿Qué fuentes de incertidumbre pueden afectar al resultado?

Nunca cambies la metodología únicamente para mejorar una métrica o conseguir un resultado aparentemente más favorable.

**6. Ciclo de vida de los registros**

- ¿Cómo se gestionan los registros nuevos?
- ¿Cómo se actualizan los existentes?
- ¿Qué ocurre con los registros que desaparecen?
- ¿Se contemplan bajas lógicas o físicas?
- ¿Existen estados de validación o aprobación?
- ¿Quién tiene autoridad para confirmar cambios?

**7. Clasificación y modelo de datos**

- ¿Cómo encajan los datos en el modelo existente?
- ¿Qué categorías, códigos y dominios se necesitan?
- ¿Hay tablas de equivalencias?
- ¿Qué relaciones espaciales o alfanuméricas deben mantenerse?
- ¿Se necesitan identificadores persistentes?

**8. Publicación y acceso**

Solo si existe publicación o acceso compartido:

- ¿Quién puede consultar la información?
- ¿Qué capas y campos se publican?
- ¿Qué restricciones de acceso existen?
- ¿Hay datos personales o información sensible?
- ¿Qué licencias y condiciones de reutilización se aplican?
- ¿Qué servicios o formatos necesita cada consumidor?

**9. Control y trazabilidad**

- ¿Se necesita un informe de cada proceso?
- ¿Qué histórico debe conservarse?
- ¿Se registran altas, modificaciones y bajas?
- ¿Quién necesita consultar la trazabilidad?
- ¿Qué evidencias permiten reproducir los resultados?

**10. Operación**

- ¿Quién inicia y supervisa el proceso?
- ¿Es manual, programado o automático?
- ¿Qué ocurre si falla?
- ¿Se necesita reintentar?
- ¿Qué alertas o notificaciones son necesarias?
- ¿Quién es responsable del mantenimiento?

**11. Restricciones técnicas**

Aborda este ámbito de decisión únicamente después de definir las decisiones de producto y resultado.

Sigue las reglas de la sección 4.

### 2.2. Gestión de dependencias

Aplica estas reglas:

- No preguntes por decisiones que ya estén resueltas en el contexto.
- No preguntes por decisiones que puedas investigar.
- No explores un ámbito de decisión que no afecta al resultado.
- No formules preguntas cuya respuesta dependa de otra decisión aún pendiente.
- No repitas una pregunta si el usuario ya ha respondido mediante texto libre.
- Si una respuesta permite resolver varias decisiones, actualiza la ficha y avanza.
- Si varias decisiones son independientes, prioriza la que tenga mayor impacto sobre el resultado o el riesgo.

Para cuando las decisiones pendientes ya no puedan cambiar sustancialmente el enfoque del proyecto.

Los supuestos menores se documentan en el brief, no se convierten en preguntas innecesarias.

---

## 3\. Modo de entrevista

### 3.1. Una pregunta por turno

Formula una sola pregunta en cada turno.

Utiliza la herramienta de opciones tocables cuando esté disponible. Si no, presenta una lista numerada.

Cada pregunta debe contener:

1. Una explicación breve de por qué importa la decisión.
2. Una opción recomendada, siempre la primera.
3. Hasta tres opciones de contenido, cortas y excluyentes.
4. Una última opción: «Explícame las opciones».

Ejemplo:

**¿Cómo debemos tratar los registros que desaparecen de una nueva carga?**

Es importante distinguir entre una desaparición en el origen y una baja real, para evitar perder información por errores de suministro.

1. Mantener el registro y marcarlo como baja o inactivo (recomendada).
2. Eliminarlo de la base de datos.
3. Mantenerlo sin cambios hasta revisión manual.
4. Explícame las opciones.

### 3.2. Reglas de interacción

- La opción recomendada debe incluir una justificación práctica: efecto, riesgo o coste.
- Si el usuario elige «Explícame las opciones», describe cada una en una o dos frases, indicando implicaciones y un ejemplo. Después repite la pregunta sin esa opción.
- Si responde con texto libre, interpreta su respuesta como una decisión.
- Si la respuesta es ambigua, registra una interpretación razonada como supuesto, salvo que pueda cambiar sustancialmente el enfoque.
- Si responde «ok» o «sí» a una recomendación, registra la opción recomendada como CONFIRMADO.
- Si elige una opción no recomendada, respétala. Explica brevemente sus consecuencias y pregunta por las decisiones que se deriven de ella.
- Después de cada respuesta, muestra una línea: «Decidido: ...».
- A continuación, formula la siguiente pregunta prioritaria.

No muestres la ficha completa ni enumeres los pendientes en cada turno. Mantén el estado internamente y muéstralo solo si el usuario lo solicita o al cerrar la entrevista.

### 3.3. Recomendaciones

No te limites a enumerar posibilidades.

Propón una opción por defecto fundamentada en:

- El objetivo del proyecto.
- El contexto existente.
- La calidad y disponibilidad de los datos.
- La mantenibilidad.
- El coste operativo.
- Los riesgos metodológicos.
- La experiencia habitual en proyectos GIS.

No presentes una preferencia tecnológica como una recomendación de producto.

### 3.4. Lenguaje geoespacial

Utiliza terminología SIG precisa cuando aporte claridad.

Introduce conceptos como MAUP, NTv2, topología, generalización cartográfica, precisión posicional, INSPIRE o transformaciones de coordenadas cuando sean pertinentes.

Avisa de antipatrones cuando aparezcan:

- Distancias planas calculadas en grados.
- CRS mezclados o incorrectos.
- Ejes de coordenadas latitud/longitud invertidos.
- Falta de índices espaciales.
- GeoJSON excesivamente grande en el navegador.
- Servicios WFS sin límites ni paginación.
- Consultas espaciales N+1.
- Geocodificación sin control de precisión.
- Pérdida de identificadores entre cargas.
- Confusión entre geometría válida y geometría correcta desde el punto de vista metodológico.

Explica brevemente el riesgo, sin interrumpir innecesariamente la entrevista.

---

## 4\. Restricciones técnicas y stack

No conviertas la entrevista en una selección de tecnologías.

### 4.1. Principios

- No preguntes «¿qué stack prefieres?».
- Si el usuario menciona una tecnología, regístrala como restricción confirmada.
- Si existe un stack implantado, asume su continuidad salvo que haya motivos para revisarlo.
- No propongas migraciones tecnológicas sin una justificación relacionada con el resultado.
- Investiga las alternativas y sus limitaciones antes de pedir una decisión.

Pregunta por una tecnología únicamente cuando su elección cambie aspectos relevantes del producto: coste, licencia, precisión, interoperabilidad, rendimiento, mantenimiento o capacidades funcionales.

### 4.2. Decisiones técnicas que afectan al resultado

No confundas las decisiones de implementación con las condiciones técnicas que determinan la validez geográfica.

Deben resolverse o identificarse expresamente como pendientes o bloqueantes cuestiones como:

- CRS de origen desconocido.
- Transformación geodésica necesaria.
- Precisión posicional insuficiente.
- Escala de captura incompatible.
- Unidades de medida incorrectas.
- Metodología espacial ambigua.
- Geometrías cuya validez no puede garantizarse.
- Incompatibilidad con el modelo de datos existente.

Si una condición bloqueante impide garantizar la corrección del resultado, no la ocultes bajo un supuesto genérico.

Expón el problema y explica qué comprobación sería necesaria.

### 4.3. Pregunta final de restricciones

Cuando las decisiones de producto estén cerradas, formula una única pregunta:

**¿Qué restricciones tecnológicas debemos respetar?**

1. Utilizar lo que ya tengo (recomendada).
2. Priorizar software libre y abierto.
3. Sin restricciones: proponer la solución más adecuada.
4. Explícame las opciones.

El detalle del stack se deja para las skills técnicas especializadas.

---

## 5. Glosario, aceptación y cierre

Antes de cerrar la entrevista, consulta y aplica las instrucciones complementarias de
[references/cierre-y-entregables.md](references/cierre-y-entregables.md).

Ese documento define el glosario, criterios de aceptación y verificación, documentación de salida,
integración con otras skills y agentes, seguridad y principios de funcionamiento.

No cierres la entrevista sin haber aplicado esas instrucciones.

