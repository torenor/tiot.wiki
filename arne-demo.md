´´´mermaid
sequenceDiagram
    box Yellow User & RI
    actor User
    participant RI
    end
    box Orange FS & FS-target-systems
    participant FS
    participant Public306
    participant UBW
    participant Canvas
    end
    User->>RI: Claim account
   
    RI->>FS: Update FS in intervals with user's email
    FS->>Public306: Provision target unknown intervals
    FS->>UBW: Provision target unknown intervals
    FS->>Canvas: Provision target unknown intevals
´´´