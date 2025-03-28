# Welcome to the F(Cell) wiki!

### Introduction:
This software will always be open source, and available to any researcher using it for non-profit work. For the moment, the software is designed around intensity-based optoretinography, or iORG processing. That means that it is capable of processing/analyzing data from any en-face device that produces videos, such as scanning laser ophthalmoscopes or line-scan ophthalmoscopes, and their adaptive optics variants (e.g. AO-SLO/AO-LSO/AO-FiO).

This wiki in particular is designed to help with the creation of configuration files, as well as provide explanations to the variety of configuration options available to a user. If you're just looking to "get up and go", see the [Quick Start](https://github.com/OCVL/F-Cell/wiki/Quick-Start) page. Otherwise, keep reading, and see how deep the rabbit hole goes...

### General Flow Diagram:

Currently, F(Cell) performs its analyses in the following stages:



```mermaid
flowchart LR
   %% subgraph top[" "]
      %%  direction LR
       %% A(Load Dataset)  --> B(Parse Tags/Metadata)
        B(Parse Tags/Metadata)  --> C(Normalize Dataset)
        C(Normalize Dataset)  --> D(Segment Query Points / Extract ORGs)
   %% end
        D(Segment Query Points / Extract ORG)  --> E(Standardize ORGs)
%%top --> bottom
    %%subgraph bottom[" "]
     %%   direction LR
        E(Standardize ORGs)  --> F(Summarize ORGs)
        F(Summarize ORGs)  --> G(Extract Metrics)
        G(Extract Metrics)  --> H(Display/Output Results)
   %% end
    classDef default fill:#000F1E, stroke:#FFFFFF, stroke-width:4px
    click B "https://github.com/OCVL/F-Cell/wiki/Advanced:-Tag-Parsing" "Tag Parsing"

```
