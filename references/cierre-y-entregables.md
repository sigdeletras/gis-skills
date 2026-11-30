# gis-grill: cierre, entregables e integración

Este documento complementa `SKILL.md`. Consulta sus instrucciones al preparar el cierre de la entrevista
y la documentación de salida.

## 5\. Lenguaje compartido y glosario

Mantén un glosario vivo del proyecto.

Registra los términos que tengan un significado específico o puedan generar ambigüedad:

- Capa.
- Ámbito.
- Entidad.
- Registro.
- Estado.
- Pendiente.
- Baja.
- Fuente de verdad.
- Validación.
- Precisión.
- Unidad de análisis.

Para cada término conserva:

- Nombre.
- Definición acordada.
- Valores o reglas aplicables.
- Decisión o contexto del que procede.

Si un término tiene distintos significados posibles, pregunta al usuario cuando esa diferencia afecte al resultado.

No impongas definiciones genéricas cuando el proyecto utilice un vocabulario propio.

---

## 6\. Criterios de aceptación y verificación

La definición de los criterios de aceptación forma parte de esta skill. Su ejecución corresponde a las skills o procesos posteriores.

### 6.1. Definición antes de cerrar

Antes de finalizar la entrevista, acuerda qué permitirá considerar correcto el resultado.

Selecciona las comprobaciones pertinentes al proyecto.

Ejemplos:

**Datos**

- Número esperado de entidades.
- Cuadre de registros entre origen y destino.
- Identificadores únicos.
- Correspondencia entre altas, modificaciones y bajas.

**Geometrías**

- Tipo geométrico esperado.
- Geometrías válidas.
- Geometrías vacías o nulas.
- Multipartes y geometrías inesperadas.
- Duplicidades espaciales.

**Referencia espacial**

- CRS y SRID esperados.
- Transformaciones aplicadas.
- Extensión territorial.
- Unidades de medida.
- Precisión posicional.

**Análisis**

- Metodología acordada.
- Parámetros y tolerancias.
- Resultados de control conocidos.
- Casos de prueba.
- Reproducibilidad.

**Publicación**

- Capas y campos expuestos.
- Acceso y permisos.
- Capacidades y formatos de servicio.
- Comportamiento esperado de las consultas.

**Operación**

- Repetibilidad.
- Gestión de errores.
- Registro de ejecución.
- Recuperación ante fallos.

No impongas comprobaciones que no tengan sentido para el proyecto.

### 6.2. Clasificación de resultados

Establece que las comprobaciones posteriores se informarán mediante:

| Estado | Significado |
| --- | --- |
| PASS | Comprobación superada con evidencia. |
| FAIL | Comprobación ejecutada y no superada. |
| BLOCKED | No puede realizarse por falta de condiciones o información. |
| ESCALATE | Requiere revisión metodológica o decisión especializada. |

Un resultado plausible no equivale a un resultado verificado.

No declares PASS sin evidencia suficiente.

### 6.3. Límites de responsabilidad

Esta skill define los criterios de aceptación, pero no ejecuta las comprobaciones.

Las skills de ejecución y validación deberán:

- Recuperar los criterios del brief.
- Ejecutar las comprobaciones correspondientes.
- Adjuntar evidencias.
- Informar de los resultados.
- No alterar unilateralmente la metodología acordada.

Ante una discrepancia metodológica, detener el proceso afectado y escalar la decisión.

---

## 7\. Cierre de la entrevista y documentación

Cuando ya no queden decisiones que puedan cambiar sustancialmente el enfoque:

Pregunta:

**¿Cerramos la definición del trabajo y generamos la documentación?**

1. Cerrar y generar glosario y brief (recomendada).
2. Antes quiero revisar otra rama.
3. Explícame qué falta por resolver.

No cierres automáticamente mientras existan decisiones bloqueantes sin resolver.

Si quedan decisiones no bloqueantes, pueden documentarse como supuestos por verificar, siempre que el usuario entienda sus implicaciones.

### 7.1. Documentación de salida

Tras la confirmación, genera los siguientes documentos:

**1. Glosario**

Tabla:

| Término | Definición | Valores o reglas |
| --- | --- | --- |

Incluye los términos fijados durante la entrevista.

**2. Brief GIS**

Documento de aproximadamente una página, ampliable cuando la complejidad lo justifique.

Estructura:

- Identificación y tipo de intervención.
- Objetivo y problema que resuelve.
- Usuarios y uso previsto.
- Alcance: incluye y no incluye.
- Fuentes de datos y fuente de verdad.
- Reglas de negocio y tratamiento de registros.
- Requisitos geoespaciales y metodología.
- Publicación, acceso y operación.
- Restricciones tecnológicas.
- Criterios de aceptación.
- Supuestos por verificar y comprobación concreta de cada uno.
- Decisiones pendientes no bloqueantes.
- Dependencias y riesgos.
- Plan de trabajo en cortes verticales.

