# Unit 7: SEO, Recommendation and Analytics, 20-minute one shot

| Minutes | Do |
|---|---|
| 0-5 | Section 1: SEO |
| 5-7 | Section 2: how a search engine works |
| 7-11 | Section 3: PageRank |
| 11-16 | Section 4: recommendation systems |
| 16-18 | Section 5: analytics |
| 18-20 | Section 6: templates, then the self-test |

**Whole unit in one story:** people **find** my hoodie site on Google (SEO), the site **suggests** hoodies they like (recommendation), and I **study** what they did (analytics).

---

## 1. SEO

**Definition:** Search Engine Optimization improves a site so it ranks higher in unpaid (organic) search results.

**Why essential:** free steady traffic, trust in top results, visitors ready to buy, better user experience, cheaper than ads over time.

| | On-page (2078) | Off-page (2079) |
|---|---|---|
| Where | Inside your site | Outside your site |
| Control | Full | Little |
| Uses | Content, tags, speed | Links, mentions |
| Tells Google | What the page is about | How trusted it is |

**Like a job seeker:** on-page = your CV. Off-page = what others say about you.

### On-page steps: go from the top of the page to the bottom

1. Research **keywords**
2. Put them in the **title**, headings and URL
3. Write a clear **meta description**
4. Publish useful, original **content**
5. Add **alt text** to images
6. Link your pages together (**internal links**)
7. Make it **fast** and mobile-friendly
8. Use **HTTPS**, a sitemap and structured data

### Off-page steps: who can talk about you?

1. **Backlinks** from trusted sites (most important)
2. Guest posts
3. Social media sharing
4. Influencer mentions and reviews
5. Local listings
6. Forums and Q&A

**White hat:** follows the rules. **Black hat:** keyword stuffing, bought links, cloaking; can be penalized.

---

## 2. How a search engine works (2081)

**Hook:** Crawl -> Index -> Understand -> Rank -> Serve

```
Web -> CRAWLER -> INDEXER -> INDEX (database)
                                 |
User query -> Query processor -> RANKING -> Results page
```

**Think of a library:**

| Step | Library | Search engine |
|---|---|---|
| Crawl | Collect the books | Bots follow links to find pages |
| Index | Make a catalogue | Store content in an **inverted index** (word -> pages) |
| Understand | Listen to the reader | Process words, spelling and intent |
| Rank | Choose the best books | Order by relevance, links, quality, speed, location |
| Serve | Hand them over | Show the results page |

---

## 3. PageRank (2082)

**Definition:** an algorithm by Larry Page and Sergey Brin that scores a page by the **number and quality of links** pointing to it.

**Idea:** a link is a **vote**. Votes from important pages count more, and a page **shares its vote** among all its outgoing links.

**PR(A) = (1 - d) + d [ PR(T1)/C(T1) + ... + PR(Tn)/C(Tn) ]**

- **T** = a page linking to A
- **C(T)** = number of outgoing links on T
- **d** = damping factor, usually 0.85, so (1 - d) = 0.15

### Numerical in 4 steps

**Question:** A links to B and C. B links to C. C links to A. Start with PR = 1.

**Step 1. Draw it and count outgoing links:** A = 2, B = 1, C = 1

**Step 2. For each page, ask "who links to me?"**
- A gets a link from C
- B gets a link from A
- C gets links from A and B

**Step 3. Write the equations**
- PR(A) = 0.15 + 0.85 x PR(C)/1
- PR(B) = 0.15 + 0.85 x PR(A)/2
- PR(C) = 0.15 + 0.85 x [PR(A)/2 + PR(B)/1]

**Step 4. Fill in the table, using only the row before**

| Iteration | A | B | C |
|---|---|---|---|
| 0 | 1 | 1 | 1 |
| 1 | 1.000 | 0.575 | 1.425 |
| 2 | 1.361 | 0.575 | 1.064 |
| Final (after many) | 1.163 | 0.644 | 1.192 |

**Order: C > A > B.** In the exam, do the number of iterations asked. After only 2, A is first, so say the values have not settled yet.

**Significance:** ranks by authority, harder to cheat than counting keywords. Today it is one of many ranking signals.

**Raise a store's PageRank:** earn links from quality sites, publish guides worth linking to, link related products, fix broken links, remove duplicate pages, get listed by suppliers and reviewers, avoid bought links.

---

## 4. Recommendation systems (2078, 2080, 2082)

**Definition:** software that predicts what a user will like and suggests it. *Amazon "customers also bought", Netflix.*

**Significance:** more sales, cross-selling, easier discovery, personalization, loyalty.

