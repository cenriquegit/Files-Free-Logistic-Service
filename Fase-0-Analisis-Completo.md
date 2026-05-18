# Informe de Análisis del Ecosistema NeoPlus – Fase 0

**Fecha:** 2026-05-12  
**Proyecto:** NeoPlus Business Suite  
**Objetivo:** Análisis completo del frontend Blazor, microservicio de referencia (humanresources-service), librería de componentes (blazor-components) y estado actual de logistics-service para determinar reutilización, patrones a seguir y nuevas piezas a crear.

---

## 1. Análisis del Frontend – `Client.Web.Blazor`

**Ruta:** `~/projects/neoplus-business-suite/src/clients/Client.Web.Blazor`

### 1.1 Estructura general

```
Client.Web.Blazor/
├── Features/
│   ├── Auth/                    ← Login, autenticación
│   │   ├── Pages/               ← Login.razor, _Imports.razor
│   │   └── Services/            ← AuthenticationService.cs, AuthenticationDelegatingHandler.cs
│   ├── CoreConfiguration/       ← Configuración principal del sistema
│   │   ├── Pages/               ← 11 páginas (BranchOffices, Catalogs, Company, Departments, etc.)
│   │   └── Services/            ← CoreConfigurationService, MockCoreConfigurationDataProvider
│   ├── Home/                    ← Página de inicio
│   │   └── Pages/               ← Home.razor
│   ├── Logistics/               ← Módulo de Logística
│   │   ├── Models/              ← LogisticsModels.cs (modelos planos del frontend)
│   │   └── Pages/               ← 34 componentes de sección
│   └── Modules/                 ← Selección de módulos
│       └── Pages/               ← ModuleSelection.razor
├── Layout/
│   ├── MainLayout.razor         ← Layout raíz (solo renderiza @Body)
│   ├── MainLayout.razor.css
│   ├── NavMenu.razor            ← Menú de navegación (Home, Counter, Weather - esqueleto)
│   └── NavMenu.razor.css
├── Pages/
│   └── NotFound.razor           ← Página 404
├── Shared/
│   └── Authorization/           ← Lógica de autorización
│       ├── Services/            ← ISessionVerifier, ApiSessionVerifier
│       └── ViewModels/          ← BlazorLoginViewModel
├── wwwroot/
│   ├── client-settings.json     ← Configuración de runtime (gateway, tenant, etc.)
│   ├── client-settings.Development.json
│   ├── css/
│   ├── js/
│   └── index.html
├── _Imports.razor
├── App.razor                    ← Router con MainLayout como default
├── Program.cs                   ← Entrypoint Blazor WASM
├── NeoPlus.Blazor.Web.csproj
├── LogisticModule.md            ← Guía de diseño de UI (Ribbon) para Logística
└── Client.Web.Blazor.sln
```

### 1.2 Páginas/Full-pages de Logística existentes

Todas las secciones se renderizan dentro de `LogisticsContent.razor` mediante un `switch` controlado por `_activeSection`. No hay sub-rutas independientes — todo vive bajo `@page "/logistics"`.

| Sección | Componente | Propósito |
|---------|-----------|-----------|
| `dashboard` | `DashboardSection.razor` | KPIs, alertas operativas, cards de flota y stock |
| `provider-list` | `ProviderListSection.razor` | Listado de proveedores |
| `supplier-edit` | `SupplierEditSection.razor` + `.razor.cs` | Formulario de edición de proveedor |
| `provider-detail` | `ProviderDetailSection.razor` | Detalle de proveedor |
| `purchase-order-list` | `PurchaseOrderListSection.razor` | Bandeja de órdenes de compra |
| `purchase-order-edit` | `PurchaseOrderEditSection.razor` | Editor de OC |
| `quotation-edit` | `QuotationEditSection.razor` | Editor de cotización |
| `requisition-edit` | `RequisitionEditSection.razor` | Editor de requerimiento |
| `evaluate-quote` | `EvaluateQuoteSection.razor` | Evaluación y aprobación de cotizaciones |
| `receiving` | `ReceivingSection.razor` | Recepción de mercadería |
| `receiving-inbox` | `ReceivingInboxSection.razor` | Bandeja de recepciones |
| `warehouse` | `WarehouseOverviewSection.razor` | Visión general del almacén |
| `warehouse-new` | `WarehouseEditSection.razor` | Edición de almacén (full-screen) |
| `stock` | `StockSection.razor` | Consulta de stock |
| `pecosa-list` | `PecosaListSection.razor` | Listado de PECOSAS |
| `pecosa-edit` | `PecosaEditSection.razor` | Editor de PECOSA |
| `transfers` | `TransferSection.razor` | Transferencias entre almacenes |
| `picking` | `PickingSection.razor` | Preparación de picking |
| `dispatch` | `DispatchSection.razor` | Despacho y guías |
| `inventory-adjustments` | `InventoryAdjustmentsSection.razor` | Ajustes de inventario |
| `vehicle-list` | `VehicleListSection.razor` | Listado de vehículos |
| `vehicle-detail` | `VehicleDetailSection.razor` | Detalle de vehículo |
| `vehicle-documents` | `VehicleDocumentsSection.razor` | Documentos vehiculares |
| `maintenance` | `MaintenanceSection.razor` | Mantenimiento de flota |
| `fuel` | `FuelSection.razor` | Registro de combustible |
| `fuel-history` | `FuelHistorySection.razor` | Historial de combustible |
| `approvals` | `ApprovalsInboxSection.razor` | Bandeja de aprobaciones |
| `quality-control` | `QualityControlSection.razor` | Control de calidad |
| `expirations` | `ExpirationsSection.razor` | Documentos por vencer |
| `catalogs` | `LogisticsCatalogsSection.razor` | Catálogos del módulo |
| `audit` | `LogisticsAuditSection.razor` | Auditoría de cambios |

### 1.3 Componentes reutilizables existentes

No hay componentes compartidos propios en `Client.Web.Blazor/Shared/` (solo tiene `Authorization/`). Toda la reutilización viene de la librería `blazor-components` (NeoPlus.UiKit.Web).

**Componentes disponibles en NeoPlus.UiKit.Web:**

