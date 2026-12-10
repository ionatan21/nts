# RED Accessibility Inspector — Rediseño del mecanismo de asociación semántica

Durante las pruebas de la implementación actual de Component Explorer se ha comprobado que la selección contextual funciona correctamente.

Es posible identificar constructores, variantes e instancias, desplazarse hasta el ejemplo correspondiente y resaltarlo visualmente.

Sin embargo, continúa existiendo una dificultad importante para asociar de manera fiable la instancia seleccionada con los nodos correspondientes del árbol semántico.

El árbol semántico cambia dinámicamente como consecuencia de interacciones, modificaciones de propiedades, cambios de estado, scroll y reconstrucciones de widgets.

Por tanto, necesitamos replantear el mecanismo de asociación, conservando las funcionalidades de selección contextual que ya funcionan.

## 1. Objetivo

Establecer una asociación fiable y dinámica entre las instancias registradas en Component Explorer y su representación dentro del árbol semántico real de Flutter.

La identidad de una instancia debe mantenerse independientemente de los cambios que experimente el árbol semántico.

No depender exclusivamente de:

- Identificadores de SemanticsNode.
- Posiciones geométricas.
- Labels accesibles.
- Orden de aparición de nodos.
- Foco de entrada.
- Acciones de toque.

## 2. Investigar SemanticsTag y tagForChildren

Realizar una investigación técnica sobre las siguientes APIs públicas de Flutter:

- SemanticsTag.
- SemanticsProperties.tagForChildren.
- SemanticsNode.tags.
- SemanticsNode.isTagged.
- SemanticsConfiguration.addTagForChildren.

Verificar su disponibilidad y comportamiento en las versiones de Flutter utilizadas localmente y en los pipelines del catálogo.

Evaluar si es posible asignar una etiqueta semántica interna única a cada instancia registrada desde el punto centralizado de renderizado en DetailsViewState.

La etiqueta debe conservar su identidad durante el ciclo de vida del ejemplo y estar vinculada al identificador contextual de Component Explorer.

Investigar si los nodos generados por la instancia pueden recuperarse posteriormente mediante dicha etiqueta.

Validar especialmente:

- Propagación de etiquetas.
- Componentes deshabilitados.
- Componentes sin foco.
- Componentes con múltiples nodos.
- Nodos fusionados.
- Componentes excluidos del árbol semántico.
- Reconstrucciones.
- Scroll.
- Debug, profile y release.

No asumir que tagForChildren garantiza la identificación de todos los descendientes.

## 3. Preservación de la semántica original

La instrumentación debe limitarse al catálogo.

No modificar los componentes productivos.

No agregar labels, roles, acciones o identifiers artificiales para facilitar la inspección.

No utilizar container, explicitChildNodes, MergeSemantics o ExcludeSemantics para forzar una asociación si esto altera el comportamiento semántico original.

Comparar el árbol semántico antes y después de introducir las etiquetas.

Verificar que se conserven:

- Jerarquía.
- Roles.
- Labels.
- Acciones.
- Estados.
- Orden de navegación.
- Comportamiento de foco.
- Representación accesible de la plataforma.

Las etiquetas internas de diagnóstico son una excepción esperada en esta comparación.

Si la instrumentación modifica la semántica observada, descartar o revisar la estrategia.

## 4. Investigar RenderObject.debugSemantics

Evaluar esta API como mecanismo complementario de diagnóstico.

Investigar la posibilidad de recorrer los RenderObject descendientes de una instancia registrada y recuperar sus nodos semánticos.

Utilizar este mecanismo para contrastar las asociaciones obtenidas mediante etiquetas y geometría durante las pruebas.

Tener en cuenta que debugSemantics no está disponible funcionalmente en release, por lo que no debe convertirse en una dependencia obligatoria del inspector.

## 5. Crear un Component Accessibility Index

Diseñar una representación derivada del árbol semántico que permita consultar los nodos asociados a cada instancia registrada.

Separar las siguientes estructuras:

