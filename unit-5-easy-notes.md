# Unit 5: Security in E-Commerce, easy notes + answer templates

One or two short questions every year (2078 to 2082), and a long question in 2078, 2079 and 2082.

- **Part A:** what to write when you forget everything
- **Part B:** the concepts
- **Part C:** answer templates for the exam
- **Part D:** mistakes to avoid and self-test

**Short on time?** Six dimensions, threats, digital signature, social engineering.

---

# Part A: When you forget everything

**Think:** "Someone is attacking my online hoodie shop."

```
What must I protect? -> Who attacks, and how? -> How do I hide and prove? -> How do I guard the door?
   (6 dimensions)          (threats)             (crypto, signature, SSL)     (access control, IDS)
```

**Write it as D-D-P-E-C:** Definition -> Diagram -> Points -> Example -> Conclusion

**Points for any THREAT:** 1. What is it? 2. How does it work? 3. What harm does it do? 4. How do we prevent it?

**Points for any PROTECTION tool:** 1. What is it? 2. How does it work? 3. What does it protect? 4. What is its limit?

**The three-places rule:** every attack and defence is at the **client**, the **channel** or the **server**.

| Topic | Core idea |
|---|---|
| Six dimensions | CIA + ANP |
| Malicious code | Harmful software |
| Social engineering | Trick the person, not the technology |
| Symmetric encryption | One shared key, fast |
| Asymmetric encryption | Public + private key pair, slow |
| Hash | One-way fingerprint |
| Digital signature | Hash encrypted with the sender's private key |
| SSL/TLS | Secure channel between browser and server |
| Access control | Who can use what |
| IDS | Burglar alarm: alerts, does not block |

**Closing line:** "Thus, X protects money and data, and builds customer trust in e-commerce."

---

# Part B: The concepts

## 1. Six dimensions of security (2079, Section A)

**Definition:** e-commerce security protects e-commerce assets from unauthorized access, use, alteration or destruction.

**Hook:** **CIA + ANP**

| Dimension | What goes wrong | Customer asks | Merchant asks | Tool |
|---|---|---|---|---|
| Confidentiality | Someone reads the data | Can others read my messages? | Can outsiders see private data? | Encryption |
| Integrity | 1 hoodie becomes 10 | Was my information changed? | Was site data changed? | Hash |
| Availability | Site is down | Can I reach the site? | Is the site working? | Backup, firewall |
| Authenticity | Shop is fake | Is this shop real? | Is this customer real? | Certificates, passwords |
| Nonrepudiation | "I never ordered" | Can the shop deny the deal? | Can the customer deny the order? | Digital signature |
| Privacy | Phone number is sold | Can I control my data's use? | How may we use customer data? | Policy, law |

- **Confidentiality** = who can **see** data. **Privacy** = how personal data is **used**.
- **Availability** = can I reach it? **Authenticity** = is it real?

**Why enforce security:** protects money and data, builds trust, avoids legal trouble, keeps business running, protects reputation.

## 2. Security threats (2078, Section A)

**Definition:** a security threat is anything that can harm an e-commerce system, its data or its users.

**Hook:** attack the **Device**, the **Person**, or the **Site/identity**.

### Device: malicious code (2078)

| Type | One line |
|---|---|
| Virus | Attaches to files and spreads when the user runs it |
| Worm | Self-replicates through networks without the user doing anything |
| Trojan horse | Looks useful, hides harm |
| Ransomware | Locks files and demands money |
| Bot / botnet | Computer(s) controlled remotely by an attacker, often used for DDoS |

| Adware (2078, 2081) | Spyware (2078) |
|---|---|
| Shows unwanted ads and pop-ups | Secretly collects information |
| Aim: ad income | Aim: steal data |
| Visible | Hidden |
| Annoying, slows the PC | Privacy and money loss |
| Comes with free software | Keylogger, screen capture |

### Person: social engineering (2080, 2082)

**Definition:** tricking people into giving information or access, rather than breaking the technology.

- **Phishing:** fake email or site that steals login details
- **Spear phishing:** phishing aimed at one person
- **Vishing / smishing:** by phone call / SMS
- **Pretexting:** invented story, "I am from your bank"
- **Baiting:** infected USB or free download

**Defence hook:** **Teach -> Block -> Respond**

1. **Teach:** staff training, fake phishing tests, "we never ask for your OTP"
2. **Block:** multi-factor authentication, email filters (SPF, DKIM, DMARC), least privilege
3. **Respond:** confirm requests by a second channel, incident response plan

**How often does it affect e-commerce?** Very often, because people are easier to fool than encryption. Attacks rise during festivals and sales. Do not invent a percentage.

### Site and identity (2079)

