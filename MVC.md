# Estructura MVC — website-planner-event (actualizado)

## Que es MVC?

| Capa | Que hace |
|---|---|
| **M** — Model | Representa los datos y las reglas del negocio. Se comunica con la base de datos. |
| **V** — View | Lo que ve el usuario (HTML, JSON, vistas Blade). |
| **C** — Controller | El intermediario. Recibe la solicitud, llama al modelo y devuelve una respuesta. |

---

## Estructura completa del proyecto

```
website-planner-event/
│
├── app/                                    ← CEREBRO de la aplicacion
│   │
│   ├── Http/
│   │   ├── Controllers/                    ← [C] CONTROLADORES
│   │   │   ├── Auth/                       ← Controladores de autenticacion (Breeze)
│   │   │   │   ├── AuthenticatedSessionController.php   (login / logout)
│   │   │   │   ├── ConfirmablePasswordController.php    (confirmar contraseña)
│   │   │   │   ├── EmailVerificationNotificationController.php (reenviar verificacion)
│   │   │   │   ├── EmailVerificationPromptController.php      (vista de verificacion)
│   │   │   │   ├── NewPasswordController.php            (nueva contraseña)
│   │   │   │   ├── PasswordController.php               (actualizar contraseña)
│   │   │   │   ├── PasswordResetLinkController.php      (enviar link de reset)
│   │   │   │   ├── RegisteredUserController.php         (registro de usuario)
│   │   │   │   └── VerifyEmailController.php            (verificar email)
│   │   │   │
│   │   │   ├── Controller.php              (clase base)
│   │   │   ├── DashboardController.php     (panel principal del usuario)
│   │   │   ├── EventoController.php        (CRUD de eventos + wizard multi-step)
│   │   │   ├── InvitadoController.php      (gestion de invitados + importacion)
│   │   │   ├── ListaInvitadoController.php (listas de invitados: CRUD + asignar)
│   │   │   ├── ProfileController.php       (perfil del usuario: editar, eliminar)
│   │   │   └── RegaloController.php        (catalogo, listas y gestion de regalos)
│   │   │
│   │   ├── Middleware/                     ← Filtros antes del controlador
│   │   │   └── .gitkeep                    (sin middleware custom actualmente)
│   │   │
│   │   └── Requests/                       ← Validaciones de formularios
│   │       ├── Auth/
│   │       │   └── LoginRequest.php        (validacion de login)
│   │       └── ProfileUpdateRequest.php    (validacion de perfil)
│   │
│   ├── Models/                             ← [M] MODELOS (una clase por tabla)
│   │   ├── CategoriaRegalo.php             (categorias: Ropa, Utensilios, etc.)
│   │   ├── Evento.php                      (evento principal del usuario)
│   │   ├── Invitado.php                    (invitado de un evento)
│   │   ├── ListaInvitado.php               (lista agrupadora de invitados)
│   │   ├── ListaRegalo.php                 (lista agrupadora de regalos)
│   │   ├── Regalo.php                      (regalo individual del catalogo)
│   │   └── User.php                        (usuario del sistema)
│   │
│   ├── Providers/                          ← Configuracion e inyeccion de dependencias
│   │   └── AppServiceProvider.php
│   │
│   ├── Services/                           ← Logica de negocio compleja
│   │   └── .gitkeep                        (sin servicios custom actualmente)
│   │
│   └── View/                               ← Clases PHP de componentes Blade
│       └── Components/
│           ├── AppLayout.php               (layout autenticado)
│           └── GuestLayout.php             (layout publico / invitado)
│
├── database/                               ← Todo lo relacionado con la base de datos
│   ├── factories/                          ← Factories para tests
│   │   └── UserFactory.php
│   │
│   ├── migrations/                         ← Archivos PHP para crear/modificar tablas
│   │   ├── create_usuarios_table.php
│   │   ├── create_eventos_table.php
│   │   ├── create_invitados_table.php
│   │   ├── create_regalos_table.php
│   │   ├── create_categorias_regalos_table.php
│   │   ├── create_regalos_reservas_table.php
│   │   ├── create_regalos_historial_cambios_table.php
│   │   ├── create_auditoria_eventos_table.php
│   │   ├── create_configuracion_usuario_table.php
│   │   ├── create_imagenes_table.php
│   │   ├── create_imagenables_table.php
│   │   ├── create_listas_invitados_table.php
│   │   └── create_listas_regalos_table.php
│   │
│   ├── seeders/                            ← Datos de prueba
│   │   ├── DatabaseSeeder.php
│   │   └── RegaloSeeder.php                (catalogo de regalos predefinidos)
│   │
│   └── schema.sql                          ← Esquema SQL para importar
│
├── routes/                                 ← Define las URLs de la aplicacion
│   ├── web.php                             ← Rutas para paginas web (con sesion)
│   ├── auth.php                            ← Rutas de autenticacion (Breeze)
│   └── console.php                         ← Comandos personalizados de Artisan
│
├── resources/                              ← [V] VISTAS y recursos del frontend
│   ├── views/                              ← Plantillas Blade
│   │   │
│   │   ├── layouts/                        ← Plantillas BASE (esqueleto HTML completo)
│   │   │   ├── app.blade.php               (layout autenticado: sidebar + contenido)
│   │   │   ├── guest.blade.php             (layout para login/registro, sin menu)
│   │   │   ├── public.blade.php            (layout publico: landing page)
│   │   │   └── navigation.blade.php        (navegacion responsive del dashboard)
│   │   │
│   │   ├── components/                     ← COMPONENTES REUTILIZABLES Blade
│   │   │   ├── application-logo.blade.php  (logo de la aplicacion)
│   │   │   ├── auth-session-status.blade.php (estado de sesion)
│   │   │   ├── button.blade.php            (boton con variantes: primary, login, etc.)
│   │   │   ├── danger-button.blade.php     (boton de accion peligrosa)
│   │   │   ├── dropdown.blade.php          (menu desplegable con Alpine.js)
│   │   │   ├── dropdown-link.blade.php     (enlace dentro de dropdown)
│   │   │   ├── footer.blade.php            (pie de pagina)
│   │   │   ├── header.blade.php            (barra superior publica)
│   │   │   ├── input-error.blade.php       (mensajes de error de campo)
│   │   │   ├── input-label.blade.php       (etiqueta de campo)
│   │   │   ├── invitado-layout.blade.php   (layout para vista publica de invitado)
│   │   │   ├── login-modal.blade.php       (modal de inicio de sesion)
│   │   │   ├── modal.blade.php             (modal generico)
│   │   │   ├── nav-link.blade.php          (enlace de navegacion del sidebar)
│   │   │   ├── navbar.blade.php            (barra de navegacion)
│   │   │   ├── primary-button.blade.php    (boton primario)
│   │   │   ├── register-modal.blade.php    (modal de registro)
│   │   │   ├── responsive-nav-link.blade.php (enlace de navegacion responsive)
│   │   │   ├── secondary-button.blade.php  (boton secundario)
│   │   │   └── text-input.blade.php        (campo de texto)
│   │   │
│   │   ├── partials/                       ← FRAGMENTOS de la landing page
│   │   │   ├── hero.blade.php              (seccion hero/banner principal)
│   │   │   ├── como-funciona.blade.php     (seccion "Como funciona")
│   │   │   ├── mision-vision.blade.php     (seccion mision y vision)
│   │   │   ├── testimonios.blade.php       (seccion de testimonios)
│   │   │   ├── faq.blade.php               (preguntas frecuentes)
│   │   │   ├── eventosCreados.blade.php    (contador de eventos creados)
│   │   │   └── sidebar.blade.php           (menu lateral del dashboard)
│   │   │
│   │   ├── auth/                           ← Paginas de autenticacion
│   │   │   ├── login.blade.php             (pagina de login)
│   │   │   ├── register.blade.php          (pagina de registro)
│   │   │   ├── confirm-password.blade.php  (confirmar contraseña)
│   │   │   ├── forgot-password.blade.php   (recuperar contraseña)
│   │   │   ├── reset-password.blade.php    (restablecer contraseña)
│   │   │   ├── verify-email.blade.php      (verificar email)
│   │   │   └── partials/
│   │   │       ├── login-form.blade.php    (formulario de login reutilizable)
│   │   │       └── register-form.blade.php (formulario de registro reutilizable)
│   │   │
│   │   ├── eventos/                        ← Paginas del modulo Eventos
│   │   │   ├── create.blade.php            (wizard crear evento)
│   │   │   ├── edit.blade.php              (editar evento)
│   │   │   ├── show.blade.php              (detalle del evento)
│   │   │   ├── invitaciones.blade.php      (gestion de invitaciones)
│   │   │   └── partials/                   ← Parciales del wizard y modales
│   │   │       ├── step1.blade.php         (paso 1: datos basicos)
│   │   │       ├── step2.blade.php         (paso 2: fecha y lugar)
│   │   │       ├── step3.blade.php         (paso 3: detalles adicionales)
│   │   │       ├── step4.blade.php         (paso 4: invitacion)
│   │   │       ├── step5.blade.php         (paso 5: confirmacion/resumen)
│   │   │       ├── scripts.blade.php       (JS del wizard multi-step)
│   │   │       ├── modal-confirmacion.blade.php (modal confirmar creacion)
│   │   │       ├── modal-cancelar.blade.php     (modal cancelar creacion)
│   │   │       └── modal-eliminar.blade.php     (modal eliminar evento)
│   │   │
│   │   ├── invitados/                      ← Paginas del modulo Invitados
│   │   │   ├── creacion-invitacion.blade.php   (panel principal de invitados)
│   │   │   ├── listas/
│   │   │   │   ├── show.blade.php          (detalle de lista de invitados)
│   │   │   │   └── edit.blade.php          (editar lista de invitados)
│   │   │   └── partials/
│   │   │       ├── modal-seleccion.blade.php   (modal seleccionar metodo)
│   │   │       ├── modal-manual.blade.php      (modal agregar invitado manual)
│   │   │       └── modal-importar.blade.php    (modal importar desde archivo)
│   │   │
│   │   ├── regalos/                        ← Paginas del modulo Regalos
│   │   │   ├── creacion-lista-regalos.blade.php    (catalogo + crear lista)
│   │   │   ├── propuestas-proximamente.blade.php   (seccion "proximamente")
│   │   │   └── partials/
│   │   │       ├── modal-crear-regalo.blade.php    (modal crear regalo custom)
│   │   │       ├── modal-detalle-regalo.blade.php  (modal ver detalle de regalo)
│   │   │       ├── modal-ver-lista.blade.php       (modal ver lista completa)
│   │   │       ├── scripts.blade.php               (JS del modulo regalos)
│   │   │       └── toast-notifications.blade.php   (notificaciones toast)
│   │   │
│   │   ├── invitacionDashboard/            ← Vistas publicas para el invitado
│   │   │   ├── confirmacion.blade.php      (pagina de confirmacion de asistencia)
│   │   │   └── mesa-regalos.blade.php      (mesa de regalos del evento)
│   │   │
│   │   ├── profile/                        ← Paginas de perfil de usuario
│   │   │   ├── edit.blade.php              (editar perfil)
│   │   │   ├── configuration.blade.php     (configuracion de cuenta)
│   │   │   └── partials/
│   │   │       ├── update-profile-information-form.blade.php (form datos personales)
│   │   │       ├── update-password-form.blade.php            (form cambiar password)
│   │   │       └── delete-user-form.blade.php                (form eliminar cuenta)
│   │   │
│   │   ├── contact/                        ← Formulario de contacto
│   │   │   └── form-contact.blade.php
│   │   │
│   │   ├── dashboard.blade.php             ← Panel principal del usuario
│   │   └── home.blade.php                  ← Landing page
│   │
│   ├── css/                                ← Estilos fuente (compilados por Vite)
│   │   └── app.css
│   │
│   └── js/                                 ← JavaScript del frontend (compilado por Vite)
│       ├── app.js
│       └── bootstrap.js
│
├── config/                                 ← Archivos de configuracion
│   ├── app.php                             (nombre app, zona horaria, idioma)
│   ├── auth.php                            (guards, providers de autenticacion)
│   ├── cache.php                           (drivers de cache)
│   ├── database.php                        (conexiones a DB)
│   ├── filesystems.php                     (discos de almacenamiento)
│   ├── logging.php                         (canales de log)
│   ├── mail.php                            (configuracion de emails)
│   ├── queue.php                           (colas de trabajo)
│   ├── services.php                        (servicios de terceros)
│   └── session.php                         (configuracion de sesiones)
│
├── storage/                                ← Archivos generados por la app
│   ├── app/
│   │   └── public/                         ← Imagenes subidas por usuarios
│   └── logs/
│       └── laravel.log                     ← Errores y logs del sistema
│
├── tests/                                  ← Pruebas automatizadas (Pest)
│   ├── Feature/                            ← Pruebas de endpoints/flujos completos
│   │   ├── Auth/
│   │   │   ├── AuthenticationTest.php      (login / logout)
│   │   │   ├── EmailVerificationTest.php   (verificacion de email)
│   │   │   ├── PasswordConfirmationTest.php (confirmar contraseña)
│   │   │   ├── PasswordResetTest.php       (reset de contraseña)
│   │   │   ├── PasswordUpdateTest.php      (actualizar contraseña)
│   │   │   └── RegistrationTest.php        (registro de usuario)
│   │   ├── ExampleTest.php
│   │   └── ProfileTest.php                 (perfil de usuario)
│   │
│   ├── Unit/                               ← Pruebas unitarias
│   │   └── ExampleTest.php
│   │
│   ├── Pest.php                            ← Configuracion de Pest
│   └── TestCase.php                        ← Clase base de tests
│
├── public/                                 ← Unico directorio publico
│   ├── index.php                           (punto de entrada de toda la app)
│   ├── img/                                ← Imagenes estaticas
│   │   ├── hero-img/                       (imagenes del hero/carousel)
│   │   ├── login-register.png
│   │   ├── mision-img.jpg
│   │   └── vision-img.jpg
│   ├── .htaccess
│   ├── favicon.ico
│   └── robots.txt
│
├── .env                                    ← Variables de entorno (DB, claves)
├── composer.json                           ← Dependencias PHP
├── package.json                            ← Dependencias Node.js (Vite, Tailwind)
└── vite.config.js                          ← Configuracion de Vite
```

