💻 HANDS-ON ACTIVITY 1
Subject: Web Systems and Technologies
Course: BSIT – 3rd Year
Term: Prelim
Week: 1

Chosen web application: Shopee
1.	What is the name and purpose of the web application?
Shopee is an e-commerce marketplace where sellers list products and buyers browse, pay for, and receive them, with built-in payment, shipping, and review features.

2.	Who are its intended users?
•	Buyers: shoppers looking for affordable products
•	Sellers: small businesses and individuals using Seller Centre
•	Administrators/staff: handle listings, disputes, and policy enforcement
•	Logistics partners and riders: deliver orders

3.	What frontend features can you identify?
•	Search bar with filters and sorting
•	Product pages with photos, price, ratings, and variations
•	Shopping cart and checkout
•	Vouchers, flash sales, and Shopee Coins
•	Buyer-seller chat
•	Order tracking page
•	Ratings and reviews
•	Login/registration and user profile
•	Notifications and wishlist ("Likes")

4.	What backend processes might be involved?
•	Account verification: the login and OTP prompts suggest credential checking and session handling.
•	Search and ranking: results appear quickly and are sorted by relevance, so some indexing and ranking logic likely exists.
•	Stock checking: limited-stock and sold-out messages suggest the system tracks inventory.
•	Order handling: order statuses (to pay, to ship, to receive, completed) suggest a workflow that moves each order through stages.
•	Payment handling: multiple payment options suggest the server coordinates with external payment providers and records the outcome.
•	Voucher checking: the system probably verifies eligibility, expiry, and minimum spend at checkout.
•	Shipping updates: tracking timelines suggest updates arrive from delivery partners.
•	Notifications: alerts about orders and promotions suggest an event-driven messaging process.
•	Moderation: reporting options hint at review processes for listings and users.
5.	What information might be stored in its database?
•	Users: name, email, phone, hashed password, addresses
•	Sellers: shop profile, ratings, performance metrics
•	Products: title, description, price, stock, images, categories, variations
•	Orders: order ID, items, quantities, totals, status, timestamps
•	Payments: transaction ID, method, status (never plain card numbers)
•	Cart and wishlist items
•	Reviews and ratings
•	Chat messages
•	Vouchers and promotions
•	Shipping and tracking records
•	Activity logs (searches, views) for recommendations

6.	How does the client communicate with the server?
•	The browser or mobile app sends requests over HTTPS when I search, open a product, add to cart, or check out.
•	The server processes the request, consults stored data, and sends back a response, probably in a structured format such as JSON that the page then displays.
•	Pages update without a full reload, which suggests the frontend fetches data in the background.
•	After login, the user stays identified through cookies or tokens, a common technique.
•	Chat and instant notifications probably use a persistent or frequently refreshed connection so messages appear quickly.

Summary
Shopee's visible features point to a typical three-part design: a frontend that displays information, a backend that applies business rules, and a database that stores users, products, and orders. The specific technologies and structures behind it are unknown to me, and everything in sections 4 to 6 is a reasoned interpretation, not documented fact.

