# Study and submission guide

## Six-day project plan

| Day | Focus |
|---|---|
| 1 | Understand requirements and plan the database |
| 2 | Build catalog models and templates |
| 3 | Add accounts, profiles and inventory administration |
| 4 | Build cart and checkout |
| 5 | Add orders, reviews and wishlist |
| 6 | Test, capture screenshots and prepare the report |

Use these as milestones and record your actual work dates.

## Read the source

1. Read store/models.py to understand the tables.
2. Read store/urls.py and store/views.py to follow a page request.
3. Read store/services.py to understand cart updates and checkout.
4. Open templates/store/ to see how data appears on each page.
5. Read store/tests.py to see expected behavior.

## Viva questions

**What is Django?** A Python web framework with models, views, templates and built-in account tools.

**What is a foreign key?** A field that links one database record to another, such as a book to its category.

**How is stock updated?** The checkout service checks available quantities and reduces stock when saving an order.

**Why use a transaction?** It keeps the order and stock changes together if an operation fails.

**How are totals calculated?** Each book price is multiplied by its quantity and the subtotals are added.

**What is the difference between a cart and wishlist?** A cart holds quantities for checkout. A wishlist saves books for later.

**How is order status updated?** Staff edit the status in Django admin and customers see it in their order details.

## Thirty-day internship outline

| Days | Project |
|---|---|
| 1–6 | Bookstore Management |
| 7–12 | Project 2 |
| 13–18 | Project 3 |
| 19–24 | Project 4 |
| 25–30 | Project 5 |

