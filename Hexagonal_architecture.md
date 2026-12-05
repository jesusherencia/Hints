# Hexagonal architecture

Also known as Ports - Adapters architecture is an architectural pattern. It aims to create an app with loosely coupled components.
Preventing it by isolating the domain components from external components with the use of Ports and Adapters.

- Basic illustration of it :
<img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/b7808890-5576-4569-9f6e-681d2720d46c" />

- Comparison with Clean Architecture :
<img width="772" height="567" alt="image" src="https://github.com/user-attachments/assets/92ece089-5cb2-47f6-bfc5-26a8ad96b85f" />

- And Onion Architecture :
<img width="419" height="420" alt="image" src="https://github.com/user-attachments/assets/db7e77fe-e185-4a92-9fd6-bd151672a7bb" />

We can obtain similarities between them :

- Isolation of the domain component
- All dependances goes from outside to inside (different from n-layers architecture, top to bottom)

In which it differs :

- Clean Architecture and Onion Architecture develop more the domain component by describing.
- Clean Architecture focus on Use Cases and Entities
- Onion Architecture focus on Application Services, Domain Services, Entities
- Hexagonal Architecture focus on how to separate domain and infrastructure components by using the abstraction of Ports and Adapters

# Example of Application Architecture following the Hexagonal Architecture

- Two main domain entities (Card and Transaction)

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

    linkStyle 3,10,11,12,13 stroke:#006400,stroke-width:2px
    linkStyle 4,5,6 stroke:#00008b,stroke-width:2px
```
