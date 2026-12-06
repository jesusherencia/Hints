Example de diagramme avec mermaid : 

```mermaid
flowchart LR
    Client["Client HTTP"]
    DB[("Base de données")]
    SF["Système SF via MQ"]
    Consumer["« interface Java »<br/>Consumer&lt;DomainEvent&gt;"]
    Spring["ApplicationEventPublisher<br/>(Spring)"]

    subgraph Infra["c3ph-infrastructure"]
        subgraph InfraAPI["adapter.api"]
            Controller["CardController"]
            Listener["DomainEventListener"]
        end

        subgraph InfraSPI["adapter.spi"]
            CardJpa["CardJpaAdapter"]
            TransactionJpa["TransactionJpaAdapter"]
            Publisher["DomainEventPublisher"]
            MQ["NotificationMqAdapter"]
        end
    end

    subgraph Application["c3ph-application"]
        App["CardApplicationService"]
    end

    subgraph Domaine["c3ph-domain"]
        Service["CardDomainService"]

        subgraph DomainAPI["port.api"]
            API["« interface »<br/>CardApiPort"]
        end

        subgraph UseCases["usecase"]
            Block["« interface »<br/>BlockCardUseCase"]
            Unblock["« interface »<br/>UnBlockCardUseCase"]
            Authorize["« interface »<br/>AuthorizeTransactionUseCase"]
        end

        subgraph DomainSPI["port.spi"]
            Cards["« interface »<br/>CardSpiPort"]
            Transactions["« interface »<br/>TransactionSpiPort"]
            Notification["« interface »<br/>NotificationSpiPort"]
        end

        subgraph Events["event"]
            DomainEvent["« interface »<br/>DomainEvent"]
        end
    end

    Client --> Controller
    Controller --> App
    App --> API
    Service -.->|implémente| API
    API -.->|étend| Block
    API -.->|étend| Unblock
    API -.->|étend| Authorize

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
    Spring ==>|événement traité après commit| Listener
    Listener --> Notification
    MQ --> SF

    Service --> DomainEvent
    Publisher --> DomainEvent

    linkStyle 3,10,11,12,13 stroke:#006400,stroke-width:2px
    linkStyle 4,5,6 stroke:#00008b,stroke-width:2px

    linkStyle 3,10,11,12,13 stroke:#006400,stroke-width:2px
    linkStyle 4,5,6 stroke:#00008b,stroke-width:2px
```
