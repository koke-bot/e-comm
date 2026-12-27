# Unit 7: Optimizing E-commerce Systems (5 hrs)

**Expect:** one or two 5-mark questions. SEO in some form came in 2078, 79, 81, 82. Recommendation came in 2078, 80, 82.

## 1. SEO

**Search Engine Optimization** improves a site so it ranks higher in unpaid (organic) search results.

**Why it is essential:** free, steady traffic; people trust top results; brings visitors ready to buy; better user experience; cheaper than ads over time.

### On-page SEO (2078): inside your own site
1. Research keywords people search.
2. Put the keyword in the title tag, headings and URL.
3. Write a clear meta description.
4. Publish useful, original content.
5. Add alt text to images.
6. Link pages to each other.
7. Make the site fast and mobile-friendly.
8. Use HTTPS, a sitemap and structured data.

### Off-page SEO (2079): outside your site
1. **Backlinks** from trusted sites (most important)
2. Guest posts
3. Social media sharing
4. Influencer mentions and reviews
5. Local listings
6. Forums and Q&A

| On-page | Off-page |
|---|---|
| Inside the site | Outside the site |
| Full control | Little control |
| Content, tags, speed | Links, mentions |
| Tells what the page is about | Tells how trusted it is |

**White hat:** follows the rules. **Black hat:** keyword stuffing, bought links, cloaking; can be penalized.

## 2. How search engines work (2081)

```
Web -> CRAWLER -> INDEXER -> INDEX (database)
                                 |
User query -> Query processor -> RANKING -> Results page
```
1. **Crawling:** bots follow links to find pages.
2. **Indexing:** content is analysed and stored in an **inverted index** (word -> pages).
3. **Query processing:** understands words, spelling and intent.
4. **Ranking:** orders by relevance, links, quality, speed, location.
5. **Serving:** shows results with ads and snippets.

## 3. PageRank (2082)

An algorithm by Larry Page and Sergey Brin that scores a page by the **number and quality of links** pointing to it. A link is like a vote, and votes from important pages count more.

**PR(A) = (1 - d) + d [ PR(T1)/C(T1) + ... + PR(Tn)/C(Tn) ]**

- T1..Tn: pages linking to A
- C(T): number of outgoing links on T
- d: damping factor, usually 0.85

### Numerical
A links to B and C. B links to C. C links to A. Start with PR = 1 and d = 0.85.

- PR(A) = 0.15 + 0.85 x PR(C)/1
- PR(B) = 0.15 + 0.85 x PR(A)/2
- PR(C) = 0.15 + 0.85 x [PR(A)/2 + PR(B)/1]

| Iteration | A | B | C |
|---|---|---|---|
| 0 | 1 | 1 | 1 |
| 1 | 1.000 | 0.575 | 1.425 |
| 2 | 1.361 | 0.575 | 1.064 |
| Final (converged) | 1.163 | 0.644 | 1.192 |

Final order: **C > A > B**. Each row uses only the values of the row before. Notice that iteration 2 still shows A first, so do not judge the order too early.

**Significance:** ranks by authority, harder to cheat than counting keywords. Today it is one of many ranking signals.

**Raising a store's PageRank:** earn links from quality sites, publish guides worth linking to, link related products internally, fix broken links, remove duplicate pages, get listed by suppliers and reviewers, avoid bought links.

## 4. Recommendation systems (2078, 80, 82)

Software that predicts what a user will like and suggests it.

**Significance:** more sales, bigger orders (cross-selling), easier discovery, personalization, loyalty. *Amazon "customers also bought", Netflix.*

### Content-based
Recommends items **similar to what the user liked before**.
Steps: describe items by features -> build user profile -> measure similarity (often cosine) -> recommend the closest.
*You bought a mystery novel, so it suggests more mystery novels.*

### Collaborative
Recommends what **similar users** liked.
- **User-based:** find similar users
- **Item-based:** find items rated alike

*You and Sita rate alike; Sita liked item X, so X is suggested to you.*

| Content-based | Collaborative |
|---|---|
| Uses item features | Uses other users' ratings |
| Works with one user | Needs many users |
| New items are fine | New items are a problem (cold start) |
| Suggestions stay similar | Can surprise the user |
| Needs good descriptions | Needs no item details |
| Problem: overspecialization | Problem: sparse data, cold start |

**Hybrid** joins both and reduces the weaknesses.

### Numerical: predict a rating

| | I1 | I2 | I3 | I4 |
|---|---|---|---|---|
| U1 | 5 | 3 | 4 | ? |
| U2 | 4 | 2 | 4 | 5 |
| U3 | 1 | 5 | 2 | 2 |

**Step 1, cosine similarity on I1 to I3**
- sim(U1,U2) = (5x4 + 3x2 + 4x4) / (sqrt50 x sqrt36) = 42/42.43 = **0.990**
- sim(U1,U3) = (5x1 + 3x5 + 4x2) / (sqrt50 x sqrt30) = 28/38.73 = **0.723**

**Step 2, weighted average**
- (0.990x5 + 0.723x2) / (0.990 + 0.723) = 6.396/1.713 = **3.73**

U1 would probably rate I4 about 3.7, so recommend it.

### Applying both as an expert (2082, 2078)
1. Collect views, purchases, ratings.
2. New user: show popular items and content-based matches.
3. User with history: collaborative filtering.
4. Combine scores (hybrid).
5. Show on home, product and cart pages.
6. Test with CTR and conversion rate.

## 5. Analytics (2079)

### Google Analytics
Free tool that tracks website visitors.
**How:** create account -> add tracking code -> set goals -> read reports -> improve.
**Shows:** users, traffic source, pages viewed, engagement, conversions, device, location.
**Significance:** shows what works, finds where buyers leave, supports ad budget decisions.

### Social media analytics
Collecting and studying social media data.
**How:** set goals -> collect data -> clean -> analyse (sentiment, trends) -> act.
**Shows:** reach, engagement, followers, shares, sentiment.
**Tools:** Meta Business Suite, X Analytics, Hootsuite.
**Significance:** understand customers, measure campaigns, watch competitors, handle complaints early.

## Test yourself
1. Recalculate the PageRank iterations without looking.
2. Five on-page and five off-page steps.
3. What is cold start, and which method suffers from it?
4. Draw the search engine flow.
