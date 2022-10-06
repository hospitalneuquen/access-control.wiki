

```mermaid
flowchart TB

subgraph Arquitectura[Arquitectura fichadas]
    ac[App:Access Control]
    sql[SQL Server:DB=Hospital]
    mongo[MongoDB:RRHH:fichadas]
    sync[App:Sync Fichador]
    geodas[App:Geodas]

    ac -->|"insert into Personal_FichadasSync"| sql
    sql -->|"select from Personal_FichadasSync"| sync
    sync -->|"rrhh.fichadas.insert"| mongo
    geodas <-->|"rrhh.fichadas"| mongo
end

```