| | Content-based | Collaborative |
|---|---|---|
| **One line** | "**Similar items** to what you liked" | "**Similar people** liked this" |
| Uses | Item features | Other users' ratings |
| Users needed | Works with one | Needs many |
| New items | Fine | Problem (cold start) |
| Suggestions | Stay similar | Can surprise you |
| Problem | Overspecialization | Sparse data, cold start |
| Example | You bought a black hoodie, so it suggests another black hoodie | You and Sita like the same things; Sita bought shoes, so it suggests shoes |

- **Content-based steps:** describe items -> build user profile -> measure similarity -> recommend the closest
- **Collaborative steps:** collect ratings -> find similar users or items -> predict rating -> recommend the highest
- **Types of collaborative:** user-based (similar users), item-based (items rated alike)
- **Cold start:** no data yet about a new user or item
- **Hybrid:** joins both and reduces their weaknesses

### Numerical: predict U1's rating for I4

| | I1 | I2 | I3 | I4 |
|---|---|---|---|---|
| U1 | 5 | 3 | 4 | **?** |
| U2 | 4 | 2 | 4 | 5 |
| U3 | 1 | 5 | 2 | 2 |

**Step 1. Similarity = (multiply and add) / (length x length)**

Length = square root of the sum of squares, using I1 to I3 only.
- U1: sqrt(25+9+16) = sqrt50. U2: sqrt(16+4+16) = sqrt36. U3: sqrt(1+25+4) = sqrt30
- sim(U1,U2) = (5x4 + 3x2 + 4x4) / (sqrt50 x sqrt36) = 42/42.43 = **0.990**
- sim(U1,U3) = (5x1 + 3x5 + 4x2) / (sqrt50 x sqrt30) = 28/38.73 = **0.723**

**Step 2. Weighted average = (similarity x rating, added) / (similarities added)**
- (0.990 x 5 + 0.723 x 2) / (0.990 + 0.723) = 6.396/1.713 = **3.73**

U1 would probably rate I4 about **3.7 out of 5**, so recommend it.

### Using both in a store (2078, 2082)

1. Collect views, purchases and ratings
2. New user: popular items and content-based
3. User with history: collaborative
4. Combine the scores (hybrid)
5. Show on home, product and cart pages
6. Test with CTR and conversion rate

---

## 5. Analytics (2079)

| | Google Analytics | Social media analytics |
|---|---|---|
| **What** | Free tool that tracks website visitors | Collecting and studying social media data |
| **How** | Account -> tracking code -> goals -> reports -> improve | Goals -> collect -> clean -> analyse -> act |
| **Shows** | Users, traffic source, pages, conversions, device, location | Reach, engagement, followers, shares, sentiment |
| **Significance** | What works, where buyers leave, where to spend on ads | Understand customers, measure campaigns, watch competitors, handle complaints early |
| **Tools** | Google Analytics | Meta Business Suite, X Analytics, Hootsuite |

---

## 6. Answer templates

### SEO (5 marks)

> **Definition:** SEO improves a site so it ranks higher in unpaid search results. ___-page SEO means work done (inside / outside) the site.
> **Points:** 5 to 6 steps, one line each.
> **Example:** A hoodie store ___.
> **Conclusion:** Thus, SEO brings free, steady visitors who are ready to buy.

### Search engine (5 marks)

> Definition -> diagram -> 5 steps (Crawl, Index, Understand, Rank, Serve) -> example search: "black hoodie Kathmandu".

### PageRank (5 marks)

> Definition -> "a link is a vote" -> formula with every symbol explained -> small example -> 4 ways to raise it.

### Content-based vs collaborative (5 marks)

> Define recommendation system -> define both in one line -> table with 4+ rows -> hoodie example of each -> hybrid as the conclusion.

### If you forget everything

> - **SEO:** "Make the site useful, fast and trusted, so search engines show it first."
> - **Search engine:** "Find pages, store them, match the query, order them, show them."
> - **Recommendation:** "Study the user or similar users, then suggest what they may like."
> - **Analytics:** "Collect data, study it, improve the business."
>
> Expand each part of the sentence into one point.

---

## Self-test (cover the answers)

1. Is a backlink on-page or off-page?
2. Write the 5 steps of a search engine.
3. X links to Y and Z. Y links to Z. Z links to X. All start at 1, d = 0.85. Find PR(Y) after one iteration.
4. Which method suffers when a new item has no ratings?
5. "People similar to you liked this": which method?

**Answers:** 1: off-page. 2: Crawl, Index, Understand, Rank, Serve. 3: 0.15 + 0.85 x 1/2 = 0.575. 4: collaborative (cold start). 5: collaborative.
