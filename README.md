# MellowMonoRepo

Sistema de punto de venta (POS) compuesto por una API REST y una aplicación Android nativa. Diseñado para gestión de inventario, ventas y clientes en comercios de retail.

## Contexto

Mellow es una solución POS orientada a pequeños negocios. Centraliza la operación de ventas, stock, clientes y reportes en dos componentes desacoplados: un backend Spring Boot que expone una API REST autenticada con JWT, y una app Android que consume esa API usando Retrofit, con capacidad de escaneo de código de barras y base de datos local Room para operación offline parcial.

El sistema contempla tres roles de usuario (`ADMINISTRADOR`, `VENDEDOR`, `BODEGUERO`), cálculo de IVA chileno (19%), gestión de ajustes de inventario y generación de reportes de venta e inventario.

## Estructura del repositorio

```
MellowMonoRepo/
├── mellow_app/        # Aplicación Android (Kotlin + Jetpack Compose)
└── mellow_backend/    # API REST (Spring Boot 3 + MySQL)
```

## Componentes

| Componente | Stack | Descripción |
|---|---|---|
| [mellow_app](./mellow_app/README.md) | Android, Kotlin, Jetpack Compose | App móvil para vendedores y bodegueros |
| [mellow_backend](./mellow_backend/README.md) | Spring Boot 3.5.6, Java 17, MySQL | API REST con JWT, JPA, Swagger |

## Requisitos del entorno

- **Backend:** JDK 17+, Maven 3.8+, MySQL 8.0+
- **App:** Android Studio Hedgehog+, SDK 33–36, emulador o dispositivo físico

## Flujo general del sistema

```
Android App
    │
    │ HTTP / JSON (JWT Bearer)
    ▼
Spring Boot API  ──► MySQL (mellow_db)
    │
    └──► Swagger UI (http://localhost:8080/swagger-ui.html)
```

1. El usuario inicia sesión desde la app → el backend valida credenciales y devuelve un JWT.
2. La app almacena el token en DataStore y lo adjunta en cada request via `Authorization: Bearer`.
3. Las operaciones de venta, inventario y reportes se realizan contra la API.
4. Room persiste datos localmente para lectura offline de productos.

## Usuarios de prueba

| Email | Password | Rol |
|---|---|---|
| admin@mellow.com | admin123 | ADMINISTRADOR |
| vendedor@mellow.com | vendedor123 | VENDEDOR |
| bodega@mellow.com | bodega123 | BODEGUERO |

> Las contraseñas están hasheadas con BCrypt en la base de datos.
