# Unit 4: Building E-commerce Systems, easy notes + answer pattern

Exactly one 5-mark question a year from 2078 to 2082, always on **catalogs** (2078, 79, 80) or **website development** (2081, 82).

**Short on time?** Learn sections 1 and 2 only.

---

# Part A: When you forget everything

**Think:** "I am building a website for my hoodie shop. What do I do first, next and last?"

```
Show the hoodies -> Build the site -> Let people choose -> Take the money -> Connect the office
   (catalog)          (SDLC)             (cart)           (gateway)            (ERP)
```

**Write it as D-D-P-E-C:** Definition -> Diagram -> Points -> Example -> Conclusion

| Topic | Core idea | Diagram |
|---|---|---|
| Catalog | Online list of products | Database -> server code -> product page |
| Website development | SDLC, with an e-commerce detail in each step | 7 steps with arrows |
| Architecture | Presentation, application, data | Browser <-> server <-> database |
| Shopping cart | Holds items until checkout; HTTP is stateless | Add -> cart -> checkout |
| Transaction processing | All succeed or none do (ACID) | Checkout to ship flow |
| Payment gateway | Connects the store with banks or wallets | Site -> gateway -> bank |
| ERP | One system for the whole company | Order -> stock, invoice, accounts |
| CMS | Build a site without coding everything | Install -> theme -> products -> launch |

**Closing line:** "Thus, X helps an online store serve customers better, save time and grow easily."

---

# Part B: The topics

## 1. Catalogs (2078, 2079, 2080)

**Definition:** an e-catalog is an online list of products with their names, prices, images, descriptions and stock.

**Why it matters:** shop window, search and comparison, easy to update, cheaper than print, personalization and cross-selling, feeds the cart.

### Static vs dynamic (2079)

| | Static | Dynamic |
|---|---|---|
| Made from | Fixed HTML pages | Database |
| Updating | By hand | Automatic when data changes |
| Visitors see | The same page | Can be personalized |
| Suits | Few products | Thousands of products |
| Cost | Cheap, simple | Needs server code and database |
| Search | Hard | Easy to search and filter |
| Example | Small shop's page | Daraz, Amazon |

**Choosing:** count **different products**, not pieces. 5 designs with 1,000 pieces each can be static. 5,000 different products, or prices and stock that change often, need dynamic.

### How to create a catalog (2078, 2080)

**Hook:** Collect, Categorize, Design, Build, Display, Search, Test

1. **Collect** product data and images.
2. **Categorize** products.
3. **Design** the database: `category(id, name)`, `product(id, name, price, stock, image, category_id)`.
4. **Build** an admin panel to add, edit and delete.
5. **Display** products using server code.
6. **Search:** add search, filter and sort.
7. **Test** and keep it updated.

```php
$stmt = $pdo->prepare("SELECT name, price FROM product WHERE category_id = ?");
$stmt->execute([$categoryId]);
foreach ($stmt as $p) {
    echo htmlspecialchars($p['name']) . " - Rs " . $p['price'];
}
```

## 2. Developing an e-commerce website (2081, 2082)

**Opening line:** an e-commerce website is developed using the Software Development Life Cycle (SDLC).

```
Planning -> Analysis -> Design -> Implementation -> Testing -> Deployment -> Maintenance
```

| Step | E-commerce detail (this earns the marks) |
|---|---|
| Planning | Business goals, target customers, budget |
| Analysis | Functions needed: catalog, cart, payment, accounts |
| Design | Page layout; logical design (data flow); physical design (servers, software) |
| Implementation | Code in-house, outsource, or use a CMS |
| Testing | Unit, system, acceptance and security testing; check cart and payment |
| Deployment | Domain, hosting, SSL |
| Maintenance | Updates, backups, SEO, monitoring |

### Basic elements of a good website (2081)

**Follow the customer's visit:**

1. **Arrives:** fast loading, mobile-friendly
2. **Looks around:** clean design, easy navigation, catalog and search
3. **Buys:** cart, simple checkout, secure payment with SSL
4. **Needs help:** customer support, clear return and privacy policies
5. **Behind the scenes:** scalability, SEO, analytics

