# RED Accessibility Inspector — Segunda iteración de mejoras funcionales y experiencia de usuario

Después de realizar una validación manual de la nueva versión del RED Accessibility Inspector, considero que la funcionalidad está mucho más alineada con el objetivo original de la iniciativa.

La actualización en tiempo real, el seguimiento de foco y la presentación contextual de propiedades semánticas representan avances importantes respecto al primer prototipo.

Sin embargo, durante las pruebas se identificaron oportunidades de mejora funcionales y visuales que deben abordarse en la siguiente iteración.

Conservar la arquitectura y las funcionalidades existentes que estén funcionando correctamente. No reconstruir innecesariamente la solución.

## 1. Independizar la selección del foco de entrada

Actualmente, el inspector parece actualizar el componente seleccionado principalmente cuando este recibe foco de entrada.

Durante las pruebas manuales se observó que:

- La navegación mediante Tab actualiza correctamente el componente inspeccionado.
- Realizar click sobre un componente no necesariamente actualiza la selección.
- Los componentes deshabilitados que no admiten foco no pueden inspeccionarse mediante el flujo habitual.
- La ausencia de foco limita la posibilidad de validar precisamente aquellos componentes que no admiten esta propiedad.

Investigar el mecanismo actual de selección y corregir esta dependencia.

La capacidad de inspeccionar un componente no debe estar condicionada a que este sea interactivo, esté habilitado o pueda recibir foco.

Diferenciar conceptualmente:

- Componente seleccionado por el inspector.
- Componente con foco de entrada.
- Componente con foco de accesibilidad.
- Componente con el que se realizó una interacción.

Estos estados pueden coincidir, pero no representan necesariamente lo mismo.

## 2. Incorporar selección mediante click o tap

Ampliar el comportamiento de Auto Follow para que no dependa exclusivamente de cambios de foco.

Evaluar mecanismos que permitan identificar el componente con el que el usuario interactúa mediante click o tap, incluso cuando esta interacción no produzca un cambio de foco.

La captura de estas interacciones no debe modificar el comportamiento original del componente ni interferir con sus callbacks, gestos o acciones.

Cuando la asociación entre una interacción y un nodo semántico no pueda determinarse de forma fiable, comunicarlo explícitamente.

## 3. Incorporar un modo Select Element

Agregar un mecanismo de selección visual inspirado en las herramientas de inspección de elementos de los navegadores.

Este modo debe permitir seleccionar un componente visible dentro del catálogo independientemente de su estado de habilitación, capacidad de recibir foco o disponibilidad de acciones semánticas.

Flujo esperado:

1. El usuario activa Select Element desde el inspector.
2. Selecciona visualmente un componente del catálogo.
3. El inspector identifica la instancia seleccionada y sus nodos semánticos asociados, cuando sea viable.
4. Se muestran sus propiedades reales.
5. La selección permanece disponible aunque el componente no tenga foco.

Evaluar la posibilidad de resaltar visualmente el elemento seleccionado mediante una capa que no altere su semántica ni sus dimensiones.

Durante este modo, evitar ejecutar accidentalmente la acción original del componente seleccionado.

Debe ser posible inspeccionar:

- Componentes habilitados.
- Componentes deshabilitados.
- Componentes en estado loading.
- Componentes informativos.
- Textos.
- Imágenes e iconos.
- Componentes sin acciones semánticas.
- Componentes que no admiten foco.

Cuando un elemento visual no tenga un nodo semántico asociado identificable, comunicar esta condición.

Diferenciar entre ausencia semántica comprobada, información fusionada en un ancestro y asociación no determinable.

No modificar los componentes productivos para forzar su aparición dentro del árbol semántico.

## 4. Excluir al inspector de su propio ámbito de inspección

Durante la navegación mediante teclado, al alcanzar el último elemento enfocable del catálogo, el foco continúa hacia los controles del inspector.

Actualmente, esto provoca que el inspector comience a analizar sus propios botones, controles y descendientes.

Corregir este comportamiento.

El inspector debe mantener un ámbito de captura y selección correspondiente al contenido del catálogo.

Cuando el usuario interactúe con los controles del propio inspector:

- No cambiar automáticamente el componente inspeccionado.
- Conservar la última selección válida del catálogo.
- Continuar actualizando las propiedades reales del componente seleccionado.
- Reflejar correctamente la pérdida de foco del componente cuando corresponda.
- Evitar ciclos de actualización provocados por modificaciones semánticas del propio panel.

No resolver este problema eliminando indiscriminadamente la semántica del inspector mediante ExcludeSemantics.

La herramienta debe continuar siendo accesible mediante teclado y tecnologías asistivas.

