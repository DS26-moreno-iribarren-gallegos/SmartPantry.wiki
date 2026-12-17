## Monolito en capas basado en ABP Application (layered)
- Todo el sistema se compila y se publica como un solo artefacto ejecutable. Se construye una única aplicación y se despliega una vez.
- Internamente el sistema esta dividido en cuatro capas con responsabilidades distintas, materializadas como proyectos independientes dentro de la solución.
- Responsabilidad de cada componente:
   * Angular: Implementa la UI. Se ejecuta en el navegador y consume la API por métodos HTTPS
   * HttpApi: Expone la funcionalidad como una API REST. Traduce llamadas HTTP en llamadas a la capa de la Aplicación, gestiona autenticación y autorización.
   * Application: Coordina los casos de uso, por ejemplo, agregar un ítem a la despensa, consultar productos por vencer, pidiendo datos a los repositorios.
   * Domain: Contiene el modelo y las reglas de negocio, define las entidades, los agregados, los objetos de valor.
   * EntityFrameworkCore: Resuelve la persistencia. Implementa las interfaces de repositorio que el dominio declara, traduce entre entidades y tablas y gestiona el mapeo, las consultas y las migraciones.
- El sistema es un monolito modular, esta modularizado internamente pero se despliega como una sola pieza. Nada escala, actualiza o falla de forma aislada. La solución no implementa microservicios. Se trabaja en un único repositorio con una única pipeline.
Esto elimina una serie de problemas que traen los sistemas distribuidos, problemas de latencia, fallos de red entre modulo, etc. Tampoco aparece la consistencia eventual, todo ocurre dentro del mismo proceso y la misma base de datos.

- Desarrollar implica abrir una solución y ejecutarla, no hace falta levantar distintos servicios ni configurar su comunicación. La depuración es directa.

- En un monolito el riesgo es que ese tipo de atajos se acumulan, que una capa invada a otra, que alguien meta una consulta SQL dentro de la capa de la aplicación, o pone una regla de negocio en un controlador, el proyecto compila igual y funciona igual, nadie se entera. 
 
## Diagrama UML de Componentes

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

## **Diagrama de Despliegue**
```mermaid
flowchart TD
    subgraph CLIENTE["Dispositivo del Usuario"]
        BROWSER["Navegador Web<br/>Angular SPA"]
    end

    subgraph APPSERVER["Servidor de Aplicacion"]
        ABPAPP["ASP.NET Core y ABP Framework<br/>HttpApi Host Application Domain EF Core"]
    end

    subgraph DBSERVER["Servidor de Base de Datos"]
        DBENG["SQL Server"]
    end

    subgraph EXTERNO["Sistema Externo"]
        OFF["Open Food Facts<br/>API Publica de Productos"]
    end

    BROWSER -->|HTTPS| ABPAPP
    ABPAPP -->|conexion de base de datos| DBENG
    ABPAPP -->|HTTPS| OFF
```
[Volver al inicio](https://github.com/DS26-moreno-iribarren-gallegos/SmartPantry/wiki)