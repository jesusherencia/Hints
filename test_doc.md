Example de diagramme avec mermaid : 

```mermaid
flowchart LR
    Client["Client HTTP"] --> Controller["CardController<br/>Adaptateur REST"]
    Controller --> App["CardApplicationService<br/>Transactions Spring"]
    App --> API["CardApiPort<br/>Port d'entrée"]
    API --> Domaine["CardDomainService<br/>Règles métier"]

    Domaine --> Cards["CardSpiPort"]
    Domaine --> Transactions["TransactionSpiPort"]
    Cards --> CardJpa["CardJpaAdapter"]
    Transactions --> TransactionJpa["TransactionJpaAdapter"]
    CardJpa --> DB[("Base de données")]
    TransactionJpa --> DB

    Domaine --> Publisher["DomainEventPublisher"]
    Publisher --> Spring["Événements Spring"]
    Spring --> Listener["DomainEventListener"]
    Listener --> Notification["NotificationSpiPort"]
    Notification --> MQ["NotificationMqAdapter"]
    MQ --> SF["Système SF via MQ"]
```
