Example de diagramme avec mermaid : 

```mermaid
flowchart LR
    Client["Client HTTP"]
    DB[("Base de données")]
    SF["Système SF via MQ"]

    subgraph Infra["c3ph-infrastructure"]
        Controller["CardController<br/>Adaptateur REST"]
        CardJpa["CardJpaAdapter"]
        TransactionJpa["TransactionJpaAdapter"]
        Publisher["DomainEventPublisher"]
        Spring["Événements Spring"]
        Listener["DomainEventListener"]
        MQ["NotificationMqAdapter"]
    end

    subgraph Application["c3ph-application"]
        App["CardApplicationService<br/>Transactions Spring"]
    end

    subgraph Domaine["c3ph-domain"]
        API["CardApiPort<br/>Port d'entrée"]
        Service["CardDomainService<br/>Règles métier"]
        Cards["CardSpiPort"]
        Transactions["TransactionSpiPort"]
        Notification["NotificationSpiPort"]
    end

    Client --> Controller --> App --> API --> Service

    Service --> Cards --> CardJpa --> DB
    Service --> Transactions --> TransactionJpa --> DB

    Service --> Publisher --> Spring --> Listener
    Listener --> Notification --> MQ --> SF
```