Evaluar mecanismos de delimitación, filtrado y exclusión lógica dentro del motor de captura y seguimiento.

## 5. Rediseñar Announcement Preview

Actualmente, la representación del anuncio estimado incluye información como:

Overlay Ghost Enabled · foco: true · acciones: tap, focus

Esta presentación mezcla el contenido potencialmente anunciado por una tecnología asistiva con propiedades técnicas de diagnóstico.

Separar ambos conceptos.

La sección Announcement Preview debe mostrar exclusivamente una representación legible del contenido que potencialmente podría anunciar un lector de pantalla.

Utilizar, cuando estén disponibles y sean pertinentes:

- Etiqueta accesible.
- Valor semántico.
- Rol semántico.
- Estados comunicables.
- Hint.
- Información de localización.

No concatenar directamente valores técnicos como:

- isFocused: true.
- focus: false.
- actions: tap, focus.
- Identificadores de nodos.
- Valores internos de enumeraciones.

Las acciones y propiedades técnicas deben aparecer en sus respectivas secciones.

Mantener una aclaración breve indicando que el anuncio es estimado y puede variar según VoiceOver, TalkBack, navegador, idioma y configuración.

No afirmar que esta representación corresponde a una transcripción real.

## 6. Revisar la interpretación de roles semánticos

Durante las pruebas se observaron componentes con:

- Role: none.
- Has tap action: Yes.
- Input focus capability: Yes.
- Enabled: true.

Investigar si la presentación actual del rol considera únicamente SemanticsData.role o también los flags semánticos disponibles.

Evaluar propiedades como isButton, isLink, isTextField, isImage y otros indicadores aplicables.

Cuando corresponda, mostrar:

- Rol original capturado.
- Flags semánticos relevantes.
- Interpretación derivada del rol.

No inferir que un componente es un botón únicamente porque expone una acción tap.

Diferenciar los valores reales de las interpretaciones realizadas por el inspector.

## 7. Mejorar la organización visual del encabezado

Actualmente, los controles Live, Auto Follow y Lock Selection se presentan como acciones de texto y ocupan una parte importante del encabezado.

Reorganizar visualmente estas funcionalidades.

Propuesta:

- Título del inspector.
- Acciones de minimizar y cerrar.
- Indicador Live o Paused.
- Control de pausa y reanudación.
- Selector de modo de inspección.
- Contexto de navegación actual.

Utilizar componentes, tokens, iconografía y patrones visuales existentes del RED Design System.

Diferenciar claramente los modos de selección y el estado de captura.

Lock Selection debe conservar el elemento seleccionado sin detener sus actualizaciones.

Pause debe congelar la captura o representación del snapshot según el comportamiento documentado.

## 8. Simplificar la información de actualización

Eliminar Last update de la vista principal del inspector.

No es necesario mostrar permanentemente un timestamp que cambia en tiempo real.

Sustituirlo por un indicador compacto:

- Live — Actualización en tiempo real.
- Paused — Captura pausada.

Conservar internamente la información temporal cuando resulte útil para diagnóstico.

Si se considera necesario exponerla, trasladarla a una sección avanzada.

## 9. Reorganizar Accessibility Overview

Actualmente, las propiedades se presentan principalmente mediante una etiqueta y su valor en líneas independientes.

Esto genera un uso excesivo del espacio vertical.

Implementar una distribución compacta mediante filas de propiedad y valor, adaptándose al ancho disponible.

Organizar la vista principal en las siguientes secciones:

### Contexto del componente

- Ruta actual.
- Categoría.
- Página.
- Componente.
- Variante.
- Origen de la selección.

### Identificación

- Etiqueta accesible.
- Rol semántico.
- Presencia en el árbol semántico.

### Interacción y foco

- Acción tap disponible.
- Capacidad de recibir foco de entrada.
- Estado actual del foco de entrada.
- Foco de accesibilidad, cuando sea observable.
- Estado habilitado o deshabilitado.

### Estados específicos

Presentar propiedades relevantes según la categoría, el rol y los comportamientos semánticos observados.

Por ejemplo:

- Checked.
- Selected.
- Toggled.
- Expanded.
- Read only.
- Required.
- Value.
- Live region.

### Announcement Preview

Mostrar únicamente el anuncio estimado en un espacio visualmente diferenciado.

### Acciones semánticas

Mostrar las acciones disponibles de manera compacta, utilizando etiquetas o elementos equivalentes.

### Información complementaria

Mostrar la última interacción observable cuando resulte útil.

Trasladar los datos técnicos de diagnóstico a Semantic Properties o Semantic Tree Explorer.

## 10. Representación visual de propiedades

