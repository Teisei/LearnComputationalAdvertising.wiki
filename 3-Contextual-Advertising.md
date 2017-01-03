# Content Match Basics

### Contextual Advertising (Content Match)

1. Targeted advertising for advertisements appearing on websites or other media.
2. Supports the diversity of the web;
3. Players: Google Adsense, Microsoft ContentAds.

### General interaction picture

	[Web Publishers]          [Advertisers]
           -                      -
             -                  -
               -              -
                 [Web Network]
                       -
                        -
                         -
                      [Users]

### Relationship with Sponsored Search

Type|Sponsored Search|Contextual Advertising
---|---|---
Main goal|increase volume|same
Ad type|same|same
Coverage||100%
Leading role||publisher
Text size|less|more
Text focused|more|less
Text intentional|more|less

### The Challenges

1. Very thin margin business;
2. CTR very low – orders of magnitude, ranges in ranges 0.001-0.1%;
3. Higher CTR variance;
4. Lower conversions – less of a clear intent;
5. High volume - many page views per day;
6. More difficult ad placement – not as intentional as search and more difficult for the advertisers to help;
7. Lower earnings: 1) lower bids 2) share revenue with the publisher;
8. Other benefits: User tracking.




<br>

---

# Content Match Ad Selection

### Two main implementation strategies

- Phrase extraction
    1. Extract phrases from the page;
    2. Use these phrases to select ads.
- IR approach
    1. Treat CM as a document similarity problem.

### Key Information Retrieval Concepts

- Representation: Treat the ads as documents in IR;
- Optimization/solution: Retrieve the ads by evaluating the query over the ad corpus.

##### Details:

1. query = full context (content, user profile, environment, etc) => features;
2. document = (ads)
3. Devise a scoring function = predicates on q-features + d-features + weights;
4. Build a search engine that produces quickly the ads that maximize the scoring function.

##### One similarity measure: Vector Space Proximity

cosine similarity, dot product

##### Metrics

- Precision: fraction of retrieved documents that are relevant;
- Recall: proportion of relevant documents (ads) in the retrieved documents.



<br>

---

# Case Studies

### Phrase Extraction for Contextual Advertising

- Reference: Finding Advertising Keywords on Web Pages. Wen-tau Yih et al. In Proc. of WWW 2006
- Goal: Given a page, find phrases that are good for placing ads.

##### System Architecture

0. Input: Web page;
1. Preprocessor: process html text;
2. Candidate Selector: generate candidates;
3. Classifier: score the candidates;
4. Postprocessor: score -> probability;
5. Output: bid phrases.

##### Candidate Selection

##### Classifier

##### Features

##### Experiments

1. Data
2. Measuring quality
3. Results
4. Feature importance

##### Conclusion

### IR Methods for content match and retrieval

- Reference: Impedance coupling in content-targeted advertising. Ribeiro-Neto et al. SIGIR 2005.



<br>

---

# Reading list

No|Paper|Method
---|---|---
1|Find Advertising Keywords on Web Pages. Wen-tau Yih et al. In Proc. of WWW 2006| phrase extraction ad selection
2 | Impedance coupling in content-targeted advertising. Ribero-Neto et al. In Proc of SIGIR 2005 | IR ad selection
3 | A Semantic Approach to Contextual Advertising..Broder et al, In Proc. of SIGIR 2007 | IR ad selection
4 | Contextual Advertising by Combining Relevance with Click Feedback. D.Chakrabarti et al. In Proc of WWW 2008 | IR ad selection using clicks
5 | To Swing or not to Swing: Predicting when (not) to Advertise. Broder et al, CIKM 2008 | various 


<br>

---

# Summary

1. One of the two textual advertising channels on the web
2. Supports a large swath of the web eco system
3. Challenging from both business and tech side
    - No clear intent
    - Lower ctr/conversion
    - Higher volume
    - Share revenue with publisher
4. Two types of ad placement mechanisms:
    - Phrase extraction form the publisher pages
    - IR-style matching of the page content to the ads
    - Use of clic
5. Industrial systems likely using a combination of technologies
6. Space for improvement in today’s state-of-the-art 