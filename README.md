# LSStarterConfig — Omega CRM HLS Fork

Fork interno del repositorio [SalesforceLabs/LSStarterConfig](https://github.com/SalesforceLabs/LSStarterConfig) mantenido por el equipo **HLS de Omega CRM Consulting**.

Proporciona un pack de metadata de inicio para proyectos de **Salesforce Life Sciences Cloud (LSC)**, permitiendo tener una sincronización funcional con los iPads (app móvil LSC) en el menor tiempo posible, sin necesidad de configurar manualmente los LifeSciConfigRecord, LifeSciMetadataRecord y trigger handlers desde cero en cada proyecto.

> 📄 **Decisión de arquitectura:** Ver [ADL-000: Starter Metadata Pack](https://omegacrm.atlassian.net/wiki/spaces/RLSCFCEAFC/pages/5823201390) en el espacio de Recursos LSC de Confluence para el contexto completo, alternativas evaluadas y consideraciones de uso.

---

## ¿Qué incluye este repositorio?

| Directorio / Fichero | Contenido |
|---|---|
| `LSConfig/lifeSciConfigRecord/` | `LifeSciConfigCategory` y `LifeSciConfigRecord` preconfigurados: `ApplicationSettings`, `DbSchema` (Account, HealthcareProvider, Visit, ActivityPlan, etc.), `CalendarEvent`, `TerritoryManagement`, `SyncProcessorConfiguration` y otros. |
| `LSConfig/lifeSciMetadataRecord/` | `LifeSciMetadataCategory`, `LifeSciMetadataRecord` y `LifeSciMetadataFieldValue`. Definen el esquema de sincronización de datos para la app móvil. |
| `PackageComponents/profiles/` | Perfil `LSC Custom Profile` con permisos de usuario base y visibilidades de tabs para la app LSC (`lsc4ce__lifeSciencesCommercial`, `lsc4ce__Planner`, `lsc4ce__AccountFilter`, `standard-Visit`, etc.). |
| `TriggerHandlers/TriggerHandlers.ts` | Lista de `DeveloperName` de los `LifeScienceTriggerHandler` del paquete que deben activarse (27 handlers: afiliaciones, territorios, planes de cuenta, MSL Case, assessment, sprint, etc.). |
| `Scripts/sh/data_load.sh` | Script bash que orquesta el proceso de carga completo (ver sección [Uso](#uso)). |
| `Scripts/sh/activate_trigger_handlers.sh` | Script independiente y reutilizable para activar/desactivar `LifeScienceTriggerHandler` (ver sección [Activación de Trigger Handlers](#activación-de-trigger-handlers)). |
| `force-app/main/default/` | Componentes LWC y Aura de referencia. |

---

## Prerrequisitos

### ORG de destino
1. Paquete **LSC4CE (2GP)** instalado.
2. Permission Set Licenses asignadas: **`Health Cloud Starter`** y **`Life Science Commercial`**.
3. Los objetos referenciados en los `DbSchema` records deben ser accesibles en la org. Si el cliente no tiene activadas ciertas funcionalidades (p.ej. Account Plan, Territory Business Plan), excluir los ficheros correspondientes antes del despliegue para evitar el error `Unable to find an enum or id that matches the value provided for: ObjectValue`.

### Máquina local
- **bash shell** — Linux, macOS o WSL en Windows.
- **Node.js** (LTS) — El script lo instala automáticamente si no está disponible (apt/brew).
- **Salesforce CLI** (`sf`) — El script lo instala automáticamente si no está disponible.
- **`jq`** y **`curl`** — El script los instala automáticamente si no están disponibles (apt/brew).

> **WSL en Windows:** Para habilitar el flujo de autenticación web desde WSL, instala `wslu` y configura la variable `BROWSER`:
> ```bash
> sudo apt-get install -y wslu
> echo 'export BROWSER=wslview' >> ~/.bashrc && source ~/.bashrc
> ```

---

## Uso

### Carga completa (data_load.sh)

```bash
# 1. Clonar el repositorio
git clone https://bitbucket.org/omegasalesforceteam/lsc-starter-config.git LSStarterConfig
cd LSStarterConfig

# 2. Instalar dependencias Node
npm install

# 3. Ejecutar el script de carga
bash Scripts/sh/data_load.sh
```

El script es interactivo y guía el proceso completo:

1. **Verificación de dependencias** — Comprueba `jq`, `curl`, `node` y `sf`. Si alguno falta, lo instala automáticamente vía `apt-get` (Debian/Ubuntu) o `brew` (macOS).
2. **Selección de org** — Lista las orgs conectadas con sus alias. Permite seleccionar una existente o autenticarse en una nueva (producción en `login.salesforce.com` o sandbox en `test.salesforce.com`).
3. **Despliegue en 4 pasos:**

| Paso | Acción | Comportamiento ante errores |
|---|---|---|
| 1/4 | Despliegue del perfil `LSC Custom Profile` | Fallo terminante |
| 2/4 | Importación de LifeSciMetadataCategory/Record/FieldValue (`sf data import tree`) | Continúa si hay duplicados (idempotente) |
| 3/4 | Despliegue de LifeSciConfigCategory/Record | Continúa si ya existen; fallo terminante en errores reales |
| 4/4 | Activación de trigger handlers | Fallo terminante |

> ⚠️ El despliegue de LifeSciConfigRecord es un **upsert**: si los registros ya existen en la org, se actualizan con los valores del repositorio. Revisa los cambios antes de desplegar en ORGs con configuración personalizada del cliente para no sobreescribir ajustes previos.

---

## Activación de Trigger Handlers

`Scripts/sh/activate_trigger_handlers.sh` es un script independiente que puede usarse también fuera del flujo de `data_load.sh`.

```bash
# Activar todos los handlers definidos en TriggerHandlers/TriggerHandlers.ts (usando la org por defecto)
bash Scripts/sh/activate_trigger_handlers.sh

# Especificar org por alias
bash Scripts/sh/activate_trigger_handlers.sh --org miAlias

# Activar handlers específicos (CSV)
bash Scripts/sh/activate_trigger_handlers.sh --org miAlias --names "AffiliationUniquenessHandler,HardAffiliationHandler"

# Activar desde un fichero con un DeveloperName por línea
bash Scripts/sh/activate_trigger_handlers.sh --org miAlias --file handlers.txt

# Desactivar handlers (útil para troubleshooting o migraciones)
bash Scripts/sh/activate_trigger_handlers.sh --org miAlias --deactivate

# Especificar versión de API
bash Scripts/sh/activate_trigger_handlers.sh --org miAlias --api-version 66.0

# Modo verboso — muestra el resultado handler a handler y un resumen final
VERBOSE=true bash Scripts/sh/activate_trigger_handlers.sh --org miAlias
```

### Comportamiento del script

- **Fuente de nombres:** `--names` (CSV) > `--file` (fichero) > auto-parseo desde `TriggerHandlers/TriggerHandlers.ts` si no se pasa ninguno.
- **API dual:** Usa la Tooling API en primer lugar; hace fallback automático a la REST API estándar si la respuesta está vacía.
- **CLI dual:** Compatible con `sf` (moderno) y `sfdx` (legacy); detecta automáticamente cuál está disponible.
- **Idempotente:** Si el handler ya está en el estado deseado, lo salta sin error.
- **Resumen de ejecución:** Contadores de activados, ya activos/inactivos, no encontrados y fallidos al finalizar (con `VERBOSE=true`).

---

## Adaptación por proyecto

Antes de desplegar en un proyecto cliente, revisar y ajustar:

1. **Perfil `LSC Custom Profile`** (`PackageComponents/profiles/`) — Añadir los permisos de objeto, permisos de campo y visibilidades de tabs propias del cliente. No desplegar el perfil base directamente en producción sin revisión previa.
2. **DbSchema records** (`LSConfig/lifeSciConfigRecord/lifeSciConfigRecords/`) — Eliminar o comentar los ficheros que referencien objetos no activados en la org del cliente (AccountPlan, TerritoryBusinessPlan, etc.) para evitar errores de despliegue.
3. **Assignments en LifeSciConfigRecord** — Los ficheros usan `LSC Custom Profile` como perfil de asignación. Si el cliente usa un nombre de perfil diferente, actualizar los ficheros antes del despliegue.

---

## Troubleshooting

### `Unable to find an enum or id that matches the value provided for: ObjectValue`
Un `DbSchema` record referencia un objeto o entidad no disponible en la org. Identifica el fichero que falla en **Setup > Deployment Status**, localiza el nombre del objeto en el nodo `ObjectValue` del XML y elimina o comenta ese fichero antes de volver a desplegar.

### `Enter an assignment level and an assignment ID`
El perfil `LSC Custom Profile` referenciado en los assignments no existe en la org. Crear el perfil con ese nombre exacto, o actualizar los ficheros de LifeSciConfigRecord con el nombre de perfil correcto antes del despliegue.

### `No package.xml found` (despliegue manual con Workbench)
Al hacer el zip manualmente para Workbench, no incluir la carpeta padre `lifeSciConfigRecord` — hacer el zip directamente sobre `package.xml`, `lifeSciConfigCategories/` y `lifeSciConfigRecords/`.

### Error de autenticación en `activate_trigger_handlers.sh`
En orgs con restricciones de IP Ranges o Connected App, el perfil usado para la autenticación CLI puede necesitar permisos adicionales. Verificar en Setup que el usuario tiene `API Enabled` y acceso a la Tooling API.

---

## Diferencias respecto al repositorio upstream

Este fork introduce las siguientes mejoras respecto a [SalesforceLabs/LSStarterConfig](https://github.com/SalesforceLabs/LSStarterConfig):

| Mejora | Detalle |
|---|---|
| **Script cross-platform en bash** | El script original asumía Windows/PowerShell. `data_load.sh` funciona en Linux, macOS y WSL. |
| **Instalación automática de dependencias** | Detecta e instala `jq`, `curl`, `node` y `sf` automáticamente vía `apt-get` o `brew`. |
| **Selector interactivo de org** | Lista las orgs conectadas con sus alias y permite autenticarse en una nueva (producción o sandbox). |
| **`activate_trigger_handlers.sh`** | Script independiente con soporte de Tooling API + REST API, `sf` + `sfdx`, flags `--names`/`--file`/`--deactivate`/`--api-version`, modo verbose e idempotencia. |
| **Salida con colores y progreso** | Indicadores ✓/✗/⚠ paso a paso para facilitar el diagnóstico durante la ejecución. |

---

## Sincronización con el upstream

El repositorio upstream puede recibir actualizaciones cuando Salesforce Labs publique nuevas versiones del paquete LSC (nuevos LifeSciConfigRecord, nuevos trigger handlers, etc.). Para sincronizar:

```bash
# Añadir el upstream como remote (solo la primera vez)
git remote add upstream https://github.com/SalesforceLabs/LSStarterConfig.git

# Traer cambios del upstream y fusionar
git fetch upstream
git merge upstream/main
```

El responsable de mantener la sincronización con el upstream es el **equipo HLS de Omega CRM Consulting**.

---

## Referencias

- [ADL-000: Starter Metadata Pack](https://omegacrm.atlassian.net/wiki/spaces/RLSCFCEAFC/pages/5823201390) — Decisión de arquitectura y justificación de uso
- [ADL-003: Estrategia de Repositorio y CI/CD](https://omegacrm.atlassian.net/wiki/spaces/RLSCFCEAFC/pages/5912494131) — Pipeline y flujo de despliegues en proyectos LSC
- [ADL-004: Estándares de desarrollo para las ORGs de LSC](https://omegacrm.atlassian.net/wiki/spaces/RLSCFCEAFC/pages/5782143030) — Nomenclatura y buenas prácticas
- [Conseguir el package.xml](https://omegacrm.atlassian.net/wiki/spaces/RLSCFCEAFC/pages/5843222694) — Referencia de tipos de metadata LSC para el retrieve inicial
- [SalesforceLabs/LSStarterConfig](https://github.com/SalesforceLabs/LSStarterConfig) — Repositorio upstream
