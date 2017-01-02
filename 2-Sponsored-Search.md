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

### Balance

##### Optimization

`Utility = α * UtilityAdvertiser + β * UtilityUser + γ * UtilitySE`

where `α + β + γ = 1`

##### Utility - more pragmatic view

##### Why do it this way?

<br>
<br>

### Concepts

- Types of `Web Queries`

    1. Informational: want to learn about sth;
    2. Navigational: want to go to that page;
    3. Transactional: want to do sth.

- Components of `Textual Ads`

    1. Visible: Title, Creative, Display URL;
    2. Invisible: Bid phrase, Bid.

- Relationship between `Ads` and `Query`
    1. Ads satisfy directly the intent of the query + sth not directly specified.

- Types of `Landing Pages`
    1. Category(37.5%): Landing page captures the broad category of the query;
    2. Search Transfer(26%): Land on dynamically generated search results on the advertiser's web page;
    3. Home page(25%): Land on advertise's home page;
    4. Other(11.5%): Land on promotions and forms.

<br>
<br>







---

# Ad Selection

### Match Types and Challenges

##### Exact Match

`Exact match` is what the advertiser bid on that specific query a certain amount;

1. Example query: "Miele dishwashers"
    - singular: Miele dishwasher;
    - misspelling: Meile dishwashers;
    - re-order, noise word: Dishwashers by Miele.
2. Choose which exact match?
    - Vary quality
    - Suitable location
    - More suitable ads
    - Budget drain
    - Economic considerations

##### Advanced Match

The advertiser did not bid on that specific keyword, but the query is deemed of interest to the advertiser. 

1. Reason for `Advanced match` is better, advertiser usually opt-in to subscribe to it:
    - Advertisers need volume;
    - Search engine needs revenue;
    - Users need relevance! 

##### Implementation

1. Lookup and ordering in Database;
2. IR approach.

### Phased selection

##### Two Phases

1. Ad Retrieval: select a small set from large search space;
2. Ad Reordering: calculate with more data and more complex calculation.

##### Two Types of Reordering

1. Reactive: choose one, see, predict preformance;
2. Predictive: select features, train model, predict performance.

##### Indication of Success

1. Relevance data
    - Limited editorial resources
    - Editors require precise instruction
    - How to deal with multiple dimensions?
    - Editors cannot understand every domain and every user need
2. Click data
    - Higher volume - might need sampling
    - Binary (click / no click)
    - CTR usually very low
    - People do not click  on ads even when they are relevant
    - Much more noise

### Data

1. Query sessions;
2. Users;
3. Queries;
4. Ads;
5. Web pages.

<br>
<br>

---

# Query Rewriting

### Typical query rewriting workflow

### Related topics

1. Guessing keywords for advertiser is risky
    - 
    - what to charge
2. Semi-automatic approach
    - Propose rewrites;
    - Let them choose;
    - Advertiser determines the bid.
3. Reading List: see in Stanford course slides.

### Query Rewriting using Web Search Logs

Use the knowledge of the users to generate rewrites.

1. Find query stream / session boundaries
    - Split by time period;
    - labeling, similarity, Machine Learning.
2. Types
    - switch tasks;
    - insertions, substitutions, deletions;
    - spell correction， mixture, specialization, generalization, other.
3. Probability of determining rewrites
    - Determine if `p(rw|q) >> p(rw)`;
    - `p(rw|q) = p(rw, q) / p(q)`;
    - Maximum likelihood, frequency in the training data, other statistical tests.

### Clicks graphs and random walks for query rewrite generation

1. Definition
    - bipartite graph: Node(queries, ads), Edge(query-ad);
    - Edge weight: unweighted, clicks, CTR;
    - Target: compute similarity between query pairs.

2. Algo: SimiRank
    - Two queries are similar if they are connected to similar ads;
    - Two ads are similar if they are connected to similar queries.


### Online query rewriting

### Query fragment rewriting