```mermaid
graph
    Card
    CardManager
    Character
    HealthSystem
    Projectile
    Skills

    CardManager --> Card
    Character --> CardManager
    Character --> HealthSystem
    Card --> Projectile
    Card --> Skills
```