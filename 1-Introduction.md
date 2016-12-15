### References

[1] [Introduction to Computational Advertising, Stanford](https://web.stanford.edu/class/msande239/lectures-2011/Lecture%2001%20Intro.pdf)<br>
[2] [网易云课堂：《计算广告学》，刘鹏](http://study.163.com/course/introduction.htm?courseId=321007#/courseDetail)<br>
[3] [MS&E 239: Introduction to Computational Advertising, Stanford University](https://web.stanford.edu/class/msande239/)<br>

---

### What is computational advertising?

`Find the "best match" between a given user in a given context and a suitable advertisement.`

##### Why online?

1. more measurable;
2. more efficient;
3. more targetable.

##### Key Sub-problems

1. Representation = represent the user, the context, and the ads in an effective & efficient way
2. Definition of the mathematical optimization
    capture the actual marketplace constraints and goals
3. Solution = solve the optimization problem in an effective & efficient way 

##### Types of Ads

1. Graphical Ads: 
2. Textual Ads: 
    1. Ads driven by search keywords = “sponsored search” 
    2. Ads driven by the content of a web page = “content match” 

---


### Terms/Concepts

- ROI: 
- `CPM` = cost per thousand impressions
- CPC = cost per click
- CPT/CPA = cost per transaction/action a.k.a.referral fees or affiliate fees
- CTR = 

---

### Parts

##### Participants and Ad selection

1. Advertisers: ROI and volume
2. User: Relevance
3. Publishers: Revenue per impressions/search
4. Ad network: Revenue and growth

`Ad selection: optimize for a goal that balances the utilities of the four participants.`

##### Setting the ad retrieval problem

1. Ads corpus =
    Textual Ads: Bid phrase(s) + Title + Creative + URL + Landing Page + …
    Graphical Ads: Advertiser supplied meta data + URL + Landing Page + Content of pages with clicks…
2. Query features =
    Search Keywords + Outside Knowledge Expansion + Context features
3. Context features (for sponsored search) =
    Location + User data + Previous searches + …
4. Context features (for content match) =
    Location + User data + Page topic + Page keywords …

##### Efficiency requirements: Scale and Cost of Serving

1. The Billions:
    - Billions of individual ads in sponsored search and content match
    - Billions of unique queries/millions of searches per hour
    - Trillions of page impressions (content match and graphical advertising)
    - Billions of users
2. The Milliseconds:
    - Requests served while the user ‘waits’: no more than 100ms response time
3. The Money:
    - Serving each requests require some CPU amount
    - Data usually needs to be in memory
    - Per-request cost needs to be lower than the serving cost
    - Low CTR make this a challenging problem


---

### New! Application domains and techniques!!

1. Conferences
    - WWW (World Wide Web)
    - WSDM (Web Search and Data Mining)
    - SIGIR (Information Retrieval)
    - CIKM (Information and Knowledge Management)
    - EC (Electronic Commerce)
    - workshops in 2009: SIGIR, KDD, EC, WINE
    - First to sixth Workshop on Sponsored Search Auctions