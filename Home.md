## Arquitectura

Para conocer la arquitectura de todo el proceso de fichadas ir a [Diagrama-de-sistemas-de-fichadas](Diagrama-de-sistemas-de-fichadas)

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

En el access control se encolan mensajes por medio del llamado a `<queue>.add(UN_ID_DE_EVENTO, data)` y es recibido por el metodo que tenga como annotation/decorator `@Processor(UN_ID_DE_EVENTO)`. 

### Ejemplo

```
//devices-sync.controller.ts
const job = await this.devicesQueue.add(DEVICE_AGENT_SYNC_JOB, jobData);
```

```
//devices-sync.consumer.ts
@Process(DEVICE_AGENT_SYNC_JOB)
async sync(job: Job<JobDevicesAgentSyncData>) {
    const { deviceId, agenteId } = job.data;
```
