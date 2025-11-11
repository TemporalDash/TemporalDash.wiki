```mermaid
graph
    Card[Card: weapon/skills]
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
- *Projectile*: the projectile instance it fires.
- Type: Skill (time frozen) or Projectile (weapon)
- Func: Exec the functionality of the card

## CardManager
- *Card*:
    1. (one) Current selected Card
    2. (list) Current owning card
- SwitchCard: Switch current selected card
- RunCard: Run current card

## HealthSystem
- Health: number
- Defense: reduce damage taken
- ApplyDamage: ... (may contains defence, calculations)

## Character
- *HealthSystem*
- *CardManager*
- Action:
    1. Dash
    2. Glide on the wall
    3. Grappling Hook
    4. Extra jump in the air

## Projectile
- Speed
- Radius
- Destructability (can it destroy destructable objects)