# Unit 3: Electronic Payment Systems, easy notes + answer pattern

This unit has given a long **and** a short question every year from 2078 to 2082.

- **Part A:** what to write when you forget everything
- **Part B:** payment methods
- **Part C:** SET
- **Part D:** auctions, Nepal, PayPal and system design
- **Part E:** ready-made answers and mistakes to avoid

**Short on time?** Part A, then SET (Part C), then credit card, e-check and wallet.

---

# Part A: When you forget everything

## 1. The pattern: D-D-P-E-C

| Step | Write | If your mind is blank |
|---|---|---|
| **D**efinition | 1 to 2 lines | "X is an electronic payment method that lets a buyer pay a seller without physical cash." |
| **D**iagram | Flow with arrows | Buyer -> Seller -> Seller's bank -> Buyer's bank |
| **P**oints | Numbered steps | Use the 5-step rescue below |
| **E**xample | One real name | eSewa, Khalti, Visa, Bitcoin |
| **C**onclusion | Pros, cons, 1 closing line | "Thus, X makes payment faster, but security and trust remain important." |

- **5 marks:** about 13 minutes, 3 to 4 points
- **10 marks:** about 28 minutes, 5 to 6 points, always with a diagram

## 2. The 5-step rescue: works for almost any payment method

**Hook:** **S**tart, **S**end, **C**heck, **M**ove, **T**ell

| Step | Ask | Credit card | E-check | Digital cash | Wallet |
|---|---|---|---|---|---|
| **Start** | How does the buyer begin? | Enters card details | Fills in and signs e-check | Buys tokens from bank | Registers, loads money |
| **Send** | Where does it go? | Merchant, then gateway | Seller, then seller's bank | Tokens to seller | Scans QR or picks wallet |
| **Check** | Who checks it? | Issuer | Buyer's bank | Issuing bank | Wallet server (PIN, balance) |
| **Move** | How does money move? | Issuer pays acquirer | Through the clearing house | Bank credits seller | Buyer's balance to seller's |
| **Tell** | Who is told? | Merchant and customer | Buyer and seller | Seller | Both get a notice |

## 3. Pros and cons when you remember none

- **Pros:** fast, convenient, no physical cash, digital record, works from anywhere
- **Cons:** needs internet, security risk, fees or set-up cost, needs user trust and knowledge

Digital cash is the exception: its strength is anonymity, so do not write "digital record" as its advantage.

## 4. One rescue line per topic

| Topic | Core idea |
|---|---|
| Credit card | Ask the customer's bank, get the answer, settle later |
| E-check | Paper cheque signed with a digital signature |
| Digital cash | Bank-signed tokens spent like notes |
| Stored value | Load first, spend later |
| Smart card | Card with a chip |
| Digital wallet | App that stores money or payment details |
| EBPP | Bills shown and paid online |
| Virtual currency | Digital value not issued by a central bank |
| SET | Shop never sees the card, bank never sees the order |
| Auction | Price decided by bidding |

---

# Part B: Payment methods

**Definition of the unit:** an electronic payment system lets a buyer pay a seller electronically, without physical cash or a paper cheque.

## 1. Online credit card transaction (2078, 2081)

**Hook:** **Ask -> Answer -> Settle**

```
Ask:     Customer -> Merchant -> Gateway -> Acquirer -> Card network -> Issuer
Answer:  Customer <- Merchant <- Gateway <- Acquirer <- Card network <- Issuer
Settle:  Issuer pays Acquirer -> Merchant is paid -> Customer is billed
```

- **Issuer** issued the card (customer's bank). **Acquirer** acquires the money (merchant's bank).
- **Gateway** links the shop's site to the banks. **Card network** is Visa or MasterCard.

**Steps**
1. Customer enters card details over SSL/TLS.
2. Merchant's site sends them to the payment gateway.
3. Gateway sends an authorization request to the acquirer.
4. Card network passes it to the issuer.
5. Issuer checks card, credit and fraud, then approves or declines.
6. The answer returns to the merchant and customer.
7. Settlement happens later: the issuer pays the acquirer, and the customer is billed.

**Pros:** easy, worldwide, buyer protection. **Cons:** fees, fraud, chargebacks.

## 2. E-check (2078, 2079, 2082)

**Definition:** the electronic version of a paper cheque, signed with a digital signature.