- **Identity theft:** using another person's details to buy, borrow or open accounts
- **Spoofing:** faking an identity (email, IP address, website)
- **Pharming:** the right address is typed, but a fake site opens, usually by changing DNS
- **DoS / DDoS:** flooding a site from one computer / many computers, so it cannot serve customers
- **Sniffing:** secretly listening to network traffic
- **Others:** hacking (white, black, grey hat), credit card fraud, insider attack, SQL injection

**Effects:** stolen payments, lost sales, chargebacks, loss of trust, damaged brand.

## 3. Client, channel and server security (2078)

| Place | Protection |
|---|---|
| Client | Antivirus, updates, strong passwords, safe browser settings, personal firewall |
| Channel (data transaction) | SSL/TLS, encryption, digital signatures, certificates, hashing, VPN |
| Server | Firewall, patches, access control, IDS, backups, log checking, input validation |

## 4. Cryptography (2076, 2081)

**Definition:** turning readable plaintext into unreadable ciphertext using a key, so only authorized people can read it.

```
Plaintext --(encrypt with key)--> Ciphertext --(decrypt with key)--> Plaintext
```

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key | Public + private pair |
| Think of | One house key | Letterbox |
| Speed | Fast | Slow |
| Problem | Sharing the key safely | Too slow for large data |
| Used for | Bulk data | Key exchange, signatures |
| Examples | AES, DES | RSA, ECC |

| Goal | Lock / sign with | Open / check with |
|---|---|---|
| Secrecy | Receiver's **public** key | Receiver's **private** key |
| Signature | Sender's **private** key | Sender's **public** key |

**Digital envelope:** encrypt the data with a fast symmetric key, then encrypt that key with the receiver's public key.

### RSA worked example

1. Choose primes p = 3, q = 11
2. n = p x q = 33
3. phi = (p-1)(q-1) = 2 x 10 = 20
4. Choose e = 7 (shares no factor with 20)
5. Find d where (e x d) mod 20 = 1: 7 x 3 = 21, so d = 3
6. Public key = (7, 33), private key = (3, 33)
7. Encrypt message 4: 4^7 mod 33 = 16384 mod 33 = **16**
8. Decrypt: 16^3 mod 33 = 4096 mod 33 = **4**

## 5. Hash function (2081)

**Definition:** a function that turns any input into a fixed-length code called a digest. *SHA-256, SHA-3; MD5 is broken.*

- **Properties:** one-way, fixed length, small change gives a very different digest, collision resistant
- **Uses:** integrity check, password storage (with salt), digital signatures
- **Encryption vs hash:** encryption hides data and can be reversed with the key. A hash fingerprints data and cannot be reversed.
- **Passwords:** store hashed, so even the site owner cannot read them. At login, compare hashes. **Salt** is random data added first, so equal passwords get different hashes.

## 6. Digital signature and nonrepudiation (2082)

**Definition:** a message's hash encrypted with the sender's private key. It proves who sent the message and that it was not changed.

```
SENDER:    Message -> Hash -> encrypt with sender's PRIVATE key -> Signature
           Sends: Message + Signature

RECEIVER:  Message   -> Hash ------------------------> digest 1 \
           Signature -> decrypt with sender's                    same? = valid
                        PUBLIC key ------------------> digest 2 /
```

- **Gives:** authenticity, integrity, nonrepudiation
- **Does not give:** confidentiality
- **Nonrepudiation:** the sender cannot deny the transaction, because only they hold the private key. A CA certificate links the key to the person.
- **Certificate contains:** owner's name, public key, serial number, issuer, validity dates, CA's signature

## 7. SSL/TLS (2081)

**Definition:** protects data travelling between browser and server, shown as `https`. TLS is the modern replacement for SSL.

**Hook:** Hello -> Hello -> Verify -> Key -> Talk

1. **Client hello:** supported ciphers, random number
2. **Server hello:** chosen cipher and certificate
3. **Verify:** browser checks the certificate against a trusted CA
4. **Key:** both sides agree a session key using public-key methods
5. **Talk:** data is encrypted with the fast session key

**In e-commerce:** protects card details and logins, helps prove the site is real, gives integrity, builds trust.
**Limit:** the padlock does not prove the shop is honest. A scammer can also get `https`.

| SSL | SET |
|---|---|
| Protects the channel | Protects the whole card payment |
| Merchant sees the card number | Merchant does not see it |
| Client rarely authenticated | All parties authenticated |
| Simple, widely used | Complex, not used now |

## 8. Authentication and access control (2080)

- **Authentication:** who are you? Something you **know** (password), **have** (OTP phone), **are** (fingerprint)
- **Authorization:** what may you do?
- **Access control:** decides who can use which resources, and what they can do with them

| Model | Who decides? | Example |
|---|---|---|
| DAC | The owner | Sharing your own Google Drive file |
| MAC | System labels | "Top secret" files |
| RBAC | Your role | Customer orders, seller edits own products, admin manages all |

