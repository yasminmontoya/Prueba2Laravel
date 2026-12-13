# Prueba 2 Laravel: clientes y usuarios con roles

Prueba técnica en Laravel: administración de clientes y usuarios con roles, más una API REST protegida con JWT.

## Funcionalidades

- Registro de usuarios eligiendo el tipo de usuario (rol).
- Crear, listar, editar y eliminar clientes y usuarios.
- API REST con autenticación JWT.

## API

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/v1/auth/login` | Inicia sesión y devuelve el token |
| POST | `/api/v1/auth/refresh` | Renueva el token |
| GET | `/api/v1/auth/logout` | Cierra la sesión |
| GET | `/api/v1/clients` | Lista los clientes (requiere token) |

## Tecnologías

PHP 7 · Laravel 7 · MySQL · JWT (tymon/jwt-auth) · Blade · Bootstrap

## Cómo ejecutarlo

Requisitos: PHP, Composer, Node.js y MySQL (por ejemplo con XAMPP).

```bash
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
```

Configura la base de datos en `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) y luego:

```bash
php artisan migrate
php artisan serve
```

Abre `http://localhost:8000/`.

Para la API, genera también la clave de JWT:

```bash
php artisan jwt:secret
```

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
