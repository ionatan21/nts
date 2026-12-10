# RED Accessibility Inspector — Revisión del prototipo y redefinición de la experiencia de inspección

Después de realizar una primera validación manual del prototipo integrado dentro del catálogo, considero necesario revisar tanto la confiabilidad de la captura semántica como el enfoque funcional y la experiencia de usuario del inspector.

La implementación actual presenta una estructura de exploración del árbol semántico mediante nodos y propiedades técnicas. Sin embargo, el objetivo principal de esta iniciativa no es construir únicamente un explorador del árbol semántico de Flutter.

El objetivo es construir una herramienta de inspección de accesibilidad contextual, intuitiva, interactiva y en tiempo real, orientada principalmente a desarrolladores y equipos de QA del RED Design System.

El árbol semántico debe ser la fuente de información de la herramienta, pero su exploración manual no debe ser la experiencia principal de uso.

## 1. Investigación del comportamiento actual

Actualmente, al activar el inspector desde la pantalla principal del catálogo con Device Preview habilitado, únicamente se visualizan cuatro nodos:

- Nodo #0.
- Nodo #1.
- Nodo #25.
- Nodo #27.

Todos aparecen sin etiqueta y con SemanticsRole.none. Sus propiedades son prácticamente idénticas, exceptuando algunos valores de locale y textDirection.

La pantalla contiene elementos visuales e interactivos que deberían generar información semántica.

Antes de continuar, investigar:

- Si los nodos visualizados son únicamente nodos estructurales.
- Si existen descendientes contraídos o no representados.
- Si visitChildren recorre recursivamente todos los niveles.
- Si se utiliza el SemanticsOwner correspondiente.
- Si la captura se realiza después de la actualización semántica de Flutter.
- Si la exclusión del inspector está descartando nodos válidos del catálogo.
- Si Device Preview afecta la captura.
- Si existen problemas de filtrado, expansión o representación.

Comparar el árbol obtenido mediante las herramientas de diagnóstico de Flutter en debug, el snapshot original, el snapshot filtrado y los nodos representados en la interfaz.

Reportar cantidades de nodos y explicar las diferencias encontradas.

## 2. Objetivo funcional

El inspector debe permitir que un desarrollador o integrante de QA navegue normalmente por el catálogo y observe en tiempo real las características de accesibilidad de los componentes con los que interactúa.

El usuario no debería necesitar conocimientos avanzados sobre SemanticsNode, SemanticsData o la estructura interna del árbol semántico para realizar una validación básica.

La herramienta debe responder rápidamente preguntas como:

- ¿Este componente está representado en el árbol semántico?
- ¿Qué información accesible comunica?
- ¿Qué rol semántico tiene?
- ¿Expone una acción tap?
- ¿Admite foco de entrada?
- ¿Tiene foco actualmente?
- ¿Está habilitado o deshabilitado?
- ¿Comunica correctamente sus estados?
- ¿Qué acciones adicionales expone?
- ¿Qué contenido podría anunciar un lector de pantalla?

No convertir automáticamente la presencia o ausencia de una propiedad en una evaluación de cumplimiento de accesibilidad.

## 3. Inspección contextual basada en el catálogo

Aprovechar la estructura de navegación y el registro de categorías y componentes que ya existen dentro del catálogo.

El inspector debe identificar automáticamente el contexto actual:

- Pantalla principal.
- Categoría funcional.
- Página de componentes.
- Instancia o variante inspeccionada, cuando pueda determinarse de forma fiable.

Por ejemplo:

Catalog / Action / Buttons / Primary Button

Al navegar hacia otra categoría o página, el contexto debe actualizarse automáticamente sin necesidad de cerrar o reiniciar el inspector.

No crear un registro paralelo innecesario de todos los componentes del Design System. Reutilizar la arquitectura y los metadatos existentes siempre que sea posible.

## 4. Seguimiento automático de interacciones

Evaluar e implementar mecanismos que permitan actualizar automáticamente el componente inspeccionado a partir de:

- Click o tap.
- Cambios de foco de entrada.
- Navegación mediante teclado.
- Selección visual.
- Cambios de estado del componente.
- Eventos semánticos observables.
- Cambios de foco de accesibilidad, cuando estén disponibles mediante APIs públicas.

La interacción normal con el catálogo debe continuar funcionando.

No interceptar ni modificar las acciones productivas de los componentes para facilitar su inspección.

Cuando no pueda establecerse una asociación fiable entre una interacción, una instancia visual y un nodo semántico, comunicar esta limitación y ofrecer selección manual.

No atribuir nodos a componentes únicamente por proximidad visual.

## 5. Modos de seguimiento

Contemplar los siguientes modos:

**Auto Follow**

Modo predeterminado. El inspector sigue automáticamente el componente con el que el usuario interactúa, siempre que pueda identificarlo de manera fiable.

**Lock Selection**

Permite mantener seleccionado un componente específico mientras se interactúa con otras áreas del catálogo.

**Live / Pause**

Permite observar actualizaciones semánticas en tiempo real o congelar temporalmente el snapshot para analizarlo.