**Tools:** access control lists, firewalls, least privilege, session timeout.

## 9. Intrusion detection system (2080)

**Definition:** an IDS monitors a network or computer for unauthorized activity and raises an alert. Think of a burglar alarm.

```
Traffic -> Sensor -> Analysis engine -> Alert -> Administrator
                          |
                   Signature database
```

| Where it watches | How it detects |
|---|---|
| **NIDS:** the network | **Signature:** matches known attacks, misses new ones |
| **HIDS:** one machine | **Anomaly:** flags unusual behaviour, more false alarms |

**IDS vs IPS:** an IDS alerts. An IPS also blocks.
**In e-commerce:** spots attacks early, helps protect customer data, keeps logs as evidence.

---

# Part C: Answer templates

Copy the shape and fill in the blanks.

## Template 1: Any threat (5 marks)

> **Definition:** ___ is a type of security threat in which an attacker ___.
> **How it works:** First, the attacker ___. Then the user ___. Finally, ___ is stolen or damaged.
> **Types / example:** ___
> **Effects:** loss of money, loss of data, loss of customer trust.
> **Prevention:** ___ at the client, ___ in the channel, ___ at the server.
> **Conclusion:** Thus, both technology and user awareness are needed to prevent ___.

## Template 2: Any protection tool (5 marks)

> **Definition:** ___ is a security technique that protects ___.
> **Diagram:** input -> process -> output
> **Working:** Step 1 ___. Step 2 ___. Step 3 ___.
> **It provides:** (choose from CIA + ANP) ___
> **Limitation:** It does not ___.
> **Example in e-commerce:** ___

## Template 3: "Differentiate" (5 marks)

> One-line definition of each, then a table with at least 4 rows: meaning, purpose, how it works, example. Finish with one line on when each is used.

## Template 4: Six dimensions (10 marks, 2079)

> 1. Define e-commerce security.
> 2. Diagram: "Security" in the centre, six dimensions around it.
> 3. Explain each dimension in 2 lines: meaning + customer's question + merchant's question + tool.
> 4. Heading "Why security must be enforced": 5 points.
> 5. Example: ordering a hoodie online.
> 6. Conclusion.

## Template 5: Threats and how to maintain security (10 marks, 2078)

> 1. Define security threat. Draw: Client <-> Channel <-> Server.
> 2. Threats: Device (malware), Person (social engineering), Site/identity (DDoS, spoofing, pharming).
> 3. Heading "Client and server security": 4 points each.
> 4. Heading "Data transaction security": SSL/TLS, encryption, signature, hash.
> 5. Conclusion.

## Template 6: Digital signature and social engineering (10 marks, 2082)

> **Heading 1, Digital signature:** definition, sender/receiver diagram, steps, what it gives, use in e-commerce.
> **Heading 2, Social engineering:** definition, types, how often it affects e-commerce.
> **Heading 3, How an expert fights it:** Teach, Block, Respond, with 2 points each.
> Conclusion.

## Ready-made 5-mark answer: "What is nonrepudiation? How is it ensured?" (2082)

> **Definition:** Nonrepudiation ensures that a person cannot deny having taken part in a transaction.
>
> **Example:** A customer orders a hoodie, receives it, then says "I never ordered it."
>
> **How it is ensured:** The customer signs the order digitally. The order is hashed, and the hash is encrypted with the customer's **private key**. The shop verifies it with the customer's **public key**. Only the customer holds the private key, so they cannot deny signing. A **CA certificate** links the key to the customer.
>
> **Diagram:** Order -> Hash -> Private key -> Signature -> Verified with public key
>
> **Threats to it:** stolen private key, shared passwords, identity theft, fake certificates, missing logs.
>
> **Conclusion:** Thus, digital signatures and certificates make online deals trustworthy.

---

# Part D: Before the exam

## Mistakes to avoid

- A flooded site is an **availability** problem, not authenticity.
- **DDoS** = **Distributed** Denial of Service, from many computers.
- For secrecy, name the key: the **receiver's public key**, not just "encryption".
- A signature uses the sender's **private** key.
- A digital signature does **not** hide the message.
- An IDS **alerts**. It does not block.
- Write "**phishing**" and "**nonrepudiation**" with the correct spelling.

## Test yourself on blank paper

1. What does CIA + ANP stand for?
2. Name 5 types of malicious code with one line each.
3. What is the difference between spoofing and pharming?
4. Draw the digital signature diagram.
5. Write the 5 SSL handshake steps.
6. What are the three layers of defence against social engineering?

**Answers:** 1: Confidentiality, Integrity, Availability, Authenticity, Nonrepudiation, Privacy. 2: section 2. 3: spoofing fakes an identity; pharming sends you to a fake site even with the right address. 4: section 6. 5: Hello, Hello, Verify, Key, Talk. 6: Teach, Block, Respond.
