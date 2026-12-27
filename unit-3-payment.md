# Unit 3: Electronic Payment System (9 hrs)

**Expect:** Section A **and** Section B, every year from 2078 to 2082. This is your most valuable unit.

## 1. SET protocol (2080, 81, 82)

**Secure Electronic Transaction** is an open encryption and security specification, developed by Visa and MasterCard, to protect credit card payments on the internet.

**Features:** confidentiality of information; integrity of data; cardholder authentication; merchant authentication.

### Participants

```
 Cardholder <---- Internet ----> Merchant
      |                             |
      |                          Internet
      |                             |
      |        CA             Payment gateway
      |  (certifies all)            |
      |                       Payment network
      |                        /          \
    Issuer <------------------          Acquirer
```

1. **Cardholder:** customer with the card
2. **Merchant:** seller
3. **Issuer:** bank that gave the card
4. **Acquirer:** merchant's bank
5. **Payment gateway:** links the internet to the bank network
6. **Certificate authority (CA):** issues X.509 certificates to the others

### Dual signature (2081)

**Purpose:** link two messages meant for two different receivers. The merchant needs the order (OI) but not the card details; the bank needs the payment (PI) but not the order. Linking them proves this payment belongs to this order.

```
PI -> H -> PIMD --\
                   ||--> H --> POMD --> Encrypt with --> DUAL SIGNATURE
OI -> H -> OIMD --/                    customer's
                                       private key PRc
```

**DS = E( PRc, H( H(PI) || H(OI) ) )**

- **Merchant has** OI, PIMD, DS. Computes H(PIMD || H(OI)) and compares it with D(PUc, DS).
- **Bank has** PI, OIMD, DS. Computes H(H(PI) || OIMD) and compares it with D(PUc, DS).

If equal, the message is genuine. The merchant never sees the PI and the bank never sees the OI.

### Registration
- **Cardholder:** initiate request -> CA sends certificate -> registration form request with card number -> CA sends form -> cardholder submits form and public key -> CA checks with issuer and issues the certificate.
- **Merchant:** asks for form -> CA sends form -> merchant submits details and **two** public keys (signature and key exchange) -> CA checks with acquirer and issues certificates.

### Purchase request (2081): four messages
1. **Initiate Request:** customer asks for certificates; sends card brand, request ID, nonce.
2. **Initiate Response:** merchant returns a signed response, transaction ID, its certificate and the gateway's certificate.
3. **Purchase Request:** customer verifies certificates, makes OI and PI, creates session key Ks, and sends:
   - *for the bank:* E(Ks, [PI + DS + OIMD]) and digital envelope E(PUbank, Ks)
   - *for the merchant:* OI, DS, PIMD
   - the cardholder certificate
4. **Purchase Response:** merchant verifies the certificate and dual signature, forwards the payment part to the gateway, and sends a signed acknowledgement.

### Payment authorization (2080)
Makes sure the issuer approves the payment, so the merchant can safely ship.
1. Merchant sends the gateway: customer's payment block, signed and encrypted authorization block, certificates.
2. Gateway verifies certificates, decrypts both blocks, checks merchant's signature and the **dual signature**, and matches transaction IDs.
3. Gateway asks the issuer through the bank network.
4. Gateway returns the **authorization response** with a **capture token**.
5. Merchant ships the goods.

### Payment capture (2080)
This is how the merchant actually gets paid.
1. Merchant sends a **capture request**: amount, transaction ID and capture token, signed and encrypted.
2. Gateway verifies it and sends a clearing request to the issuer.
3. Money moves to the merchant's account at the acquirer.
4. Gateway sends a **capture response**, which the merchant keeps for its records.

**Why SET failed in practice:** complex, customers needed special software and certificates, costly for merchants. SSL/TLS was simpler.

## 2. Online credit card transaction (2078, 2081)

```
1 Customer -> 2 Merchant -> 3 Payment gateway -> 4 Acquirer
                                                    |
7 Money settled <- 6 Approve/decline <- 5 Card network -> Issuer
```
1. Customer enters card details over SSL.
2. Merchant's site sends them to the payment gateway.
3. Gateway sends to the acquiring bank.
4. Card network contacts the issuer.
5. Issuer checks account, balance and fraud, then approves or declines.
6. The answer goes back to merchant and customer.
7. Issuer pays the acquirer later (settlement), and the customer is billed.

**Pros:** easy, worldwide, buyer protection. **Cons:** merchant risk (chargebacks), fees around 2 to 3.5% plus a fixed fee, fraud, not everyone has a card.

## 3. E-check (2078, 79, 82)

An **e-check** is the electronic version of a paper cheque, signed with a digital signature.