---

## Relaciones entre Modelos

```
User (usuarios)
 ├── hasMany → Evento
 └── hasMany → ListaRegalo

Evento (eventos)
 ├── belongsTo → User
 ├── hasMany   → Invitado
 └── hasMany   → ListaInvitado

ListaInvitado (listas_invitados)
 ├── belongsTo → Evento
 └── hasMany   → Invitado

Invitado (invitados)
 ├── belongsTo → Evento
 └── belongsTo → ListaInvitado

ListaRegalo (listas_regalos)
 ├── belongsTo → User
 └── hasMany   → Regalo

Regalo (regalos)
 ├── belongsTo → ListaRegalo
 └── belongsTo → CategoriaRegalo

CategoriaRegalo (categorias_regalos)
 └── hasMany → Regalo
```

---

## Flujo de una peticion MVC

```
Usuario hace una peticion (ej: GET /eventos/5)
        │
        ▼
   routes/web.php              ← Ruta define que controller la maneja
        │
        ▼
   Middleware (auth, etc.)     ← Esta logueado? Tiene permiso?
        │
        ▼
   EventoController.php       ← [C] Recibe la peticion
        │
        ▼
   Evento.php (Model)         ← [M] Consulta la base de datos
        │
        ▼
   show.blade.php (View)      ← [V] Muestra el resultado al usuario
```

