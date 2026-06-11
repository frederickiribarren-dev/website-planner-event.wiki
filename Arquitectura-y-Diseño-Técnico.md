El proyecto Website Planner Event está construido sobre un stack robusto enfocado en la mantenibilidad y escalabilidad.

## Stack Tecnológico
- **Backend:** Laravel 12 (PHP 8.2)
- **Frontend:** Blade, TailwindCSS, Alpine.js y Vite
- **Base de Datos:** MySQL / MariaDB
- **Autenticación:** Laravel Breeze
- **Testing:** Pest PHP

---

## Patrón Arquitectónico (MVC)

El proyecto sigue estrictamente el patrón **Modelo-Vista-Controlador (MVC)** que propone Laravel, con una clara separación de responsabilidades:

1. **Controladores (`app/Http/Controllers/`)**: Son el "cerebro" de cada módulo. Reciben la petición del usuario, aplican lógica a través de los modelos y devuelven una vista. Contamos con controladores específicos como `EventoController`, `InvitadoController` y `RegaloController`.
2. **Modelos (`app/Models/`)**: Representan las tablas de la base de datos e incluyen las relaciones con Eloquent (ej. Un `Evento` tiene muchos `Invitados`).
3. **Vistas (`resources/views/`)**: Renderizan el HTML usando Blade. Están fuertemente modularizadas mediante componentes (ej. `<x-button>`, `<x-modal>`) y parciales (`partials/`) para maximizar la reutilización del código.

> **Ver documento detallado:** Para revisar el árbol completo de carpetas y el detalle de cada controlador, modelo y vista, consulta el documento: [Estructura MVC Completa](mvc_estructura.md).

---

## Base de Datos (Relacional)

El modelo de datos está diseñado para soportar múltiples usuarios organizando múltiples eventos de forma simultánea y aislada.

**Entidades Principales:**
- **Usuarios**: Entidad raíz (organizador).
- **Eventos**: Pertenecen a un usuario.
- **Invitados y Listas de Invitados**: Pertenecen a un evento. Cada invitado posee un `token_acceso` único para poder interactuar con el sistema sin requerir contraseña.
- **Regalos, Categorías y Reservas**: La relación fundamental ocurre en `regalos_reservas`, que vincula a un `Invitado` con un `Regalo` asegurando consistencia de datos para que los regalos no se dupliquen.

> **Ver documento detallado:** Para revisar el diagrama Entidad-Relación, los tipos de datos exactos (`BIGINT UNSIGNED`) y el diccionario de tablas, consulta el documento: [Esquema de Base de Datos](db_estructura.md).

---

## Componentes UI y Tailwind

Hemos abstraído los elementos visuales repetitivos en **Componentes Blade** (`resources/views/components/`).
Esto nos permite llamar botones, modales o tarjetas simplemente escribiendo:
```blade
<x-button variant="primary">Guardar</x-button>
```
El diseño está gobernado por **TailwindCSS**, lo que permite crear interfaces personalizadas y responsivas sin abandonar los archivos HTML. La interactividad de la interfaz (como modales, menús desplegables y el Wizard de eventos) se logra mediante **Alpine.js**, un framework ligero ideal para complementar Blade.
