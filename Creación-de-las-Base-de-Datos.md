# Base de Datos Planner Events

Este documento describe la estructura de la base de datos para el sitio web [nombre de la pagina], un sistema para gestionar eventos de baby showers y similares.

## Diagrama ER (Entidad-Relación)

### Visualización de tablas, relaciones y cardinalidades

```
usuarios (1) -- (N) eventos
eventos (1) -- (N) invitados
eventos (1) -- (N) regalos
invitados (1) -- (0..1) regalos (reservado_por_invitado_id)
usuarios (1) -- (1) configuracion_usuario
```

- **usuarios**: Entidad central que representa a los usuarios del sistema.
- **eventos**: Eventos creados por usuarios, relacionados 1:N con usuarios.
- **invitados**: Personas invitadas a un evento, relacionados 1:N con eventos.
- **regalos**: Regalos sugeridos o externos para un evento, relacionados 1:N con eventos y opcionalmente con invitados para reservas.
- **configuracion_usuario**: Configuración personal por usuario, relacionado 1:1 con usuarios.

Cardinalidades:
- Un usuario puede tener múltiples eventos (1:N).
- Un evento pertenece a un usuario (N:1).
- Un evento puede tener múltiples invitados (1:N).
- Un invitado pertenece a un evento (N:1).
- Un evento puede tener múltiples regalos (1:N).
- Un regalo pertenece a un evento (N:1).
- Un regalo puede ser reservado por un invitado (0:1), un invitado puede reservar múltiples regalos (1:N).
- Un usuario tiene una configuración (1:1).

## Descripción de tablas y campos

### usuarios
**Propósito**: Almacena información de los usuarios registrados en el sistema.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID())) |
| nombre | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | UNIQUE NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| telefono | VARCHAR(20) | |
| fecha_registro | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

### eventos
**Propósito**: Representa los eventos creados por los usuarios, como baby showers.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID())) |
| usuario_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES usuarios(id) ON DELETE CASCADE |
| nombre_bebe | VARCHAR(100) | |
| genero_bebe | ENUM('Niño', 'Niña', 'Sorpresa') | NOT NULL |
| fecha_evento | DATE | NOT NULL |
| hora_evento | TIME | NOT NULL |
| ubicacion | VARCHAR(500) | |
| mensaje_invitacion | VARCHAR(1000) | |
| color_tema | ENUM('Azul', 'Rosa', 'Verde', 'Amarillo', 'Morado', 'Naranja', 'Gris', 'Blanco') | |
| estado | ENUM('Borrador', 'Activo', 'Finalizado') | DEFAULT 'Borrador' |

### invitados
**Propósito**: Lista de invitados para cada evento.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID())) |
| evento_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES eventos(id) ON DELETE CASCADE |
| nombre | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | |
| telefono | VARCHAR(20) | |
| estado_invitacion | ENUM('Pendiente', 'Enviado', 'Error') | DEFAULT 'Pendiente' |
| estado_asistencia | ENUM('Sin responder', 'Confirmado', 'Rechazado') | DEFAULT 'Sin responder' |
| cantidad_asistentes | INT | DEFAULT 1 |

### regalos
**Propósito**: Regalos sugeridos o externos para los eventos, con posibilidad de reserva por invitados.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| id | BINARY(16) | PRIMARY KEY, DEFAULT (UUID_TO_BIN(UUID())) |
| evento_id | BINARY(16) | NOT NULL, FOREIGN KEY REFERENCES eventos(id) ON DELETE CASCADE |
| nombre_regalo | VARCHAR(200) | NOT NULL |
| descripcion | TEXT | |
| link_referencia | VARCHAR(500) | |
| reservado_por_invitado_id | BINARY(16) | FOREIGN KEY REFERENCES invitados(id) ON DELETE SET NULL |
| tipo_regalo | ENUM('Sugerido', 'Externo') | DEFAULT 'Sugerido' |

### configuracion_usuario
**Propósito**: Configuraciones personales de cada usuario.

| Columna | Tipo de dato | Restricciones |
|---------|--------------|---------------|
| usuario_id | BINARY(16) | PRIMARY KEY, FOREIGN KEY REFERENCES usuarios(id) ON DELETE CASCADE |
| notificaciones_email | TINYINT(1) | DEFAULT 1 |
| idioma | CHAR(2) | DEFAULT 'es' |

## Relaciones clave

Las foreign keys conectan las entidades de la siguiente manera:

- **eventos.usuario_id** -> **usuarios.id**: Cada evento pertenece a un usuario. Si se elimina un usuario, se eliminan en cascada todos sus eventos.
- **invitados.evento_id** -> **eventos.id**: Cada invitado pertenece a un evento. Si se elimina un evento, se eliminan en cascada todos sus invitados.
- **regalos.evento_id** -> **eventos.id**: Cada regalo pertenece a un evento. Si se elimina un evento, se eliminan en cascada todos sus regalos.
- **regalos.reservado_por_invitado_id** -> **invitados.id**: Un regalo puede ser reservado por un invitado. Si se elimina un invitado, la reserva se establece en NULL.
- **configuracion_usuario.usuario_id** -> **usuarios.id**: Cada configuración pertenece a un usuario. Si se elimina un usuario, se elimina su configuración.

