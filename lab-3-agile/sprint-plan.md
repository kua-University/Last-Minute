# Lab 3: Agile Scrum Sprint — Simple E-Commerce Website

## 1. Product Backlog (User Stories)

1. User Registration & Login (Authentication)
   * As a new customer, I want to create an account and log in securely, so that I can save my profile and track my orders.
2. Product Listing
   * As a shopper, I want to browse available products with images, descriptions, and prices, so that I can see what items are in stock.
3. Product Search & Filtering
   * As a shopper, I want to search for products by keyword or category, so that I can quickly find the exact item I need.
4. Add to Shopping Cart
   * As a shopper, I want to add items to a shopping cart and update quantities, so that I can buy multiple products in one order.
5. Remove from Shopping Cart
   * As a shopper, I want to remove unwanted items from my cart, so that I only pay for the products I intend to purchase.
6. Order Placement & Checkout
   * As a registered customer, I want to enter my delivery address and place an order, so that my items can be shipped to me.
7. Order Confirmation
   * As a customer, I want to receive an order summary and confirmation ID after checkout, so that I know my order was received.

---

## 2. Sprint 1 Planning & Task Breakdown

* Sprint Duration: 2 Weeks
* Sprint Goal: Deliver a working Minimum Viable Product (MVP) supporting user login, product browsing/search, cart management, and order placement.

| ID | User Story | Priority (MoSCoW) | Sub-Tasks | Story Points | Assigned To | Status |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| US-1 | User Registration & Login | Must Have | Design login/signup UI; Create auth API & password hashing | 5 | Eyob Bekele | Done |
| US-2 | Product Listing | Must Have | Create product database schema; Build product grid page | 3 | Eyob Bekele | Done |
| US-3 | Product Search | Should Have | Add search bar UI; Implement keyword filter query | 3 | Eyob Bekele | In Progress |
| US-4 | Add/Update Shopping Cart | Must Have | Build cart state logic; Create cart drawer/page | 5 | Eyob Bekele | To Do |
| US-5 | Remove from Cart | Must Have | Add remove item button; Recalculate cart total | 2 | Eyob Bekele | To Do |
| US-6 | Order Placement | Must Have | Build checkout form; Save order record to database | 5 | Eyob Bekele | Backlog |
| US-7 | Order Confirmation | Could Have | Display order receipt screen with unique order ID | 2 | Eyob Bekele | Backlog |

---

## 3. Sprint Review Summary

* Completed Work: User Registration/Login (US-1) and Product Listing (US-2) were completed, tested, and demonstrated to stakeholders.
* In-Progress / Carryover: Product Search (US-3) is 70% complete and will carry over alongside Shopping Cart (US-4, US-5) into the next sprint iteration.
* Stakeholder Feedback: Stakeholders requested adding product stock indicators ("In Stock" / "Out of Stock") on the product listing cards.

---

## 4. Sprint Retrospective

* What Went Well:
  * Breaking user stories into small tasks with clear Story Points kept daily progress transparent.
  * Using a Kanban/Scrum board prevented work bottlenecks.
* What Didn't Go Well:
  * Underestimated the time required for form validation during user authentication.
* Action Items for Next Sprint:
  * Add buffer time for input validation and automated testing when estimating tasks.
  * Keep pull requests small and review them daily.