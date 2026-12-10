# RED Accessibility Inspector — Integración de Component Explorer y selección contextual de instancias

Después de realizar nuevas pruebas manuales sobre la versión actual del RED Accessibility Inspector, se considera que las mejoras de organización visual, presentación de propiedades y contexto de navegación han sido positivas.

Sin embargo, continúa existiendo una limitación importante en el mecanismo de selección de componentes.

## 1. Hallazgos actuales

Durante las pruebas se identificaron los siguientes comportamientos:

- Auto Follow permite inspeccionar componentes que reciben foco.
- Select Element no siempre logra identificar el componente seleccionado visualmente.
- Los componentes deshabilitados continúan siendo difíciles o imposibles de seleccionar mediante los mecanismos actuales.
- El inspector identifica correctamente la ruta, categoría y página actual, pero no identifica la variante específica del componente.
- Diferentes instancias pueden compartir exactamente la misma etiqueta accesible, dificultando su diferenciación.

Por ejemplo, dentro de Catalog / Action / Links, en la ruta `/linksView`, existen diferentes ejemplos organizados mediante constructor y variante:

**BacLink**
- no icon.
- medium size.
- large size.

**BacLink.onBackground**
- medium size.
- large size.

Estos ejemplos pueden compartir la etiqueta accesible Text Here.

Actualmente, al seleccionar uno de ellos, el inspector muestra sus propiedades semánticas, pero el campo Variante permanece como No observable.

La estructura del catálogo ya contiene información que permitiría identificar estos ejemplos independientemente de su representación semántica.

## 2. Nuevo enfoque arquitectónico

Implementar un mecanismo de selección basado en la estructura real del catálogo, denominado Component Explorer.

El inspector no debe depender exclusivamente del árbol semántico, del foco o de las interacciones para identificar qué instancia se desea inspeccionar.

Separar las siguientes responsabilidades:

- Identificación contextual del ejemplo dentro del catálogo.
- Localización de la instancia renderizada.
- Asociación con los nodos del árbol semántico real.
- Presentación de propiedades de accesibilidad.

El catálogo será la fuente de verdad para identificar componentes, constructores, variantes e instancias.

El árbol semántico continuará siendo la fuente de verdad para obtener las propiedades de accesibilidad observadas.

No sustituir propiedades semánticas reales por valores inferidos a partir de los parámetros del constructor.

## 3. Analizar y reutilizar la estructura existente

Antes de implementar, investigar cómo se construyen actualmente las páginas de componentes y cómo se representan sus constructores, variantes y ejemplos.

Prestar especial atención a:

- DetailsView.
- Modelos utilizados para representar ejemplos.
- Widgets compartidos para renderizar variantes.
- Registro de categorías y componentes.
- Configuración de rutas.
- Páginas que no utilizan DetailsView.
- Templates y componentes con estructuras especiales.

Determinar si existe un punto de integración centralizado que permita registrar automáticamente los ejemplos sin modificar individualmente los componentes productivos.

Priorizar la reutilización de los modelos y estructuras existentes.

Evitar crear un inventario manual duplicado de todos los componentes del Design System.

No utilizar la lectura o interpretación de textos visibles como mecanismo principal para identificar constructores y variantes.

## 4. Registro contextual de ejemplos

Crear o adaptar un mecanismo que permita registrar las instancias de ejemplo disponibles dentro de cada ruta del catálogo.

Cada instancia debería disponer, cuando corresponda, de:

- Identificador único y estable dentro del catálogo.
- Ruta.
- Categoría.
- Página.
- Nombre del componente.
- Constructor.
- Variante.
- Nombre o identificador del ejemplo.
- Estado de demostración, cuando esté definido.
- Referencia para localizar la instancia renderizada.
- Información necesaria para asociar sus nodos semánticos.

El identificador de la instancia no debe depender exclusivamente del label semántico ni del identificador temporal de un SemanticsNode.

Diferentes ejemplos con etiquetas accesibles idénticas deben poder seleccionarse independientemente.

El registro debe contemplar ejemplos declarados que todavía no estén montados debido a mecanismos de construcción diferida.

## 5. Nueva sección Component Explorer

Incorporar una sección de selección contextual dentro del inspector.

La sección debe actualizarse automáticamente al navegar entre las diferentes páginas del catálogo.

Propuesta de jerarquía:

Categoría → Página → Constructor → Variante → Instancia.

Como la categoría y página ya se conocen mediante la ruta actual, no es necesario que el usuario vuelva a seleccionarlas manualmente.

Mostrar controles para seleccionar:

- Constructor.
- Variante.
- Instancia de ejemplo, cuando exista más de una.

Los selectores deben ser dependientes entre sí.

