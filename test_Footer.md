```mermaid
flowchart LR
    w --> diff(( -))
    diff -->|$e$| R[Regler]
    R-->|u| RS[Regelstrecke]
    RS --> y
    y --> diff
```