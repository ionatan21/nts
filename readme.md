# RED Accessibility Inspector — Aprobación de arquitectura y prueba de viabilidad

Se aprueba la propuesta arquitectónica presentada como base para el desarrollo del RED Accessibility Inspector.

El análisis realizado identifica correctamente los puntos de integración, las diferencias entre las páginas del catálogo, las versiones de Flutter utilizadas, las limitaciones de Device Preview y los riesgos asociados a la delimitación del árbol semántico.

Antes de proceder con la implementación completa del MVP, se autoriza iniciar exclusivamente la primera etapa: prueba de viabilidad técnica y visual.

## 1. Decisiones aprobadas

- Implementar la herramienta exclusivamente dentro del catálogo.
- Utilizar un host global bajo ProviderScope, independiente de DetailsView.
- Utilizar Riverpod para administrar el estado global y las preferencias de sesión.
- Mantener la independencia entre Device Preview y Accessibility Inspector.
- Utilizar BacIconButton.ghost y BacIcons.accessibility para el acceso a la herramienta, siempre que resulte compatible con la estructura existente.
- Capturar información directamente desde el árbol semántico real.
- Utilizar listeners y snapshots inmutables en lugar de recorridos periódicos innecesarios.
- Mantener un panel lateral para pantallas amplias y un panel inferior no modal para pantallas reducidas.
- Mantener fuera del MVP las reglas automáticas de diagnóstico, el historial, la exportación JSON y la comparación avanzada de snapshots.

## 2. Niveles de inspección

Evaluar la viabilidad de proporcionar tres niveles de inspección:

- **Variant:** inspección de una instancia o variante específica.
- **Component:** inspección del contexto de la página del componente y sus ejemplos.
- **Scene:** inspección de la escena semántica completa, incluyendo overlays.

Estos niveles deben depender de la capacidad real de atribuir los nodos semánticos.

Si no es posible delimitar una variante o componente mediante APIs públicas sin modificar su semántica, utilizar la inspección de escena y comunicar explícitamente la limitación.

No introducir wrappers que alteren roles, etiquetas, agrupaciones, acciones o estados de foco únicamente para facilitar la inspección.

## 3. Diseño del panel

La interfaz debe seguir la identidad visual existente del RED Design System y utilizar sus tokens y componentes.

Evaluar la siguiente organización:

### Barra superior

- Nombre de la herramienta.
- Estado de captura Live o Snapshot.
- Selector del alcance de inspección.
- Minimizar y cerrar.
- Acceso a búsqueda y filtros.

### Explorador semántico

- Jerarquía de nodos.
- Etiqueta, rol e identificador.
- Expansión y contracción.
- Selección individual.
- Resaltado visual cuando sea técnicamente viable.

### Panel de propiedades

Contemplar dos modos:

**Summary:** visualización rápida de identificación, rol, foco, estado y acciones.

**Advanced:** inventario completo de propiedades, organizado mediante las nueve categorías previamente definidas.

Mantener los nombres técnicos originales de las propiedades del SDK y agregar descripciones breves cuando sea necesario.

No representar automáticamente los valores false, null o none como errores de accesibilidad.

## 4. Gestión del foco

Diferenciar explícitamente:

- Foco de entrada.
- Foco de accesibilidad.
- Selección del nodo dentro del inspector.

No presentar isFocused como evidencia del foco actual de VoiceOver o TalkBack.

La selección de un nodo dentro del inspector no debe solicitar automáticamente el foco del componente inspeccionado.

Evaluar mecanismos de captura estática que permitan conservar el estado anterior a una interacción con el panel.

## 5. Escenarios de viabilidad

Construir una prueba funcional mínima utilizando componentes existentes del catálogo, sin duplicar sus implementaciones.

Validar los siguientes escenarios:

1. BacLink: etiqueta, rol, acciones y cambios de foco.
2. OfficialBanner: variantes y diferencias semánticas entre isLoading true y false.
3. Checkbox: actualización dinámica del estado de selección.
4. InputText: cambios de valor y foco.
5. Modal o BottomSheet: captura de nodos generados en overlays.
6. OnboardingTemplateView: acceso global en una página que no utiliza DetailsView.

## 6. Validaciones técnicas obligatorias

Comprobar:

- Captura del árbol semántico real mediante APIs públicas.
- Actualización mediante listeners.
- Liberación correcta de SemanticsHandle y listeners.
- Ausencia de ciclos de actualización provocados por el inspector.
- Exclusión del inspector de sus propios resultados sin excluirlo de las tecnologías asistivas.
- Preservación de la geometría y MediaQuery del dispositivo simulado.
- Ausencia de modificaciones involuntarias en el árbol semántico del componente.
- Preservación del comportamiento mediante teclado.
- Funcionamiento con Device Preview activo y desactivado.
- Compatibilidad con Flutter 3.38.1, 3.38.3 y 3.41.6, según corresponda a los entornos del proyecto.
- Funcionamiento en web release.
- Comportamiento en ventanas amplias y reducidas.
- Compatibilidad con los modos claro y oscuro.

Cuando sea posible, comparar las capturas semánticas del componente antes y después de activar el inspector.

Distinguir los cambios legítimos asociados a la activación de semántica de aquellos cambios introducidos involuntariamente por la estructura del inspector.

## 7. Restricciones de esta etapa

- Trabajar sobre la rama activa de la iniciativa.
- Mantener los cambios dentro del proyecto del catálogo.
- No modificar componentes productivos.
- No modificar la API pública del Design System.
- No actualizar las versiones de Flutter como parte de esta iniciativa.
- No introducir dependencias externas sin justificar su necesidad.
- No realizar todavía commits, push ni crear una pull request.
- No implementar funcionalidades avanzadas fuera del alcance de la prueba de viabilidad.

## 8. Entregable esperado

Al finalizar esta etapa, presentar:

1. Resultado de la prueba de viabilidad.
2. Archivos creados y modificados.
3. Evidencias visuales del prototipo en web y Device Preview.
4. Resultado de cada escenario de validación.
5. Comparación semántica antes y después de activar el inspector.
6. Alcances de inspección que pudieron implementarse de manera fiable.
7. Limitaciones técnicas encontradas.
8. Resultados de pruebas automatizadas.
9. Validaciones realizadas en las diferentes versiones y modos de compilación.
10. Ajustes recomendados para la arquitectura definitiva.

Clasificar cada validación como satisfactoria, parcialmente satisfactoria, fallida o pendiente de ejecución.

No presentar como comprobado ningún comportamiento que no haya sido ejecutado o validado.

Una vez revisados y aprobados los resultados de esta prueba de viabilidad, se autorizará continuar con las siguientes etapas de implementación del MVP.