Por ejemplo, al seleccionar BacLink.onBackground, únicamente deben aparecer las variantes correspondientes a ese constructor.

Si una variante contiene una única instancia, seleccionarla automáticamente y evitar mostrar controles redundantes.

Si contiene múltiples ejemplos, permitir elegir individualmente cada uno.

La interfaz debe ser compacta, intuitiva y utilizar los componentes y tokens existentes del RED Design System.

## 6. Selección independiente de la accesibilidad

El nuevo mecanismo debe permitir seleccionar cualquier ejemplo registrado, independientemente de que:

- Esté habilitado.
- Esté deshabilitado.
- Admita foco.
- Tenga una acción tap.
- Sea interactivo.
- Posea un nodo semántico propio.
- Esté en estado loading.
- Comparta información semántica con otros nodos.

La selección del inspector no debe ejecutar las acciones originales del componente.

No solicitar foco sobre el componente como requisito para inspeccionarlo.

No modificar su estado para permitir la inspección.

El objetivo es poder evaluar las propiedades originales del componente en las condiciones reales en las que está siendo presentado.

## 7. Desplazamiento automático

Al seleccionar manualmente una instancia desde Component Explorer, desplazar automáticamente la vista del catálogo hasta localizar el ejemplo correspondiente.

Evaluar el uso de Scrollable.ensureVisible, referencias de contexto, identificadores de instancia y mecanismos de desplazamiento por índice.

Contemplar ejemplos que todavía no estén montados.

En estos casos:

1. Localizar el ejemplo dentro de la estructura de la página.
2. Desplazar la lista hasta su posición.
3. Esperar a que se renderice.
4. Resolver su asociación semántica.
5. Actualizar el inspector.

Evitar desplazamientos repetitivos durante las actualizaciones semánticas en tiempo real.

El desplazamiento automático debe producirse principalmente como consecuencia de una selección manual explícita.

## 8. Resaltado visual

Agregar una indicación visual sobre el ejemplo seleccionado dentro del catálogo.

El resaltado debe:

- Permitir identificar rápidamente la instancia inspeccionada.
- Actualizarse cuando cambie la selección.
- Adaptarse al desplazamiento y a los cambios de tamaño.
- Funcionar tanto en Device Preview como en el catálogo web.
- No alterar las dimensiones del componente.
- No modificar su semántica.
- No interceptar interacciones normales.
- No confundirse con el indicador real de foco del componente.

Utilizar una capa visual independiente cuando sea técnicamente viable.

El resaltado representa la selección del inspector, no el foco de entrada ni el foco de accesibilidad.

## 9. Asociación entre instancia y árbol semántico

Investigar cómo asociar cada instancia registrada con su representación dentro del árbol semántico real.

Evaluar las APIs públicas disponibles en las versiones de Flutter utilizadas por el proyecto.

Considerar referencias a RenderObject, límites de renderizado, relaciones entre nodos y mecanismos de asociación fiables.

No asumir que existe una relación uno a uno entre una instancia visual y un nodo semántico.

Una instancia puede contener:

- Un único nodo semántico.
- Múltiples nodos semánticos.
- Información fusionada en un ancestro.
- Ningún nodo semántico propio.

Cuando existan múltiples nodos, permitir explorar el subárbol asociado y seleccionar sus nodos individuales.

Diferenciar claramente los siguientes resultados:

- Nodo semántico asociado.
- Múltiples nodos asociados.
- Semántica fusionada en un ancestro.
- Ausencia semántica comprobada.
- Asociación no determinable.
- Instancia todavía no renderizada.

No interpretar automáticamente una asociación fallida como ausencia de accesibilidad.

No introducir nodos semánticos artificiales para facilitar el funcionamiento del inspector.

## 10. Integración con los mecanismos existentes

Conservar Auto Follow, Select Element, Lock Selection, Semantic Tree Explorer y Live/Pause.

Integrar todos estos mecanismos mediante un estado de selección compartido.

Cuando Auto Follow identifique un nodo asociado a una instancia registrada, actualizar automáticamente:

- Constructor.
- Variante.
- Instancia.
- Propiedades semánticas.
- Resaltado visual.

Cuando el usuario seleccione manualmente una instancia, conservar dicha selección aunque el componente no tenga foco.

Definir un modo de selección manual que evite que Auto Follow sobrescriba inmediatamente la instancia seleccionada.

Lock Selection debe conservar la identidad de la instancia mientras sus propiedades continúan actualizándose.

Select Element debe permanecer como mecanismo complementario de selección visual, no como único mecanismo para inspeccionar componentes no enfocables.

Mantener la exclusión lógica del propio inspector de los objetivos de inspección.

## 11. Actualización del contexto del componente

