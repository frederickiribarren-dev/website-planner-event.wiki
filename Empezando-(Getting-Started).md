Bienvenido a la guía de inicio de **Website Planner Event**. Aquí encontrarás todo lo necesario para preparar tu entorno local y levantar el proyecto en cuestión de minutos.

---

## Requisitos Previos

Asegúrate de tener instalados los siguientes componentes en tu máquina antes de comenzar:

- **PHP** >= 8.2
- **Composer** (Gestor de dependencias de PHP)
- **Node.js** y **npm** (Para compilar los assets del frontend)
- **MySQL** o MariaDB (Servidor de base de datos)
- **Git** (Control de versiones)

---

## Guía de Instalación Paso a Paso

### 1. Clonar el repositorio
Abre tu terminal y clona el proyecto desde GitHub:
```bash
git clone https://github.com/frederickiribarren-dev/website-planner-event.git
cd website-planner-event
```

### 2. Instalar dependencias del Backend (PHP)
Utiliza Composer para instalar las librerías necesarias de Laravel:
```bash
composer install
```

### 3. Instalar dependencias del Frontend (JavaScript/CSS)
Utiliza npm para instalar las dependencias de Vite, TailwindCSS y Alpine.js:
```bash
npm install
```

---

## Configuración de Base de Datos y Entorno

Laravel utiliza un archivo `.env` para gestionar las variables de entorno locales.

1. **Crear el archivo de entorno**:
Copia el archivo de ejemplo para crear tu configuración local.
```bash
cp .env.example .env
```

2. **Generar la clave de la aplicación**:
Esta clave se utiliza para encriptar sesiones y otros datos seguros.
```bash
php artisan key:generate
```

3. **Configurar la conexión a la base de datos**:
Crea una base de datos vacía en tu gestor MySQL (por ejemplo, llamada `planner_db`). Luego abre el archivo `.env` recién creado en la raíz del proyecto y ajusta las siguientes líneas:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=planner_db  # El nombre de tu base de datos
DB_USERNAME=root        # Tu usuario de MySQL
DB_PASSWORD=            # Tu contraseña de MySQL (déjalo vacío si no tiene)
```

4. **Ejecutar las migraciones y seeders**:
Esto creará todas las tablas necesarias y cargará datos de prueba básicos (como las categorías de regalos).
```bash
php artisan migrate --seed
```

---

## Iniciar el Entorno de Desarrollo

Para ver el proyecto funcionando en tu navegador, necesitas levantar dos servicios simultáneamente (en dos pestañas diferentes de tu terminal):

**Terminal 1 (Servidor PHP):**
```bash
php artisan serve
```

**Terminal 2 (Compilador de Assets Vite):**
```bash
npm run dev
```

Una vez que ambos estén corriendo, abre tu navegador y visita: **[http://localhost:8000](http://localhost:8000)**

---

## Comandos Útiles del Día a Día

Aquí tienes un resumen de los comandos que usarás con más frecuencia:

| Comando | Qué hace |
|---------|----------|
| `php artisan migrate:fresh --seed` | Borra toda la DB, la recrea y vuelve a inyectar los datos semilla. (⚠️ **Destructivo**) |
| `php artisan route:list` | Muestra todas las URLs (rutas) disponibles en la aplicación. |
| `php artisan optimize:clear` | Limpia todas las cachés del sistema (vistas, rutas, config). Útil si algo no se actualiza. |
| `npm run build` | Compila los assets de CSS y JS para producción. |
