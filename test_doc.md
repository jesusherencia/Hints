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
```
