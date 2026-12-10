# RED Accessibility Inspector — Validación del mecanismo de asociación semántica

La implementación de la PoC representa un avance importante. Antes de generalizar esta solución al resto del catálogo, necesitamos validar la fiabilidad del mecanismo de asociación mediante SemanticsTag.

No realizar todavía una refactorización general ni incorporar nuevas funcionalidades visuales.

## 1. Validación aislada de SemanticsTag

Implementar temporalmente un modo de diagnóstico que permita desactivar las heurísticas complementarias de asociación.

El objetivo es comprobar qué instancias pueden asociarse exclusivamente mediante SemanticsTag, sin depender de geometría, labels, foco, orden de nodos ni proximidad visual.

Cuando no exista una coincidencia mediante etiquetas, mostrar explícitamente que no se encontró una asociación, en lugar de seleccionar automáticamente otro nodo.

## 2. Trazabilidad de las asociaciones

Agregar dentro de la sección avanzada del inspector información de diagnóstico que permita identificar:

- ID contextual de la instancia.
- SemanticsTag asignado.
- Método utilizado para resolver la asociación.
- Cantidad de nodos encontrados.
- Identificadores de los nodos asociados.
- Estado de asociación.
- Uso o no de fallback.
- Revisión del árbol semántico.
- Motivo de una asociación fallida, cuando sea determinable.

Diferenciar claramente las asociaciones obtenidas mediante etiquetas de aquellas obtenidas mediante heurísticas.

## 3. Validación funcional en Links

Comprobar todas las variantes disponibles de BacLink y BacLink.onBackground.

Verificar que las instancias con labels idénticos, como Text Here, puedan diferenciarse correctamente mediante su identidad contextual.

Confirmar que la selección desde Component Explorer recupera las propiedades del ejemplo correspondiente, independientemente de su foco.

## 4. Validación funcional en Buttons

Comprobar las variantes enabled, disabled y loading.

La selección de una instancia deshabilitada debe ser posible desde Component Explorer, independientemente de que no admita acciones de tap o foco.

Si la instancia tiene representación semántica, recuperar sus propiedades reales.

Si no se puede establecer una asociación fiable, comunicar esta limitación sin mostrar propiedades de otro componente.

## 5. Validación de cambios dinámicos

Comprobar que la asociación se mantiene o se resuelve nuevamente cuando ocurren:

- Cambios de propiedades booleanas.
- Cambios de estado.
- Reconstrucciones de widgets.
- Scroll.
- Desmontaje y montaje de ejemplos.
- Cambios de tema.
- Cambios de ruta.
- Selecciones consecutivas de diferentes instancias.

Verificar que nunca se muestran datos obsoletos como si pertenecieran a la captura actual.

## 6. Preservación de la semántica original

Comparar el árbol semántico con y sin la instrumentación de SemanticsTag.

Comprobar que las etiquetas no modifican la jerarquía, roles, labels, acciones, estados, fusiones de nodos ni comportamiento de navegación accesible.

No modificar componentes productivos para conseguir asociaciones exitosas.

## 7. Validación de pruebas automatizadas

Revisar las 15 pruebas existentes y determinar cuáles verifican realmente la asociación de instancias con nodos semánticos generados por Flutter y cuáles solamente validan modelos o lógica interna.

Incorporar pruebas de integración que comprueben asociaciones reales en widgets renderizados, incluyendo componentes deshabilitados y labels duplicados.

Validar también el comportamiento en web release.

## 8. Reporte técnico

Entregar un reporte que incluya:

- Resultados por componente, constructor y variante.
- Asociaciones exitosas mediante SemanticsTag.
- Asociaciones que requieren mecanismos complementarios.
- Casos indeterminados.
- Comportamiento ante cambios dinámicos.
- Limitaciones técnicas encontradas.
- Resultados de la comparación semántica antes y después.
- Recomendación sobre la viabilidad de generalizar esta estrategia al catálogo completo.

No considerar que una prueba de análisis estático o una suite de pruebas aprobada demuestra por sí sola la fiabilidad funcional de la asociación.

No realizar commits ni push hasta revisar los resultados.