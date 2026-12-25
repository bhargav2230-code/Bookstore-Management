# Verification results

The project was verified with Python 3.12, Django 5.2 and MySQL 8.4.

## Completed

- Applied all database migrations to MySQL.
- Loaded the sample book catalog.
- Ran the Django system check with no issues.
- Ran the eight automated tests against MySQL. All eight passed.
- Started the development server and confirmed the catalog route returned HTTP 200.
- Checked that the included migration matches the current models.

## Automated test coverage

1. Catalog search and category filtering
2. Login required for cart access
3. Order total, saved price and stock deduction
4. Insufficient stock prevents order creation
5. Wishlist and review creation
6. Registration and checkout page flow
7. Order details restricted to the owning customer
8. Staff sales report

The screenshots folder contains browser captures from the local application using sample data.

The tests use a temporary database. The application does not process live payments.
