# Apothecary Express — Project Handoff Notes

**Project stage:** Frontend integration and workflow refinement  
**Date:** 29 November 2026  
**Architecture:** Spring Boot microservices + Eureka + API Gateway + MySQL + Vite frontend

## 1. Project purpose

Apothecary Express is a medicine-store and order-management application. It supports customer purchasing, inventory and expiry management, order fulfilment, delivery receipt verification, reviews, and complaint handling. The frontend is intended to replace routine Postman interaction during demonstrations.

## 2. Current architecture

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service registry and discovery |
| API Gateway | 8080 | Single frontend API entry point and JWT gateway filtering |
| User Service | 8081 | Registration, login, password hashing, JWT issuance |
| Medicine Service | 8082 | Medicine catalogue, CRUD, stock and expiry checks |
| Order Service | 8083 | Checkout, order lifecycle, receipt upload, complaints, reviews, notifications |
| Frontend (Vite) | 5173 | Customer and administrator web interface |

Frontend requests use `http://localhost:8080`; browser code should not call individual microservices directly.

## 3. Databases and preservation

Existing MySQL databases:
- `apothecary_user_db`
- `apothecary_medicine_db`
- `apothecary_order_db`

Existing legacy tables include `users`, `medicines`, and `orders`. New workflow entities use separate `workflow_*` tables. Preserve existing databases and records. Do not use Hibernate `create` or `create-drop`; retain safe schema evolution (`update`) and back up databases before changing versions.

Database credentials are local/private configuration. Never commit `config/secrets.properties` or credentials to Git. Commit only `config/secrets.properties.example`.

## 4. User roles

- `USER`: browse medicines, maintain a local cart, checkout, view own orders, confirm receipt, upload a receipt photo, file complaints, and submit a review after an order is delivered.
- `ADMIN`: manage inventory, view all orders, approve and ship orders, inspect receipt photos, verify delivery, investigate complaints, and view reviews/notifications.

Role authorization must be enforced by backend services, not only by hiding frontend navigation. Public admin registration is a security-sensitive policy and must be explicitly controlled by the backend; a frontend role selector is not authorization.

## 5. Main customer workflow

1. Register and sign in.
2. Browse medicines; show stock and expiry dates.
3. Add several medicines to the cart and edit quantities/remove items.
4. Checkout with delivery address. Backend rechecks expiry and stock.
5. Track order status: `PLACED` → `APPROVED` → `SHIPPED`.
6. When the parcel arrives, click **Order received**, capture/select a photo, enter what was actually received, and submit.
7. Backend stores receipt details and compares received medicine IDs/quantities against order items.
8. Admin inspects evidence and records verification; status becomes `DELIVERED` or `DELIVERY_MISMATCH`.
9. Customer can submit a review for a delivered order and/or file a complaint against an order.
10. Customer can track complaint status and admin response.

## 6. Main administrator workflow

1. Sign in with an authorized ADMIN account.
2. View incoming orders and notifications.
3. Approve `PLACED` orders.
4. Mark `APPROVED` orders as `SHIPPED`.
5. Receive notification when a customer submits a receipt, complaint, or review.
6. Inspect receipt photograph and received-item details.
7. Approve or reject receipt verification with an explanatory note.
8. Investigate complaints and record status/response.
9. Manage medicine inventory and expiry dates.

## 7. Existing API surface (from current workflow backend source)

- `POST /workflow/checkout`
- `GET /workflow/orders/mine`
- `GET /workflow/orders`
- `PUT /workflow/orders/{id}/approve`
- `PUT /workflow/orders/{id}/ship`
- `POST /workflow/orders/{id}/receive` (multipart image + comment)
- `PUT /workflow/orders/{id}/verify`
- `GET /workflow/orders/{id}/photo`
- `POST /workflow/orders/{id}/complaints`
- `GET /workflow/complaints/mine`
- `GET /workflow/complaints`
- `PUT /workflow/complaints/{id}/resolve`
- `POST /workflow/orders/{id}/reviews`
- `GET /workflow/reviews`
- `GET /workflow/notifications`

Medicine API is under `/medicines`; authentication under `/auth`.

## 8. Frontend project

The current frontend is a Vite application with vanilla JavaScript:
- `src/main.js`: routing, API client, role dashboards, forms and workflow actions.
- `src/style.css`: responsive visual system, cards, sidebar, tables, modal and toast styles.
- `index.html`, `package.json`.

Run locally:
```bash
npm install
npm run dev
```
Default local URL: `http://localhost:5173`.

## 9. Git setup and safe commits

Suggested repository structure:
```text
ApothecaryExpress/
  api-gateway/
  eureka-server/
  user-service/
  medicine-service/
  order-service/
  config/secrets.properties.example
  ApothecaryExpress-Frontend/
  README.md
  DATABASE_MIGRATION.md
  ACCEPTANCE_TESTS.md
  .gitignore
```

Before committing:
- Ensure `config/secrets.properties` is ignored.
- Ensure `target/`, `node_modules/`, `.env`, uploaded receipt files and IDE metadata are ignored.
- Commit the notes and source code, never real DB passwords, JWT secrets, admin credentials, or customer receipt photos.

Suggested initial Git commands:
```bash
git init
git add .
git status   # inspect staged files and confirm no secrets/uploads
 git commit -m "Add Apothecary Express microservices and frontend baseline"
```

## 10. Verification status and known limitations

The prior handoff ZIPs were checked for basic archive integrity and source/configuration structure, but the complete project has not been proven by an end-to-end run against the user's local MySQL databases. A screenshot of Eureka previously showed API Gateway, Medicine, Order and User services registered as UP; this proves registration at that moment, not all business flows.

The receipt workflow has now been extended in the working tree: the customer submits a photograph, comment, and structured `receivedItems` JSON; the backend persists the JSON and a `receiptMatches` result after comparing medicine IDs and quantities with the order lines. The admin verification view displays the reported items and the automatic comparison. The backend blocks an approval if the reported receipt does not match; the admin must reject it with a note. A rejected mismatch can be resubmitted by the customer. The customer complaint page now has a prominent **File a complaint** action and order selector, in addition to per-order complaint actions. The administrator complaint queue continues to show status and response.

These source changes have passed JavaScript syntax checking and static XML/YAML/archive checks, but the Java build and live MySQL/API integration still require execution in the user's environment.

Required acceptance tests before calling the workflow complete:
- Customer can only read their own orders/complaints.
- Admin-only actions reject USER tokens.
- Checkout rejects expired/out-of-stock items and reserves stock.
- Receipt upload accepts valid image files only and enforces size limits.
- Received items and quantities are compared with ordered items.
- Admin can retrieve receipt image and review structured receipt details.
- Complaints persist, notify admins, and expose admin response/status to the customer.
- Reviews are limited to eligible orders and notify admins.
- All services compile and start with the user's actual MySQL setup.

## 11. Next implementation focus

Prioritize two complete customer-facing sections:
1. **Order receiving:** prominent awaiting-receipt panel, camera/file upload, structured received-item quantities, delivery notes, submission state, and admin comparison view.
2. **Complaints/support:** dedicated file-complaint action from Support and Orders, order selector, complaint category, description, optional evidence, clear submission confirmation, customer status/response tracking, and admin resolution.

Keep the existing five-service architecture and preserve all current data. Do not replace functioning areas just to redesign them.