1. Buyer fills in the e-check and signs it digitally.
2. It is sent, encrypted, to the seller.
3. Seller verifies, endorses it and sends it to the seller's bank.
4. The clearing house passes it to the buyer's bank.
5. Buyer's bank checks signature and balance, then transfers the money.

**Pros:** cheap, good for large and B2B payments, faster than paper. **Cons:** not instant, can bounce, needs a bank account.

## 4. Digital cash (2079)

**E-cash** is money stored in digital form, issued by a bank, and spent like cash.

1. Buyer opens an account and buys e-cash.
2. Bank issues digitally signed tokens (a **blind signature** hides who holds them).
3. Buyer sends tokens to the seller.
4. Seller checks with the bank that they are valid and unspent.
5. Bank credits the seller.

**Properties:** monetary value, interoperable, storable, secure, anonymous.
**Pros:** private, low cost, good for small payments. **Cons:** double spending, money laundering, lost if the device fails.

## 5. Stored-value systems and smart cards (2078)

**Stored-value:** money is loaded first and spent later, from a prepaid account or card. *Examples: gift cards, prepaid cards, PayPal balance.*

**Smart card:** a card with an embedded chip that stores and processes data. **Contact** cards go into a reader; **contactless** cards use NFC/RFID. Safer than magnetic stripe, but needs readers.

**Pros:** no bank approval each time, limits loss. **Cons:** must be loaded first, can be lost.

## 6. Digital wallet (2078, 2080)

A **digital wallet** is software that stores payment details and lets the user pay electronically. *eSewa, Khalti, Google Pay, Apple Pay.*

**How it works:** register and verify (KYC) -> link bank/card or load money -> choose wallet at checkout or scan QR -> confirm with PIN or fingerprint -> wallet server moves the money -> both sides are notified.

**Types:** closed (one company only), semi-closed (listed merchants), open (bank-backed, also cash withdrawal).
**Mobile wallet technology:** NFC, QR code, app-based.
**Pros:** fast, one tap, offers, tokens hide card details. **Cons:** needs internet and battery, phone theft, limits.

**P2P payments:** person-to-person transfer by phone or social app, such as Venmo or eSewa "send money".

**Designing an e-payment system (2076):** security, privacy, ease of use, cost, reliability, scalability, interoperability, legal compliance.

## 7. EBPP (2079)

**Electronic Billing Presentment and Payment** shows bills online and lets customers pay them.
- **Biller-direct:** pay on the biller's own site (NEA portal).
- **Consolidator:** many bills in one place (eSewa).

**Flow:** biller creates bill -> presented online -> customer reviews -> pays -> biller updates the account.
**Pros:** saves paper, faster payment, reminders. **Cons:** needs internet, security worry, set-up cost.

## 8. Virtual currency (2080)

**Virtual currency** is digital value not issued by a central bank, accepted by a community. Types: closed (game coins), one-way, and two-way convertible (Bitcoin).

**Bitcoin in five steps:** user signs a transaction -> broadcast to peers -> miners group it in a block -> proof of work validates it -> block joins the **blockchain**.

**Uses:** cross-border payment, low fees, micro-payments, loyalty tokens.
**Problems:** price swings, legal limits (**cryptocurrency trading and mining are illegal in Nepal**), irreversible.

## 9. Auctions (2079, 2082)

An **online auction** is a market where price is set by bidding.

| Type | How it works | Good for |
|---|---|---|
| **English** | Price goes up; highest bidder wins | Art, used goods (eBay) |
| **Dutch** | Price starts high and drops; first to accept wins | Flowers, perishables |
| **Vickrey** | Sealed bids; highest wins but pays the **second-highest** price | Ad slots, honest bidding |
| **Double** | Many buyers and sellers bid; matched where prices meet | Stock exchange |

**Vickrey example:** bids 100, 120, 150. The 150 bidder wins and pays 120.

**Working:** seller lists item -> sets start price and time -> bidders register and bid -> auction closes -> winner pays -> item delivered.
**Benefits:** fair price, wide reach. **Risks:** fake bids (shill bidding), non-delivery, winner's curse.

**For a startup (2082):** recommend English for general goods because users know it, Dutch for clearing stock, Vickrey for ad space, double when both sides are large.

## 10. Status in Nepal
eSewa (first major wallet, 2009), Khalti, IME Pay; Fonepay and NepalPay QR; connectIPS by NCHL for bank transfers. Regulated by **Nepal Rastra Bank**, which licenses PSPs and PSOs. Problems: digital divide, limited international payment, trust, outages.
**Global case, PayPal:** hides card details from the seller, buyer protection, earns transaction fees.

## Test yourself
1. Draw the dual signature without looking.
2. What does the merchant hold, and what does the bank hold?
3. What is a capture token for?
4. Who wins and pays what in a Vickrey auction?
