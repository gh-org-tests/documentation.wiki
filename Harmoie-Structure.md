
# Harmonie Stucture 
## Cart
- dotted lines mean upstream update
- filled lines mean downstream update
```mermaid
flowchart
  subgraph ACCORD
    IAL_A[IAL]
  end 

  subgraph Harmonie
    IAL_H[IAL]
    Const_H[Const]
    Auxlibs_H[Auxlibs]
  end 
 

  subgraph Forked Harmonie 
    IAL_F[IAL]
    Const_F[Const]
    Auxlibs_F[Auxlibs]
  end
  %% Downstrema updates
  IAL_A --> IAL_H
  IAL_H --> IAL_F
  Const_H --> Const_F
  Auxlibs_H --> Auxlibs_F
  %% downstream updates
  IAL_F -.-> IAL_H
  Const_F -.-> Const_H
  Auxlibs_F -.-> Auxlibs_H

```
