Example de diagramme avec mermaid : 

```mermaid
flowchart LR
    Client["Client HTTP"]
    DB[("Base de données")]
    SF["Système SF via MQ"]

    subgraph Infra["c3ph-infrastructure"]
        Controller["CardController"]
        CardJpa["CardJpaAdapter"]
        TransactionJpa["TransactionJpaAdapter"]
        Publisher["DomainEventPublisher"]
        Spring["ApplicationEventPublisher"]
        Listener["DomainEventListener"]
        MQ["NotificationMqAdapter"]
    end

    subgraph Application["c3ph-application"]
        App["CardApplicationService"]
    end

    subgraph Domaine["c3ph-domain"]
        API["« interface »<br/>CardApiPort"]
        Service["CardDomainService"]
        Cards["« interface »<br/>CardSpiPort"]
        Transactions["« interface »<br/>TransactionSpiPort"]
        Notification["« interface »<br/>NotificationSpiPort"]
        Consumer["Consumer&lt;DomainEvent&gt;<br/>Interface Java utilisée par le domaine"]
    end

    Client --> Controller
    Controller --> App
    App --> API
    Service -.->|implémente| API

    Service --> Cards
    Service --> Transactions
    Service --> Consumer

    CardJpa -.->|implémente| Cards
    TransactionJpa -.->|implémente| Transactions
    Publisher -.->|implémente| Consumer
    MQ -.->|implémente| Notification

    CardJpa --> DB
    TransactionJpa --> DB
    Publisher --> Spring
    Spring ==>|diffuse après commit| Listener
    Listener --> Notification
    MQ --> SF
```
