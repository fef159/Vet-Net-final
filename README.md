# 🐾 VetCitas — Reserva de citas para una clínica veterinaria

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET%20Core-MVC-5C2D91)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Pruebas](https://img.shields.io/badge/pruebas-31-success)

Aplicación web (proyecto final) para que los clientes de una clínica veterinaria registren a sus mascotas, reserven
citas en horarios libres y las paguen en línea, mientras los veterinarios gestionan su agenda y el administrador
supervisa todo desde un panel con gráficos.

## Contenido

- [Funcionalidades](#funcionalidades)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Ejecutar en local](#ejecutar-en-local)
- [Usuarios de demostración](#usuarios-de-demostración)
- [Pruebas](#pruebas)
- [Pasarela de pago simulada](#pasarela-de-pago-simulada)
- [Variables de entorno](#variables-de-entorno)
- [Despliegue en Azure](#despliegue-en-azure)
- [Documentación técnica](#documentación-técnica)

## Funcionalidades

| Rol | Qué puede hacer |
|---|---|
| **Cliente** | Registrarse, administrar sus mascotas, reservar citas eligiendo horarios libres, pagar en línea (simulado), cancelar citas y ver el historial clínico. |
| **Veterinario** | Ver su agenda, confirmar citas y registrar la atención (diagnóstico). |
| **Administrador** | Panel con gráficos, catálogo de servicios, veterinarios, usuarios y roles, y vista de todas las citas y mascotas. |

### Reglas de negocio

- **Sin cruces de horario:** un mismo veterinario o una misma mascota no pueden tener dos citas a la vez. La reserva se
  hace dentro de una transacción `SERIALIZABLE` para evitar choques entre peticiones simultáneas.
- **Horario de atención:** de lunes a sábado, de 09:00 a 18:00, en bloques de 30 minutos (configurable).
- **Un solo pago aprobado por cita,** garantizado por un índice único filtrado en la base de datos.
- **Privacidad:** cada cliente solo puede ver y modificar sus propios datos.

## Tecnologías

| Capa | Herramienta |
|---|---|
| Backend | ASP.NET Core MVC sobre .NET 10 |
| Datos | Entity Framework Core 10 + SQL Server / Azure SQL |
| Autenticación | ASP.NET Core Identity con roles (Administrador, Veterinario, Cliente) |
| Validación | DataAnnotations en los DTOs |
| Mapeo | AutoMapper (Entidad ↔ DTO) |
| Interfaz | Razor + Bootstrap 5, gráficos en el panel del administrador |
| Pruebas | xUnit, SQLite en memoria y SQL Server real para la prueba de concurrencia |

## Estructura del proyecto

```
VetCitas.slnx
├── src/VetCitas.Web/
│   ├── Controllers/      Reciben la petición HTTP y devuelven una vista (sin lógica de negocio)
│   ├── Services/         Reglas de negocio (CitaService, PagoService, MascotaService, ReporteService)
│   ├── Dtos/             Objetos de transferencia + DataAnnotations (validación)
│   ├── Mapping/          Perfil de AutoMapper (Entidad ↔ DTO)
│   ├── Models/Entities/  Entidades de la base de datos
│   ├── Data/             DbContext, migraciones y datos iniciales (DbSeeder)
│   ├── Configuration/    Roles y opciones tipadas (appsettings / variables de entorno)
│   ├── Views/            Vistas Razor + Bootstrap 5
│   └── wwwroot/          CSS, JavaScript, audios e íconos
├── tests/VetCitas.Tests/ 31 pruebas: reglas de negocio, pagos, mapeo y concurrencia
├── deploy/               Script de despliegue en Azure
└── docs/                 Diseño técnico (modelo entidad-relación y arquitectura)
```

## Ejecutar en local

**Requisitos:** [.NET 10 SDK](https://dotnet.microsoft.com/download) y SQL Server (o LocalDB).

```powershell
git clone https://github.com/fef159/Vet-Net-final.git
cd Vet-Net-final/src/VetCitas.Web

# 1. Secretos locales (NO se suben a Git). Elige la contraseña del administrador y de los usuarios demo.
dotnet user-secrets set "Seed:AdminPassword" "TuClave123"
dotnet user-secrets set "Seed:DemoPassword"  "TuClave123"

# 2. Iniciar la aplicación
dotnet run --launch-profile http
```

Abre <http://localhost:5205> (con el perfil `https`: <https://localhost:7098>).

> La cadena de conexión de desarrollo está en `appsettings.Development.json` (SQL Server local con autenticación de
> Windows). Al iniciar, la aplicación aplica las migraciones y carga los datos de demostración automáticamente.

## Usuarios de demostración

Todos usan la contraseña que definiste en `Seed:DemoPassword` (el administrador usa `Seed:AdminPassword`).

| Rol | Correos |
|---|---|
| Administrador | `admin@vetcitas.test` |
| Veterinario | `vet1@vetcitas.test`, `vet2@vetcitas.test`, `vet3@vetcitas.test` |
| Cliente | `cliente1@vetcitas.test` … `cliente4@vetcitas.test` |

## Pruebas

```powershell
dotnet test
```

La prueba de concurrencia se ejecuta contra un SQL Server local; si no hay uno disponible, se omite automáticamente.

## Pasarela de pago simulada

| Caso | Número de tarjeta |
|---|---|
| ✅ Aprobada | `4111 1111 1111 1111` |
| ❌ Rechazada | `4000 0000 0000 0002` |

Usa cualquier fecha de vencimiento futura y un CVV de 3 dígitos. No se realiza ningún cobro real, y nunca se guarda el
número completo de la tarjeta ni el CVV (solo los últimos 4 dígitos).

## Variables de entorno

Ningún secreto está en el código. En producción se definen como variables de entorno, donde el doble guion bajo (`__`)
reemplaza a `:`. Plantilla completa en [`.env.example`](.env.example).

| Variable | Descripción |
|---|---|
| `ConnectionStrings__Default` | Cadena de conexión a SQL Server / Azure SQL (**obligatoria**) |
| `Seed__AdminEmail` | Correo del administrador inicial (por defecto `admin@vetcitas.test`) |
| `Seed__AdminPassword` | Contraseña del administrador inicial (si falta, no se crea) |
| `Seed__DatosDemo` / `Seed__DemoPassword` | Cargar datos de demostración y su contraseña |
| `AutoMapper__LicenseKey` | Licencia comunitaria de AutoMapper (opcional) |
| `Clinica__ZonaHoraria`, `Clinica__Cultura` | Zona horaria y cultura (por defecto `America/Lima`, `es-PE`) |
| `Clinica__HoraApertura`, `Clinica__HoraCierre`, `Clinica__IntervaloMinutos` | Horario de atención (por defecto 9, 18 y 30) |
| `Database__MigrateOnStartup` | `false` para no aplicar migraciones al iniciar |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | `true` cuando la app está detrás de un proxy o Docker |

## Despliegue en Azure

El script [`deploy/desplegar-azure.ps1`](deploy/desplegar-azure.ps1) crea todo lo necesario (grupo de recursos, Azure
SQL serverless gratuito y App Service F1 en Linux), configura las variables de entorno y publica la aplicación.
Requiere Azure CLI con sesión iniciada (`az login`) y el .NET 10 SDK.

```powershell
./deploy/desplegar-azure.ps1
```

Las contraseñas se generan automáticamente y se guardan solo en Azure y en `deploy/.secretos-azure.txt` (ignorado por Git).

## Documentación técnica

El modelo entidad-relación y las decisiones de diseño están en [`docs/DISENO-TECNICO.md`](docs/DISENO-TECNICO.md).