| Categoría | Componentes |
|-----------|------------|
| **Tablas/Grids** | `NeoGrid`, `NeoEditableGrid`, `NeoGridColumn`, `NeoGridTemplateColumn`, `NeoGridAggregateColumn` |
| **Formularios** | `NeoForm`, `NeoFormBody`, `NeoFormFooter`, `NeoFormHeader`, `NeoFormGrid`, `NeoField`, `NeoFieldGroup` |
| **Inputs** | `NeoTextField`, `NeoNumberField`, `NeoCurrencyField`, `NeoPercentageField`, `NeoDatePicker`, `NeoDateRangePicker`, `NeoSelect`, `NeoAutocomplete`, `NeoTextArea`, `NeoCheckbox`, `NeoRadioGroup`, `NeoToggle`, `NeoTimeField` |
| **Upload/Archivos** | `NeoAttachmentPanel` (drag & drop, validación tipo/tamaño, máximo archivos) |
| **Diálogos modales** | `NeoDialog`, `NeoConfirmDialog`, `NeoDrawer`, `NeoPopover` |
| **Secciones colapsables** | `NeoAccordion`, `NeoAccordionItem`, `NeoSection`, `NeoPanel`, `NeoFilterPanel` |
| **Maestro-detalle** | `NeoSplitView`, `NeoMasterDetailPage`, `NeoContextPanel` |
| **Indicadores de estado** | `NeoStatusBadge`, `NeoBadge`, `NeoTag`, `NeoAlert`, `NeoInlineMessage`, `NeoCompliancePanel` |
| **Bandejas operativas** | `NeoOperationalTray`, `NeoApprovalBanner`, `NeoApprovalGuard` |
| **Seguridad/permisos** | `NeoAuthorize`, `NeoVisibilityGuard`, `NeoSessionGuard`, `NeoReadonlyGuard`, `NeoActionGuard` |
| **Layout de página** | `NeoRibbonPage`, `NeoCrudPage`, `NeoPageHeader`, `NeoMainShell`, `NeoRibbon`, `NeoRibbonTab`, `NeoRibbonGroup`, `NeoRibbonButton` |
| **Acciones/botones** | `NeoButton`, `NeoIconButton`, `NeoLinkButton`, `NeoSplitButton`, `NeoCommandButton`, `NeoQuickActions` |
| **Estados de carga** | `NeoSkeleton`, `NeoEmptyState`, `NeoProgressOverlay` |
| **Notificaciones** | `NeoToast`, `NeoAlert` |
| **Paneles especializados** | `NeoAuditPanel`, `NeoSummarySurface`, `NeoSummaryCard`, `NeoStatCard`, `NeoAttachmentPanel`, `NeoCompliancePanel`, `NeoTimeline`, `NeoTransactionSummary` |

**Componentes que FALTAN:**
- Visor de XML (facturas electrónicas, comprobantes)
- Tabla comparativa de cotizaciones (comparación lado a lado)
- Selector de producto con stock en tiempo real
- Indicador de nivel de stock con barra de progreso
- Lector de código de barras

### 1.4 Estilo y librerías utilizadas

- **Librería UI principal:** `Microsoft.FluentUI.AspNetCore.Components` + `Microsoft.FluentUI.AspNetCore.Components.Icons`
- **Componentes propios:** `NeoPlus.UiKit.Web` (wrappers institucionales sobre Fluent UI)
- **Framework CSS:** Fluent UI (Microsoft) con CSS personalizado `neoplus-uikit.css`
- **Estilo visual consistente:** `NeoRibbonPage` como shell, `NeoPageHeader` para títulos, `NeoSection`/`NeoPanel` para agrupación, `NeoForm` para formularios, `NeoCard` para tarjetas
- **Colores de estado:**
  - 🔴 Rojo (`#d13438`) → Vencido/Crítico
  - 🟡 Amarillo (`#d19c00`) → Atención/Por vencer
  - 🟢 Verde (`#107c10`) → Normal/Vigente
  - ⚪ Gris → Inactivo/Deshabilitado

### 1.5 Navegación y ruteo

- **Definición de rutas:** Atributo `@page` en componentes Razor
  - `@page "/logistics"` → `LogisticsPage.razor`
  - `@page "/login"` → `Login.razor`
  - `@page "/core-configuration"` → `CoreConfigurationPage.razor`
  - `@page "/"` → Home (desde `Home.razor`)
- **Router:** `App.razor` con `<Router AppAssembly="@typeof(App).Assembly" NotFoundPage="typeof(Pages.NotFound)">`
- **Layout por defecto:** `MainLayout` (solo renderiza `@Body`, layout mínimo)
- **Menú de navegación:** `NavMenu.razor` con `NavLink` (Home, Counter, Weather) — esqueleto básico
- **Navegación interna en Logística:** Sistema propio basado en `_activeSection` (string) con `switch` sobre `LogisticsContent.razor`. No hay sub-rutas de Blazor.
- **App Launcher:** Botones que invocan `neoOpenModule(url)` via JS interop para cambiar entre módulos
- **NavigationManager:** Usado en login para redirigir después de autenticación

### 1.6 Comunicación con backend

**Configuración en `Program.cs`:**

```csharp
// HttpClient genérico (sin nombre)
builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

// HttpClient para auth con delegating handler
builder.Services.AddScoped(sp => {
    var settings = sp.GetRequiredService<ClientRuntimeSettings>();
    var loginState = sp.GetRequiredService<LoginPresentationState>();
    var handler = new AuthenticationDelegatingHandler(settings, loginState) { InnerHandler = new HttpClientHandler() };
    return new HttpClient(handler) { BaseAddress = new Uri(new Uri(settings.GatewayBaseUrl), "auth/") };
});
```

**Patrones identificados:**
- `AuthenticationDelegatingHandler` agrega header `Authorization: Bearer` automáticamente
- `X-Tenant-Token` se configura desde el login y se almacena en `TenantProfileService`
- Gateway URL configurable via `client-settings.json` (producción: `https://api-gateway-dev.neoplus.pe/`, development: `https://api-gateway-dev.infinitus.pe/`)
- No hay un `ApiClient` genérico que encapsule todas las peticiones HTTP
- Los servicios se inyectan directamente en las páginas (ej. `AuthenticationService`, `CoreConfigurationService`)

### 1.7 Organización del código

**Patrón:** MVVM ligero

```
Página (Razor) → ViewModel → Service/WorkflowCoordinator → API/HttpClient
```