- Component Registry: identidad y metadatos de los ejemplos.
- Semantics Capture: captura del árbol semántico real.
- Semantic Association Engine: resolución de relaciones.
- Component Accessibility Index: resultado de las asociaciones para una revisión concreta del árbol.

No reconstruir ni sustituir el árbol semántico real de Flutter.

El índice debe construirse a partir de los nodos realmente observados.

Una instancia puede estar asociada a cero, uno o múltiples nodos.

Un nodo también puede contener información procedente de varias instancias o de un ancestro compartido.

## 6. Identidad persistente y selección dinámica

InspectorState debe conservar como selección principal el identificador contextual de la instancia.

No conservar un SemanticsNode ID como identidad permanente del componente.

Cuando se produzca una actualización semántica:

1. Capturar el árbol actualizado.
2. Generar una nueva revisión del snapshot.
3. Invalidar asociaciones obsoletas.
4. Resolver nuevamente los nodos asociados a la instancia seleccionada.
5. Actualizar sus propiedades en el panel.

La selección contextual debe permanecer intacta durante cambios de estado, scroll y reconstrucciones.

Evitar presentar propiedades correspondientes a capturas anteriores como si fueran actuales.

Descartar resultados de resoluciones anteriores cuando cambie la ruta, la selección o la revisión semántica.

## 7. Sincronización del ciclo de vida

Analizar el orden de ejecución entre:

- Selección de instancia.
- Scroll automático.
- Montaje del ejemplo.
- Layout.
- Actualización del árbol semántico.
- Captura.
- Resolución de asociaciones.

Verificar que la asociación no se esté ejecutando antes de que Flutter complete la actualización semántica.

Utilizar listeners y mecanismos de sincronización con el ciclo de renderizado.

Evitar polling permanente y retrasos arbitrarios como solución principal.

Prevenir ciclos de actualización provocados por el propio inspector.

## 8. Estrategia de asociación

Priorizar mecanismos de identificación explícita cuya fiabilidad haya sido comprobada.

Utilizar relaciones jerárquicas y geometría como mecanismos complementarios.

No considerar una coincidencia geométrica como evidencia definitiva de pertenencia.

Cuando no exista evidencia suficiente, mostrar un estado de asociación indeterminada.

No mostrar propiedades de otro componente únicamente para evitar un resultado vacío.

## 9. Estados de asociación

Contemplar como mínimo:

- Nodo único asociado.
- Múltiples nodos asociados.
- Semántica fusionada.
- Asociación indeterminada.
- Instancia no montada.
- Instancia fuera del viewport.
- Actualización pendiente.
- Ausencia semántica comprobada.

Diferenciar la selección exitosa de una instancia de la resolución exitosa de sus nodos semánticos.

## 10. Prueba de concepto

Utilizar inicialmente las páginas Links y Buttons.

En Links, validar diferentes constructores y variantes que comparten exactamente el mismo label accesible.

En Buttons, validar ejemplos enabled, disabled y loading.

Agregar escenarios controlados para:

- Cambiar dinámicamente un booleano.
- Alternar entre enabled y disabled.
- Hacer scroll fuera y dentro del viewport.
- Reconstruir el componente.
- Eliminar y volver a incorporar un nodo.
- Inspeccionar componentes con múltiples nodos.
- Inspeccionar componentes sin representación semántica.
- Cambiar rápidamente de instancia y de ruta.
- Validar Device Preview y catálogo web release.

Comparar los resultados de asociación mediante SemanticsTag, debugSemantics y geometría.

## 11. Resultado esperado

El usuario debe poder seleccionar cualquier instancia desde Component Explorer y conservar esa selección mientras sus propiedades semánticas se actualizan en tiempo real.

La herramienta debe poder identificar correctamente los nodos actuales aunque cambien sus identificadores, estados o posiciones.

Si no es posible determinar la asociación, debe comunicarlo explícitamente.

Antes de realizar una refactorización general, presentar los resultados de la investigación y de una prueba técnica controlada.

Documentar qué mecanismos funcionan, cuáles no, sus limitaciones y la estrategia recomendada para una implementación compatible con todo el catálogo.

No realizar commits ni push hasta revisar los resultados.