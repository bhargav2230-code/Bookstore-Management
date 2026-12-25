# Bookstore Management System

The included project was tested against MySQL 8.4. All eight automated tests passed. See VERIFICATION.md for the checks and Bookstore-Project-Report.pdf for the project report.

Submission materials include SUBMISSION-KIT.txt, blog-content.txt, the demo video and browser screenshots using sample data. The video and source still need to be uploaded to the relevant services to obtain submission URLs.

A Django and MySQL bookstore application. Python handles the server and business logic. HTML and CSS provide the browser pages.

## Features

| Feature | Implementation |
|---|---|
| Book catalog | Title, author, category, genre, search and filters |
| Inventory | Stock quantities, low-stock labels and admin stock filter |
| Shopping cart | Add, update, remove and calculate totals |
| Checkout | Shipping address, payment choice and order summary |
| Accounts | Register, login, logout and edit profile |
| Orders | Order history, details and status tracking |
| Reviews | One editable rating and review per user per book |
| Wishlist | Save and remove books |
| Sales reporting | Staff view order totals and top books by date |

The Django admin manages categories, books, stock and order statuses. Stock is deducted when an order is placed. The checkout records cash on delivery or a manual bank-transfer choice. It does not process online payments.

## Setup on Windows

Install Python 3.12 and MySQL Server 8.0 or newer. MySQL Workbench is useful for creating the database. Open PowerShell in this project folder.

Create the environment and install dependencies:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

In MySQL Workbench, connect to your local server and run:

```sql
CREATE DATABASE bookstore CHARACTER SET utf8mb4;
```

Set the connection values in the same PowerShell window. Replace the example password with your local MySQL password and set the user to your MySQL account.

```powershell
$env:MYSQL_DATABASE = "bookstore"
$env:MYSQL_USER = "root"
$env:MYSQL_PASSWORD = "YOUR_LOCAL_MYSQL_PASSWORD"
$env:MYSQL_HOST = "127.0.0.1"
$env:MYSQL_PORT = "3306"
```

Apply the included migrations, add sample books and create an admin account:

```powershell
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py seed_books
.\.venv\Scripts\python.exe manage.py createsuperuser
.\.venv\Scripts\python.exe manage.py runserver
```

Open http://127.0.0.1:8000/ for the catalog and http://127.0.0.1:8000/admin/ for administration. The database environment variables must be set again in a new terminal. Stop the server with Ctrl+C.

## Try the application

1. Register a customer account and open a book.
2. Add a book to the wishlist and add books to the cart.
3. Update quantities and proceed to checkout.
4. Enter a shipping address and choose a payment method.
5. Open Orders to view the order details and status.
6. Sign in to the admin in another browser session and update the order status.
7. Return to the customer order page to see the new status.
8. Add a review and check the low-stock label on a book with five or fewer copies.

## Tests

Run the included tests against MySQL:

```powershell
.\.venv\Scripts\python.exe manage.py test store
```

Django creates a temporary test database. The MySQL account needs permission to create and remove that test database. For an optional quick test using an in-memory SQLite database instead, set BOOKSTORE_TEST_SQLITE to 1 before running tests and remove it afterward:

```powershell
$env:BOOKSTORE_TEST_SQLITE = "1"
.\.venv\Scripts\python.exe manage.py test store
Remove-Item Env:BOOKSTORE_TEST_SQLITE
```

The normal application uses MySQL. SQLite tests do not verify MySQL-specific behavior.

## Project structure

- config/ holds Django settings and root URLs.
- store/models.py defines database tables.
- store/views.py handles page requests.
- store/services.py handles cart changes and order placement.
- store/forms.py defines forms.
- store/admin.py configures inventory and order administration.
- store/migrations/ contains the initial database migration.
- store/management/commands/seed_books.py adds sample books.
- templates/ contains HTML pages.
- static/store.css contains the styling.
- store/tests.py contains automated tests.

This is a local internship demonstration. No live payment gateway, shipping carrier integration or email service is included. The development settings are intended for local use.

