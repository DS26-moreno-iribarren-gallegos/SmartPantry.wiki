Agregar: arquitectura adoptada, diagrama de componentes, diagrama de despliegue

```mermaid
flowchart TD
    subgraph PRES["Capa de Presentacion"]
        ANG["Angular<br/>SPA Cliente Web"]
    end

    subgraph API["Capa de Distribucion Remota"]
        HOST["HttpApi.Host<br/>REST Controllers Auth DI Root"]
    end

    subgraph APP["Capa de Aplicacion"]
        APPL["Application<br/>Casos de Uso DTOs AppServices"]
    end

    subgraph DOM["Capa de Dominio"]
        DOMAIN["Domain<br/>Entidades Agregados Contratos"]
    end

    subgraph INFRA["Capa de Infraestructura"]
        EF["EntityFrameworkCore<br/>DbContext Repositorios Migraciones"]
        OFFC["OpenFoodFactsClient<br/>Adaptador HTTP"]
    end

    subgraph EXT["Sistemas Externos"]
        DB[(Base de Datos SQL Server)]
        OFF["Open Food Facts<br/>API Publica de Productos"]
    end

    ANG -->|HTTP REST JSON| HOST
    HOST -->|invoca casos de uso| APPL
    APPL -->|usa entidades y contratos| DOMAIN
    EF -->|implementa IRepository| DOMAIN
    OFFC -->|implementa IProductInfoProvider| DOMAIN
    HOST -.->|inyecta por DI| EF
    HOST -.->|inyecta por DI| OFFC
    EF -->|SQL ORM| DB
    OFFC -->|HTTPS por codigo de barras| OFF

    classDef pres fill:#1e3a5f,stroke:#4a9eff,stroke-width:2px,color:#ffffff
    classDef api fill:#1e4d3a,stroke:#3ddc84,stroke-width:2px,color:#ffffff
    classDef app fill:#4d3a1e,stroke:#ffb84a,stroke-width:2px,color:#ffffff
    classDef dom fill:#4d1e3a,stroke:#ff4a9e,stroke-width:2px,color:#ffffff
    classDef infra fill:#3a1e4d,stroke:#9e4aff,stroke-width:2px,color:#ffffff
    classDef ext fill:#2d2d2d,stroke:#888888,stroke-width:2px,color:#ffffff

    class ANG pres
    class HOST api
    class APPL app
    class DOMAIN dom
    class EF,OFFC infra
    class DB,OFF ext
```

[Volver al inicio](https://github.com/DS26-moreno-iribarren-gallegos/SmartPantry/wiki)