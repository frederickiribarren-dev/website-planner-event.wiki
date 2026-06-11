# Base de Datos — Planner Event (Actualizado)

Este documento describe la estructura completa de la base de datos para la aplicación **Planner Event**, reflejando el esquema real actual (`database/schema.sql`).

---

## Diagrama ER (Entidad-Relación)

```
usuarios (1) ──────────── (N) eventos
usuarios (1) ──────────── (1) configuracion_usuario
usuarios (1) ──────────── (N) imagenables
eventos  (1) ──────────── (N) listas_invitados
eventos  (1) ──────────── (N) invitados
eventos  (1) ──────────── (N) regalos
eventos  (1) ──────────── (N) auditoria_eventos
eventos  (1) ──────────── (N) imagenables
listas_invitados (1) ──── (N) invitados
invitados(1) ──────────── (N) regalos_reservas
regalos  (1) ──────────── (N) regalos_reservas
regalos  (1) ──────────── (N) regalos_historial_cambios
regalos  (1) ──────────── (N) imagenables
categorias_regalos (1) ── (N) regalos
imagenables (1) ───────── (N) imagenes
```

---

## Cardinalidades Principales

| Relación | Tipo |
|---|---|
| Un usuario puede tener múltiples eventos | 1:N |
| Un usuario tiene una configuración | 1:1 |
| Un evento pertenece a un usuario | N:1 |
| Un evento tiene listas de invitados | 1:N |
| Un evento puede tener múltiples invitados y regalos | 1:N |
| Una lista de invitados agrupa a múltiples invitados | 1:N |
| Un invitado puede reservar múltiples regalos | 1:N |
| Un regalo puede ser reservado por múltiples invitados | 1:N |
| Un regalo pertenece a un evento y opcionalmente a una categoría | N:1 |
| Las imágenes se asocian polimórficamente a usuarios, eventos o regalos via `imagenables` | 1:N |

---

## Descripción de Tablas

> [!IMPORTANT]  
> A diferencia del diseño inicial, todos los IDs (PK) y llaves foráneas (FK) utilizan el tipo `BIGINT UNSIGNED AUTO_INCREMENT` de MySQL, en lugar de UUIDs (`BINARY(16)`), mejorando el rendimiento nativo con Laravel.

### `usuarios`
Entidad central del sistema. Almacena la información de los usuarios registrados.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `nombre` | `VARCHAR(100)` | Nombre completo |
| `email` | `VARCHAR(255)` | Correo único |
| `password_hash` | `VARCHAR(255)` | Contraseña hasheada |
| `telefono` | `VARCHAR(20)` | Teléfono (opcional) |
| `estado` | `ENUM` | `Activo`, `Suspendido`, `Eliminado` (default `Activo`) |
| `imagen_portada_url` | `VARCHAR(500)` | URL imagen de perfil |
| `ultimo_login` | `DATETIME` | Último acceso |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |
| `deleted_at` | `TIMESTAMP` | Soft delete |

---

### `categorias_regalos`
Categorías predefinidas para clasificar los regalos.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `nombre` | `ENUM` | `Ropa`, `Utensilios`, `Accesorios`, `Grupal` (único) |
| `icono_url` | `VARCHAR(255)` | URL del ícono (opcional) |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |

---

### `eventos`
Eventos creados por los usuarios (baby showers, etc.).

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `usuario_id` | `BIGINT UNSIGNED` | FK → `usuarios.id` |
| `slug` | `VARCHAR(100)` | URL amigable (único) |
| `nombre_bebe` | `VARCHAR(100)` | Nombre del bebé (opcional) |
| `genero_bebe` | `ENUM` | `Niño`, `Niña`, `Sorpresa`, `Múltiple` |
| `fecha_evento` | `DATETIME` | Fecha del evento |
| `ubicacion_nombre` | `VARCHAR(255)` | Nombre del lugar |
| `mensaje_invitacion` | `LONGTEXT` | Texto de la invitación |
| `color_tema` | `VARCHAR(7)` | Color HEX del tema (default `#60A5FA`) |
| `estado` | `ENUM` | `Borrador`, `Publicado`, `Finalizado`, `Cancelado` |
| `imagen_portada_url` | `VARCHAR(500)` | URL imagen de portada |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |
| `deleted_at` | `TIMESTAMP` | Soft delete |