**Ejemplo del flujo de login:**
```
Login.razor
  → BlazorLoginViewModel (en Shared.Authorization.ViewModels)
    → LoginWorkflowCoordinator (en Shared.DomainUi.Workflows)
      → IAuthenticationService → HttpClient
```

**DTOs:**
- **Frontend models:** En `Features/Logistics/Models/LogisticsModels.cs` (modelos planos: `Provider`, `PurchaseOrder`, `Vehicle`, etc.)
- **Shared Contracts:** `NeoPlus.Shared.Contracts` para DTOs compartidos entre canales
- **Presentation Models:** `NeoPlus.Shared.Presentation.Models` (ej. `EvaluateQuotePresentationModel`)

**Validación:**
- `DataAnnotations` en el servidor (`[Required]`, `[StringLength]`, `[EmailAddress]`)
- `FluentValidation` en el frontend (`NeoPlus.Shared.Validation`, ej. `EvaluateQuoteValidator`)

**Shared.Core (librerías de lógica compartida):**
- `NeoPlus.Shared.Contracts/` — DTOs, interfaces, record structs
- `NeoPlus.Shared.Presentation/` — Presentation models, base ViewModels
- `NeoPlus.Shared.DomainUi/` — Workflow coordinators, orchestrators
- `NeoPlus.Shared.ApplicationState/` — Sesión, tenant, favoritos
- `NeoPlus.Shared.Validation/` — Validadores FluentValidation

---

## 2. Análisis del microservicio de referencia – `humanresources-service`

**Ruta:** `~/projects/neoplus-business-suite/src/services/humanresources-service`

### 2.1 Estructura de capas (Arquitectura Hexagonal)

```
HumanResourcesService.sln
├── HumanResourcesService.API/           ← Capa de entrada/adaptador primario
│   ├── Controllers/
│   │   ├── WorkersController.cs
│   │   ├── JobsController.cs
│   │   ├── JobAreasController.cs
│   │   ├── WorkerGeolocationsController.cs
│   │   ├── AgencyGoalsController.cs
│   │   ├── AnalystGoalsController.cs
│   │   ├── CompanyGoalsController.cs
│   │   ├── GoalMatricesController.cs
│   │   ├── CanonicalWorkersController.cs
│   │   └── CanonicalHrCatalogsController.cs
│   ├── DTOs/
│   │   ├── Requests/                    ← 8 request DTOs (Create*, Update*)
│   │   └── Responses/                   ← 4 response DTOs
│   ├── Middleware/
│   │   ├── ExceptionHandlingMiddleware.cs
│   │   └── TenantMiddleware.cs
│   ├── OpenApi/
│   │   └── RemoveSecuritySchemesTransformer.cs
│   ├── Program.cs
│   ├── appsettings.json
│   └── appsettings.Development.json
│
├── HumanResourcesService.Core/         ← Capa de dominio
│   ├── Configuration/
│   │   └── TenantConfiguration.cs
│   ├── Constants/
│   │   └── ErrorCodes.cs               ← 40+ códigos de error
│   ├── DTOs/                            ← DTOs de consulta/filtro
│   │   ├── WorkerFilterDto.cs
│   │   ├── JobFilterDto.cs
│   │   ├── WorkerFamiliarFilterDto.cs
│   │   └── WorkerGeolocationDto.cs
│   ├── Enums/
│   ├── Exceptions/
│   │   ├── ApiException.cs             ← Clase base
│   │   ├── NotFoundException.cs
│   │   ├── ValidationException.cs
│   │   └── ConflictException.cs
│   ├── Interfaces/                     ← 16 interfaces
│   │   ├── IRepository.cs              ← IRepository<T> genérico
│   │   ├── IUnitOfWork.cs
│   │   ├── IWorkerService.cs
│   │   ├── IJobService.cs
│   │   ├── IJobAreaService.cs
│   │   ├── ITenantConnectionResolver.cs
│   │   ├── IApplicationDbContextFactory.cs
│   │   ├── IIdentityServiceClient.cs
│   │   └── ... más interfaces de servicio
│   ├── Models/                          ← 14 entidades de dominio
│   │   ├── Worker.cs
│   │   ├── WorkerFamiliar.cs
│   │   ├── Job.cs
│   │   ├── JobArea.cs
│   │   ├── CanonicalWorker.cs
│   │   ├── CanonicalJobPosition.cs
│   │   ├── CanonicalJobArea.cs
│   │   ├── CanonicalWorkerAgencyAssignment.cs
│   │   ├── AgencyGoal.cs
│   │   ├── AnalystGoal.cs
│   │   ├── CompanyGoal.cs
│   │   ├── GoalMatrix.cs
│   │   ├── GoalMatrixLine.cs
│   │   └── WorkerGeolocation.cs
│   └── Services/                        ← 4 implementaciones de dominio
│       └── WorkerService.cs, JobService.cs, JobAreaService.cs, WorkerFamiliarService.cs
│
├── HumanResourcesService.Infrastructure/  ← Capa de infraestructura
│   ├── Data/
│   │   └── ApplicationDbContext.cs
│   ├── Repositories/
│   │   ├── BaseRepository.cs
│   │   └── UnitOfWork.cs
│   └── Services/                        ← 10 implementaciones concretas
│       ├── TenantConnectionResolver.cs
│       ├── ApplicationDbContextFactory.cs
│       ├── WorkerService.cs (no existe aquí — está en Core)
│       ├── IdentityServiceClient.cs
│       ├── CanonicalWorkerService.cs
│       ├── CanonicalHrCatalogService.cs
│       ├── AgencyGoalService.cs
│       ├── AnalystGoalService.cs
│       ├── CompanyGoalService.cs
│       ├── GoalMatrixService.cs
│       └── WorkerGeolocationService.cs
│
└── HumanResourcesService.Tests/
    └── UnitTest1.cs                     ← Esqueleto
```

### 2.2 Ejemplo concreto: `WorkersController.cs`

**Atributos:**
```csharp
[ApiController]
[Route("api/v1/workers")]
public class WorkersController : ControllerBase
```

**Inyección de dependencias:**
```csharp
public WorkersController(
    IWorkerService workerService,
    IWorkerFamiliarService workerFamiliarService,
    ILogger<WorkersController> logger)
```