---

## Modulos principales y sus archivos

### Modulo Eventos
| Capa | Archivo |
|---|---|
| Controller | [EventoController.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Controllers/EventoController.php) |
| Model | [Evento.php](file:///home/frederickiribarren/website-planner-event-main/app/Models/Evento.php) |
| Vistas | [create.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/eventos/create.blade.php), [show.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/eventos/show.blade.php), [edit.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/eventos/edit.blade.php) |
| JS | [scripts.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/eventos/partials/scripts.blade.php) (wizard multi-step) |

### Modulo Invitados
| Capa | Archivo |
|---|---|
| Controllers | [InvitadoController.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Controllers/InvitadoController.php), [ListaInvitadoController.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Controllers/ListaInvitadoController.php) |
| Models | [Invitado.php](file:///home/frederickiribarren/website-planner-event-main/app/Models/Invitado.php), [ListaInvitado.php](file:///home/frederickiribarren/website-planner-event-main/app/Models/ListaInvitado.php) |
| Vistas | [creacion-invitacion.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitados/creacion-invitacion.blade.php), [show.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitados/listas/show.blade.php), [edit.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitados/listas/edit.blade.php) |
| Modales | [modal-seleccion.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitados/partials/modal-seleccion.blade.php), [modal-manual.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitados/partials/modal-manual.blade.php), [modal-importar.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitados/partials/modal-importar.blade.php) |

### Modulo Regalos
| Capa | Archivo |
|---|---|
| Controller | [RegaloController.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Controllers/RegaloController.php) |
| Models | [Regalo.php](file:///home/frederickiribarren/website-planner-event-main/app/Models/Regalo.php), [ListaRegalo.php](file:///home/frederickiribarren/website-planner-event-main/app/Models/ListaRegalo.php), [CategoriaRegalo.php](file:///home/frederickiribarren/website-planner-event-main/app/Models/CategoriaRegalo.php) |
| Vistas | [creacion-lista-regalos.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/regalos/creacion-lista-regalos.blade.php), [propuestas-proximamente.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/regalos/propuestas-proximamente.blade.php) |
| JS | [scripts.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/regalos/partials/scripts.blade.php) |
| Modales | [modal-crear-regalo.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/regalos/partials/modal-crear-regalo.blade.php), [modal-detalle-regalo.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/regalos/partials/modal-detalle-regalo.blade.php), [modal-ver-lista.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/regalos/partials/modal-ver-lista.blade.php) |

### Modulo Dashboard
| Capa | Archivo |
|---|---|
| Controller | [DashboardController.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Controllers/DashboardController.php) |
| Vista | [dashboard.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/dashboard.blade.php) |

### Modulo Perfil
| Capa | Archivo |
|---|---|
| Controller | [ProfileController.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Controllers/ProfileController.php) |
| Request | [ProfileUpdateRequest.php](file:///home/frederickiribarren/website-planner-event-main/app/Http/Requests/ProfileUpdateRequest.php) |
| Vistas | [edit.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/profile/edit.blade.php), [configuration.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/profile/configuration.blade.php) |

### Modulo Invitacion Publica (vista del invitado)
| Capa | Archivo |
|---|---|
| Vistas | [confirmacion.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitacionDashboard/confirmacion.blade.php), [mesa-regalos.blade.php](file:///home/frederickiribarren/website-planner-event-main/resources/views/invitacionDashboard/mesa-regalos.blade.php) |

---

## Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| Laravel 11 | Framework backend PHP |
| Blade | Motor de plantillas |
| Tailwind CSS | Framework de estilos utility-first |
| Alpine.js | Interactividad ligera en el frontend |
| Vite | Bundler y dev server para assets |
| MySQL | Base de datos relacional |
| Pest | Framework de testing |
| Laravel Breeze | Scaffolding de autenticacion |

---

## Carpetas que NO debes tocar (las maneja Laravel)
- `vendor/` — dependencias instaladas por Composer
- `bootstrap/cache/` — cache interna del framework
- `storage/framework/` — sesiones y cache del framework
- `node_modules/` — dependencias instaladas por npm

> [!TIP]
> Para este proyecto lo mas importante es mantener la coherencia entre los Modelos (uno por tabla), los Controllers con sus Requests de validacion, y las Vistas organizadas por modulo con sus partials y modales separados.