---

### `configuracion_usuario`
Configuración personal por usuario (relación 1:1 con `usuarios`).

| Campo | Tipo | Descripción |
|---|---|---|
| `usuario_id` | `BIGINT UNSIGNED` | FK → `usuarios.id` (PK) |
| `notificaciones_push` | `BOOLEAN` | Activa/desactiva push (default `1`) |
| `notificaciones_email` | `BOOLEAN` | Activa/desactiva email (default `1`) |
| `idioma` | `CHAR(5)` | Código de idioma (default `es-CL`) |
| `timezone` | `VARCHAR(50)` | Zona horaria (default `America/Santiago`) |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |

---

### `listas_invitados`
Listas personalizadas para agrupar invitados (ej: "Familia", "Amigos del Trabajo").

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `evento_id` | `BIGINT UNSIGNED` | FK → `eventos.id` |
| `nombre` | `VARCHAR(150)` | Nombre de la lista |
| `categoria` | `TEXT` | Detalles adicionales / categoría |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |
| `deleted_at` | `TIMESTAMP` | Soft delete |

---

### `invitados`
Personas invitadas a un evento, asignables opcionalmente a una lista.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `evento_id` | `BIGINT UNSIGNED` | FK → `eventos.id` |
| `lista_invitado_id`| `BIGINT UNSIGNED`| FK → `listas_invitados.id` (opcional) |
| `nombre` | `VARCHAR(100)` | Nombre del invitado |
| `email` | `VARCHAR(255)` | Correo (opcional) |
| `telefono` | `VARCHAR(20)` | Teléfono (opcional) |
| `token_acceso` | `VARCHAR(64)` | Token único para acceso sin login (único) |
| `estado_invitacion` | `ENUM` | `Pendiente`, `Enviado`, `Leído`, `Error` |
| `estado_asistencia` | `ENUM` | `Sin responder`, `Confirmado`, `Rechazado` |
| `cantidad_adultos` | `INT` | Adultos que asistirán (default `1`) |
| `cantidad_ninos` | `INT` | Niños que asistirán (default `0`) |
| `alergias_notas` | `LONGTEXT` | Notas o alergias |
| `fecha_confirmacion` | `DATETIME` | Cuándo confirmó |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |
| `deleted_at` | `TIMESTAMP` | Soft delete |

---

### `regalos`
Regalos sugeridos para un evento.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `evento_id` | `BIGINT UNSIGNED` | FK → `eventos.id` |
| `categoria_id` | `BIGINT UNSIGNED` | FK → `categorias_regalos.id` (opcional) |
| `nombre_regalo` | `VARCHAR(200)` | Nombre del regalo |
| `descripcion` | `LONGTEXT` | Descripción detallada |
| `prioridad` | `ENUM` | `Baja`, `Media`, `Alta`, `Urgente` (default `Media`) |
| `link_referencia` | `VARCHAR(500)` | Enlace de referencia |
| `precio_estimado` | `DECIMAL(12,2)` | Precio estimado |
| `cantidad_solicitada` | `INT` | Cantidad necesaria (default `1`) |
| `cantidad_completada` | `INT` | Cantidad ya reservada (default `0`) |
| `estado` | `ENUM` | `Disponible`, `Reservado_Parcial`, `Completado` |
| `imagen_portada_url` | `VARCHAR(500)` | URL imagen del regalo |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |
| `deleted_at` | `TIMESTAMP` | Soft delete |

---

### `auditoria_eventos`
Registro de cambios realizados en eventos, invitados y regalos.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK autoincremental |
| `evento_id` | `BIGINT UNSIGNED` | FK → `eventos.id` |
| `entidad_tipo` | `ENUM` | `EVENTO`, `INVITADO`, `REGALO`, `RESERVA` |
| `entidad_id` | `BIGINT UNSIGNED` | ID del objeto modificado |
| `accion` | `ENUM` | `CREAR`, `ACTUALIZAR`, `ELIMINAR`, `CONFIRMACION` |
| `detalle_cambio` | `JSON` | Detalle del cambio en formato JSON |
| `usuario_operador` | `BIGINT UNSIGNED` | ID del usuario que realizó la acción |
| `created_at` | `TIMESTAMP` | Fecha del registro |

---

