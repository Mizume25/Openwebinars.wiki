## Gestoria Inteligente [Act1](https://gnivicelaportafolio.rf.gd/Avanzadas/Gestoria/InstitutoWeb.html)

#### Modularización del Código (Patrón ESM) La novedad más importante es la división del programa en archivos independientes mediante Módulos de JavaScript (ES Modules). Esto permite aplicar el Principio de Responsabilidad Única (SRP):
api.js (Capa de Datos): Se encarga exclusivamente de la comunicación externa (Fetch API) y la conversión de datos JSON.

* service.js (Capa de Lógica/Negocio): Contiene las funciones "puras" de filtrado, ordenación, cálculos de promedios y procesamiento de datos. No toca el DOM, solo procesa información.

* ui.js (Capa de Interfaz): Es el único módulo que manipula el DOM, gestiona los estilos y genera el HTML dinámico.

* main.js (Orquestador): El punto de entrada que importa los otros módulos y coordina los eventos del usuario con la lógica del servicio.

* Gestión Avanzada del DOM y Vistas Dinámicas A diferencia de proyectos anteriores, aquí el DOM es totalmente maleable:
Reconfiguración de Cabeceras: El script es capaz de añadir, eliminar o renombrar columnas de la tabla (ID, Nota, Fecha) en tiempo real dependiendo de la vista seleccionada (Optativas vs. Todos).

* Manipulación de Selects: La función selectUpdate reconstruye dinámicamente las opciones de un menú desplegable para que los filtros siempre coincidan con la vista actual.

* Uso de map() y join(): Para el renderizado de tablas, se optimiza el rendimiento generando una gran cadena de texto antes de una única inserción en el DOM.

Lógica de Negocio Compleja El proyecto incluye algoritmos de procesamiento de datos más sofisticados:

1. Cálculo de Promedios Dinámicos: La función mediaStudent itera sobre notas de materias fijas y optativas para generar una propiedad de "media" sobre la marcha.

2. Mapeo de Datos (Data Mapping): Uso de objetos de mapeo (ej. "1": "Primero") para traducir valores de formularios a llaves del objeto JSON, evitando el uso excesivo de if-else.

3. Validaciones de Integridad: Se implementan cálculos para encontrar el último ID disponible (Math.max) y asegurar que los nuevos alumnos no dupliquen identificadores.

#### CRUD Funcional (Create & Update) Beta Se ha pasado de una página de solo lectura a una aplicación interactiva con formularios:
1. Creación: Formulario inyectado dinámicamente que procesa FormData para añadir nuevos objetos al estado de la aplicación.

2. Edición con Contexto: Implementación de un flujo de edición donde, al hacer clic en una fila, se capturan los datos de ese alumno específico y se precargan en un formulario de edición (llenarFormularioEdicion).

3. Filtrado Multidimensional y Sincronización Filtrado por Optativas: Un sistema que busca dentro de arrays anidados (p.optativas.some) para encontrar alumnos inscritos en materias específicas.
Ordenación Cronológica: Uso de comparadores de fechas (new Date(b) - new Date(a)) para organizar los registros por antigüedad o fecha de matrícula.

4. Decoración de UI: Gestión de estados activos en la navegación para que el usuario siempre sepa qué filtro o sección está visualizando.

* Robustez y Manejo de Errores Async/Await Exhaustivo: Todas las operaciones de carga y renderizado son asíncronas, asegurando que la interfaz no se bloquee mientras se procesan los datos.
* Try/Catch en Cascada: Control de errores tanto en la petición de red como en la inicialización de la lógica principal para evitar que la aplicación falle silenciosamente.