Modificar la sección Contexto del componente para aprovechar los datos del registro del catálogo.

Debe mostrar:

- Ruta actual.
- Categoría.
- Página.
- Componente.
- Constructor.
- Variante.
- Instancia.
- Origen de selección.

Evitar mostrar Variante: No observable cuando esta información esté disponible dentro de la estructura del catálogo.

Diferenciar los metadatos del catálogo de las propiedades obtenidas directamente del árbol semántico.

## 12. Announcement Preview

Realizar un ajuste adicional sobre el anuncio estimado.

Actualmente pueden aparecer expresiones como:

Text Here · link (derivado de isLink) · Esta acción te llevará fuera de la aplicación actual.

La explicación derivado de isLink es información técnica y no debe formar parte del anuncio estimado.

Mostrar únicamente una representación natural del contenido potencialmente anunciado, utilizando las propiedades semánticas disponibles.

Por ejemplo:

Text Here, enlace. Esta acción te llevará fuera de la aplicación actual.

Conservar la explicación sobre la derivación del rol dentro de Semantic Properties.

Mantener la aclaración de que el anuncio es estimado y no constituye una transcripción real de VoiceOver o TalkBack.

## 13. Escenarios de validación obligatorios

### A. BacLink y variantes

Ingresar a Action / Links.

Verificar que Component Explorer muestre los constructores y variantes existentes.

Seleccionar no icon, medium size y large size.

Comprobar que el contexto, resaltado y propiedades correspondan a la instancia correcta, incluso cuando todas compartan el label Text Here.

### B. Componentes deshabilitados

Ingresar a una página que contenga ejemplos deshabilitados.

Seleccionarlos directamente desde Component Explorer.

Verificar que puedan inspeccionarse sin recibir foco ni ejecutar acciones.

### C. Componentes informativos

Seleccionar textos, imágenes y componentes sin acciones.

Verificar que la ausencia de interactividad no impida su inspección.

### D. Ejemplos fuera del área visible

Seleccionar una variante ubicada fuera del viewport.

Verificar el desplazamiento automático, renderizado y resaltado.

### E. Componentes compuestos

Seleccionar OfficialBanner, Line Detail, Accordion u otro componente con múltiples descendientes.

Verificar que puedan explorarse sus nodos semánticos asociados sin perder el contexto del ejemplo principal.

### F. Cambio dinámico de estado

Seleccionar una instancia y modificar su estado de enabled a disabled o loading.

Verificar que se conserve la identidad del ejemplo y se actualicen sus propiedades reales.

### G. Auto Follow

Navegar mediante teclado entre diferentes variantes.

Verificar que el inspector actualice el constructor, variante e instancia cuando la asociación sea fiable.

### H. Navegación entre páginas

Cambiar de Links a Buttons, Inputs u otra categoría.

Verificar que el inventario de ejemplos se actualice y que no permanezcan referencias obsoletas.

### I. Páginas especiales

Validar páginas que no utilicen DetailsView, incluyendo templates y componentes de pantalla completa.

Documentar los mecanismos alternativos necesarios.

### J. Ausencia o fusión semántica

Seleccionar ejemplos sin nodo propio o con semántica fusionada.

Verificar que el inspector comunique correctamente el resultado sin fabricar propiedades.

## 14. Restricciones técnicas

Mantener la implementación exclusivamente dentro del catálogo.

No modificar innecesariamente los componentes productivos ni la API pública del Design System.

No alterar el árbol semántico observado para facilitar su inspección.

No introducir dependencias del foco para identificar instancias.

No utilizar temporizadores permanentes innecesarios.

Preservar el funcionamiento de Device Preview, navegación, temas, overlays y dimensiones del viewport.

Priorizar una integración centralizada, reutilizable y escalable para todos los componentes del catálogo.

## 15. Plan de implementación

Antes de modificar archivos, presentar un análisis de:

- Estructura actual de los ejemplos.
- Puntos de integración reutilizables.
- Viabilidad del registro contextual.
- Mecanismo de asociación semántica.
- Estrategia de desplazamiento y resaltado.
- Limitaciones técnicas identificadas.

Posteriormente, implementar primero una prueba de concepto utilizando BacLink y una página de botones que incluya ejemplos deshabilitados.

Una vez validado este mecanismo, generalizarlo al resto del catálogo mediante los puntos de integración compartidos.

Ejecutar las pruebas automatizadas correspondientes y documentar los resultados.

No realizar commits ni push hasta completar la revisión.

El objetivo final es que cualquier desarrollador o integrante de QA pueda ingresar a una página del catálogo, seleccionar explícitamente cualquier constructor, variante o instancia y visualizar sus propiedades reales de accesibilidad, independientemente de que el componente pueda recibir foco o ejecutar acciones.