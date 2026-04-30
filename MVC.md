# Estructura MVC — website-planner-event (completa)

## ¿Qué es MVC?

| Capa | Qué hace |
|---|---|
| **M** — Model | Representa los datos y las reglas del negocio. Se comunica con la base de datos. |
| **V** — View | Lo que ve el usuario (HTML, JSON, vistas Blade). |
| **C** — Controller | El intermediario. Recibe la solicitud, llama al modelo y devuelve una respuesta. |

---

## Estructura completa del proyecto

```
website-planner-event/
│
├── app/                            ← CEREBRO de la aplicación
│   │
│   ├── Http/
│   │   ├── Controllers/            ← [C] CONTROLADORES
│   │   │   ├── AuthController.php
│   │   │   ├── EventoController.php
│   │   │   ├── InvitadoController.php
│   │   │   ├── RegaloController.php
│   │   │   ├── ReservaController.php
│   │   │   ├── ImagenController.php
│   │   │   ├── CategoriaController.php
│   │   │   └── UsuarioController.php
│   │   │
│   │   ├── Middleware/             ← Filtros que se ejecutan ANTES del controlador
│   │   │   ├── Authenticate.php    (verifica si el usuario está logueado)
│   │   │   └── CheckEventOwner.php (verifica si el evento pertenece al usuario)
│   │   │
│   │   └── Requests/               ← Validaciones de formularios/API
│   │       ├── StoreEventoRequest.php
│   │       ├── StoreInvitadoRequest.php
│   │       ├── StoreRegaloRequest.php
│   │       └── UpdateEventoRequest.php
│   │
│   ├── Models/                     ← [M] MODELOS (una clase por tabla)
│   │   ├── Usuario.php
│   │   ├── Evento.php
│   │   ├── Invitado.php
│   │   ├── Regalo.php
│   │   ├── RegalosReserva.php
│   │   ├── RegalosHistorialCambio.php
│   │   ├── AuditoriaEvento.php
│   │   ├── CategoriaRegalo.php
│   │   ├── Imagenable.php
│   │   ├── Imagen.php
│   │   └── ConfiguracionUsuario.php
│   │
│   ├── Services/                   ← Lógica de negocio compleja (opcional pero recomendado)
│   │   ├── EventoService.php       (crear evento, calcular asistentes, etc.)
│   │   ├── InvitacionService.php   (enviar emails, generar tokens)
│   │   └── RegaloService.php       (calcular disponibilidad, reservas)
│   │
│   └── Providers/                  ← Configuración e inyección de dependencias
│       └── AppServiceProvider.php
│
├── database/                       ← Todo lo relacionado con la base de datos
│   ├── migrations/                 ← Archivos PHP para crear/modificar tablas
│   ├── seeders/                    ← Datos de prueba (usuarios demo, categorías, etc.)
│   │   ├── DatabaseSeeder.php
│   │   ├── UsuarioSeeder.php
│   │   └── CategoriaRegaloSeeder.php
│   └── schema.sql                  ← Tu esquema SQL para importar en phpMyAdmin
│
├── routes/                         ← Define las URLs de la aplicación
│   ├── web.php                     ← Rutas para páginas web (con sesión)
│   ├── api.php                     ← Rutas para API REST (con token)
│   └── console.php                 ← Comandos personalizados de Artisan
│
├── resources/                      ← [V] VISTAS y recursos del frontend
│   ├── views/                      ← Plantillas Blade (HTML del servidor)
│   │   │
│   │   ├── layouts/                ← Plantillas BASE (esqueleto HTML completo)
│   │   │   ├── app.blade.php       (layout autenticado: con navbar + sidebar + footer)
│   │   │   └── guest.blade.php     (layout público: para login y registro, sin menú)
│   │   │
│   │   ├── components/             ← COMPONENTES REUTILIZABLES
│   │   │   ├── header.blade.php    (barra superior con logo y menú de usuario)
│   │   │   ├── navbar.blade.php    (navegación principal)
│   │   │   ├── footer.blade.php    (pie de página)
│   │   │   ├── sidebar.blade.php   (menú lateral, si aplica)
│   │   │   ├── alert.blade.php     (mensajes de éxito/error/advertencia)
│   │   │   ├── modal.blade.php     (ventana emergente genérica)
│   │   │   ├── card-evento.blade.php    (tarjeta resumen de evento)
│   │   │   ├── card-regalo.blade.php    (tarjeta resumen de regalo)
│   │   │   ├── card-invitado.blade.php  (tarjeta resumen de invitado)
│   │   │   ├── badge-estado.blade.php   (etiqueta de estado: Publicado, Borrador...)
│   │   │   └── pagination.blade.php     (controles de paginación)
│   │   │
│   │   ├── partials/               ← FRAGMENTOS pequeños (secciones de páginas)
│   │   │   ├── _hero.blade.php     (sección hero/banner de portada)
│   │   │   ├── _stats.blade.php    (estadísticas del evento)
│   │   │   └── _empty-state.blade.php (mensaje "no hay datos" reutilizable)
│   │   │
│   │   ├── auth/                   ← Páginas de autenticación
│   │   │   ├── login.blade.php
│   │   │   └── register.blade.php
│   │   │
│   │   ├── eventos/                ← Páginas del módulo Eventos
│   │   │   ├── index.blade.php     (listado de eventos del usuario)
│   │   │   ├── show.blade.php      (detalle de un evento)
│   │   │   ├── create.blade.php    (formulario crear evento)
│   │   │   └── edit.blade.php      (formulario editar evento)
│   │   │
│   │   ├── invitados/              ← Páginas del módulo Invitados
│   │   │   ├── index.blade.php
│   │   │   ├── show.blade.php
│   │   │   └── create.blade.php
│   │   │
│   │   ├── regalos/                ← Páginas del módulo Regalos
│   │   │   ├── index.blade.php
│   │   │   ├── show.blade.php
│   │   │   └── create.blade.php
│   │   │
│   │   └── dashboard.blade.php     ← Panel principal del usuario
│   │
│   ├── css/                        ← Estilos fuente (compilados por Vite)
│   └── js/                         ← JavaScript del frontend (compilado por Vite)
│
├── config/                         ← Archivos de configuración
│   ├── app.php                     (nombre app, zona horaria, idioma)
│   ├── auth.php                    (guards, providers de autenticación)
│   ├── database.php                (conexiones a DB)
│   └── mail.php                    (configuración de emails)
│
├── storage/                        ← Archivos generados por la app
│   ├── app/
│   │   └── public/                 ← Imágenes subidas por usuarios
│   └── logs/
│       └── laravel.log             ← Errores y logs del sistema
│
├── tests/                          ← Pruebas automatizadas
│   ├── Feature/                    ← Pruebas de endpoints/flujos completos
│   │   ├── EventoTest.php
│   │   └── AuthTest.php
│   └── Unit/                       ← Pruebas de funciones específicas
│       └── RegaloServiceTest.php
│
├── public/                         ← Único directorio público (apunta el servidor aquí)
│   └── index.php                   (punto de entrada de toda la app)
│
├── .env                            ← Variables de entorno (DB, claves, emails)
└── composer.json                   ← Dependencias PHP del proyecto
```

---

## Flujo de una petición MVC

```
Usuario hace una petición (ej: GET /eventos/5)
        │
        ▼
   routes/web.php          ← Ruta define qué controller la maneja
        │
        ▼
   Middleware/             ← ¿Está logueado? ¿Tiene permiso?
        │
        ▼
   EventoController.php   ← [C] Recibe la petición
        │
        ▼
   Evento.php (Model)     ← [M] Consulta la base de datos
        │
        ▼
   show.blade.php (View)  ← [V] Muestra el resultado al usuario
```

---

## Carpetas que NO debes tocar (las maneja Laravel)
- `vendor/` — dependencias instaladas por Composer
- `bootstrap/cache/` — caché interna del framework
- `storage/framework/` — sesiones y caché del framework

> [!TIP]
> Para este proyecto lo más importante es crear primero los **Modelos** (uno por tabla) y los **Controllers** con sus **Requests** de validación. Los **Services** se añaden cuando la lógica de negocio se vuelve compleja.
