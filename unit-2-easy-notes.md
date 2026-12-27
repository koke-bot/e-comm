# Unit 2: Business models, easy notes

Seven topics. Read one at a time, then do its quick check. Answers are at the end.

| Topic | Asked in | Status |
|---|---|---|
| 1. Business model, 8 elements | 2078 (Section A) | Done, 8/8 recalled |
| 2. Revenue models | Likely | Started, redo the check |
| 3. Competitive advantage | 2080 (Section A) | To do |
| 4. B2C models | 2079 (Section A) | To do |
| 5. B2B models | 2081 (Section A), 2082 | To do |
| 6. EDI | 2076 (Section A), 2080 | To do |
| 7. Value chains | 2078, 2079 | To do |

**Short on time?** Do 5, then 4, then 3.

---

## 1. Business model and its 8 elements

**Definition:** a set of planned activities designed to make a profit in a market.

**Story:** I sell tasty momo and earn money. There are many hungry students, but a rival opens next door. My secret achar beats theirs, so I advertise on TikTok, hire staff into teams, and put a good manager in charge.

| Element | Question it answers | Momo app example |
|---|---|---|
| Value proposition | Why buy from you? | Hot momo in 20 minutes |
| Revenue model | How do you earn? | Commission per order |
| Market opportunity | Which market, how big? | Students and office workers in Kathmandu |
| Competitive environment | Who are your rivals? | Foodmandu, local shops |
| Competitive advantage | Why do you beat them? | Exclusive deals with top momo shops |
| Market strategy | How will you attract customers? | TikTok ads, first-order discount |
| Organizational development | How is work organized? | Delivery, IT, support teams |
| Management team | Who leads? | Experienced founders |

**Quick check 1:** What is the difference between competitive environment and competitive advantage?

---

## 2. Revenue models

**Trick:** **A S**mart **T**eacher **S**ells **A**pples

| Model | How it earns | Example |
|---|---|---|
| Advertising | Advertisers pay to show ads | YouTube |
| Subscription | Users pay a regular fee | Netflix |
| Transaction fee | A cut of someone else's transaction | eBay, eSewa |
| Sales | Sells its own goods or services | Amazon |
| Affiliate | Paid for referring customers | Blog with Amazon links |

**Tell these three apart:**
- **Sold its own** product -> Sales
- **Hosted or processed** someone else's sale -> Transaction fee
- **Sent** the customer to another business -> Affiliate

**Quick check 2:** Name the model.
a) eSewa takes a small charge on a bill payment
b) A travel blogger earns when you book through their link
c) Apple sells iPhones on its own website
d) Pathao keeps a percentage of each fare

---

## 3. Competitive advantage

**Definition:** a firm has it when it makes a better product, or sells at a lower price, than most or all competitors.

| Term | Simple meaning | Example |
|---|---|---|
| Asymmetry | One firm has more resources than others | Apple's design knowledge and brand |
| Complementary resources | Assets that support the product | Amazon's warehouses |
| Perfect market | Everyone is equal, so nobody has a lasting advantage | Many shops selling identical goods at one price |
| Leverage | Using a current strength to win in a related market | Amazon entering groceries |
| First-mover advantage | Benefit of being first | An early wallet that signs up most users |
| Unfair advantage | Something rivals cannot buy | A trusted brand |

**How they connect:** asymmetry creates advantage. A perfect market has no asymmetry, so firms try to move away from it by being different or cheaper.

**Quick check 3:** Why is there no lasting advantage in a perfect market?

---

## 4. B2C models

**Trick:** **P**lease **E**at **C**hatpate, **T**hen **M**omo, **S**amosa, **C**howmein

| Model | What it does | Earns from | Example |
|---|---|---|---|
| Portal | Search, news, email in one place | Ads, subscriptions | Yahoo |
| E-tailer | Online retail store | Sales | Amazon, Daraz |
| Content provider | Distributes news, music, video | Ads, subscriptions | Netflix |
| Transaction broker | Processes transactions for customers | Transaction fees | Online stockbroker, travel booking |
| Market creator | Brings buyers and sellers together | Transaction fees | eBay, Uber |
| Service provider | Sells services online | Fees, subscriptions | Google Drive |
| Community provider | Connects people with shared interests | Ads, fees | Facebook |

**E-tailer types:** virtual merchant (online only), bricks-and-clicks (store + online), catalog merchant, manufacturer-direct (Dell).

**Easy to confuse:** a broker *does the transaction for you*. A market creator *gives you a place to meet the other side*.

**Quick check 4:** Name the model for a) Netflix, b) eBay, c) Facebook.

---

## 5. B2B models

**Definition:** B2B e-commerce is trade between businesses over networks. Orders are large, relationships are long-term, and prices are often negotiated.

