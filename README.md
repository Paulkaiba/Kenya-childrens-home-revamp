# Kenya Children’s Homes: Kelvin Loaf Bakery

An online ordering system for **Kelvin Loaf Bakery**, an income-generating project of [Kenya Children’s Homes (KCH)](https://kch.co.ke). Customers browse the menu, create an account and place orders online. The bakery team runs orders, production, scheduling and reports from a staff app.

**Status: complete.** The customer app, staff app, PHP API, PostgreSQL database and email are all working. We tested the prototype with users before deployment, and they found the interface easy to understand and use. **Next:** deploy the system with the stakeholder (KCH), then run user testing again once it is live.

<!-- Add screenshots here -->
![Bakery Landing page](assets/site/portfolio-01.jpg)
Landing page: one clear action, “Order Online”.

![Customer's menu page](assets/site/portfolio-05.jpg)
Menu with filters and honest “From Ksh” prices.

![Product page](assets/site/portfolio-06.jpg)
Ingredients and allergens appear before the customer orders.

![Staff Dashboard](assets/site/portfolio-01.jpg)
Staff dashboard. Each role sees only what it needs.

## What’s inside

| Part | Path | Purpose |
|---|---|---|
| Landing page | `Landing/` | Introduces the bakery, its products and contact details |
| Customer app | `Bakery/` | Menu, accounts, ordering and order history |
| Staff app | `Staff/` | Day-to-day running of the bakery, with role-based access |
| API | `PHP/` | PHP endpoints used by both apps |
| Database | `schema.sql`, `migrations/` | PostgreSQL schema and changes |

## Features

**Customers**
- Menu of breads, cakes and pastries with sizes, flavours, ingredients and allergens
- Custom cake ordering, with pickup or delivery
- Accounts: register, verify your email, log in and reset your password
- Order history, serial numbers and a request-to-cancel option
- Emails for order confirmation with an invoice, order ready, and a feedback request

**Bakery rules (stored in the database)**
- Minimum notice time per product, depending on quantity
- Opening days, closed weekdays and closed dates
- Daily order capacity

**Staff**
- Three roles: manager, supervisor and baker
- Order queue, status updates and cancellations
- Menu management, including sold-out and hidden items
- Scheduling rules and staff accounts
- Reports

## Tech stack

- **Front end:** HTML, CSS and vanilla JavaScript (ES modules)
- **Back end:** PHP
- **Database:** PostgreSQL
- **Email and PDFs:** PHPMailer and Dompdf, installed with Composer
- **Tests:** Node.js built-in test runner

## Getting started

**Requirements:** PHP 8, PostgreSQL, Composer and Node.js 18+ (for tests).

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/Paulkaiba/Kenya-childrens-home-revamp.git
   cd Kenya-childrens-home-revamp
   composer install
   ```
2. Create a PostgreSQL database named `kch_bakery`, then load `schema.sql` and the files in `migrations/`.
3. Create `PHP/config/database.php` with your own database host, port, name, user and password. **Never commit this file.**
4. Add your own SMTP details for email in the mail configuration. **Never commit passwords or app passwords.**
5. From the project root, start the server:
   ```bash
   php -S localhost:8000
   ```
6. Open:
   - Landing page: `http://localhost:8000/Landing/`
   - Customer app: `http://localhost:8000/Bakery/index.html`
   - Staff app: `http://localhost:8000/Staff/`

The schema seeds three demo staff accounts: `amina` (manager), `supervisor` and `peter` (baker).

## Tests

```bash
npm test
```

## Why there is no public demo

The system sends data between the front end and a PHP and PostgreSQL back end, so it needs paid hosting. It will be deployed with the stakeholder.

## Team

- **Paul Kaiba**: first wireframes and visual design, staff accounts, scheduling rules, product catalogue and the database connection · [@Paulkaiba](https://github.com/Paulkaiba)
- **Nyaga Gacheru**: CSS styling and shared development · [@NyagaGacheru](https://github.com/NyagaGacheru)
- **Emma Karanja**: Did usertesting and documentation of the whole project · [@emmakaranja757](https://github.com/emmakaranja757)
- **Sabian Hassan**: Did collection of information in multiple ways and documentation of the whole project · [@sabianhassan](https://github.com/sabianhassan)
## License

[MIT](LICENSE)