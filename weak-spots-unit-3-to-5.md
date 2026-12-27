# Weak spots: Units 3 to 5

Made from the question session. Scores are estimates, not official marks.

| Unit | Score | Note |
|---|---|---|
| 3 Payment | 26.5/50 (53%) | All 10 questions tried |
| 4 Building | 14.5/25 (58%) | Two parts skipped, so the real level is probably higher |
| 5 Security | Not enough data | Only 1 question marked (2/5); the rest skipped or not asked |

## Revise in this order

1. **SET purchase request** (0/5; asked 2081)
2. **SET authorization and capture** (2/5; asked 2080)
3. **Auctions** (2/5; asked 2079, 2082)
4. **Access control, IDS, SSL** (not confident; asked 2080, 2081)
5. **Dual signature: what the merchant receives** (3/5; asked 2081)
6. **Digital cash** (2.5/5; asked 2079)
7. Everything else in Part A, then the checklist in Part B

## The habit that costs the most marks

**Leaving parts of a question unanswered.** It happened in most answers.

- Number your answers to match the question: 1, 2, 3, 4.
- Before moving on, count the parts asked and the parts written.
- For "name and explain", write one line beside every name.
- Do not skip a part because it is easy. Easy parts are quick marks.

---

# Part A: Weak points, with the correct answer

## Unit 3: Payment

### 1. SET purchase request (top priority)

**Hook:** Hello -> Hello back -> Order -> Received

1. **Initiate Request:** customer asks for certificates.
2. **Initiate Response:** merchant sends a transaction ID, its certificate and the gateway's certificate.
3. **Purchase Request:** customer sends the order, plus a locked box for the bank.
4. **Purchase Response:** merchant verifies the certificate and DS, forwards the box to the gateway, and acknowledges the order.

```
For the merchant:       OI + PIMD + DS
For the bank (locked):  PI + OIMD + DS
Also:                   digital envelope, cardholder certificate
```

- A random **session key** locks the box.
- **Digital envelope** = that session key locked with the **gateway's public key**.
- The merchant cannot open it, because only the gateway has the matching **private key**.

### 2. SET authorization and capture (top priority)

**Authorization = permission. Capture = money.** Think of a hotel: card checked at check-in, money taken at check-out.

| Authorization | Capture |
|---|---|
| 1. Merchant sends the locked box and its signed request to the gateway | 1. Merchant sends a capture request with the **capture token** |
| 2. Gateway opens the box, checks certificates and DS | 2. Gateway verifies it and sends a clearing request to the issuer |
| 3. Gateway asks the **issuer**, which approves | 3. Money moves to the merchant's account at the **acquirer** |
| 4. Gateway returns a **capture token** | 4. Gateway sends a capture response as a record |
| 5. Merchant ships the goods | |

### 3. Auctions (top priority)

| Type | How it works | Picture |
|---|---|---|
| English | Price goes up, highest bidder wins | Climbing stairs |
| Dutch | Price comes down, first to accept wins | Going down a slide |
| Vickrey | Sealed bids, highest wins, pays the second-highest price | Closed envelopes |
| Double | Many buyers and sellers bid, matched where prices meet | Stock market |

**Vickrey:** bids 100, 120, 150. The 150 bidder wins and pays **120**.

### 4. Dual signature

- **I wrote:** the merchant receives PI. **Correct:** the merchant receives **OI + PIMD + DS** and never reads the PI.
- The bank receives **PI + OIMD + DS**.
- **Rule:** own message + the other's hash + DS.
- **Merchant's check:** hash OI -> join with PIMD -> hash again -> compare with the DS opened using the customer's public key.
- The DS is not only a hash. It is the final hash **signed with the customer's private key**.

### 5. Digital cash

- Spending one token twice = **double spending**.
- The bank checks that a token is genuine and **unspent**, not whether it has expired.
- After use, the bank records the serial number as spent and credits the **seller**.
- **Blind signature:** the bank signs without seeing the serial number, which keeps the customer **anonymous**.
- **eSewa is not digital cash:** it is a balance in an account. With digital cash, the token itself is the money.

### 6. Virtual currency

- It is **not** a form of digital cash. A bank issues digital cash. Virtual currency is **not issued by a central bank**.
- **Bitcoin:** Sign -> **Broadcast** -> **Block** -> **Proof of work** -> Chain

### 7. Smaller fixes

| Topic | Correct point |
|---|---|
| Credit card: approval | The **issuer** approves. The card network only passes messages. |
| Credit card: issuer checks | Card validity, available credit, fraud |
| Credit card: after approval | **Settlement:** issuer pays acquirer -> merchant is paid -> customer is billed. Hook: Ask -> Answer -> Settle |
| E-check: who checks | The clearing house is the postman. The **buyer's bank** is the judge. |
| E-check: advantage over a card | Lower fees, good for large B2B payments |
| E-check: seller's step | The seller **endorses** it |
| Stored value | Load money **first**, spend later |
| Smart card | A card with a **chip**. **Contact** = insert, **contactless** = tap (NFC/RFID) |
| Wallet: server's role | Checks PIN and balance, moves the money, notifies both sides |
| Wallet types | **Closed:** one company. **Semi-closed:** shops with an agreement. **Open:** almost anywhere, plus cash withdrawal |
| EBPP | **Shows** bills online and lets customers **pay** them |
| Consolidator | Bills from **many companies in one place** |
| SET: how the CA checks | Asks the **issuer** about the cardholder and the **acquirer** about the merchant |
| Certificate | Links an identity to a **public key** |
| Nepal | Regulator: **Nepal Rastra Bank** |

