## Modelo Conceptual

El modelo conceptual de nuestro *Gestor de Tickets de TI* representa la estructura y relaciones fundamentales dentro del sistema. Este modelo proporciona una visión clara de cómo se organizan los datos y cómo interactúan los distintos componentes para garantizar una gestión eficiente de incidentes y solicitudes de soporte.

### Entidades Principales

|_. Entidad       |_. Atributos Clave                                        |_. Descripción                                             |_. Relaciones |
| Usuario        | id_usuario, nombre, correo, contraseña, rol                | Representa a los usuarios del sistema, como técnicos y clientes. | - Ticket: Relacionado a través de @id_usuario@ |
| Ticket         | id_ticket, titulo, descripcion, fecha_creacion, estado, prioridad, id_usuario, id_categoria | Representa una incidencia o solicitud de soporte. | - Usuario: Relacionado a través de @id_usuario@ <br> - Categoría: Relacionado a través de @id_categoria@ <br> - Comentario: Relacionado a través de @id_ticket@ <br> - Historial: Relacionado a través de @id_ticket@ |
| Categoría      | id_categoria, nombre                                       | Define el tipo de ticket (ej. Software, Hardware, Red, Seguridad). | - Ticket: Relacionado a través de @id_categoria@ |
| Comentario     | id_comentario, id_ticket, id_usuario, contenido, fecha     | Permite el seguimiento y actualización de tickets mediante mensajes. | - Ticket: Relacionado a través de @id_ticket@ <br> - Usuario: Relacionado a través de @id_usuario@ |
| Historial      | id_historial, id_ticket, id_usuario, estado_anterior, estado_nuevo, fecha_cambio | Registra los cambios en los tickets para auditoría y seguimiento. | - Ticket: Relacionado a través de @id_ticket@ <br> - Usuario: Relacionado a través de @id_usuario@ |
| Notificación   | id_notificacion, id_usuario, tipo, mensaje, fecha_envio    | Envío de alertas sobre actualizaciones de tickets. | - Usuario: Relacionado a través de @id_usuario@ |

