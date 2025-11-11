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
## Card
- Type: Skill (time frozen) or Projectile (weapon)
- Func: Exec the functionality of the card
## CardManager
- *Card*
