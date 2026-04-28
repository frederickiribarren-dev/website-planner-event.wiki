# Base de Datos Planner Event

Este documento describe la estructura de la base de datos para la aplicación Planner Event, un sistema para gestionar eventos de baby showers y similares.

## Diagrama ER (Entidad-Relación)

### Visualización de tablas, relaciones y cardinalidades

```
usuarios (1) -- (N) eventos
usuarios (1) -- (1) configuracion_usuario
usuarios (1) -- (N) imagenables
eventos (1) -- (N) invitados
eventos (1) -- (N) regalos
eventos (1) -- (N) auditoria_eventos
eventos (1) -- (N) imagenables
invitados (1) -- (N) regalos_reservas
regalos (1) -- (N) regalos_reservas
regalos (1) -- (N) regalos_historial_cambios
regalos (1) -- (N) imagenables
categorias_regalos (1) -- (N) regalos
imagenables (1) -- (N) imagenes
```

- **usuarios**: Entidad central que representa a los usuarios del sistema.
- **eventos**: Eventos creados por usuarios.
- **invitados**: Personas invitadas a un evento.
- **regalos**: Regalos sugeridos para un evento.
- **categorias_regalos**: Categorías para clasificar regalos.
- **configuracion_usuario**: Configuración personal por usuario.
- **auditoria_eventos**: Registro de cambios en eventos, invitados y regalos.
- **regalos_historial_cambios**: Historial de modificaciones en regalos.
- **regalos_reservas**: Reservas de regalos por invitados.
- **imagenables**: Entidad polimórfica para asociar imágenes a usuarios, eventos o regalos.
- **imagenes**: Almacena las imágenes asociadas a través de imagenables.

Cardinalidades principales:
- Un usuario puede tener múltiples eventos (1:N).
- Un usuario tiene una configuración (1:1).
- Un evento pertenece a un usuario (N:1).
- Un evento puede tener múltiples invitados y regalos (1:N).
- Un invitado puede reservar múltiples regalos (1:N), un regalo puede ser reservado por múltiples invitados (1:N).
- Un regalo pertenece a un evento y opcionalmente a una categoría (N:1).
- Las imágenes se asocian polimórficamente a usuarios, eventos o regalos a través de imagenables (1:N).

## Descripción de tablas y campos

### usuarios
**Propósito**: Almacena información de los usuarios registrados en el sistema.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| nombre | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | NOT NULL UNIQUE |
| password_hash | VARCHAR(255) | NOT NULL |
| telefono | VARCHAR(20) | NULL |
| estado | ENUM('Activo', 'Suspendido', 'Eliminado') | NULL DEFAULT 'Activo' |
| imagen_portada_url | VARCHAR(500) | NULL |
| ultimo_login | DATETIME | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
| deleted_at | TIMESTAMP | NULL |

### categorias_regalos
**Propósito**: Categorías para clasificar los regalos.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| nombre | VARCHAR(100) | NOT NULL UNIQUE |
| icono_url | VARCHAR(255) | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

### eventos
**Propósito**: Eventos creados por usuarios.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| usuario_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES usuarios(id) ON DELETE CASCADE |
| slug | VARCHAR(100) | NOT NULL UNIQUE |
| nombre_bebe | VARCHAR(100) | NULL |
| genero_bebe | ENUM('Niño', 'Niña', 'Sorpresa', 'Múltiple') | NOT NULL |
| fecha_evento | DATETIME | NOT NULL |
| ubicacion_nombre | VARCHAR(255) | NULL |
| lat | DOUBLE | NULL |
| lng | DOUBLE | NULL |
| mensaje_invitacion | LONGTEXT | NULL |
| color_tema | VARCHAR(7) | NULL DEFAULT '#60A5FA' |
| estado | ENUM('Borrador', 'Publicado', 'Finalizado', 'Cancelado') | NULL DEFAULT 'Borrador' |
| imagen_portada_url | VARCHAR(500) | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
| deleted_at | TIMESTAMP | NULL |

### configuracion_usuario
**Propósito**: Configuración personal por usuario.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| usuario_id | BINARY(16) | PRIMARY KEY, FOREIGN KEY REFERENCES usuarios(id) ON DELETE CASCADE |
| notificaciones_push | BOOLEAN | NULL DEFAULT 1 |
| notificaciones_email | BOOLEAN | NULL DEFAULT 1 |
| idioma | CHAR(5) | NULL DEFAULT 'es-CL' |
| timezone | VARCHAR(50) | NULL DEFAULT 'America/Santiago' |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

### invitados
**Propósito**: Personas invitadas a un evento.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| evento_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES eventos(id) ON DELETE CASCADE |
| nombre | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | NULL |
| telefono | VARCHAR(20) | NULL |
| token_acceso | VARCHAR(64) | NULL UNIQUE |
| estado_invitacion | ENUM('Pendiente', 'Enviado', 'Leído', 'Error') | NULL DEFAULT 'Pendiente' |
| estado_asistencia | ENUM('Sin responder', 'Confirmado', 'Rechazado') | NULL DEFAULT 'Sin responder' |
| cantidad_adultos | INT | NULL DEFAULT 1 |
| cantidad_ninos | INT | NULL DEFAULT 0 |
| alergias_notas | LONGTEXT | NULL |
| fecha_confirmacion | DATETIME | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
| deleted_at | TIMESTAMP | NULL |

