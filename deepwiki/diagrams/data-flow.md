# Data Flow

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph LR
    In["Input / request"]
    In --> N0["templates"]
    N0 --> N1["images"]
    N1 --> N2["bits"]
    N2 --> Out["Output / response"]
```