**Endpoints:**
| Método | Ruta | Parámetros | Respuesta |
|--------|------|------------|-----------|
| `GET` | `/api/v1/workers` | `[FromQuery] WorkerFilterDto` | `Ok(IEnumerable<WorkerResponse>)` |
| `GET` | `/api/v1/workers/{workId}` | Route `workId` | `Ok(WorkerResponse)` |
| `POST` | `/api/v1/workers` | `[FromBody] CreateWorkerRequest` | `CreatedAtAction` |
| `PATCH` | `/api/v1/workers/{workId}` | Route + `[FromBody] UpdateWorkerRequest` | `NoContent()` |
| `DELETE` | `/api/v1/workers/{workId}` | Route | `NoContent()` |
| `GET` | `/api/v1/workers/{workId}/family-members` | Route + `[FromQuery] WorkerFamiliarFilterDto` | `Ok(IEnumerable<WorkerFamiliarResponse>)` |
| `POST` | `/api/v1/workers/{workId}/family-members` | Route + `[FromBody]` | `CreatedAtAction` |
| `PATCH` | `/api/v1/workers/{workId}/family-members/{wofaid}` | Route + `[FromBody]` | `NoContent()` |
| `DELETE` | `/api/v1/workers/{workId}/family-members/{wofaid}` | Route | `NoContent()` |

**Patrones observados:**
- **Sin MediatR** — servicios inyectados directamente
- **Manejo de errores:** try/catch en controlador que lanza excepciones personalizadas
- **Mapeo:** Métodos manuales `MapToWorkerResponse()` / `MapToWorkerFamiliarResponse()` en el controlador
- **Excepciones mapeadas:** `KeyNotFoundException` → `NotFoundException`, `InvalidOperationException` → `ConflictException`
- **Códigos de error:** Constantes de `ErrorCodes.cs` (ej. `WORKER_NOT_FOUND`, `CONFLICT`, `DUPLICATE_FAMILIAR`)

### 2.3 Configuración de la API en `Program.cs`

```csharp
// 1. Configuración adicional
builder.Configuration
    .AddJsonFile("appsettings.Local.json", optional: true)
    .AddJsonFile("/app/config/tenants.json", optional: true);

// 2. Servicios base
builder.Services.AddControllers();
builder.Services.AddOpenApi(options => {
    options.AddDocumentTransformer<RemoveSecuritySchemesTransformer>();
});
builder.Services.AddCors(options => {
    options.AddDefaultPolicy(policy => {
        policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader();
    });
});
builder.Services.AddHttpContextAccessor();

// 3. Configuración de tenants (singleton)
var tenantsSection = builder.Configuration.GetSection("Tenants");
var tenants = tenantsSection.Get<Dictionary<string, string>>();
builder.Services.AddSingleton<TenantConfiguration>(sp => {
    return new TenantConfiguration { Tenants = tenants ?? new Dictionary<string, string>() };
});
builder.Services.Configure<TenantConfiguration>(tenantsSection);

// 4. Servicios de tenencia
builder.Services.AddScoped<ITenantConnectionResolver, TenantConnectionResolver>();
builder.Services.AddScoped<IApplicationDbContextFactory, ApplicationDbContextFactory>();

// 5. DbContext (factory pattern para multi-tenencia)
builder.Services.AddScoped<ApplicationDbContext>(sp => {
    var factory = sp.GetRequiredService<IApplicationDbContextFactory>();
    return (ApplicationDbContext)factory.CreateDbContext();
});
builder.Services.AddScoped<DbContext>(sp => sp.GetRequiredService<ApplicationDbContext>());

// 6. Repositorios
builder.Services.AddScoped<IRepository<Worker>, BaseRepository<Worker>>();
builder.Services.AddScoped<IRepository<WorkerFamiliar>, BaseRepository<WorkerFamiliar>>();
builder.Services.AddScoped<IRepository<Job>, BaseRepository<Job>>();
builder.Services.AddScoped<IRepository<JobArea>, BaseRepository<JobArea>>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// 7. Servicios de negocio (todos Scoped)
builder.Services.AddScoped<IWorkerService, WorkerService>();
builder.Services.AddScoped<IWorkerFamiliarService, WorkerFamiliarService>();
builder.Services.AddScoped<IJobService, JobService>();
builder.Services.AddScoped<IJobAreaService, JobAreaService>();
builder.Services.AddScoped<ICanonicalWorkerService, CanonicalWorkerService>();
builder.Services.AddScoped<ICanonicalHrCatalogService, CanonicalHrCatalogService>();
builder.Services.AddScoped<IAgencyGoalService, AgencyGoalService>();
builder.Services.AddScoped<IAnalystGoalService, AnalystGoalService>();
builder.Services.AddScoped<ICompanyGoalService, CompanyGoalService>();
builder.Services.AddScoped<IGoalMatrixService, GoalMatrixService>();
builder.Services.AddScoped<IWorkerGeolocationService, WorkerGeolocationService>();

// 8. Cliente HTTP externo
builder.Services.AddHttpClient<IIdentityServiceClient, IdentityServiceClient>((provider, client) => {
    var configuration = provider.GetRequiredService<IConfiguration>();
    client.BaseAddress = new Uri(configuration["IdentityService:BaseUrl"] ?? "http://localhost:5070");
});

// 9. Middleware pipeline
var app = builder.Build();
app.MapOpenApi();
app.MapScalarApiReference();
app.UseMiddleware<RequestIdMiddleware>();
app.UseMiddleware<ExceptionHandlingMiddleware>();
app.UseCors();
app.UseMiddleware<TenantMiddleware>();
app.MapControllers();
app.Run();
```

### 2.4 Modelos y Base de Datos

**Características de las entidades:**

```csharp
[Table("worker")]
public class Worker
{
    [Key]
    [Column("workid")]
    public int WorkId { get; set; }

    [Required]
    [Column("wenstid", TypeName = "char(2)")]
    public string EntityStatusId { get; set; } = "AC";

    // ... más columnas con data annotations

    // Navigation properties
    public virtual Job? Job { get; set; }
    public virtual Worker? Recorder { get; set; }
    public virtual ICollection<WorkerFamiliar>? Familiars { get; set; }
}
```