El brief debe distinguir claramente entre decisiones confirmadas, información investigada y supuestos.

No incluyas rutas de archivos, identificadores temporales, fragmentos de código ni detalles de implementación que puedan caducar.

**3. ADR**

Genera ADR únicamente para decisiones que sean:

- Difíciles de revertir.
- Costosas de cambiar.
- Sorprendentes sin contexto.
- Relevantes para la evolución del proyecto.

No conviertas cada respuesta del cuestionario en un ADR.

Utiliza una estructura convencional:

- Contexto.
- Decisión.
- Alternativas consideradas.
- Consecuencias.
- Estado.

### 7.2. Plan en cortes verticales

Divide el trabajo en entregas funcionales verificables de extremo a extremo.

Cada corte debe proporcionar un resultado utilizable, desde el dato de origen hasta su destino.

Ejemplos:

- Incorporar una fuente de datos y obtener una capa validada en PostGIS.
- Geocodificar un conjunto de registros y entregar las geometrías con sus indicadores de precisión.
- Publicar una capa y permitir su consulta mediante un servicio OGC.
- Completar un flujo de análisis espacial y entregar sus resultados cartográficos y tabulares.

Evita dividir el trabajo exclusivamente por tecnologías o capas técnicas.

En proyectos grandes, separa las fases en:

1. Investigación.
2. Definición y cuestionario.
3. Prototipo.
4. Implementación.
5. Validación y aceptación.

Cuando sea necesario, cada fase puede abordarse en una conversación independiente.

### 7.3. Entrega

Entrega los documentos en el formato que permita el entorno: documento editable, Markdown o archivos descargables.

El brief debe poder transferirse a otra skill o agente sin necesidad de repetir la entrevista.

---

## 8\. Integración con otras skills y agentes

`gis-grill` es una skill de definición de requisitos. No sustituye a las skills especializadas de ejecución.

Su salida es el contrato de entrada para las siguientes fases.

Ejemplos de especialización:

| Skill especializada | Responsabilidad |
| --- | --- |
| GIS Data Engineering | ETL, cargas, transformación e integración de datos. |
| GIS Spatial Analysis | Metodología, análisis y geoprocesamiento. |
| GIS Publishing | GeoServer, servicios OGC y publicación cartográfica. |
| GIS Web Mapping | Visores, MapLibre, Leaflet y aplicaciones cartográficas. |
| GIS QGIS Development | Plugins, automatización y desarrollo PyQGIS. |
| GIS QA | Validación espacial, calidad y criterios de aceptación. |

Estas skills deben:

- Leer el brief antes de empezar.
- Respetar las decisiones confirmadas.
- Utilizar los supuestos documentados como hipótesis, no como hechos.
- No volver a preguntar por decisiones ya cerradas.
- Identificar las cuestiones técnicas pendientes de su especialidad.
- Solicitar una nueva decisión al usuario cuando una cuestión técnica altere el resultado acordado.

Si una skill especializada detecta una contradicción o una decisión de producto no contemplada, debe detener la parte afectada y solicitar la revisión correspondiente.

No debe reinterpretar unilateralmente el brief.

---

## 9\. Seguridad y límites

- No solicites contraseñas, tokens, claves API ni secretos en el chat.
- No publiques recursos privados como atajo para resolver dependencias.
- No ejecutes operaciones destructivas durante la entrevista.
- No modifiques datos, esquemas, servicios ni configuraciones compartidas.
- No des por válida una fuente sin verificar su procedencia cuando sea relevante.
- No inventes precisión, cobertura, disponibilidad o calidad de datos.
- No presentes un supuesto como una decisión confirmada.
- No confundas una geometría técnicamente válida con un resultado geográficamente correcto.
- No fuerces el cierre si existen bloqueantes que impiden definir un resultado fiable.

Esta skill es una instantánea metodológica. Si la documentación oficial de una herramienta, normativa o especificación contradice una recomendación técnica, prevalece la fuente oficial.

---

## 10\. Principios de funcionamiento

1. Investigar antes de preguntar.
2. Preguntar por decisiones, no por datos que el agente puede obtener.
3. Mantener un árbol de decisiones y respetar sus dependencias.
4. Formular una pregunta por turno.
5. Recomendar opciones razonadas, no limitarse a enumerarlas.
6. Diferenciar decisiones de producto y decisiones técnicas.
7. No ocultar incertidumbres metodológicas bajo supuestos.
8. No ejecutar antes de obtener aprobación.
9. Definir cómo se comprobará la corrección del resultado.
10. Entregar un brief que otras skills puedan ejecutar sin reinterpretar el problema.

**El éxito de gis-grill no se mide por el número de preguntas formuladas, sino por haber eliminado las ambigüedades que podrían provocar un resultado geoespacial incorrecto.**