Estas relaciones mantienen la integridad referencial y permiten consultas eficientes entre entidades relacionadas.

## Reglas de negocio

### Validaciones
- Los emails en `usuarios` y `invitados` deben ser únicos donde se especifica.
- Los ENUMs restringen los valores permitidos para géneros, estados, etc.
- Campos obligatorios: nombre, email, password_hash en usuarios; usuario_id, genero_bebe, fecha_evento, hora_evento en eventos; evento_id, nombre en invitados; evento_id, nombre_regalo en regalos.

### Triggers y procedimientos almacenados
No se han definido triggers ni procedimientos almacenados en el esquema actual. Se pueden agregar en el futuro para automatizar procesos como:
- Actualizar estados automáticamente.
- Enviar notificaciones al cambiar estados de invitaciones.

## Ejemplos de consultas

### Obtener todos los eventos de un usuario
```sql
-- Si tienes el UUID como string: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890'
SELECT BIN_TO_UUID(id) as id, nombre_bebe, fecha_evento, estado 
FROM eventos 
WHERE usuario_id = UUID_TO_BIN('a1b2c3d4-e5f6-7890-abcd-ef1234567890');
```

### Listar invitados confirmados de un evento
```sql
-- Obtener invitados que confirmaron asistencia
SELECT BIN_TO_UUID(id) as id, nombre, email, cantidad_asistentes
FROM invitados 
WHERE evento_id = UUID_TO_BIN('b2c3d4e5-f6a7-8901-bcde-f12345678901')
AND estado_asistencia = 'Confirmado';
```

### Regalos disponibles para reserva en un evento
```sql
-- Mostrar regalos aún no reservados
SELECT BIN_TO_UUID(id) as id, nombre_regalo, descripcion, link_referencia
FROM regalos 
WHERE evento_id = UUID_TO_BIN('c3d4e5f6-a7b8-9012-cdef-1234567890ab')
AND reservado_por_invitado_id IS NULL
ORDER BY nombre_regalo;
```

### Reservar un regalo por un invitado
```sql
-- Un invitado reserva un regalo
UPDATE regalos 
SET reservado_por_invitado_id = UUID_TO_BIN('d4e5f6a7-b8c9-0123-def0-123456789012')
WHERE id = UUID_TO_BIN('e5f6a7b8-c9d0-1234-ef01-23456789012a')
AND evento_id = UUID_TO_BIN('c3d4e5f6-a7b8-9012-cdef-1234567890ab');
```

### Crear un nuevo evento
```sql
-- Insertar evento (el id se genera automáticamente en BINARY(16))
INSERT INTO eventos (usuario_id, nombre_bebe, genero_bebe, fecha_evento, hora_evento, color_tema) 
VALUES (
    UUID_TO_BIN('a1b2c3d4-e5f6-7890-abcd-ef1234567890'),
    'Lucía',
    'Niña',
    '2025-06-15',
    '14:30:00',
    'Rosa'
);

-- Obtener el ID generado
SELECT BIN_TO_UUID(id) as evento_id FROM eventos ORDER BY fecha_registro DESC LIMIT 1;
```

### Obtener configuración de un usuario
```sql
-- Ver preferencias de notificaciones e idioma
SELECT u.nombre, u.email, c.notificaciones_email, c.idioma
FROM usuarios u
JOIN configuracion_usuario c ON u.id = c.usuario_id
WHERE u.id = UUID_TO_BIN('a1b2c3d4-e5f6-7890-abcd-ef1234567890');
```

### Contar invitados por estado para un evento
```sql
-- Resumen de asistencia
SELECT 
    estado_asistencia,
    COUNT(*) as total,
    SUM(cantidad_asistentes) as personas_totales
FROM invitados
WHERE evento_id = UUID_TO_BIN('c3d4e5f6-a7b8-9012-cdef-1234567890ab')
GROUP BY estado_asistencia;
```

### Buscar un usuario por email
```sql
-- Obtener UUID del usuario por email
SELECT BIN_TO_UUID(id) as usuario_id, nombre, email, fecha_registro
FROM usuarios
WHERE email = 'juan@example.com';
```

### Actualizar estado de invitación
```sql
-- Marcar invitación como enviada
UPDATE invitados
SET estado_invitacion = 'Enviado'
WHERE evento_id = UUID_TO_BIN('c3d4e5f6-a7b8-9012-cdef-1234567890ab')
AND estado_invitacion = 'Pendiente';
```

## Convenciones de nombres

- **Tablas**: Nombres en español, en minúsculas, plurales (ej: usuarios, eventos).
- **Columnas**: Nombres en español, en snake_case (ej: usuario_id, fecha_registro).
- **Claves primarias**: Siempre `id` de tipo BINARY(16) con DEFAULT (UUID_TO_BIN(UUID())).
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