**Hallazgos clave:**
- **Entidades de dominio = Modelos EF** — no hay separación entre entidades de dominio y entidades de EF Core
- **`ApplicationDbContext`** en `Infrastructure/Data` — no hereda de ninguna clase base
- **Multi-tenencia:** No se usa filtro global ni columna `TenantId`. Se usa **factory pattern**: cada petición resuelve la connection string según el header `X-Tenant-Token` y crea un DbContext independiente apuntando a la BD del tenant correspondiente
- **Migraciones:** No se encontraron carpetas de migraciones
- **Proveedor de BD:** PostgreSQL via `UseNpgsql()`

### 2.5 Servicios de negocio e inyección de dependencias

**Patrón Repositorio + Unit of Work:**

```csharp
// IRepository<T> — genérico
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate);
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);         // Soft delete si tiene Status bool
    Task<bool> ExistsAsync(int id);
    Task<int> CountAsync();
    Task<int> CountAsync(Expression<Func<T, bool>> predicate);
}
```

**BaseRepository** implementa todas las operaciones con EF Core. `DeleteAsync` hace soft delete si la entidad tiene propiedad `Status` bool.

**UnitOfWork:**
```csharp
public interface IUnitOfWork : IDisposable
{
    IRepository<Worker> Workers { get; }
    IRepository<WorkerFamiliar> WorkerFamiliars { get; }
    IRepository<Job> Jobs { get; }
    IRepository<JobArea> JobAreas { get; }
    Task<int> SaveChangesAsync();
    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}
```

**Implementación de servicios de negocio** (ej. `WorkerService`):
- Se inyecta `IUnitOfWork` + clientes externos necesarios
- Validaciones de negocio antes de crear/actualizar
- Manejo de transacciones explícitas con `Begin/Commit/Rollback`
- Llamadas a servicios externos via interfaces tipo `IIdentityServiceClient`

### 2.6 Eventos y mensajería

- **No existe carpeta `Events`** en `HumanResourcesService.Core`
- **No hay RabbitMQ** ni ningún otro sistema de mensajería
- **No hay patrón Outbox** implementado
- **No hay publicadores/consumidores** de eventos de integración

### 2.7 Generación de documentos

- **No hay generación de PDFs** en `humanresources-service`
- **No hay comunicación directa** con `export-service`
- No se encontró ningún `IExportServiceClient` o similar

---

## 3. Análisis de la librería de componentes – `blazor-components`

**Ruta:** `~/projects/blazor-components`

### 3.1 Estructura

```
blazor-components/
├── NeoPlus.UiKit.Web/
│   └── Components/
│       ├── Actions/           ← 12 archivos
│       ├── Data/              ← 5 archivos
│       ├── Inputs/            ← 18 archivos
│       ├── Layout/            ← 39 archivos
│       ├── Overlays/          ← 10 archivos
│       ├── Presentation/      ← 36 archivos
│       ├── Security/          ← 5 archivos
│       ├── Template/          ← 2 archivos
│       └── Templates/         ← 4 archivos
├── NeoPlus.Shared.Contracts/
├── NeoPlus.Shared.Presentation/
├── NeoPlus.Shared.DomainUi/
├── NeoPlus.Shared.ApplicationState/
├── NeoPlus.Shared.Validation/
├── Client.Blazor/
├── Docs/
├── Errors/
├── GUIA_COMPONENTES.md        ← 1246 líneas de documentación
├── CHANGELOG.md
├── LOG_IMPLEMENTACION.md
└── NeoPlus.slnx
```

### 3.2 Componentes relevantes para Logística (con parámetros clave)