### `regalos_historial_cambios`
Historial de modificaciones en regalos específicos.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK autoincremental |
| `regalo_id` | `BIGINT UNSIGNED` | FK → `regalos.id` |
| `campo_modificado` | `VARCHAR(100)` | Nombre del campo cambiado |
| `valor_anterior` | `LONGTEXT` | Valor antes del cambio |
| `valor_nuevo` | `LONGTEXT` | Valor después del cambio |
| `fecha_cambio` | `TIMESTAMP` | Fecha del cambio |

---

### `regalos_reservas`
Reservas de regalos realizadas por los invitados.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `regalo_id` | `BIGINT UNSIGNED` | FK → `regalos.id` |
| `invitado_id` | `BIGINT UNSIGNED` | FK → `invitados.id` |
| `cantidad_reservada` | `INT` | Cantidad reservada (default `1`) |
| `comprobante_url` | `VARCHAR(500)` | URL del comprobante de compra |
| `fecha_reserva` | `TIMESTAMP` | Fecha de la reserva |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |

> ⚠️ La combinación `(regalo_id, invitado_id)` es única: un invitado no puede reservar el mismo regalo dos veces.

---

### `imagenables`
Entidad polimórfica que asocia imágenes a usuarios, eventos o regalos de forma flexible.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `usuario_id` | `BIGINT UNSIGNED` | FK → `usuarios.id` (opcional) |
| `evento_id` | `BIGINT UNSIGNED` | FK → `eventos.id` (opcional) |
| `regalo_id` | `BIGINT UNSIGNED` | FK → `regalos.id` (opcional) |
| `descripcion` | `VARCHAR(255)` | Descripción del grupo de imágenes |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |

> Solo uno de los tres campos FK (`usuario_id`, `evento_id`, `regalo_id`) debe estar activo a la vez.

---

### `imagenes`
Almacena las imágenes individuales asociadas a través de `imagenables`.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `BIGINT UNSIGNED` | Identificador único (PK) |
| `imagenable_id` | `BIGINT UNSIGNED` | FK → `imagenables.id` |
| `url` | `VARCHAR(500)` | URL de la imagen |
| `nombre_archivo` | `VARCHAR(255)` | Nombre original del archivo |
| `alt_text` | `VARCHAR(255)` | Texto alternativo (accesibilidad) |
| `tipo` | `VARCHAR(50)` | Tipo de imagen (portada, galería, etc.) |
| `orden` | `INT` | Orden de visualización (default `0`) |
| `metadata` | `JSON` | Metadatos adicionales (dimensiones, etc.) |
| `is_primary` | `BOOLEAN` | Si es la imagen principal (default `0`) |
| `created_at` | `TIMESTAMP` | Fecha de creación |
| `updated_at` | `TIMESTAMP` | Última modificación |

---

## Convenciones Reales de la Base de Datos

- **IDs**: Se utiliza `BIGINT UNSIGNED AUTO_INCREMENT` para todas las claves primarias (PK) y foráneas (FK), lo que sigue el estándar nativo y óptimo de Laravel 11.
- **Claves foráneas**: Nombre de la tabla referenciada + `_id` (ej: `usuario_id`, `evento_id`).
- **Nombres y Convenciones**: Las restricciones y constraints llevan sufijos estandarizados (ej: `fk_eventos_usuario`).
- **Timestamps**: `created_at` y `updated_at` se manejan por defecto con `CURRENT_TIMESTAMP` a nivel de motor de base de datos.
- **Índices**: Se han configurado índices de búsqueda clave (`idx_usuarios_email`, `idx_eventos_usuario`, `idx_reservas_regalo`, etc.).

---

## Cómo Importar la Base de Datos

1. Crear la base de datos local (ej. `planner_db`) en MySQL/MariaDB.
2. Ir a la línea de comandos o usar phpMyAdmin/DBeaver.
3. Importar directamente el archivo `database/schema.sql` del repositorio.

> El archivo `schema.sql` incluye instrucciones `DROP TABLE IF EXISTS` al inicio, por lo que puede reimportarse de forma segura para reiniciar la base de datos de desarrollo a su estado "limpio".

---

## Migraciones

Los cambios en la base de datos están alineados con los archivos `.php` del directorio `database/migrations/`. La estructura real y definitiva se rige por el contenido de `schema.sql`.