```
Buyer -> Seller -> Seller's bank -> Clearing house -> Buyer's bank
                         <------------ money ------------
```

1. Buyer fills in the e-check and signs it digitally.
2. It is sent, encrypted, to the seller.
3. Seller verifies it, **endorses** it and deposits it at their bank.
4. The clearing house **passes** it to the buyer's bank.
5. The **buyer's bank** checks signature and balance, then pays, or the e-check bounces.

**Pros:** cheap for large B2B payments, faster than paper. **Cons:** not instant, can bounce, needs a bank account.

## 3. Digital cash (2079)

**Definition:** money in electronic form, issued by a bank as digitally signed tokens and spent like cash. *Example: DigiCash (1990s).*

```
Buyer --(buys tokens)--> Bank
Buyer --(sends tokens)-> Seller --(checks, deposits)--> Bank
```

1. Buyer pays the bank and receives signed tokens.
2. Buyer sends tokens to the seller.
3. Seller asks the bank if they are real and unspent.
4. Bank records the serial number as spent and credits the seller.

- **Double spending:** using a copied token twice. The bank's spent list stops it.
- **Blind signature:** the bank signs without seeing the serial number, like signing a sealed envelope with carbon paper inside. The token is proved genuine, but cannot be linked to the customer.

**Properties:** monetary value, interoperable, storable, secure, anonymous.

**Pros:** private, low cost, good for small payments. **Cons:** double-spending risk, money laundering, lost if the device fails.

## 4. Stored value and smart cards (2078)

- **Stored value** (the method): load money first, spend later. *Gift card, prepaid card.*
- **Smart card** (the technology): card with a chip that stores and processes data.
  - **Contact:** inserted into a reader. **Contactless:** tapped, using NFC/RFID.
- A metro card is **both**.

| Credit card | Debit card | Stored value |
|---|---|---|
| Pay later | Pay now | Pay before |

**Pros:** quick, limits the loss, a chip is safer than a magnetic stripe. **Cons:** must be loaded, can be lost, needs readers.

## 5. Digital wallet (2078, 2080)

**Definition:** software that stores payment details or money and lets the user pay electronically. *eSewa, Khalti, Google Pay.*

**Hook:** Register -> Load -> Choose -> Confirm -> Transfer -> Notify

1. Register and complete KYC.
2. Load money or link a bank account.
3. Choose the wallet at checkout, or scan a QR code.
4. Confirm with PIN or fingerprint.
5. The wallet server checks the balance and moves the money.
6. Both sides are notified.

| Type | Where it works |
|---|---|
| Closed | Only with the company that issued it |
| Semi-closed | Shops that have an agreement with it |
| Open | Almost anywhere, plus cash withdrawal; bank-backed |

**Mobile wallet technology:** NFC (tap), QR code (scan), app-based.

**P2P payment:** person-to-person transfer by phone or app. *eSewa "send money", Venmo.*

**Pros:** fast, convenient, hides card details from the shop. **Cons:** needs internet and battery, limits, phone theft.

## 6. EBPP (2079)

**Definition:** Electronic Bill Presentment and Payment shows bills to customers online and lets them pay electronically.

```
Biller creates bill -> Shown online -> Customer reviews -> Pays -> Biller updates account
```

- **Biller-direct:** on that company's own site. *Internet provider's portal.*
- **Consolidator:** many companies' bills in one place. *eSewa, Khalti.*

**Test:** is this app the company that sent the bill? Yes = direct, no = consolidator.

**Pros:** saves paper, reminders, no queue. **Cons:** needs internet, security worry, set-up cost.

## 7. Virtual currency (2080)

**Definition:** digital value not issued by a central bank but accepted by a community as a means of payment.

| Type | Buy with real money? | Change back? | Example |
|---|---|---|---|
| Closed | No | No | Coins earned in a game |
| One-way | Yes | No | Purchased game credits |
| Two-way | Yes | Yes | Bitcoin |

**Bitcoin:** **Sign -> Broadcast -> Block -> Proof -> Chain**

1. User signs the transaction.
2. It is broadcast to the network.
3. Miners group transactions into a block.
4. Proof of work validates the block.
5. The block joins the blockchain.

**Uses:** cross-border payment, small payments, loyalty tokens.
**Problems:** price swings, irreversible, cryptocurrency trading and mining are illegal in Nepal.

---

# Part C: SET (2080, 2081, 2082)