| Componente | Archivo | Parámetros principales |
|-----------|---------|----------------------|
| **NeoGrid** | `Data/NeoGrid.razor` | `Items`, `TGridItem`, `UseReportLayout`, `Height`, `MinWidth`, `UseAggregateSummary`, `AggregateColumns`, `SummaryColumnsTemplate` |
| **NeoEditableGrid** | `Data/NeoEditableGrid.razor` | `Items`, `TGridItem`, `UseAggregateSummary`, `AggregateColumns` |
| **NeoGridColumn** | `Data/NeoGridColumn.razor` | `TGridItem`, `TProp`, `Property`, `Title`, `Sortable`, `Align`, `Format`, `Width` |
| **NeoGridTemplateColumn** | `Data/NeoGridTemplateColumn.razor` | `TGridItem`, `Title`, `Align`, `Width`, `ChildContent` |
| **NeoSelect** | `Inputs/NeoSelect.razor` | `TValue`, `Items`, `@bind-Value`, `OptionText`, `OptionTemplate` |
| **NeoAutocomplete** | `Inputs/NeoAutocomplete.razor` | Búsqueda con autocompletado y template |
| **NeoTextField** | `Inputs/NeoTextField.razor` | `@bind-Value`, `Placeholder`, `ReadOnly`, `TextFieldType` |
| **NeoNumberField** | `Inputs/NeoNumberField.razor` | `TValue`, `@bind-Value`, `Min`, `Max`, `Step` |
| **NeoCurrencyField** | `Inputs/NeoCurrencyField.razor` | `@bind-Value`, `CurrencySymbol`, `Step` |
| **NeoPercentageField** | `Inputs/NeoPercentageField.razor` | `@bind-Value`, `Min`, `Max`, `Step` |
| **NeoDatePicker** | `Inputs/NeoDatePicker.razor` | `@bind-Value`, `Label`, `Placeholder`, `ReadOnly` |
| **NeoDateRangePicker** | `Inputs/NeoDateRangePicker.razor` | `@bind-StartValue`, `@bind-EndValue`, `StartLabel`, `EndLabel` |
| **NeoTextArea** | `Inputs/NeoTextArea.razor` | `@bind-Value`, `Rows`, `Maxlength`, `Placeholder`, `Resize` |
| **NeoCheckbox** | `Inputs/NeoCheckbox.razor` | `@bind-Value`, `ThreeState` |
| **NeoRadioGroup** | `Inputs/NeoRadioGroup.razor` | `TValue`, `@bind-Value`, `Options` |
| **NeoToggle** | `Inputs/NeoToggle.razor` | `@bind-Value` |
| **NeoField** | `Layout/NeoField.razor` | `Label`, `Required`, `ChildContent` |
| **NeoFieldGroup** | `Layout/NeoFieldGroup.razor` | `Columns`, `Gap`, `Align`, `Responsive` |
| **NeoForm** | `Layout/NeoForm.razor` | `ChildContent` |
| **NeoFormHeader** | `Layout/NeoFormHeader.razor` | `Title`, `Subtitle`, `Status`, `ChildContent` |
| **NeoFormBody** | `Layout/NeoFormBody.razor` | `EnableScroll`, `Loading` |
| **NeoFormFooter** | `Layout/NeoFormFooter.razor` | `Sticky`, `JustifyContent`, `ShowDivider` |
| **NeoSection** | `Layout/NeoSection.razor` | `Title`, `Class`, `ChildContent` |
| **NeoPanel** | `Layout/NeoPanel.razor` | `Title`, `Subtitle`, `Elevated`, `ChildContent` |
| **NeoCard** | `Layout/NeoCard.razor` | `Title`, `Style`, `ChildContent`, `FooterContent` |
| **NeoAccordion** | `Layout/NeoAccordion.razor` | `ChildContent` |
| **NeoAccordionItem** | `Layout/NeoAccordionItem.razor` | `Title`, `Expanded`, `ChildContent` |
| **NeoRibbonPage** | `Templates/NeoRibbonPage.razor` | `Title`, `Subtitle`, `RibbonTabs`, `MainContent`, `LeftPanelContent`, `RightPanelContent`, `ShowLeftPanel`, `ShowRibbon`, `AppLauncherItems` |
| **NeoRibbon** | `Layout/NeoRibbon.razor` | `ActiveIndicatorColor`, `ButtonHoverBackgroundColor` |
| **NeoRibbonTab** | `Layout/NeoRibbonTab.razor` | `Id`, `Title`, `ChildContent` (NeoRibbonGroup) |
| **NeoRibbonGroup** | `Layout/NeoRibbonGroup.razor` | `Title`, `ChildContent` (NeoRibbonButton) |
| **NeoRibbonButton** | `Actions/NeoRibbonButton.razor` | `Text`, `Icon`, `OnClick` |
| **NeoContextPanel** | `Layout/NeoContextPanel.razor` | `Title`, `Placement` (Left/Right), `@bind-Collapsed`, `Width` |
| **NeoFilterPanel** | `Layout/NeoFilterPanel.razor` | `Title`, `@bind-Collapsed`, `OnApply`, `OnReset`, `Collapsible` |
| **NeoSearchPanel** | `Layout/NeoSearchPanel.razor` | `Placeholder`, `@bind-SearchText`, `OnSearch`, `EnableRecentSearches`, `AdvancedSearchTemplate` |
| **NeoCrudPage** | `Layout/NeoCrudPage.razor` | `TGridItem`, `Title`, `OnLoadData`, `Items`, `TotalCount`, `PageSize`, `FiltersTemplate`, `GridColumnsTemplate` |
| **NeoSplitView** | `Layout/NeoSplitView.razor` | `PrimarySize`, `SecondarySize`, `Orientation`, `Resizable`, `InitialPrimaryWidth`, `PrimaryContent`, `SecondaryContent` |
| **NeoMasterDetailPage** | `Template/NeoMasterDetailPage.razor` | Plantilla maestro-detalle |
| **NeoDialog** | `Overlays/NeoDialog.razor` | `@bind-Visible`, `Title`, `AriaLabel`, `ChildContent`, `FooterContent` |
| **NeoConfirmDialog** | `Overlays/NeoConfirmDialog.razor` | `@bind-Visible`, `Title`, `Message`, `ConfirmText`, `CancelText`, `OnConfirm` |
| **NeoDrawer** | `Overlays/NeoDrawer.razor` | `@bind-Visible`, `Title`, `Width`, `ChildContent`, `FooterContent` |
| **NeoToast** | `Overlays/NeoToast.razor` | `Position`, `Timeout` |
| **NeoProgressOverlay** | `Overlays/NeoProgressOverlay.razor` | `Visible`, `Message`, `ChildContent` |
| **NeoPopover** | `Overlays/NeoPopover.razor` | `AnchorId`, `@bind-Open`, `ChildContent` |
| **NeoTooltip** | `Overlays/NeoTooltip.razor` | `Anchor`, `Text` |
| **NeoButton** | `Actions/NeoButton.razor` | `Appearance`, `OnClick`, `Disabled`, `IconStart`, `ChildContent` |
| **NeoIconButton** | `Actions/NeoIconButton.razor` | `Title`, `Icon`, `Disabled`, `OnClick` |
| **NeoLinkButton** | `Actions/NeoLinkButton.razor` | `Text`, `Href`, `Target` |
| **NeoSplitButton** | `Actions/NeoSplitButton.razor` | `Text`, `Appearance`, `OnClick`, `Items` |
| **NeoCommandButton** | `Actions/NeoCommandButton.razor` | `Text`, `Description`, `IconStart`, `OnClick` |
| **NeoQuickActions** | `Actions/NeoQuickActions.razor` | `Preset`, `Actions`, `CollapseToMenu`, `MaxVisibleItems` |
| **NeoActionGuard** | `Actions/NeoActionGuard.razor` | `OnConfirm`, `ConfirmationRequired`, `ConfirmationMessage`, `GuardCondition`, `IsExecuting` |
| **NeoStatusBadge** | `Presentation/NeoStatusBadge.razor` | `Appearance`, `ChildContent` |
| **NeoBadge** | `Presentation/NeoBadge.razor` | `Appearance`, `ChildContent` |
| **NeoTag** | `Presentation/NeoTag.razor` | `Appearance`, `ChildContent` |
| **NeoAlert** | `Presentation/NeoAlert.razor` | `Intent`, `Title`, `Message` |
| **NeoInlineMessage** | `Presentation/NeoInlineMessage.razor` | `Intent`, `Title`, `Message` |
| **NeoEmptyState** | `Presentation/NeoEmptyState.razor` | `Title`, `Description`, `ActionsContent` |
| **NeoSkeleton** | `Presentation/NeoSkeleton.razor` | `Lines`, `Width`, `LastLineWidth`, `Variant` |
| **NeoSummaryCard** | `Presentation/NeoSummaryCard.razor` | `Title`, `Label`, `Value`, `DeltaText`, `DeltaAppearance` |
| **NeoStatCard** | `Presentation/NeoStatCard.razor` | `Title`, `Subtitle`, `Label`, `Value`, `DeltaText`, `DeltaAppearance`, `FooterContent` |
| **NeoSummarySurface** | `Presentation/NeoSummarySurface.razor` | `Title`, `Items` (List\<SummaryItem\>), `Layout`, `Columns`, `ShowStatusBanner`, `Status` |
| **NeoApprovalBanner** | `Presentation/NeoApprovalBanner.razor` | `Header`, `CurrentState`, `OnApprove`, `OnReject`, `ReasonRequired`, `ShowAttachments`, `ReadOnly` |
| **NeoApprovalGuard** | `Layout/NeoApprovalGuard.razor` | `CurrentState`, `AllowedStates`, `NotAllowedStates`, `Mode` |
| **NeoReadonlyGuard** | `Layout/NeoReadonlyGuard.razor` | `IsReadOnly`, `Reason`, `ReadOnlyMode` |
| **NeoAttachmentPanel** | `Presentation/NeoAttachmentPanel.razor` | `Title`, `Files`, `AllowUpload`, `AllowDelete`, `MaxFileSize`, `MaxFiles`, `AcceptedTypes`, `DragDrop`, `OnFileAdded`, `OnFileRemoved` |
| **NeoAuditPanel** | `Presentation/NeoAuditPanel.razor` | `Title`, `Entries`, `ShowTimeline`, `EnableFilters` |
| **NeoOperationalTray** | `Presentation/NeoOperationalTray.razor` | `Title`, `Items`, `EnableFilters`, `EnableSorting`, `PageSize`, `OnRefresh`, `OnActionClicked`, `OnBatchAction` |
| **NeoCompliancePanel** | `Presentation/NeoCompliancePanel.razor` | `Title`, `Items`, `ShowStatusBanner` |
| **NeoTimeline** | `Presentation/NeoTimeline.razor` | `Entries`, `ShowTimestamp`, `MaxEntries` |
| **NeoTransactionSummary** | `Presentation/NeoTransactionSummary.razor` | Resumen de transacciones |
| **NeoAuthorize** | `Security/NeoAuthorize.razor` | `Permission`, `Permissions`, `Mode` (Hide/Disable), `Invert`, `RequireAll` |
| **NeoVisibilityGuard** | `Security/NeoVisibilityGuard.razor` | `Permission`, `Permissions`, `RequireAll`, `Invert`, `HideMode` (Remove/Hidden), `LoadingTemplate` |
| **NeoSessionGuard** | `Security/NeoSessionGuard.razor` | `OnValidateSession`, `ChildContent` |
| **NeoValidationSummary** | `Inputs/NeoValidationSummary.razor` | `Title`, `Errors`, `ShowFieldNames`, `EnableNavigation`, `DisplayMode`, `SeverityFilter` |
| **NeoFormTemplate** | `Templates/NeoFormTemplate.razor` | Template de formulario completo |
| **NeoRibbonPage** | `Templates/NeoRibbonPage.razor` | Template de página con Ribbon |
| **NeoStack** | `Layout/NeoStack.razor` | `Vertical`, `Wrap`, `Gap`, `ChildContent` |
| **NeoTabs** | `Layout/NeoTabs.razor` | `Items`, `Title`, `Subtitle`, `TabPanelTemplate` |
| **NeoToolbar** | `Layout/NeoToolbar.razor` | Toolbar de acciones |
| **NeoPageHeader** | `Layout/NeoPageHeader.razor` | `Title`, `Subtitle`, `Actions` |

