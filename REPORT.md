# Bookstore Management System

Student name: [Your name]  
Organization: [Internship organization]  
Submission date: [Actual date]

## Introduction

The project is a web-based bookstore application built with Python, Django and MySQL. Customers can browse books, manage a cart, place orders and follow their order status. Staff can manage books and stock through Django admin.

## Problem statement

A bookstore needs a consistent way to organize books, track available copies and maintain customer orders. Manual tracking can make stock and order information difficult to maintain.

## Objectives

- Provide a searchable catalog with categories, authors and genres.
- Track stock and highlight low-stock books.
- Support cart updates, checkout and order history.
- Provide customer accounts, reviews and wishlists.

## Technologies

Python provides application logic. Django supplies the web framework, forms, authentication and administration. MySQL stores application data. HTML and CSS render and style the pages.

## Design

The browser sends requests to Django. Views process requests and use models to read or write MySQL records. Templates render the resulting pages.

## Database

| Model | Purpose |
|---|---|
| Category | Book categories |
| Book | Title, author, genre, category, price and stock |
| User | Django account information |
| Profile | Saved shipping address |
| CartItem | Customer, book and quantity |
| Order | Customer, address, payment choice, status and total |
| OrderItem | Book, quantity and price at purchase |
| Review | Customer rating and comment |
| WishlistItem | Saved book for a customer |

## Order workflow

The customer adds books to the cart and enters shipping information. The server checks current stock, calculates the order total, saves the order and reduces stock in a database transaction. Staff update the order status in the admin panel.

## Testing

Run the included tests and record the result. Complete the following table after manually checking the pages.

| Check | Expected result | Actual result |
|---|---|---|
| Catalog search | Matching books appear | [Fill after testing] |
| Cart update | Quantity and total change | [Fill after testing] |
| Checkout | Order saved and stock reduced | [Fill after testing] |
| Wishlist | Saved book appears | [Fill after testing] |
| Review | Rating and comment appear | [Fill after testing] |
| Order status | Updated status appears in history | [Fill after testing] |

## Screenshots

Insert your own screenshots of the catalog, cart, checkout, order history and admin inventory after running the project.

## Limitations

Payment selection is recorded for demonstration. Live payment processing and shipping integration are outside this project.

## Conclusion

The project connects a customer-facing bookstore with a database-backed inventory and order management workflow.

