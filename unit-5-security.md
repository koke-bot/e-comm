# Unit 5: Security in E-Commerce (7 hrs)

**Expect:** one or two 5-mark questions, plus Section A in 2078, 79 and 82. This is your backup long answer.

## 1. Six dimensions of security (2079, Section A)

**E-commerce security** protects e-commerce assets from unauthorized access, use, alteration or destruction.

| Dimension | Customer asks | Merchant asks | Tool |
|---|---|---|---|
| **Integrity** | Was the information I sent or received altered? | Was site data altered? Is customer data valid? | Hash |
| **Nonrepudiation** | Can the seller deny the deal later? | Can the customer deny ordering? | Digital signature |
| **Authenticity** | Am I dealing with the real shop? | Is this the real customer? | Certificates, passwords |
| **Confidentiality** | Can others read my messages? | Can outsiders see private data? | Encryption |
| **Privacy** | Can I control use of my data? | How may we use customer data? | Policy, law |
| **Availability** | Can I reach the site? | Is the site working? | Backup, firewall |

**Why it must be enforced:** protects money and data, builds trust, prevents legal trouble, keeps the business running, protects reputation.

**Confidentiality vs privacy:** confidentiality is who can *see* a message; privacy is control over how personal data is *used*.

## 2. Security threats (2078, Section A)

**Vulnerable points:** client, server, communication channel.

### Malicious code (2078)
- **Virus:** attaches to files, needs the user to run it
- **Worm:** spreads by itself through networks
- **Trojan horse:** looks useful, hides harm
- **Ransomware:** locks files and demands money
- **Bot/botnet:** infected computers controlled remotely

### Adware vs spyware (2078, 2081)

| Adware | Spyware |
|---|---|
| Shows unwanted ads and pop-ups | Secretly collects information |
| Aim: ad income | Aim: steal data |
| Visible | Hidden |
| Annoying, slows the PC | Privacy and money loss |
| Comes with free software | Keylogger, screen capture |

### Social engineering (2080, 2082)
Tricking **people** into giving information or access, rather than breaking the technology.
- **Phishing:** fake e-mail or site asking for login details
- **Spear phishing:** aimed at one person
- **Vishing/smishing:** by phone call or SMS
- **Pretexting:** invented story ("I am from your bank")
- **Baiting:** infected USB or free download

**How often it affects e-commerce (2082):** very often. Phishing is regularly reported among the most common causes of breaches, because people are easier to fool than encryption. Attacks rise during festivals and sales. Write it this way rather than inventing a percentage.

**How a security expert fights it:** staff training and fake phishing tests; multi-factor authentication; e-mail filters (SPF, DKIM, DMARC); least-privilege access; checking requests by a second channel; warning customers "we never ask for your OTP"; incident response plan.

### Spoofing, pharming, identity theft (2079)
- **Identity theft:** using another person's details to buy, borrow or open accounts.
- **Spoofing:** hiding one's identity by using a fake e-mail, IP address or website.
- **Pharming:** sending users to a fake site even when they typed the right address, usually by changing DNS.
- **Effects:** stolen payments, lost sales, chargebacks, loss of trust, damaged brand.

### Others
**Hacking** (white, black and grey hat), **credit card fraud**, **DoS/DDoS** (floods a site so it cannot serve), **sniffing** (listening on a network), **insider attack**, **SQL injection**.

## 3. Client, server and transaction security (2078)

- **Client:** antivirus, updates, strong passwords, safe browser settings, personal firewall
- **Server:** firewall, patches, access control, IDS, backups, log checking, input validation
- **Data transaction:** SSL/TLS, encryption, digital signatures, certificates, hashing, VPN

## 4. Cryptography (2076, 2081)

Turning plaintext into unreadable ciphertext using a key.

| Symmetric | Asymmetric |
|---|---|
| One shared key | Public + private key pair |
| Fast | Slow |
| Key sharing is a problem | Easy key distribution |
| Bulk data | Key exchange, signatures |
| AES, DES | RSA, ECC |

**RSA example:** p=3, q=11, n=33, phi=20, e=7, d=3 (7x3=21, and 21 mod 20 = 1).
Message 4: 4^7 mod 33 = **16**. Decrypt: 16^3 mod 33 = **4**.

**Digital envelope:** encrypt the message with a fast symmetric key, then encrypt that key with the receiver's public key.

## 5. Hash functions (2081)
Turn any input into a fixed-length digest. *SHA-256, SHA-3; MD5 is broken.*
**Properties:** one-way, fixed length, small change gives a very different result, collision resistant.
**Uses:** integrity check, password storage (with salt), digital signatures.

## 6. Digital signature and nonrepudiation (2082)

```
SENDER:   Message -> Hash -> Encrypt with sender's PRIVATE key -> Signature
          Send: Message + Signature

RECEIVER: Message   -> Hash ------------------> digest 1 \
          Signature -> Decrypt with sender's              compare
                       PUBLIC key ------------> digest 2 /
          Equal = valid
```
**Gives:** authenticity, integrity, **nonrepudiation**. It does **not** give confidentiality.

**Nonrepudiation** means a person cannot deny having done a transaction. A digital signature ensures it, because only the sender holds the private key. A **CA certificate** links the key to the person.

**Digital certificate contains:** owner's name, public key, serial number, issuer, validity dates, CA's signature.

## 7. SSL/TLS (2081)

Protects data between browser and server. Shown as `https` and a padlock. TLS is the modern replacement for SSL.

**Handshake**
1. Client hello: supported ciphers, random number.
2. Server hello: chosen cipher and **certificate**.
3. Client checks the certificate with the CA.
4. Both sides agree a **session key** using public-key methods.
5. Data is encrypted with the fast symmetric session key.

**In e-commerce:** protects card details and logins, proves the site is real, gives integrity, builds trust.

| SSL | SET |
|---|---|
| Protects the channel | Protects the whole card payment |
| Merchant sees card number | Merchant does not see it |
| Client rarely authenticated | All parties authenticated |
| Simple, widely used | Complex, not used now |

## 8. Authentication and access control (2080)

**Authentication** proves who you are: something you **know** (password), **have** (OTP phone), **are** (fingerprint).
**Authorization** decides what you may do.

**Access control models**
- **DAC:** the owner decides
- **MAC:** system labels decide (secret, top secret)
- **RBAC:** by role. *Customer: order. Seller: edit own products. Admin: everything.*

**Tools:** access control lists, firewalls, least privilege, session timeout.

## 9. Intrusion detection system (2080)

**Intrusion** is an unauthorized attempt to access or harm a system. An **IDS** watches traffic or systems and raises an alert.

```
Traffic -> Sensor -> Analysis engine -> Alert -> Administrator
                          |
                   Signature database
```

| By place | By method |
|---|---|
| **NIDS:** watches the network | **Signature:** matches known attacks; misses new ones |
| **HIDS:** watches one machine | **Anomaly:** flags unusual behaviour; more false alarms |

**IDS vs IPS:** IDS only alerts; IPS also blocks.
**In e-commerce:** spots attacks early, protects customer data, keeps logs as evidence.

## Test yourself
1. Fill in the six dimensions table from memory.
2. Which key signs, and which verifies?
3. Spoofing vs pharming in one line each.
4. Five steps of the SSL handshake.