**Careful:** "how to develop" = the 7 steps. "Basic elements" = the features.

## 3. Architecture

```
Browser <-> Web server <-> Application server <-> Database
(HTML/JS)   (Apache)       (PHP, business logic)  (MySQL)
                                  |
                    Payment gateway / ERP / courier
```

- **Two-tier:** client and server.
- **Three-tier:** presentation (waiter), application (kitchen), data (storeroom). Scales better and is safer, because customers never touch the database directly.

## 4. Shopping cart

**Definition:** software that holds the customer's chosen items until checkout.

**Why it needs a session:** HTTP is stateless, so the server forgets the user after each request.

1. Server creates a session ID.
2. Its **response** sends the ID in the `Set-Cookie` header.
3. The browser stores it and sends it back in the `Cookie` header of each **request**.
4. The server uses the ID to find the cart, in the session or the database.

**Functions:** add, update quantity, remove, show total, apply tax/discount/shipping, checkout.

**Building it:** create `cart` and `cart_item` tables -> start session -> add-to-cart code -> cart page -> checkout creates the order.

## 5. Transaction processing

**Definition:** completing a group of related operations as one unit, so either all succeed or none do.

```
Checkout -> Validate -> Reserve stock -> Pay -> Create order -> Confirm -> Ship
```

| ACID | Meaning | Example |
|---|---|---|
| Atomicity | All or nothing | Payment fails, so stock is restored |
| Consistency | Data follows the rules | Stock never goes below 0 |
| Isolation | Transactions do not disturb each other | Two buyers cannot both get the last hoodie |
| Durability | Saved data survives | The order is still there after a crash |

## 6. Payment gateway integration

**Definition:** a payment gateway securely connects an online store with banks or wallets to process payments.

**Hook:** Register -> Send -> Pay -> Return -> Verify -> Mark

1. Register as a merchant and get keys.
2. Send the amount and order ID.
3. Customer pays on the gateway's page.
4. Gateway returns to the success or failure URL.
5. **The server verifies the payment with the gateway.** Without this, anyone could open the success URL and get free goods.
6. Mark the order as paid.

## 7. ERP integration

**Definition:** Enterprise Resource Planning joins a company's finance, inventory, HR and sales in one system.

```
Online order -> ERP -> stock reduced + invoice made + accounts updated
```

- **Benefits:** real-time stock, automatic orders and invoices, no double entry, better reports
- **Challenges:** cost, different data formats, old systems
- **Connected by:** APIs, middleware or EDI

## 8. Open-source CMS

**Definition:** a Content Management System is software for building and managing a site without coding everything. *WooCommerce, OpenCart, PrestaShop, Magento Open Source.*

**Steps:** hosting -> install -> theme -> add products -> payment and shipping -> test -> launch

**Pros:** free software, fast, plugins, community. **Cons:** plugin security holes, regular updates, limited deep customization.

---

# Part C: In the exam

## Ready-made 5-mark answer: "What is a catalog? How is it created?"

> **Definition:** An e-catalog is an online list of products with their names, prices, images, descriptions and stock. It can be static (fixed HTML pages) or dynamic (generated from a database).
>
> **Diagram:** Admin panel -> Database -> Server code -> Product page
>
> **Steps:** 1. Collect product data and images. 2. Organize them into categories. 3. Design the category and product tables. 4. Build an admin panel. 5. Write server code to display products. 6. Add search, filter and sort. 7. Test and update.
>
> **Example:** Daraz uses a dynamic catalog, because it has thousands of products and changing prices.
>
> **Conclusion:** Thus, a catalog works as the shop window of an online store and feeds the shopping cart.

## Test yourself on blank paper

1. Write 5 differences between static and dynamic catalogs.
2. Write the 7 SDLC steps with one e-commerce detail each.
3. Why does a cart need a session?
4. What does ACID stand for?
5. Why must the server verify a payment?

**Answers:** 1: section 1. 2: section 2. 3: HTTP is stateless. 4: Atomicity, Consistency, Isolation, Durability. 5: the success URL can be faked.
