# References

[1] [Computational Advertising: Lecture 3, Sponsored search 1](https://web.stanford.edu/class/msande239/lectures-2011/Lecture%2003%20Sponsored%20Search%201%202011.pdf) <br>

---

# Sponsored Search

### Three participants:

1. Advertisers: 
    - Submit ads associated to certain bid phrases
    - Bid for position
    - Pay CPC
2. User:
    - Make queries to search engine, expressing some intent
3. Publisher, Agency: Search Engine
    - Executes query against web corpus + other data sources
    - Executes query against the ad corpus
    - Display a Search Results Page(SERP) = integration of web results, other data, and ads

### Utility: What do they want? Conflicts

1. Advertiser:
    - Immediate value
    - Future value: hard to model
2. User:
    - useful ads
3. Search Engine:
    ...

Role          | CPS           | clicks      | good ads         | PPC
---           | ---           | ---         | ---              | ---
Advertiser    | no, expensive | yes, volume | ~                | yes, RIO
Search Engine | yes, revenue  | yes, revenue| yes, more clicks | yes, Revenue
User          | ~             | ~           | yes, useful      | no, bad experience

<br>

### Balance => Optimization

`Utility = α * UtilityAdvertiser + β * UtilityUser + γ * UtilitySE`

where `α + β + γ = 1`

### Utility - more pragmatic view

### Why do it this way?

<br>
<br>

---

# Web Queries