### regalos
**Propósito**: Regalos sugeridos para un evento.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| evento_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES eventos(id) ON DELETE CASCADE |
| categoria_id | BINARY(16) | NULL, FOREIGN KEY REFERENCES categorias_regalos(id) ON DELETE SET NULL |
| nombre_regalo | VARCHAR(200) | NOT NULL |
| descripcion | LONGTEXT | NULL |
| prioridad | ENUM('Baja', 'Media', 'Alta', 'Urgente') | NULL DEFAULT 'Media' |
| link_referencia | VARCHAR(500) | NULL |
| precio_estimado | DECIMAL(12,2) | NULL |
| cantidad_solicitada | INT | NULL DEFAULT 1 |
| cantidad_completada | INT | NULL DEFAULT 0 |
| estado | ENUM('Disponible', 'Reservado_Parcial', 'Completado') | NULL DEFAULT 'Disponible' |
| imagen_portada_url | VARCHAR(500) | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
| deleted_at | TIMESTAMP | NULL |

### auditoria_eventos
**Propósito**: Registro de cambios en eventos, invitados y regalos.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT |
| evento_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES eventos(id) ON DELETE CASCADE |
| entidad_tipo | ENUM('EVENTO', 'INVITADO', 'REGALO', 'RESERVA') | NULL |
| entidad_id | BINARY(16) | NOT NULL |
| accion | ENUM('CREAR', 'ACTUALIZAR', 'ELIMINAR', 'CONFIRMACION') | NULL |
| detalle_cambio | JSON | NULL |
| usuario_operador | BINARY(16) | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |

### regalos_historial_cambios
**Propósito**: Historial de modificaciones en regalos.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BIGINT | PRIMARY KEY AUTO_INCREMENT |
| regalo_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES regalos(id) ON DELETE CASCADE |
| campo_modificado | VARCHAR(100) | NULL |
| valor_anterior | LONGTEXT | NULL |
| valor_nuevo | LONGTEXT | NULL |
| fecha_cambio | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |

### regalos_reservas
**Propósito**: Reservas de regalos por invitados.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| regalo_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES regalos(id) ON DELETE CASCADE |
| invitado_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES invitados(id) ON DELETE CASCADE |
| cantidad_reservada | INT | NULL DEFAULT 1 |
| comprobante_url | VARCHAR(500) | NULL |
| fecha_reserva | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

### imagenables
**Propósito**: Entidad polimórfica para asociar imágenes a usuarios, eventos o regalos.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| usuario_id | BINARY(16) | NULL, FOREIGN KEY REFERENCES usuarios(id) ON DELETE CASCADE |
| evento_id | BINARY(16) | NULL, FOREIGN KEY REFERENCES eventos(id) ON DELETE CASCADE |
| regalo_id | BINARY(16) | NULL, FOREIGN KEY REFERENCES regalos(id) ON DELETE CASCADE |
| descripcion | VARCHAR(255) | NULL |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

### imagenes
**Propósito**: Almacena las imágenes asociadas.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID(), 1)) |
| imagenable_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES imagenables(id) ON DELETE CASCADE |
| url | VARCHAR(500) | NOT NULL |
| nombre_archivo | VARCHAR(255) | NULL |
| alt_text | VARCHAR(255) | NULL |
| tipo | VARCHAR(50) | NULL |
| orden | INT | NULL DEFAULT 0 |
| metadata | JSON | NULL |
| is_primary | BOOLEAN | NULL DEFAULT 0 |
| created_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
- **Claves foráneas**: Nombre de la tabla referenciada seguido de `_id` (ej: usuario_id).
- **Índices**: Se crean automáticamente en PRIMARY KEY y FOREIGN KEY. Ver OPTIMIZACION.md para índices adicionales.
- **ENUMs**: Valores en español, capitalizados.
- **UUIDs**: Se almacenan como BINARY(16) internamente, se convierten con UUID_TO_BIN() al insertar/buscar y BIN_TO_UUID() al mostrar.

## Migraciones y versiones

Los cambios en la base de datos se gestionan mediante scripts SQL versionados. Se recomienda usar una herramienta como Flyway o Liquibase para manejar migraciones.

- **Estructura de migraciones**: Archivos nombrados como `V1__Initial_schema.sql`, `V2__Add_new_table.sql`, etc.
- **Proceso**: 
  1. Crear un nuevo script de migración para cada cambio.
  2. Ejecutar las migraciones en orden ascendente.
  3. Mantener un historial de versiones para rollback si es necesario.
- **Entorno**: En desarrollo, aplicar migraciones automáticamente; en producción, revisar y aplicar manualmente.

Para visualizar el diagrama ER, se puede usar herramientas como MySQL Workbench o draw.io basándose en esta descripción.