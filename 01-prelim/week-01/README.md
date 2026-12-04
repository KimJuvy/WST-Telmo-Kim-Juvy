Student Name: Kim Juvy M. Telmo
Course and Section: BSIT - 3
Activity Title: 

#List of Installed Development Tools#
1. Visual Studio Code
2. Git
3. Github
4. PHP
5. Composer
6. Laravel
7. MySQL
8. Node.js
9. Npm
10. Web Browser

#Screenshots of Development Tools#
1. Development Environment Verification
    ![CMD](screenshots/CMD.png)
2. Visual Studio code
    ![Visual Studio code](screenshoots/Visual-studio-code.png)
4. Github
    ![Github](screenshots/github.png)
   
#Summary of Web Application Analysis#
Chosen web application: Shopee

This analysis is based on what I can observe as a user and on my general understanding of e-commerce platforms. I do not have access to Shopee's internal architecture, so the backend and database parts are conceptual.

Purpose: Shopee is an online marketplace where many sellers list products and buyers search, order, pay, and track deliveries.

Intended users: Buyers, sellers, platform administrators or support staff, and delivery partners (who appear indirectly through tracking updates).

Visible frontend features: Search with filters and sorting, product pages, cart and checkout, vouchers and flash sales, order tracking, buyer-seller chat, ratings and reviews, login and profile, notifications, and a wishlist.

Possible backend processes: Login and OTP verification, search and ranking, stock checking, order status handling, payment processing with external providers, voucher validation, shipping updates, notifications, and moderation of listings and users.

Possible database information: Users, shops, products and variations, carts, orders and order items, payments, shipments, reviews, vouchers, and chat messages, all connected through relationships.

Client-server communication: The browser or app sends HTTPS requests. The server processes them, reads or writes stored data, and returns a response (probably JSON) that the page displays. Cookies or tokens keep the user logged in, and chat and notifications likely use a persistent or frequently refreshed connection.

#Web Architecture Diagram#

#Brief Explanation of the Web Architecture#
The Task Management Web Service is organized into three layers.

1. Presentation Layer (client side) The user opens a web browser, which loads the frontend application written in HTML, CSS, and JavaScript. HTML gives the page its structure, CSS styles it, and JavaScript sends requests to the server and shows the results on the page.

2. Application Layer (server side) The Laravel backend receives requests through its REST API routes. Controllers apply the application logic (such as validating input and checking login), and models handle the data. Laravel then sends a response back to the frontend.

3. Data Layer A MySQL or PostgreSQL database stores the application's data, such as users and tasks.

Request and response flow

The frontend sends an HTTP/HTTPS request (for example, to create or view a task) to the Laravel REST API.
Laravel sends an SQL query to the database.
The database returns the query result to Laravel.
Laravel sends an HTTP/HTTPS response, usually in JSON, back to the frontend, which displays it to the user.

#Learning Reflection#

For the learning reflection, answer the following questions:
1. What did you learn from this activity?
   I learned that a web application is made of several connected parts and not just the pages I see on screen. By analyzing Shopee, I practiced separating what I can observe (the frontend) from what I can only reason about (the backend and database). Drawing the architecture diagram helped me see how a request travels from the browser to the server, to the database, and back as a response. I also set up the tools I will use for the rest of the course.
   
2. Why is web architecture important in application development?
   Web architecture gives a project a clear structure before coding starts. Separating the presentation, application, and data layers means each part has one job, so it is easier to build, test, and fix. It also helps teammates work on different parts at the same time and makes it easier to change or grow the application later, for example by changing the frontend design without rewriting the database. A clear architecture also supports security, because data access is controlled through the backend.
   
3. How can Git and GitHub help you manage your future development projects?
   Git records every change I make, so I can go back to an earlier version if something breaks. Branches let me try new features without affecting working code. GitHub stores my repository online as a backup, lets me share my work with my instructor and teammates, and supports collaboration through commits, pull requests, and issues. It also builds a history of my progress that I can show as a portfolio.
