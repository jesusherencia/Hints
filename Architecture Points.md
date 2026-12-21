# Hexagonal architecture

Also known as Ports - Adapters architecture is an architectural pattern. It aims to create an app with loosely coupled components.
Preventing it by isolating the domain components from external components with the use of Ports and Adapters.

- Basic illustration of it :
<img alt="image" style ="width: 60%" src="https://github.com/user-attachments/assets/b7808890-5576-4569-9f6e-681d2720d46c" />

- Clean Architecture :
<img alt="image" style ="width: 60%" src="https://github.com/user-attachments/assets/92ece089-5cb2-47f6-bfc5-26a8ad96b85f" />

- And Onion Architecture :
<img alt="image" style ="width: 40%" src="https://github.com/user-attachments/assets/db7e77fe-e185-4a92-9fd6-bd151672a7bb" />

We can obtain similarities between them :

- Isolation of the business logic so that it remains independent from infrastructure concerns.
- All dependances go from outside to inside (different from n-layers architecture, top to bottom)

In which it differs :

- Clean Architecture and Onion Architecture develop more the business logic by describing more domain concepts or elements.
- Clean Architecture focuses on Use Cases and Entities.
- Onion Architecture focuses on Application Services, Domain Services, Domain Model.
- Hexagonal Architecture focuses on how to separate domain logic and infrastructure components by using the abstraction of Ports and Adapters.
- Hexagonal Architecture refers to notions of Primary (Driver) Adapter and Secondary (Driven) Adapter also known as API and SPI in references and implementations.

# Example of Application Architecture following the Hexagonal Architecture

This implementation will follow mainly the principles of Hexagonal Architecture and use some concepts of other architectures to structure the Domain Components.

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
```

> Note :  
> In the case of SPI, Adapters implement the Ports. In the case of API, Adapters depend on the Ports.  
> Ex: CardJpaAdapter implements CardSpiPort. CardController (Adapter) depends on CardApiPort. Meanwhile CardDomainService implements CardApiPort without considering CardDomainService as an Adapter.

# Saga Architecture

Is a design pattern for coordinating a business operations across multiple services. 

Taking account that transactions can't perform outside a service, a distruted transaction is necessary. Some technologies can be compatible with distributed transactions (e.g. XA transactions) but it's not the default behavior for the rest of technologies.

For this the Saga pattern offer an alternative by coordinating actions and if something goes wrong executing the compensating actions.
Two ways to implement it exist, Choreography and Orchestration.
In both cases a middleware (e.g. Kafka) can be used to handle communication between services.

- Choreography:
The services perform local operations and inform something happened through events in the middleware. The other services will listen to events they care of in order to execute their local operations and inform if necessary through events. If something wrong happens during a local operation, a compensation procedure or rollback can be executed and an informing event is created, the other services will hear this event and execute compensating procedures.

- Orchestration:
A Saga objet will take care calling the other participant services, every participant will execute a local procedure (if an error occurs execute a compensating procedure or rollback) and inform through an event. The Saga object will listen to participant events and decides what to do next.

What happen if timers, long term procedures or people actions are required to complete a distributed procedure ? In these cases a Workflow Engine can be necessary.  
A suitable solution for this is to use a bpmn workflow engine (e.g. Drools, Camunda).
For describing processes in bpmn, different ways are available :
- Orchestration : Describes the sequences of actions that happens inside a participant process:
- Chroeography : Describes the messages between participants, choreography tasks are used.
- Collaborations : Shows the interaction inside (sequence flows) and between participants (message flows).