### 3.3 Documentación disponible

- **`GUIA_COMPONENTES.md`** — 1246 líneas con documentación exhaustiva: ejemplos de código, parámetros clave, buenas prácticas de uso para cada componente
- **`Docs/`** — carpeta presente (contenido no detallado)
- **`CHANGELOG.md`** y **`LOG_IMPLEMENTACION.md`** disponibles

### 3.4 Validación y estado

- Los componentes de entrada **soportan validación integrada** via `EditContext` en cascada desde `NeoForm`
- `NeoValidationSummary` centraliza errores con navegación a campo
- Binding estándar: `@bind-Value`
- Componentes de seguridad: `NeoAuthorize`, `NeoVisibilityGuard`, `NeoReadonlyGuard`, `NeoActionGuard`

---

## 4. Integración con el ecosistema y otros servicios

### 4.1 Consumo de productos desde `product-catalog-service`

- **No se encontró** un cliente HTTP tipificado para `product-catalog-service` en el código analizado
- **No hay constantes** como `ServiceEndpoints.ProductCatalog` en `Common.Infrastructure`
- El patrón a seguir es el de `IdentityServiceClient`: interface en `Core/Interfaces`, implementación en `Infrastructure/Services` con `HttpClient` tipificado registrado via `AddHttpClient<Interface, Implementation>()`
- Las respuestas se envuelven en `ApiResponse<T>` de `Common.Core.DTOs`

### 4.2 Flujo de autenticación

**Frontend:**
1. Usuario ingresa credenciales en `Login.razor`
2. `BlazorLoginViewModel.TryLoginAsync()` delega en `LoginWorkflowCoordinator`
3. `LoginWorkflowCoordinator` usa `IAuthenticationService` para llamar al endpoint de auth via gateway
4. El token JWT se almacena en `LoginPresentationState.Model.AuthToken`
5. `AuthenticationDelegatingHandler` agrega `Authorization: Bearer` a todas las peticiones salientes
6. El tenant token se configura manualmente en el diálogo de login y se persiste via `TenantProfileService`

**Backend (API Gateway → Microservicios):**
- `X-Tenant-Token` es validado por `TenantMiddleware` en cada microservicio
- `TenantMiddleware` verifica que el token exista en la configuración y lo almacena en `HttpContext.Items["TenantToken"]`
- `TenantConnectionResolver` resuelve la connection string según el token

**Roles y permisos:**
- No se encontró implementación concreta de autorización basada en roles en el frontend
- Los componentes `NeoAuthorize` y `NeoVisibilityGuard` están listos para usarse con un evaluador configurable globalmente en `Program.cs` mediante `NeoAuthorizeOptions.Evaluator`
- En el servidor: `[Authorize]` está disponible pero no se vio en `WorkersController` (la autenticación se maneja probablemente a nivel de API Gateway)

---

## 5. Estado actual de `logistics-service`

**Ruta:** `~/projects/neoplus-business-suite/src/services/logistics-service`

**Estado: ESQUELETO / PLANTILLA — sin lógica de negocio implementada**

