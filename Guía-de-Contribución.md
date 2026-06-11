¡Gracias por tu interés en contribuir a **Website Planner Event**! Para mantener el código organizado y asegurar la calidad del proyecto, te pedimos que sigas estas directrices al enviar tus cambios.

---

## Flujo de Trabajo con Git (Git Workflow)

Utilizamos un modelo de ramas basado en Pull Requests para revisar el código antes de integrarlo a la rama principal (`main`).

### 1. Actualiza tu repositorio
Antes de comenzar a trabajar, asegúrate de tener la última versión del proyecto:
```bash
git checkout main
git pull origin main
```

### 2. Crea una nueva rama (Branch)
Nunca trabajes directamente sobre `main`. Crea una rama descriptiva para tu nueva funcionalidad, mejora o corrección de error.
```bash
git checkout -b feature/nombre-de-tu-funcionalidad
# Si es un bugfix: git checkout -b bugfix/descripcion-del-error
```

### 3. Realiza tus cambios y Commits
Realiza commits lógicos y descriptivos. Trata de mantener cada commit enfocado en un solo cambio.
```bash
git add .
git commit -m "feat: agrega formulario para edición manual de invitados"
# Prefijos recomendados: feat: (nueva función), fix: (corrección), docs: (documentación), style: (formato).
```

### 4. Sube tu rama y abre un Pull Request (PR)
Sube tu rama al repositorio remoto en GitHub:
```bash
git push origin feature/nombre-de-tu-funcionalidad
```
Ve a GitHub y abre un Pull Request contra la rama `main`. Asegúrate de escribir una descripción detallada de qué cambia tu PR y por qué.

---

## Estándares de Código

Para mantener la legibilidad, utilizamos estándares automatizados. Antes de subir tu código, asegúrate de cumplir con lo siguiente:

- **PHP**: Seguimos el estándar **PSR-12**.
  - Utiliza el comando integrado de Laravel (Pint) para formatear tu código automáticamente antes de hacer commit:
    ```bash
    php artisan pint
    ```
- **JavaScript**: Utiliza convenciones estándar modernas (ES6+). Evita ensuciar el HTML directamente con lógicas JS complejas; prefiere Alpine.js para interactividad menor o extrae la lógica a archivos en `resources/js/`.
- **Análisis de Código (SonarCloud)**: El proyecto utiliza herramientas de análisis estático. Revisa que tu código no contenga variables no utilizadas, dependencias circulares, o elementos interactivos HTML no accesibles (ej. `<div onclick="...">` en lugar de botones).

---

## Cómo Reportar Errores (Issues)

Si encuentras un error o tienes una idea para una mejora, por favor abre un **Issue** en GitHub.

Un buen reporte de error debe incluir:
1. **Descripción clara** del problema.
2. **Pasos para reproducirlo** (ej. "1. Ve a la vista de evento, 2. Haz clic en eliminar...").
3. **Comportamiento esperado** (lo que debería pasar).
4. **Comportamiento real** (lo que ocurre realmente, incluyendo mensajes de error si los hay).
5. Información del **entorno** (Navegador, versión de PHP si aplica).
