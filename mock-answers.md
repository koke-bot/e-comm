# Mock Answers and Marking Guide

The mark splits are my estimate of a fair scheme, not TU's official one. Be strict: a point counts only if you **explained** it.

## MOCK 1

**1. Dual signature (10)** -> `unit-3-payment.md`, section 1
- Definition and need, linking OI and PI for two receivers (2)
- Diagram and formula DS = E(PRc, H(H(PI) || H(OI))) (3)
- Verification by merchant and bank (2)
- Four purchase request messages, with contents of the third (3)

**2. B2B (10)** -> `unit-2-business-models.md`, section 4
- Definition and features (1.5)
- Classification diagram (1.5)
- Four net marketplaces with examples (4)
- Two private networks with examples (2)
- Benefits (1)

**3. Threats and security (10)** -> `unit-5-security.md`, sections 2 and 3
- Definition and three vulnerable points (1)
- Five or more threats explained (4)
- Client (1.5), server (1.5), transaction (2)

**4. ETA offences (5)** -> `unit-1-introduction.md`, section 1
- Introduction (1), four offences with punishments (4)

**5. Revenue models (5)** -> `unit-2-business-models.md`, section 1
- Definition (1), five types with examples (4)

**6. Auctions (5)** -> `unit-3-payment.md`, section 9
- Three types compared (3)
- **The Rs 800 bidder wins and pays Rs 720**, the second-highest bid (2)

**7. Shopping cart (5)** -> `unit-4-building.md`, section 4
- Definition (1), functions (2), building steps with session (2)

**8. Digital signature (5)** -> `unit-5-security.md`, section 6
- Nonrepudiation defined (1), diagram (2), signing and verifying (1), why only the private key holder could sign, and the CA's role (1)

**9. Numerical (5):** one mark each
- CTR = 2500/100000 x 100 = **2.5%**
- CPM = 15000/100000 x 1000 = **Rs 150**
- CPC = 15000/2500 = **Rs 6**
- Conversion rate = 50/2500 x 100 = **2%**
- CPA = 15000/50 = **Rs 300**

**10. Programmatic and RTB (5)** -> `unit-6-digital-marketing.md`, section 4
- Definition (1), diagram (1.5), RTB steps (1.5), pros/cons (1)

**11. Search engine (5)** -> `unit-7-seo-recommendation.md`, section 2
- Diagram (2), crawl, index, rank and serve explained (3)

**12. Filtering (5)** -> `unit-7-seo-recommendation.md`, section 4
- Definitions with examples (2), four differences (2), cold start (1)
- **Cold start:** a new user or item has no ratings, so collaborative filtering cannot compare it. Fix with popular items, content-based matches or asking preferences at sign-up.

## MOCK 2

**1. Business model for online grocery (10):** definition (1), eight elements (8), conclusion (1)
- *Value proposition:* fresh food delivered in 2 hours
- *Revenue:* sales margin, delivery fee, supplier ads
- *Market opportunity:* busy city families in Kathmandu Valley
- *Competitive environment:* local kirana shops, supermarkets, other apps
- *Competitive advantage:* direct links with farmers, so fresher and cheaper
- *Market strategy:* first-order discount, referral, Facebook ads
- *Organization:* buying, storage, delivery, IT, support
- *Management:* people experienced in retail and logistics

**2. Payments (10)** -> `unit-3-payment.md`, sections 2, 3, 6
- Each method's working, 2.5 x 3 (7.5), comparison (2.5)

| | Wallet | E-check | Credit card |
|---|---|---|---|
| Speed | Instant | Slow clearing | Instant approval |
| Cost | Low | Low | Higher fees |
| Best for | Small daily payments | Large B2B | Online shopping, foreign sites |
| Risk | Phone theft | May bounce | Card fraud, chargeback |

**3. Digital marketing (10)** -> `unit-6-digital-marketing.md`, sections 1 and 3
- Definition (1), four or five reasons (3), four metrics with formula/meaning and action (6)

**4. Omni-channel (5):** definitions (2), differences (2), example (1)
- Multi-channel: separate channels, separate data. Omni-channel: connected channels, shared cart and history.

**5. EDI (5):** definition (1), four layers (3), example or flow (1)

**6. SET authorization and capture (5):** authorization (2.5), capture (2.5). Mention the **capture token**.

**7. Catalogs (5):** four differences (2.5), creation steps (2.5)

**8. Social engineering (5):** definition (1), types (1.5), defences (2.5)

**9. SSL (5):** handshake (3), three or more differences from SET (2)

**10. Pricing models (5):** introduction (1), four models with use (4)

**11. PageRank (5):** formula (1), equations (1), iterations (3)

| Iteration | A | B | C |
|---|---|---|---|
| 1 | 1.000 | 0.575 | 1.425 |
| 2 | 1.361 | 0.575 | 1.064 |

If you used new values immediately within an iteration, your numbers will differ. That is also a known method, but state which one you use.

**12. Off-page SEO (5):** definition (1), four or more methods (3), e-commerce example (1)

## ORAL TEST ANSWERS

1. Secure Electronic Transaction
2. Certificate authority
3. The card/payment information (PI)
4. Sender's private key
5. Double
6. Dutch
7. clicks / impressions x 100
8. earnings / impressions x 1000
9. Hits
10. % who buy once and do not return within a year
11. 0.85
12. Off-page
13. Map from words to the pages containing them
14. Collaborative
15. Law (chair), IT, commerce
16. Product, process, delivery agent
17. Large firms in that industry
18. ANSI X12, EDIFACT
19. Value proposition
20. Advertising, subscription, transaction fee, sales, affiliate
21. DNS
22. Integrity
23. IPS
24. HTTP is stateless
25. Showing ads to people who visited before

## What your Mock 1 score means

| Score | Do next |
|---|---|
| 45+ | Revise weak spots, then rest |
| 38-44 | On track. Redo every answer below 3/5 |
| 28-37 | Revise the "safe 14" in `important-questions.md` |
| Below 28 | Skip Tier 3. Memorize Tier 1 only, then retry Section B |