## Unit 4: Building

| Topic | Correct point |
|---|---|
| E-catalog | An **online list of products** with names, prices, images, descriptions and stock |
| Catalog steps, the end | Search, filter and sort -> test and update |
| Three tiers | **Presentation, application, data** |
| Shopping cart | Software that holds the customer's chosen items until checkout |
| Cart functions | Add, update quantity, remove, show total, checkout |
| Payment gateway | The **server must verify the payment with the gateway**, because the success URL can be faked |
| ERP updates | Stock, invoice, accounts |
| CMS | For building and managing a **website**, not an ERP. *WooCommerce, OpenCart* |
| CMS pros and cons | Free, fast, plugins / security holes, regular updates |

**ACID** (I wrote "integrity" for I)

| | Meaning | Example |
|---|---|---|
| **Atomicity** | All or nothing | Payment fails, so stock is restored |
| **Consistency** | Data always follows the rules | Stock never goes below 0 |
| **Isolation** | Transactions do not disturb each other | Two buyers cannot both get the last hoodie |
| **Durability** | Committed data survives a crash | The order is still there |

## Unit 5: Security

### Confidentiality vs privacy

| | Question | Example |
|---|---|---|
| Confidentiality | Who can **see** it? | A hacker reads my card number |
| Privacy | How is my data **used**? | A shop sells my phone number to advertisers |

**Availability vs authenticity** (mixed up in the lesson): can I reach the site? / is the site real?

### Access control (not confident)

- **Authentication:** who are you? (password, OTP, fingerprint)
- **Authorization:** what may you do?

| Model | Who decides? | Example |
|---|---|---|
| DAC | The owner | Sharing my own Google Doc |
| MAC | System labels | "Secret" clearance files |
| RBAC | Role | Customer, seller, admin |

### Intrusion detection system (not confident)

**Definition:** monitors a network or computer for unauthorized activity and raises an alert. A burglar alarm.

```
Traffic -> Sensor -> Analysis engine -> Alert -> Administrator
```

- **Where:** NIDS = network, HIDS = one computer
- **How:** Signature = known attacks, misses new ones. Anomaly = unusual behaviour, more false alarms
- **IDS** alerts. **IPS** also blocks.

### SSL/TLS (not confident)

**Definition:** protects data travelling between browser and server, shown as `https`.

**Hook:** Hello -> Hello -> Verify -> Key -> Talk

1. Browser sends the encryption methods it supports.
2. Server replies with its choice and its certificate.
3. Browser checks the certificate against a trusted CA.
4. Both agree a session key.
5. Data is encrypted with that key.

**SSL vs SET:** with SSL, the merchant can see the card number. With SET, it cannot.

---

# Part B: Skipped or not tested

I may know these, but have not proved it. **Write each from memory, then tick it.**

## Unit 4

- [ ] **Static vs dynamic catalog**, 4 differences (2079). *Made from, updating, what visitors see, number of products*
- [ ] **SDLC with one e-commerce detail per step** (2081, 2082). *Goals; catalog and cart; page layout and database; code or CMS; test cart and payment; domain, hosting and SSL; updates and backups*

## Unit 5

- [ ] **Six dimensions**, all names with one line each (2079). *CIA + ANP*
- [ ] **Malicious code** (2078, 2081). *Virus needs the user, worm spreads itself, Trojan hides harm, ransomware locks files, botnet is used for DDoS*
- [ ] **Adware vs spyware**, 4 differences (2078). *Shows ads / steals data; visible / hidden*
- [ ] **Social engineering types** (2080, 2082). *Phishing, vishing, smishing, pretexting, baiting*
- [ ] **Fighting social engineering**, 2 actions each (2082). *Teach: training, fake tests. Block: MFA, email filters. Respond: second channel, incident plan*
- [ ] **Spoofing vs pharming vs identity theft** (2079). *Fake identity / fake site at the right address / using another person's details*
- [ ] **Client, channel and server security** (2078). *Antivirus / SSL / firewall*
- [ ] **Symmetric vs asymmetric** (2076, 2081). *One shared key, fast / key pair, slow*
- [ ] **Hash properties** (2081). *One-way, fixed length, sensitive, collision resistant*
- [ ] **Digital signature diagram and nonrepudiation** (2082). *Hash, sign with the sender's private key, verify with the public key*

---

# Part C: 45-minute repair plan

| Minutes | Do |
|---|---|
| 0-15 | Write the purchase request, authorization and capture from memory. Check. Repeat what was wrong. |
| 15-20 | Auction table with the Vickrey example |
| 20-30 | Access control, IDS diagram, SSL steps |
| 30-35 | What merchant and bank receive in the dual signature; digital cash |
| 35-45 | Part B: write the first three you are least sure of |

# Part D: Retest (cover the answers)

1. What is the digital envelope locked with?
2. What does the merchant get in return for a successful authorization request?
3. Bids are Rs 300, 450 and 400 in a Vickrey auction. Who wins, and what do they pay?
4. What three things does the merchant receive with a dual signature?
5. What does the I in ACID mean?
6. Which access control model uses roles?
7. Does an IDS block an attack?
8. Who checks the balance on an e-check?
9. A shop sells your phone number. Confidentiality or privacy?
10. What happens in settlement?

**Answers:** 1: the gateway's public key. 2: a capture token. 3: the Rs 450 bidder wins and pays Rs 400. 4: OI, PIMD, DS. 5: Isolation. 6: RBAC. 7: no, it only alerts. 8: the buyer's bank. 9: privacy. 10: the issuer pays the acquirer, the merchant is paid, and the customer is billed.