**Definition:** Secure Electronic Transaction is an open encryption and security specification, developed by Visa and MasterCard, to protect credit card payments on the internet.

**The whole idea in one line:** the merchant sees the **order** but not the card. The bank sees the **payment** but not the order.

**Provides:** confidentiality, integrity, cardholder authentication, merchant authentication.

**Story order:** Register -> Request -> Authorize -> Capture

## 1. Six participants

```
Cardholder <--- Internet ---> Merchant <---> Payment gateway
    |                                              |
  Issuer <---------- Payment network ----------> Acquirer

Certificate authority (CA): certifies cardholder, merchant and gateway
```

Cardholder (customer), Merchant (seller), Issuer (customer's bank), Acquirer (merchant's bank), Payment gateway (links internet and bank network), CA (issues certificates, like a passport office).

## 2. Registration

| | Cardholder | Merchant |
|---|---|---|
| Submits | Card details, a public key | Business details, **two** public keys |
| CA checks with | Issuer | Acquirer |
| Receives | Certificate | Certificates |

**Cardholder steps:** initiate request -> CA sends its certificate -> request form with card number -> CA sends form -> submit form and public key -> CA checks with issuer and issues certificate.

**Merchant steps:** ask for form -> CA sends form -> submit details and two public keys (signature, key exchange) -> CA checks with acquirer and issues certificates.

**Keys:** the **private key** is secret and creates signatures. The **public key** is shared and checks them.

## 3. Dual signature (2081)

**Definition:** a signature that links two messages meant for two different receivers, so each can verify the link without seeing the other's message.

**Hook:** **Hash, Hash, Join, Hash, Sign**

```
PI -> hash -> PIMD --\
                      join -> hash -> POMD -> sign with PRc -> DUAL SIGNATURE
OI -> hash -> OIMD --/
```

**DS = E( PRc, H( H(PI) || H(OI) ) )**

OI = order information, PI = payment information, MD = message digest (hash), PRc = customer's private key, PUc = customer's public key, || = join.

| | Merchant | Bank (through the gateway) |
|---|---|---|
| Receives | **OI** + PIMD + DS | **PI** + OIMD + DS |
| Computes | H(PIMD \|\| H(OI)) | H(H(PI) \|\| OIMD) |
| Compares with | D(PUc, DS) | D(PUc, DS) |
| Never sees | Card number | Order |

If the two results match, the order and payment belong together and were not changed.

## 4. Purchase request (2081)

**Hook:** Hello -> Hello back -> Order -> Received

1. **Initiate Request:** customer asks for certificates; sends card brand, request ID and nonce.
2. **Initiate Response:** merchant sends a signed response, transaction ID, its certificate and the gateway's certificate.
3. **Purchase Request:** customer checks the certificates and sends the packages below.
4. **Purchase Response:** merchant checks the certificate and dual signature, forwards the locked box, and sends a signed acknowledgement.

```
CUSTOMER SENDS TO MERCHANT
├── For the merchant:        OI + PIMD + DS
├── For the bank (locked):   E(Ks, [PI + DS + OIMD]) + digital envelope E(PUb, Ks)
└── Cardholder certificate
```

- **Ks** = random session key that locks the box. **PUb** = the payment gateway's public key.
- **Digital envelope** = the session key locked with the gateway's public key. The merchant cannot open it, because only the gateway has the matching private key.

## 5. Payment authorization (2080): "Is this payment approved?"

1. Merchant sends the gateway the customer's locked box, its own signed and encrypted authorization block, and certificates.
2. Gateway checks certificates, opens the blocks, checks the merchant's signature and the **dual signature**, and matches transaction IDs.
3. Gateway asks the issuer through the bank network.
4. Issuer approves, and the gateway returns the response with a **capture token**.
5. Merchant ships the goods.

## 6. Payment capture (2080): "Now pay me"

1. Merchant sends a capture request: amount, transaction ID and **capture token**.
2. Gateway verifies it and sends a clearing request to the issuer.
3. Money moves to the merchant's account at the acquirer.
4. Gateway sends a capture response, which the merchant keeps as a record.

**Remember:** authorization = **permission**. Capture = **money**. The capture token is like a claim ticket that connects them.

## 7. Why SET failed

Complex, customers needed special software and certificates, and it was costly for merchants. SSL/TLS was simpler.

---

# Part D: Auctions, Nepal, PayPal and system design

