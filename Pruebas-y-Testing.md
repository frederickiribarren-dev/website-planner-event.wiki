Para garantizar la estabilidad y calidad de **Website Planner Event**, utilizamos **Pest PHP** como nuestro framework de pruebas principal. Pest es una capa elegante sobre PHPUnit que permite escribir tests de forma más legible y expresiva.

---

## Cómo Ejecutar las Pruebas

Para correr toda la suite de pruebas automatizadas en tu entorno local, ejecuta el siguiente comando en la raíz del proyecto:

```bash
php artisan test
```

Alternativamente, si tienes instalado Pest globalmente o prefieres usar su binario:
```bash
./vendor/bin/pest
```

### Ejecutar Pruebas Específicas
Si solo deseas ejecutar las pruebas de un archivo específico (por ejemplo, la autenticación):
```bash
php artisan test --filter=AuthenticationTest
```

---

## Estructura de Directorios de Tests

Los archivos de pruebas se encuentran en el directorio `tests/`:

- **`tests/Feature/`**: Aquí residen las pruebas de integración (Feature Tests). Estas pruebas simulan el comportamiento real del usuario: envían peticiones HTTP, interactúan con la base de datos y verifican que la aplicación responda correctamente (ej. `ProfileTest.php`, `Auth/AuthenticationTest.php`).
- **`tests/Unit/`**: Aquí colocamos pruebas unitarias enfocadas en métodos individuales, clases o lógicas aisladas que no requieren arrancar toda la aplicación de Laravel.

---

## Convenciones al Escribir Pruebas

1. **Usa Pest (Sintaxis Closure):**
Preferimos la sintaxis funcional de Pest sobre las clases tradicionales de PHPUnit.
```php
// Buen ejemplo (Pest)
test('un usuario puede iniciar sesión', function () {
    // Preparación
    $user = User::factory()->create();

    // Ejecución
    $response = $this->post('/login', [
        'email' => $user->email,
        'password' => 'password',
    ]);

    // Afirmación (Assert)
    $this->assertAuthenticated();
    $response->assertRedirect('/dashboard');
});
```

2. **Base de Datos Limpia (RefreshDatabase):**
Nuestras pruebas deben ser independientes. Nos aseguramos de que el trait `RefreshDatabase` o equivalente esté configurado para que cada test corra sobre una base de datos limpia en memoria o en un entorno de pruebas, evitando que un test contamine a otro.

3. **Cobertura de Pruebas (Coverage):**
Idealmente, cualquier nuevo controlador, Endpoint de API o Servicio crítico que agregues al proyecto debe ir acompañado de su respectivo Test de Integración.

## Resultados de Pruebas

| Tipo | Cantidad |
|--------|----------|
| Tests ejecutados | 37 |
| Assertions | 84 |
| Errors | 0 |
| Failures | 0 |
| Skipped | 0 |

### Casos de prueba implementados

#### Autenticación
- Login screen can be rendered
- Users can authenticate using the login screen
- Users cannot authenticate with invalid password
- Users can logout

#### Verificación de correo
- Email verification screen can be rendered
- Email can be verified
- Email is not verified with invalid hash

#### Gestión de eventos
- Authenticated user can create an event

#### Lista de invitados
- User can create a guest list and add a guest to it

#### Lista de regalos
- User can create a gift list with items from the catalog

#### Perfil de usuario
- Profile page is displayed
- Profile information can be updated
- User can delete their account

<img width="1039" height="425" alt="image" src="https://github.com/user-attachments/assets/894b1268-40f3-40bc-8570-5bdf5f61da67" />
<img width="1047" height="502" alt="image" src="https://github.com/user-attachments/assets/87af1ef2-de41-4e2f-a638-67a77306827d" />



