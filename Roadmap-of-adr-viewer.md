The following is an indicative roadmap for the adr-viewer tool.

This roadmap is meant to be representative only, and, whilst every effort will be made to comply, some features may not make a release, or be discarded altogether, others may be delayed, nor will any release necessarily be on the date publicised.

```mermaid
gantt
    title Roadmap for adr-viewer
    dateFormat  YYYY-MM-DD
    section Release 1.4.0 "Boron"
        Start of Boron Release : boron-0, 2022-08-19, 0d
        Remove/Upggrade Bootstrap : done, boron-1,2022-08-20, 2022-08-24 
        ADR page title         : done, boron-2, 2022-08-20, 2022-08-24
        Timelines              : active, boron-3, after boron-1,  10d
        Deploy using Github Actions : done, boron-4, after boron-1, 10d
        Improve Accessibility  : done, boron-5, after boron-1, 10d
        Boron Release Ready    : boron-done, after boron-5, 0d
    
    section Release 1.5.0 "Carbon"
        Different formats of ADRs :  carbon-1, after boron-done, 10d
        Carbon Release Ready      :  carbon-done, after carbon-1, 0d
    
    section Release 1.6.0 "Nitrogen"
        Visualisation      : nitrogen-1, after carbon-done,10d
        Graphs             : nitrogen-2, after carbon-done, 10d
        Nitrogen Release Ready : nitrogen-done-done, after nitrogen-2, 0d
```