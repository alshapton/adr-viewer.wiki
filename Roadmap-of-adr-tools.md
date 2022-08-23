
```mermaid
gantt
    title Roadmap for adr-tools
    dateFormat  YYYY-MM-DD
    section Release 1.4.0 "Boron"
        Start of Boron Release : boron-1, 2022-08-19, 0d
        ADR page title         : done, boron-1, 2022-08-20, 2022-08-24
        Timelines              : active, boron-2, after boron-1,  10d
        Deploy using Github Actions : done, boron-3, after boron-2, 10d
        Boron Release Ready    : boron-done, after boron-3, 0d
    
    section Release 1.5.0 "Carbon"
        Different formats of ADRs :  carbon-1, after boron-done, 10d
        Carbon Release Ready      :  carbon-done, after carbon-1, 0d
    
    section Release 1.6.0 "Nitrogen"
        Visualisation      : nitrogen-1, after carbon-done,10d
        Graphs             : nitrogen-2, after carbon-done, 10d
        Nitrogen Release Ready : nitrogen-done-done, after nitrogen-2, 0d
```