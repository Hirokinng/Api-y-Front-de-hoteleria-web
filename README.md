# Api-y-Front-de-hoteleria-web

## Descripción
Sistema web para gestión hotelera, organizado con arquitectura limpia (por capas).

## Tecnologías
- .NET 9 (ASP.NET Core MVC)
- JavaScript - HTML - CSS (Bootstrap)
- SQL Server (previsto para la capa de persistencia)

## Arquitectura

| Proyecto | Responsabilidad |
|---|---|
| `HoteleriaApp` | Capa de presentación (MVC: controladores, vistas, `wwwroot`) y arranque (`Program.cs`). |
| `HoteleriaApp.Core.Domain` | Entidades y reglas del dominio. |
| `HoteleriaApp.Core.Application` | Casos de uso, interfaces y DTOs. |
| `HoteleriaApp.Infrastructure.Persistence` | Acceso a datos (contextos, repositorios, migraciones). |
| `HoteleriaApp.Infrastructure.Identity` | Autenticación y autorización. |
| `HoteleriaApp.Infrastructure.Shared` | Servicios compartidos (correo, fechas, etc.). |

Las dependencias apuntan hacia el núcleo (`Core`): la infraestructura depende de `Application` y esta de `Domain`.

## Requisitos
- [.NET SDK 9](https://dotnet.microsoft.com/download)
- SQL Server (cuando se habilite la persistencia)

## Cómo correr el proyecto

```bash
dotnet restore
dotnet build
dotnet run --project HoteleriaApp
```

Si se habilita Swagger en la API, estará disponible en `/swagger` (solo en entorno `Development`).

## Configuración de la cadena de conexión (sin subir secretos)

**No guardes contraseñas ni cadenas de conexión reales en `appsettings.json`**, porque se versionan. En desarrollo usa *user-secrets*:

```bash
cd HoteleriaApp
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=Hoteleria;User Id=...;Password=...;TrustServerCertificate=True"
```

En producción usa variables de entorno (`ConnectionStrings__DefaultConnection`) o el gestor de secretos de tu hosting. El código lo lee con `builder.Configuration.GetConnectionString("DefaultConnection")`.

## Integración continua
GitHub Actions compila la solución en cada push y pull request (`.github/workflows/ci.yml`); no requiere base de datos.

## Contribuir
Trabaja en una rama por funcionalidad y abre un pull request hacia `master`.
