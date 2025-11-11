# ClassName (e.g., APlayerCharacter)

## Overview
Short summary of role and where used.

## Header / Source
`Source/GameName/Public/ClassName.h`  
`Source/GameName/Private/ClassName.cpp`

## Key Functions
- `void BeginPlay()` – initializes abilities
- `void Tick(float DeltaTime)` – updates movement

## Properties
| Variable | Type | Purpose |
|-----------|------|----------|
| JumpCount | int32 | Tracks available jumps |

## Dependencies
- Uses: `UCardComponent`, `UDashComponent`
- Used by: `AGameModeAlpha`
```mermaid
graph DEP
    A(APlayerCharacter) --> U1(UCardComponent)
    A --> U2(UDashComponent)
    B1(AGameModeAlpha) --> A
```

## Notes
- TODOs, known issues, testing notes.
