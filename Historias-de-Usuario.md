h1. Historias de Usuario del Proyecto Gestor de Tickets de TI

h2. HU-01: Registro de Tickets
Como usuario
Quiero registrar una solicitud de soporte
Para que el equipo de TI pueda atender mi incidencia

h3. Criterios de Aceptación:

El usuario debe completar los campos obligatorios: título, descripción, prioridad y categoría.

La solicitud debe almacenarse en la base de datos con un identificador único.

Se debe generar una notificación para el equipo de soporte.

h2. HU-02: Notificaciones de Cambio de Estado
Como usuario
Quiero recibir alertas cuando mi solicitud cambie de estado
Para estar informado sobre el progreso de mi solicitud

h3. Criterios de Aceptación:

Se enviará una notificación cada vez que se actualice el estado de un ticket.

La notificación debe incluir información relevante (ID del ticket, nuevo estado, fecha y responsable del cambio).

El usuario debe poder visualizar todas las notificaciones en su perfil.

h2. HU-03: Asignación de Tickets
Como administrador
Quiero asignar tickets a técnicos específicos
Para garantizar una mejor gestión de los incidentes

h3. Criterios de Aceptación:

La asignación puede realizarse manualmente o automáticamente según reglas predefinidas.

El técnico asignado recibirá una notificación.

Los tickets asignados deben aparecer en el panel del técnico correspondiente.

h2. HU-04: Comunicación dentro de los Tickets
Como usuario
Quiero agregar comentarios en mis solicitudes
Para comunicarme con el técnico asignado

h3. Criterios de Aceptación:

Los comentarios deben almacenarse con la fecha y hora de publicación.

Los técnicos y usuarios pueden responder en un hilo dentro del ticket.

Se debe notificar a los participantes cuando se agregue un nuevo comentario.

h2. HU-05: Búsqueda y Filtros de Tickets
Como usuario
Quiero buscar y filtrar mis solicitudes
Para encontrar fácilmente un ticket específico

h3. Criterios de Aceptación:

Se debe permitir la búsqueda por ID, estado, prioridad y técnico asignado.

Los filtros deben aplicarse en tiempo real.

Los resultados deben mostrarse en una lista ordenada por fecha de creación.

h2. HU-06: Panel de Métricas para Administradores
Como administrador
Quiero visualizar métricas de tickets
Para evaluar el desempeño del equipo de soporte

h3. Criterios de Aceptación:

El panel debe mostrar el número de tickets abiertos, en proceso y cerrados.

Se debe incluir un gráfico con tiempos promedio de resolución.

Los datos deben actualizarse en tiempo real.

h2. HU-07: Seguridad y Accesos
Como usuario
Quiero iniciar sesión de manera segura
Para acceder solo a la información correspondiente a mi perfil

h3. Criterios de Aceptación:

Se debe implementar autenticación basada en roles.

La contraseña debe cifrarse antes de almacenarse.

Se debe registrar cada intento de inicio de sesión.