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
graph
    U1(UCardComponent) --> A(APlayerCharacter)
    U2(UDashComponent) --> A
    A --> B1(AGameModeAlpha)
```

## Notes
- TODOs, known issues, testing notes.