Diferenciar la selección del componente de la pausa de captura. Bloquear una selección no debe impedir que sus propiedades continúen actualizándose.

## 6. Experiencia de usuario y organización visual

Rediseñar el panel para que la experiencia principal esté centrada en componentes y no en identificadores de nodos.

Proponer una interfaz sencilla, compacta y consistente con los tokens y componentes del RED Design System.

Organizar el inspector en las siguientes vistas:

### Accessibility Overview

Vista predeterminada orientada a validaciones rápidas.

Mostrar:

- Contexto de navegación.
- Nombre del componente y variante, cuando estén disponibles.
- Etiqueta accesible.
- Rol semántico.
- Presencia en el árbol semántico.
- Capacidad de recibir foco.
- Estado actual del foco de entrada.
- Estado habilitado o deshabilitado.
- Acciones disponibles.
- Estados relevantes según el tipo de componente.
- Anuncio accesible estimado.
- Última interacción observable.

Priorizar información comprensible y utilizar nombres técnicos como información complementaria.

### Semantic Properties

Vista detallada de las propiedades semánticas reales.

Mantener las categorías previamente definidas:

1. Identification.
2. Role.
3. Focus & Navigation.
4. State.
5. Actions.
6. Dynamic Content.
7. Tree Structure.
8. Geometry.
9. Advanced.

Utilizar secciones expandibles y contraíbles, nombres técnicos originales y descripciones breves.

Representar explícitamente valores true, false, null, none, no aplicable, no disponible y no observable.

### Semantic Tree Explorer

Mantener el explorador del árbol semántico como herramienta avanzada de diagnóstico.

Debe permitir:

- Explorar la jerarquía completa.
- Seleccionar nodos manualmente.
- Buscar etiquetas, roles y propiedades.
- Expandir y contraer ramas.
- Mostrar identificadores.
- Mostrar la cantidad total de nodos capturados y visibles.
- Ocultar visualmente nodos puramente estructurales.
- Resaltar nodos cuando su geometría pueda determinarse de manera fiable.

Esta vista no debe ser la experiencia inicial del inspector.

## 7. Perfiles de inspección por categoría

Aprovechar las categorías funcionales existentes del catálogo para priorizar propiedades relevantes.

**Action:** rol, etiqueta, foco, habilitación y acciones de activación.

**Selection:** checked, selected, toggled, foco y cambios de estado.

**Inputs:** etiqueta, valor, edición, obligatoriedad, foco, selección de texto y ocultación.

**Communication:** contenido accesible, regiones dinámicas, acciones y actualizaciones.

**Containment:** agrupación, descendientes, expansión, contenido y acciones.

**Navigation:** roles, selección, navegación y orden de recorrido.

**Assets:** etiquetas descriptivas, rol de imagen y exposición semántica.

**Texts:** etiquetas, encabezados, idioma y dirección de lectura.

**Template:** estructura, agrupación, rutas, navegación y orden semántico.

Implementar estos perfiles como mecanismos de priorización de información, no como restricciones de captura.

Considerar también el rol y las propiedades realmente observadas en el nodo. Un componente puede tener comportamientos pertenecientes a diferentes perfiles.

Evitar implementar manualmente un inspector independiente para cada componente.

## 8. Announcement Preview

Incorporar una sección que permita visualizar una estimación del contenido que podría anunciar una tecnología asistiva.

Construir esta representación a partir de las propiedades semánticas disponibles, como:

- label.
- value.
- hint.
- role.
- Estados relevantes.
- Acciones disponibles.
- Información de localización.

Mostrar claramente que se trata de una estimación y no de una transcripción real de VoiceOver o TalkBack.

Evaluar la posibilidad de presentar ejemplos diferenciados por plataforma, siempre que sus limitaciones estén documentadas.

No inventar información que no esté presente en el árbol semántico ni afirmar que un lector anunciará exactamente un contenido que no ha sido comprobado.

Una posible reproducción mediante síntesis de voz puede evaluarse posteriormente como funcionalidad complementaria, diferenciándola de una prueba real con tecnologías asistivas.

## 9. Diferenciación de foco y tecnologías asistivas

Distinguir explícitamente:

- Capacidad de recibir foco de entrada.
- Estado actual del foco de entrada.
- Foco de accesibilidad.
- Selección realizada dentro del inspector.
- Estado de activación de tecnologías asistivas.
- Disponibilidad de acciones semánticas.

No utilizar isFocused como evidencia del foco de VoiceOver o TalkBack.

No asumir que un nodo es detectable por un lector de pantalla únicamente porque existe dentro del árbol semántico.

Cuando una propiedad o evento no pueda observarse de manera fiable, mostrar su estado como no observable o no disponible.

## 10. Integración global y diseño responsivo

Mantener la integración exclusivamente dentro del catálogo.

El inspector debe:

- Activarse una sola vez y permanecer disponible durante la navegación.
- Actualizar su contexto automáticamente.
- Funcionar en páginas que utilicen DetailsView y en páginas independientes.
- Funcionar con Device Preview habilitado y deshabilitado.
- Presentarse lateralmente en pantallas amplias.
- Adaptarse a paneles estrechos mediante pestañas o distribución vertical.
- Permitir minimizarse, cerrarse y redimensionarse cuando exista espacio suficiente.
- Respetar los modos claro y oscuro.
- Preservar las dimensiones del dispositivo simulado.
- Evitar que su propia interfaz contamine los resultados de inspección.

Evitar dividir permanentemente el panel en columnas estrechas que dificulten la lectura.

## 11. Escenario funcional de referencia

Utilizar Action / Buttons como primer escenario para validar la experiencia completa.

Flujo esperado:

1. El usuario abre el catálogo.
2. Activa el inspector.
3. Navega hacia Action.
4. Ingresa en Buttons.
5. El inspector actualiza automáticamente su contexto.
6. El usuario interactúa con un botón primario.
7. El inspector identifica la instancia cuando sea técnicamente viable.
8. Presenta sus propiedades semánticas relevantes.
9. El usuario navega mediante teclado hacia otro botón.
10. El inspector actualiza la selección y el estado de foco observable.
11. El usuario inspecciona un botón deshabilitado.
12. El inspector muestra las diferencias semánticas reales.
13. El usuario inspecciona una variante loading.
14. El inspector refleja sus cambios de estado.
15. El usuario consulta Semantic Properties o Semantic Tree Explorer únicamente si necesita profundizar en el diagnóstico.

Complementar este escenario con BacLink, Checkbox, Switch, InputText, OfficialBanner, Line Detail, Accordion, Modal o BottomSheet y una página de template independiente.

## 12. Confiabilidad de la información

Todas las propiedades presentadas deben proceder de información semántica real o de fuentes de contexto explícitamente identificadas.

Diferenciar:

- Información obtenida del árbol semántico.
- Información obtenida del registro del catálogo.
- Información obtenida de eventos de interacción.
- Información derivada o estimada.
- Información no observable.

No mostrar valores predeterminados como si fueran propiedades realmente capturadas.

No asumir que una propiedad false representa un error de accesibilidad.

No modificar roles, etiquetas, acciones, agrupaciones ni estados de foco de los componentes únicamente para facilitar su inspección.

## 13. Arquitectura y escalabilidad

Revisar la arquitectura actual para contemplar las siguientes responsabilidades:

- Context Awareness.
- Interaction Tracking.
- Semantic Capture.
- Semantic Normalization.
- Component and Node Association.
- Inspection Profiles.
- Announcement Preview.
- Inspector Presentation.

Reutilizar el estado global mediante Riverpod y la infraestructura de captura ya desarrollada cuando sean compatibles con este enfoque.

La solución debe ser escalable al conjunto completo de átomos, moléculas, organismos y templates del Design System, sin requerir modificaciones individuales de todos los componentes productivos.

## 14. Validaciones y criterios de aceptación

La nueva propuesta debe demostrar:

- Captura completa y confiable del árbol semántico.
- Actualización automática del contexto de navegación.
- Identificación fiable de componentes o nodos inspeccionados.
- Seguimiento de interacciones observables.
- Actualización dinámica de propiedades.
- Diferenciación correcta entre los distintos tipos de foco.
- Priorización de propiedades según el tipo de componente.
- Acceso a la información técnica completa.
- Representación clara de limitaciones y estados desconocidos.
- Preservación del comportamiento original del catálogo.
- Ausencia de regresiones semánticas introducidas por el inspector.
- Compatibilidad con las versiones de Flutter utilizadas por el proyecto.
- Funcionamiento en web release y Device Preview.
- Correcta liberación de recursos y ausencia de ciclos de actualización.

Las pruebas automatizadas y la inspección semántica deben complementarse con validaciones reales mediante teclado, VoiceOver y TalkBack.

## 15. Entregable y siguientes pasos

Antes de continuar con la implementación completa:

1. Diagnosticar el comportamiento observado en la primera versión.
2. Identificar qué partes de la arquitectura actual pueden reutilizarse.
3. Evaluar la viabilidad técnica del seguimiento automático de componentes.
4. Proponer el mecanismo de asociación entre instancias visuales y nodos semánticos.
5. Presentar una propuesta visual actualizada del inspector.
6. Definir los perfiles de inspección por categoría.
7. Documentar las limitaciones de foco de accesibilidad y Announcement Preview.
8. Presentar un plan de implementación incremental.
9. Identificar las pruebas necesarias para validar la solución.
10. Distinguir funcionalidades viables para el MVP de aquellas que requieren investigación adicional.

Priorizar una experiencia de uso sencilla y una fuente de información confiable sobre la exposición indiscriminada de propiedades técnicas.

No realizar commits, push ni modificaciones a la API pública o a los componentes productivos del Design System durante esta etapa de revisión.

El resultado esperado es una herramienta que permita validar rápidamente la accesibilidad de cualquier componente del catálogo, acompañando al usuario durante su navegación e interacción normal, sin obligarlo a explorar manualmente el árbol semántico para cada validación.