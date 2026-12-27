# Unit 4: Building E-commerce Systems (5 hrs)

**Expect:** exactly one 5-mark question. Catalogs came in 2078, 79, 80; website development in 2081, 82. Learn both and this is nearly free marks.

## 1. Catalogs (2078, 79, 80)

An **e-catalog** is an online list of products with names, prices, images, descriptions and stock.

**Why it matters:** acts as the shop window; helps search and comparison; easy to update; cheaper than print; supports personalization and cross-selling; feeds the shopping cart.

| Static catalog | Dynamic catalog |
|---|---|
| Written in fixed HTML pages | Generated from a database |
| Edited by hand | Updates automatically |
| Same for every visitor | Can be personalized |
| Suits few products | Suits thousands of products |
| Cheap, simple | Needs server scripting and database |
| Search is hard | Search and filter are easy |
| Small shop's page | Daraz, Amazon |

**How a catalog is created**
1. Collect product data and images.
2. Organize into categories and subcategories.
3. Design the database: `category(id, name)`, `product(id, name, price, stock, image, category_id)`.
4. Build an admin panel to add, edit and delete.
5. Write server code to read products and make pages.
6. Add search, filter and sort.
7. Test and keep it updated.

```php
$stmt = $pdo->prepare("SELECT name, price FROM product WHERE category_id = ?");
$stmt->execute([$categoryId]);
foreach ($stmt as $p) {
    echo htmlspecialchars($p['name']) . " - Rs " . $p['price'];
}
```

## 2. Developing an e-commerce website (2081, 2082)

**Development steps (SDLC)**
```
Planning -> Analysis -> Design -> Build -> Test -> Launch -> Maintain
```
1. **Planning:** business goals, target customers, budget
2. **Analysis:** functions needed: catalog, cart, payment, accounts
3. **Design:** logical (data flow) and physical (servers, software); page layout
4. **Build:** in-house, outsource, or use a CMS
5. **Test:** unit, system, acceptance, security
6. **Launch:** domain, hosting, SSL
7. **Maintain:** updates, backup, SEO, monitoring

**Basic elements to consider (2081)**
- Easy navigation and clean design
- Mobile-friendly layout
- Fast loading
- Product catalog and search
- Shopping cart and simple checkout
- Secure payment and SSL
- Scalability
- SEO, analytics, customer support
- Clear return and privacy policies

## 3. Architecture

```
Browser <-> Web server <-> Application server <-> Database
(HTML/JS)   (Apache)       (PHP, business logic)  (MySQL)
                                  |
                    Payment gateway / ERP / courier
```
**Two-tier:** client and server. **Three-tier:** presentation, application, data. Three-tier scales better and is more secure.

## 4. Shopping cart

Software that holds chosen items until checkout. HTTP is stateless, so the cart is remembered with **sessions, cookies or a database**.

**Functions:** add, update quantity, remove, show total, apply tax/discount/shipping, go to checkout.

**Building:** create `cart` and `cart_item` tables -> start a session -> add-to-cart handler -> cart page -> checkout creates an order.

## 5. Transaction processing

```
Checkout -> Validate -> Reserve stock -> Pay -> Create order -> Confirm -> Ship
```
Must follow **ACID**: Atomicity (all or nothing), Consistency, Isolation, Durability. Example: if payment fails, stock must be restored.

## 6. Payment gateway integration
1. Register as a merchant and get keys.
2. Customer clicks Pay; site sends amount and order ID.
3. Customer pays on the gateway's page.
4. Gateway returns to a success or failure URL.
5. **Server verifies the transaction with the gateway**; never trust the redirect alone.
6. Mark order as paid.

## 7. ERP integration
**ERP** joins finance, inventory, HR and sales in one system. Connecting the store gives real-time stock, automatic orders and invoices, no double entry, and better reports. Done with APIs, middleware or EDI. Challenges: cost, different data formats, old systems.

## 8. Open-source CMS
Software for building sites without coding everything. *WooCommerce (WordPress), Magento Open Source, OpenCart, PrestaShop.*

**Steps:** hosting -> install -> choose theme -> add products -> set payment and shipping -> test -> launch.
**Pros:** free, fast, plugins, community. **Cons:** plugin security holes, updates needed, limited deep customization.

## Test yourself
1. Give five static/dynamic differences.
2. Why does a cart need a session?
3. Why must the server verify a payment?
