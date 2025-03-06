h1. Historias de Usuario del Proyecto Gestor de Tickets de TI

h2. HU-01: Registro de Tickets
| ID | HU-01 |
| Rol | Usuario |
| Descripción | Quiero registrar una solicitud de soporte para que el equipo de TI pueda atender mi incidencia. |
| Criterios de Aceptación |
| - El usuario debe completar los campos obligatorios: título, descripción, prioridad y categoría. |
| - La solicitud debe almacenarse en la base de datos con un identificador único. |
| - Se debe generar una notificación para el equipo de soporte. |

h2. HU-02: Notificaciones de Cambio de Estado
| ID | HU-02 |
| Rol | Usuario |
| Descripción | Quiero recibir alertas cuando mi solicitud cambie de estado para estar informado sobre el progreso de mi solicitud. |
| Criterios de Aceptación |
| - Se enviará una notificación cada vez que se actualice el estado de un ticket. |
| - La notificación debe incluir información relevante (ID del ticket, nuevo estado, fecha y responsable del cambio). |
| - El usuario debe poder visualizar todas las notificaciones en su perfil. |

h2. HU-03: Asignación de Tickets
| ID | HU-03 |
| Rol | Administrador |
| Descripción | Quiero asignar tickets a técnicos específicos para garantizar una mejor gestión de los incidentes. |
| Criterios de Aceptación |
| - La asignación puede realizarse manualmente o automáticamente según reglas predefinidas. |
| - El técnico asignado recibirá una notificación. |
| - Los tickets asignados deben aparecer en el panel del técnico correspondiente. |

h2. HU-04: Comunicación dentro de los Tickets
| ID | HU-04 |
| Rol | Usuario |
| Descripción | Quiero agregar comentarios en mis solicitudes para comunicarme con el técnico asignado. |
| Criterios de Aceptación |
| - Los comentarios deben almacenarse con la fecha y hora de publicación. |
| - Los técnicos y usuarios pueden responder en un hilo dentro del ticket. |
| - Se debe notificar a los participantes cuando se agregue un nuevo comentario. |

h2. HU-05: Búsqueda y Filtros de Tickets
| ID | HU-05 |
| Rol | Usuario |
| Descripción | Quiero buscar y filtrar mis solicitudes para encontrar fácilmente un ticket específico. |
| Criterios de Aceptación |
| - Se debe permitir la búsqueda por ID, estado, prioridad y técnico asignado. |
| - Los filtros deben aplicarse en tiempo real. |
| - Los resultados deben mostrarse en una lista ordenada por fecha de creación. |

h2. HU-06: Panel de Métricas para Administradores
| ID | HU-06 |
| Rol | Administrador |
| Descripción | Quiero visualizar métricas de tickets para evaluar el desempeño del equipo de soporte. |
| Criterios de Aceptación |
| - El panel debe mostrar el número de tickets abiertos, en proceso y cerrados. |
| - Se debe incluir un gráfico con tiempos promedio de resolución. |
| - Los datos deben actualizarse en tiempo real. |

h2. HU-07: Seguridad y Accesos
| ID | HU-07 |
| Rol | Usuario |
| Descripción | Quiero iniciar sesión de manera segura para acceder solo a la información correspondiente a mi perfil. |
| Criterios de Aceptación |
| - Se debe implementar autenticación basada en roles. |
| - La contraseña debe cifrarse antes de almacenarse. |
| - Se debe registrar cada intento de inicio de sesión. |