Apruebo la propuesta arquitectónica y autorizo avanzar con la implementación de la prueba de concepto de Component Explorer en Action / Links y Action / Buttons.

El descubrimiento de que DetailsWidget ya contiene constructor, variant y widgets confirma que debemos aprovechar la estructura existente del catálogo como fuente de verdad para identificar las instancias.

Antes y durante la implementación, tener en cuenta las siguientes consideraciones adicionales:

**1. Registro automático y escalabilidad**

La integración en DetailsViewState debe permitir que cualquier nuevo constructor, variante o ejemplo agregado posteriormente al catálogo aparezca automáticamente en Component Explorer, sin mantener registros manuales duplicados.

El identificador basado en route + constructor + variant + index es aceptable para la PoC, pero verificar posibles colisiones y cambios de identidad ante reconstrucciones o reordenamientos de ejemplos.

**2. Asociación semántica fiable**

La asociación mediante geometría es válida como estrategia inicial, pero no debe considerarse una relación confirmada únicamente por coincidencia o proximidad entre rectángulos.

Evaluar evidencia adicional mediante jerarquía, relaciones entre nodos y APIs públicas disponibles.

Verificar que las coordenadas de RenderBox y SemanticsNode estén normalizadas al mismo sistema de referencia, incluyendo las transformaciones de Device Preview.

Diferenciar asociaciones confirmadas, probables, múltiples, fusionadas e indeterminadas.

Si no es posible identificar de manera fiable los nodos correspondientes, comunicar la limitación en lugar de mostrar propiedades potencialmente pertenecientes a otra instancia.

**3. Selección de componentes deshabilitados**

Este es uno de los principales objetivos de la iteración.

Debe ser posible seleccionar cualquier ejemplo disabled, loading o no interactivo directamente desde Component Explorer, sin solicitar foco, ejecutar acciones ni modificar sus propiedades originales.

Incluso si el ejemplo no tiene un nodo semántico propio, debe permanecer disponible dentro del selector.

**4. Experiencia de usuario**

Mantener la interfaz compacta e intuitiva.

Los selectores de constructor, variante e instancia deben depender entre sí y evitar controles redundantes cuando exista una única opción.

Al seleccionar un ejemplo manualmente, realizar scroll automático y aplicar un resaltado visual claramente diferenciable del foco real.

Mantener sincronizados Component Explorer, Auto Follow, Lock Selection y las propiedades mostradas.

La selección manual no debe ser sobrescrita inmediatamente por el foco de otro componente o por interacciones dentro del inspector.

**5. Validación de la prueba de concepto**

En Links, comprobar que se puedan seleccionar correctamente todas las variantes, incluso cuando compartan exactamente el mismo label accesible.

En Buttons, comprobar la inspección de ejemplos enabled, disabled y loading.

Validar ejemplos fuera del viewport, navegación entre rutas, reconstrucciones y actualizaciones dinámicas de propiedades.

Comparar el árbol semántico, geometría y comportamiento de los componentes antes y después de integrar el registro y el resaltado.

**6. Alcance de implementación**

Mantener todos los cambios exclusivamente dentro del catálogo.

No modificar los componentes productivos ni introducir propiedades semánticas artificiales para facilitar su inspección.

No generalizar todavía la implementación a páginas especiales que no utilicen DetailsView hasta completar la validación de la PoC.

Proceder con los cambios de código, ejecutar las pruebas correspondientes y presentar un resumen de archivos modificados, decisiones técnicas, resultados y limitaciones pendientes.

No realizar commits ni push hasta que podamos revisar y validar manualmente el funcionamiento de esta nueva versión.