Utilizar una representación consistente y fácil de interpretar para los valores semánticos.

Diferenciar:

- Sí.
- No.
- Sin valor.
- No aplicable.
- No disponible.
- No observable.

Evitar representar automáticamente todos los valores false como errores.

Por ejemplo, que un componente deshabilitado no exponga una acción tap puede ser un comportamiento correcto.

Los indicadores deben comunicar el estado de una propiedad y no una certificación automática de accesibilidad.

No depender exclusivamente del color para transmitir información.

## 11. Reorganizar la información avanzada

Trasladar a Semantic Tree Explorer o a una sección de diagnóstico avanzado:

- Raw nodes.
- Filtered nodes.
- Visible nodes.
- Identificadores internos.
- Información de actualización.
- Información de captura.
- Geometría.
- Relaciones entre nodos.

Revisar también el significado y consistencia de los contadores actuales.

Durante las pruebas se observó Raw: 114, Filtered: 1 y Visible: 80. Explicar qué representa cada contador y verificar que sus nombres sean coherentes con sus valores.

La experiencia principal debe estar orientada a validar componentes y no a interpretar métricas internas del motor semántico.

## 12. Mejorar el comportamiento responsivo

Mantener una interfaz compacta y legible tanto en ventanas amplias como en paneles estrechos.

Considerar:

- Filas de propiedad y valor.
- Secciones expandibles.
- Encabezados compactos.
- Desplazamiento independiente del panel.
- Controles de selección claramente identificables.
- Compatibilidad con temas claro y oscuro.
- Preservación de las dimensiones del dispositivo simulado.

Evitar truncamientos que dificulten comprender etiquetas, roles o valores semánticos.

## 13. Escenarios de validación obligatorios

### Escenario A — Componente habilitado

Seleccionar un botón habilitado mediante teclado y posteriormente mediante click.

Verificar que el inspector identifique correctamente el componente y muestre sus propiedades reales.

### Escenario B — Componente deshabilitado

Seleccionar un botón deshabilitado mediante Select Element.

Verificar que pueda inspeccionarse aunque no admita foco ni acciones.

### Escenario C — Componente informativo

Seleccionar un texto, imagen o componente sin acciones.

Verificar que la ausencia de interactividad no impida su inspección.

### Escenario D — Cambio de estado

Seleccionar un componente y modificar su estado de enabled a disabled o loading.

Verificar que la selección y sus propiedades se actualicen correctamente, incluso si pierde el foco o cambia su representación semántica.

### Escenario E — Navegación hacia el inspector

Navegar mediante Tab hasta alcanzar los controles del inspector.

Verificar que estos controles sean accesibles, pero que no se conviertan en el objetivo de inspección.

### Escenario F — Announcement Preview

Validar componentes con diferentes etiquetas, roles, valores y estados.

Verificar que el anuncio estimado no incluya propiedades técnicas como foco true o acciones tap, focus.

### Escenario G — Componente sin representación semántica identificable

Seleccionar visualmente un elemento sin nodo semántico propio.

Verificar que el inspector diferencie entre ausencia semántica, fusión de nodos y asociación no determinable.

### Escenario H — Selección bloqueada

Bloquear un componente, interactuar con otros elementos y modificar su estado.

Verificar que el inspector conserve la selección mientras continúa actualizando sus propiedades.

## 14. Alcance técnico y entregables

Mantener la implementación exclusivamente dentro del catálogo.

No introducir modificaciones innecesarias en los componentes productivos ni en la API pública del RED Design System.

Antes de implementar los cambios, revisar la arquitectura existente e identificar la causa de los comportamientos observados.

Priorizar:

1. Independencia entre selección y foco.
2. Selección de componentes deshabilitados y no interactivos.
3. Exclusión lógica del propio inspector.
4. Corrección del Announcement Preview.
5. Reorganización visual del panel.
6. Validaciones automatizadas y manuales.

Si alguna funcionalidad requiere APIs no disponibles o no permite una asociación fiable entre instancias visuales y nodos semánticos, documentar la limitación y presentar alternativas.

Al finalizar, entregar un resumen de:

- Causas identificadas.
- Cambios implementados.
- Archivos modificados.
- Decisiones arquitectónicas.
- Limitaciones técnicas.
- Pruebas ejecutadas.
- Resultados obtenidos.
- Funcionalidades pendientes.

El objetivo de esta iteración es consolidar el RED Accessibility Inspector como una herramienta intuitiva de validación semántica en tiempo real, que permita inspeccionar cualquier componente del catálogo independientemente de su capacidad de interacción.

No realizar commits ni push hasta completar la revisión de los cambios.