```
logistics-service/
├── LogisticService.API/
│   ├── Controllers/
│   │   └── WeatherForecastController.cs      ← Plantilla (eliminar)
│   ├── Program.cs                            ← Mínimo: sin tenants, sin DbContext, sin middlewares
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   ├── Properties/
│   └── LogisticService.API.csproj
├── LogisticService.Core/
│   └── Class1.cs                             ← Esqueleto (eliminar)
├── LogisticService.Infraestructure/
│   └── Class1.cs                             ← Esqueleto (eliminar)
├── LogisticService.Tests/
│   └── UnitTest1.cs                          ← Esqueleto
├── LogisticService.slnx
├── ci-trigger.txt
└── README.md
```

**Hallazgos clave:**
- `Program.cs` tiene solo configuración mínima (falta: tenencia, DbContext, middlewares, CORS, repositorios)
- `WeatherForecastController` y `WeatherForecast.cs` son plantillas a eliminar
- Sin entidades de dominio, sin interfaces, sin servicios de negocio
- Sin `appsettings.Local.json` para development local
- Sin `Middleware/` ni configuración de tenencia

---

## 6. Huecos detectados y recomendaciones

### 6.1 Para el microservicio `logistics-service`

**Acciones necesarias:**

1. **Eliminar archivos esqueleto:**
   - `WeatherForecastController.cs`
   - `WeatherForecast.cs`
   - `Class1.cs` en Core e Infrastructure
   - `UnitTest1.cs` (reemplazar con tests reales)

2. **Replicar arquitectura de `humanresources-service`:**
   - `LogisticService.Core/Models/` — entidades de dominio
   - `LogisticService.Core/Interfaces/` — repositorios, servicios, UnitOfWork, tenant resolver
   - `LogisticService.Core/Services/` — servicios de negocio (lógica de dominio)
   - `LogisticService.Core/DTOs/` — DTOs de filtro/consulta
   - `LogisticService.Core/Exceptions/` — NotFoundException, ValidationException, ConflictException, ApiException
   - `LogisticService.Core/Constants/` — ErrorCodes
   - `LogisticService.Core/Configuration/` — TenantConfiguration
   - `LogisticService.Infrastructure/Data/` — ApplicationDbContext
   - `LogisticService.Infrastructure/Repositories/` — BaseRepository, UnitOfWork
   - `LogisticService.Infrastructure/Services/` — TenantConnectionResolver, ApplicationDbContextFactory, implementaciones de servicios
   - `LogisticService.API/Controllers/` — controladores REST
   - `LogisticService.API/Middleware/` — TenantMiddleware, ExceptionHandlingMiddleware
   - `LogisticService.API/DTOs/Requests/` y `Responses/` — DTOs de API

3. **Configurar completamente `Program.cs`:**
   - Tenencia multi-tenant con `TenantConfiguration` + `TenantMiddleware`
   - DbContext con factory pattern y PostgreSQL (`UseNpgsql`)
   - Repositorios, UnitOfWork y servicios registrados con Scoped
   - Clientes HTTP para servicios externos (product-catalog-service, etc.)
   - Middleware: RequestId, ExceptionHandling, Tenant, CORS
   - OpenAPI/Scalar con document transformer

4. **Entidades a modelar (dominio de logística):**
   - Requisition (Requerimiento)
   - Quotation (Cotización)
   - PurchaseOrder (Orden de Compra)
   - PurchaseOrderLine (Línea de OC)
   - Receipt (Recepción/Acta)
   - QualityControl (Control de Calidad)
   - NEA (Nota de Entrada al Almacén)
   - Pecosa (Salida de Almacén)
   - PecosaLine (Línea de PECOSA)
   - Transfer (Transferencia entre almacenes)
   - Vehicle (Vehículo)
   - VehicleDocument (Documento vehicular: SOAT, revisión técnica, seguro)
   - Maintenance (Mantenimiento)
   - FuelRecord (Registro de combustible)
   - Provider (Proveedor)
   - Warehouse (Almacén)
   - WarehouseLocation (Ubicación dentro del almacén)
   - StockMovement (Movimiento de stock/kardex)
   - InventoryAdjustment (Ajuste de inventario)
   - Dispatch (Despacho/Guía de Remisión)

### 6.2 Para el Frontend

**Acciones necesarias:**

1. **Crear servicios HTTP** que se comuniquen con `logistics-service` siguiendo el patrón de `AuthenticationService`
2. **Reemplazar datos mock** por llamadas reales a la API en todas las secciones de logística
3. **Agregar DTOs de logística** en `NeoPlus.Shared.Contracts` o localmente en `Features/Logistics/Models/`
4. **Agregar validadores FluentValidation** en `NeoPlus.Shared.Validation`
5. **Configurar `NeoAuthorizeOptions.Evaluator`** en `Program.cs` para habilitar control de permisos con `NeoAuthorize`/`NeoVisibilityGuard`
6. **Agregar sub-rutas** para las secciones de logística si se desea navegación independiente (actualmente todo es un solo switch)

### 6.3 Componentes que faltan crear en `blazor-components`

1. **Visor de XML** — para previsualizar facturas electrónicas, comprobantes, documentos tributarios
2. **Tabla comparativa de cotizaciones** — comparación lado a lado de múltiples proveedores con resaltado de mejor opción
3. **Selector de producto con stock** — autocomplete que muestre código, descripción y stock disponible en tiempo real
4. **Indicador de nivel de stock** — barra de progreso visual con colores según nivel (mínimo/máximo)
5. **Wizard de recepción** — flujo guiado multi-paso para recepción de compras (inspiración: el diseño existe en `LogisticModule.md` sección 12)

### 6.4 Recomendaciones generales

1. **No romper nada existente:** El frontend actual funciona con datos mock. Los nuevos servicios HTTP deben implementarse de forma que los componentes sigan funcionando con datos mock hasta que la API esté lista
2. **Seguir el patrón de `humanresources-service`** al pie de la letra para mantener consistencia en el ecosistema
3. **Usar `Common.Infrastructure.Middleware.RequestIdMiddleware`** y **`Common.Infrastructure.Diagnostics.ApiErrorHandlingSupport`** ya disponibles en la librería compartida
4. **Usar `Common.Core.DTOs.ApiResponse<T>`** para respuestas estandarizadas
5. **Crear `appsettings.Local.json`** en `LogisticService.API` para desarrollo local (con cadena de conexión local)

---

*Fin del informe de análisis Fase 0 — 2026-05-12*
