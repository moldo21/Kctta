# KCTTA · Tienda de muebles

Tienda web para consultar muebles por categoría, gestionar un carrito y realizar pedidos. El catálogo y las cuentas de usuario se administran mediante dos APIs REST con permisos por operación.

## Arquitectura de microservicios

El proyecto reúne tres aplicaciones Laravel en un mismo repositorio. Cada una se ejecuta en su propio proceso y gestiona su propia base de datos MySQL. La tienda renderiza las páginas con Blade y consulta las APIs por HTTP.

| Aplicación | Responsabilidad | URL local | Base de datos |
| --- | --- | --- | --- |
| [Tienda](./tienda_principal/) · Laravel 12 | Interfaz web, sesiones, carritos y pedidos | http://127.0.0.1:8000 | `tienda_muebles` |
| [API de usuarios](./api_usuarios/) · Laravel 13 | Registro, autenticación con Sanctum, roles y permisos | http://127.0.0.1:8001/api/v1 | `api_usuarios` |
| [API de muebles](./api_muebles/) · Laravel 13 | Productos, categorías y galerías de imágenes | http://127.0.0.1:8002/api/v1 | `api_muebles` |

```mermaid
flowchart LR
    Navegador --> Tienda
    Tienda -->|Registro y acceso| Usuarios[API de usuarios]
    Tienda -->|Catálogo| Muebles[API de muebles]
    Muebles -->|Validación de permisos| Usuarios
```

El catálogo se puede consultar sin iniciar sesión. Para modificarlo, la API de muebles consulta a la de usuarios con el token recibido y comprueba el permiso necesario. Por eso, ambas APIs deben estar disponibles para administrar el catálogo.

## Instalación local

Necesitas PHP 8.4 con `pdo_mysql`, Composer 2 y MySQL. Las dependencias fijadas en las APIs requieren PHP 8.4. Para compilar los recursos de la tienda con Vite, usa Node.js 22.12 o posterior y npm.

Clona el [repositorio de KCTTA](https://github.com/moldo21/Kctta) y entra en la carpeta del proyecto:

```powershell
git clone https://github.com/moldo21/Kctta.git
cd Kctta
```

### 1. Crear las bases de datos

Ejecuta en MySQL:

```sql
CREATE DATABASE IF NOT EXISTS api_usuarios CHARACTER SET utf8mb4;
CREATE DATABASE IF NOT EXISTS api_muebles CHARACTER SET utf8mb4;
CREATE DATABASE IF NOT EXISTS tienda_muebles CHARACTER SET utf8mb4;
```

### 2. Configurar cada aplicación

Desde la raíz del proyecto, ejecuta en PowerShell:

```powershell
foreach ($app in 'api_usuarios', 'api_muebles', 'tienda_principal') {
    if (-not (Test-Path "$app/.env")) {
        Copy-Item "$app/.env.example" "$app/.env"
    }
    composer install --working-dir=$app
}
```

Revisa `DB_HOST`, `DB_PORT`, `DB_USERNAME` y `DB_PASSWORD` en cada `.env`. Conserva un `DB_DATABASE` distinto por aplicación: las migraciones crean tablas con nombres comunes.

Las plantillas de [usuarios](./api_usuarios/.env.example), [muebles](./api_muebles/.env.example) y [tienda](./tienda_principal/.env.example) usan los puertos de la tabla. Si cambias un puerto o dominio, actualiza `APP_URL` en el servicio y `API_USUARIOS_URL` o `API_MUEBLES_URL` en sus consumidores. Estas dos últimas deben incluir `/api/v1`.

### 3. Inicializar una instalación nueva

Genera una clave independiente por aplicación. Si ya tienes un entorno configurado, omite `key:generate` donde `APP_KEY` tenga valor para no invalidar los datos cifrados.

```powershell
php api_usuarios/artisan key:generate
php api_muebles/artisan key:generate
php tienda_principal/artisan key:generate

php api_usuarios/artisan migrate --seed
php api_muebles/artisan migrate --seed
php tienda_principal/artisan migrate

npm --prefix tienda_principal ci
npm --prefix tienda_principal run build
```

Los datos de ejemplo incluyen roles, usuarios, categorías, productos y galerías. Úsalos solo en desarrollo. No publiques los archivos `.env` ni reutilices credenciales de prueba en producción.

### 4. Arrancar los servicios

Ejecuta cada comando en una terminal distinta desde la raíz del proyecto:

```powershell
php api_usuarios/artisan serve --host=127.0.0.1 --port=8001
php api_muebles/artisan serve --host=127.0.0.1 --port=8002
php tienda_principal/artisan serve --host=127.0.0.1 --port=8000
```

Abre la [tienda](http://127.0.0.1:8000) y comprueba que se muestra el catálogo.

## Comprobar las APIs

Para verificar el catálogo sin autenticación, abre [muebles](http://127.0.0.1:8002/api/v1/muebles) o [categorías](http://127.0.0.1:8002/api/v1/categorias). Ambos endpoints deben devolver JSON.

También puedes importar la [colección de Postman](./TiendaMuebles.postman_collection.json). Si usas los servidores de Artisan, reemplaza `http://api_usuarios.test` por `http://127.0.0.1:8001` y `http://api_muebles.test` por `http://127.0.0.1:8002` en las solicitudes. Conserva `/api/v1`.

Para probar rutas protegidas, inicia sesión con `POST /api/v1/login` en usuarios y usa el token devuelto como `Bearer` en `GET /api/v1/perfil`. Las rutas completas están en [usuarios](./api_usuarios/routes/api.php) y [muebles](./api_muebles/routes/api.php).

## Autor y licencia

© 2026 Andrei David Moldovan. El proyecto se distribuye bajo la [licencia MIT](./LICENSE). Las dependencias conservan sus propias licencias.