## 1. Auctions (2079, 2082)

**Definition:** an online auction is a market where the price is decided by bidding.

| Type | How it works | Picture | Good for |
|---|---|---|---|
| English | Price goes **up**, highest wins | Climbing stairs | Art, used goods (eBay) |
| Dutch | Price comes **down**, first to accept wins | Sliding down | Flowers, perishables |
| Vickrey | Sealed bids, highest wins, pays the **second-highest** price | Closed envelopes | Ad slots |
| Double | Many buyers and sellers bid, matched where prices meet | Stock market | Shares |

**Vickrey example:** bids are Rs 100, 120 and 150. The Rs 150 bidder wins and pays **Rs 120**.

**Working:** list item -> set start price and time -> bidders register and bid -> auction closes -> winner pays -> item delivered.
**Benefits:** fair price, wide reach. **Risks:** fake bids (shill bidding), non-delivery, winner's curse.
**For a startup (2082):** English for general goods, Dutch for clearing stock, Vickrey for ad space, double when there are many buyers and sellers.

## 2. E-payment in Nepal

- **Wallets:** eSewa (2009), Khalti, IME Pay
- **QR:** Fonepay, NepalPay QR
- **Bank transfer:** connectIPS by NCHL
- **Regulator:** Nepal Rastra Bank, which licenses payment companies
- **Problems:** digital divide, limited international payment, trust, outages

## 3. Global case: PayPal

Hides card details from the seller, offers buyer protection, and earns transaction fees.

## 4. Designing an e-payment system (2076, old pattern)

Consider: security, privacy, ease of use, cost, reliability, scalability, interoperability, legal compliance.

---

# Part E: In the exam

## Ready-made 5-mark answer: "Explain SET and its participants" (2082)

> **Definition:** SET is an open encryption and security specification, developed by Visa and MasterCard, to protect credit card payments on the internet. It provides confidentiality, integrity, and authentication of cardholder and merchant.
>
> **Diagram:** the six-participant diagram from Part C.
>
> **Participants:** Cardholder: customer who owns the card. Merchant: seller. Issuer: customer's bank. Acquirer: merchant's bank. Payment gateway: links the internet and the bank network. CA: issues digital certificates that prove identities.
>
> **Example:** when buying a hoodie, the shop sees the order but not the card number, and the bank sees the payment but not the order.
>
> **Conclusion:** SET is very secure, but it was complex and costly, so SSL/TLS became more common.

## Plan for the big 10-mark questions

| Question | Write in this order |
|---|---|
| Dual signature and purchase request (2081) | Define SET in 1 line -> define DS -> diagram and formula -> how merchant and bank check -> 4 messages -> conclusion |
| Wallet, plus SET authorization and capture (2080) | Heading 1: wallet definition, 6 steps, types -> Heading 2: authorization, 5 steps -> Heading 3: capture, 4 steps |
| Card, e-check, stored value or digital cash (2078, 2079) | One heading each: definition, flow, steps, pros and cons |
| E-check and auctions (2082) | Heading 1: e-check flow and 5 steps -> Heading 2: auction table, example, startup advice |

## If you forget SET completely

Write these five lines, then draw the participants:

1. SET protects online card payments and was developed by Visa and MasterCard.
2. Everyone has a digital certificate from a CA.
3. The merchant sees the order but not the card; the bank sees the payment but not the order.
4. A dual signature links the order and the payment.
5. The bank first authorizes the payment, then the merchant captures the money.

## Mistakes to avoid

- The gateway sends an **authorization request**, not a withdrawal.
- The **buyer's bank** checks an e-check. The clearing house only passes it on.
- Digital cash is **anonymous**, not unrecorded.
- Signatures are made with the **private** key and checked with the **public** key.
- The merchant receives **OI + PIMD + DS**, not only PIMD.
- eSewa showing many bills is a **consolidator**, not biller-direct.

## Test yourself on blank paper

1. Draw the credit card flow with all six names.
2. Write the 5 dual signature steps and the formula.
3. What does the merchant hold, and what does the bank hold?
4. What is the difference between authorization and capture?
5. Bids are Rs 500, 700 and 650 in a Vickrey auction. Who wins, and what do they pay?

**Answers:** 1, 2, 3: check Parts B and C. 4: authorization is permission, capture moves the money. 5: the Rs 700 bidder wins and pays Rs 650.
