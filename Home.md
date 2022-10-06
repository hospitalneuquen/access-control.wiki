## Arquitectura

```mermaid
flowchart TB

subgraph Arquitectura[Arquitectura de la App]
    Legend1[Cliente]
    Legend2[Access Control]
    Legend3[BullMQ]
    Legend4[Redis]

    Legend1 <--> Legend2
    Legend2 <--> Legend3
    Legend3 <--> Legend4
end

```

```mermaid
flowchart TB

subgraph Arquitectura[Uso de BullMQ]
    ac[Access Control]
    bullmq[BullMQ]

    ac -->|"&lt;Queue&gt;.add(ID, data)"| bullmq
    bullmq -->|"method in consumer with @Processor(ID) annotation"| ac


end

```