```
                     B2B
          ____________|____________
         |                         |
  NET MARKETPLACES      PRIVATE INDUSTRIAL NETWORKS
  - E-distributor         - Single firm
  - E-procurement         - Industry-wide
  - Exchange
  - Industry consortium
```

### Net marketplaces

| Model | Simple meaning | Earns from | Example |
|---|---|---|---|
| E-distributor | One company's online store for businesses | Sales | Grainger |
| E-procurement | Digital market plus software to manage purchasing | Fees, licences | SAP Ariba |
| Exchange | Independent market for quick, one-time (spot) buying | Commission | Independent industry marketplace |
| Industry consortium | Market owned by the industry's big firms | Fees | Exostar (aerospace) |

**Direct goods** go into the product (flour for noodles). **Indirect goods** support the work (office paper).

### Exchange vs consortium (2081)

| | Exchange | Consortium |
|---|---|---|
| Owner | Independent third party | Big firms in the industry |
| Buying | Spot | Long-term contracts |
| Access | Open to many | Usually invited suppliers |
| Focus | Price | Relationships, common standards |
| Backing | Often struggles to get enough traders | Strong |

### Private industrial networks (2082)

**Definition:** digital networks that coordinate communication among firms that do business together.

- **Single firm:** one large company links its own suppliers. *Walmart Retail Link.*
- **Industry-wide:** several firms in an industry share standards and coordination.

**Benefits:** less inventory, shorter product cycles, better demand forecasts, shared information.

### Adopting e-distribution and e-procurement (2082)

1. Separate direct and indirect purchases
2. Digitize the product catalog
3. Set approval rules and budgets
4. Register and verify suppliers
5. Integrate with ERP and accounting
6. Automate order, invoice and payment
7. Train staff and measure results

**Purchasing steps:** search -> qualify seller -> negotiate -> purchase order -> invoice -> shipping -> payment

**Quick check 5:** Who owns an exchange, and who owns a consortium?

---

## 6. EDI

**Definition:** Electronic Data Interchange is the computer-to-computer exchange of business documents in a standard format (ANSI X12, EDIFACT), with no re-typing.

**Example:** a supermarket's stock runs low. Its system sends an order to the supplier's system, which replies with an invoice automatically.

```
Buyer app -> Translator -> [VAN / Internet] -> Translator -> Seller app
        <--------- acknowledgement / invoice ----------
```

**Four layers, top to bottom**

| Layer | Job |
|---|---|
| Semantic (application) | Business meaning: purchase order, invoice |
| Standards translation | Converts to X12 / EDIFACT |
| Packing (transport) | Sends by email, FTP, HTTP |
| Physical | Dial-up, internet, VAN |

- **Significance:** speed, fewer errors, less paper, better inventory, faster payment
- **Limits:** set-up cost, different standards, both sides must agree
- **International trade:** customs, bank, shipper and buyer share documents at once, so goods clear faster

**Quick check 6:** Why does EDI reduce errors?

---

## 7. Value chains

**Definition:** the set of activities that turn raw inputs into a final product, each adding value.

**1. Industry value chain** (2078): the whole industry, six players

```
Suppliers -> Manufacturers -> Transporters -> Distributors -> Retailers -> Customers
```

Removing middlemen is called **disintermediation**.

**2. Firm value chain** (2079): inside one firm
- *Primary:* inbound logistics, operations, outbound logistics, sales and marketing, after-sales service
- *Secondary:* administration, HR, information systems, procurement, finance

**3. Firm value web** (2079): connects the value chains of a firm and its partners

| Firm value chain | Value web |
|---|---|
| Inside one firm | Across many firms |
| Linear | Networked |
| Internal efficiency | Coordination with partners |

**Significance:** lower cost, faster response, customization, close supplier links.

**Quick check 7:** Name the six players in order.

---

## Case studies

- **Amazon (global):** began as an online bookshop in 1995. Now e-tailer, market creator and service provider. Strengths: logistics, recommendations, Prime.
- **Daraz (local):** marketplace that earns commission and accepts wallets and cash on delivery. Challenges: delivery and seller quality.

## Exam reminders

- **Answer every part of the question.** "Name and explain" is two jobs.
- **"Differentiate"** means a table with at least 4 rows.
- **10 marks:** definition, diagram, 5 to 6 explained points, example, conclusion.

## Answers

1. Environment = who your rivals are. Advantage = why you beat them.
2. a) Transaction fee, b) Affiliate, c) Sales, d) Transaction fee
3. Everyone has equal access to resources, so nobody has an asymmetry to use.
4. a) Content provider, b) Market creator, c) Community provider
5. Exchange: an independent third party. Consortium: big firms in the industry.
6. Data passes directly between computers, so nobody re-types it.
7. Suppliers, manufacturers, transporters, distributors, retailers, customers
