# Apothecary Express — Project Progress Notes

**Progress snapshot:** 29 November 2026  
**Purpose:** Git-ready handoff documenting architecture, current workflows, progress and verification still required.

## 1. Project overview

Apothecary Express is a Spring Boot microservices pharmacy management and medicine-ordering application. It supports separate customer and administrator workflows, medicine inventory and expiry tracking, order processing, delivery receipt verification, reviews and complaints. The lightweight frontend is intended to replace routine Postman testing.

## 2. Technology stack

- Java 21
- Spring Boot 3.5.x
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Spring Security and JWT
- Spring Data JPA / Hibernate
- MySQL
- Maven
- HTML, CSS, JavaScript and Vite frontend
- Eclipse IDE

## 3. Microservice architecture

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service registration and discovery |
| API Gateway | 8080 | Single entry point and routing |
| User Service | 8081 | Registration, login, user data and JWT |
| Medicine Service | 8082 | Medicine catalogue, inventory, prices and expiry |
| Order Service | 8083 | Orders, receipt verification, reviews and complaints |

Frontend API base: `http://localhost:8080`.

### Startup order

1. Eureka Server
2. User Service
3. Medicine Service
4. Order Service
5. API Gateway
6. Frontend (`npm run dev`)

Eureka previously showed API Gateway, Medicine Service, Order Service and User Service registered as UP. This confirms registration at that point, not that every endpoint or workflow works correctly.

## 4. Database configuration and preservation

Existing MySQL databases:

- `apothecary_user_db`
- `apothecary_medicine_db`
- `apothecary_order_db`

Known tables:

- User Service: `users`
- Medicine Service: `medicines`
- Order Service: `orders`

The medicine table includes `expiry_date`. The orders table stores user ID, medicine ID, quantity, status, order date and total price.

**Data-preservation rules**
- Back up all three databases before using an updated backend.
- Keep Hibernate schema management at `ddl-auto: update`.
- Never use `create` or `create-drop` against existing databases.
- Do not drop or recreate existing databases or tables.
- Keep local credentials out of public Git. Use an ignored local secrets file or environment variables; commit only a safe example configuration.
- Never commit database passwords, JWT signing secrets or administrator provisioning secrets.

## 5. Roles and responsibilities

### Customer (`USER`)
- Register and log in.
- Browse/search medicines and view price, stock and expiry.
- Add multiple medicines to a cart, edit quantities and remove items.
- Checkout and create orders.
- Track personal orders.
- Confirm receipt and upload a photograph.
- Submit a review.
- File and track complaints.

### Administrator (`ADMIN`)
- Log in to a separate administrator dashboard.
- Manage medicines and inventory.
- Monitor expired and soon-to-expire medicines.
- View, approve and ship orders.
- Inspect receipt photographs and submitted receipt details.
- Approve/reject receipt verification with an explanation.
- Review customer feedback.
- Investigate and resolve complaints.
- Receive operational notifications.

**Security requirement:** A public registration form must not allow arbitrary users to grant themselves ADMIN privileges. Administrator provisioning must be controlled by a trusted setup process or an existing administrator. A frontend role selector is not an authorization mechanism.

## 6. Core business rules

### Inventory and stock
- Medicine stock is persisted by Medicine Service in MySQL.
- Successful checkout must reserve/decrease stock through the backend.
- Frontend refresh/polling should fetch current inventory; it does not itself prove database persistence.
- Stock reservation must reject insufficient stock and prevent overselling.
- Multi-item checkout must compensate safely if a later item fails, or use a reliable distributed transaction/outbox/saga design.

### Expiry-date handling
- Expiry dates are stored in `apothecary_medicine_db.medicines.expiry_date`.
- The backend must validate expiry during order/stock reservation, not only in the frontend.
- Expired medicines must not be ordered.
- Expired medicines should be marked unavailable in the customer catalogue while retained for inventory history.
- The current workflow discussion used a 90-day soon-to-expire threshold.
- Test date boundaries, especially medicines expiring today.

Useful database inspection query:

```sql
USE apothecary_medicine_db;

SELECT
    id, name, stock, expiry_date,
    CASE
        WHEN expiry_date < CURDATE() THEN 'EXPIRED'
        WHEN expiry_date <= DATE_ADD(CURDATE(), INTERVAL 90 DAY)
            THEN 'EXPIRING SOON'
        ELSE 'AVAILABLE'
    END AS expiry_status
FROM medicines;
```

This query reports expiry status; it does not prove the backend enforces the same rule. Confirm the date-boundary rule in the actual service code and tests.

### Order receiving and verification
Intended flow:
1. Admin marks an order as shipped.
2. Customer sees an order awaiting receipt confirmation.
3. Customer confirms arrival.
4. Customer uploads a photograph.
5. Customer submits received medicine IDs, quantities and comments.
6. Backend compares received details with the original order.
7. Admin inspects evidence and records approval/rejection.
8. A mismatch remains visible with an explanation.
9. Customer may resubmit if the workflow permits.

Photographs must be stored persistently by the backend or durable object storage, not only in browser memory. Validate file type, size and authorization.

### Reviews and complaints
Reviews should be linked to the customer and order and persist in MySQL. Support rating and written positive/negative feedback.

Complaints should be linked to a customer and order and support:
- Missing medicine
- Wrong medicine
- Incorrect quantity
- Damaged package
- Other

Persist description, evidence, status, administrator response, timestamps and resolution history. New reviews and complaints should create persistent notifications visible to all authorized administrators.

Customers must only access their own orders, reviews and complaints.

## 7. Frontend progress

The frontend is a lightweight Vite application intended to replace routine Postman usage. Iterations have included:
- Separate customer and administrator views.
- Medicine catalogue and inventory displays.
- Shopping cart and checkout.
- Order history and tracking.
- Live stock refresh/polling.
- Expiry status display.
- Complaint and receipt sections.
- Receipt photograph input.
- Reviews and administrator notifications.
- Sliding navigation and responsive styling.

Latest packages discussed:
- `ApothecaryExpress_Frontend_ReceiptComplaint_Enhanced.zip`
- `ApothecaryExpress_Backend_ReceiptComplaint_Enhanced.zip`

These names identify the versions discussed; they are not proof every workflow passed runtime tests. Treat the actual extracted source and Git history as authoritative.

From the frontend directory:

```bash
npm install
npm run dev
```

Open the Vite URL shown in the terminal (commonly `http://localhost:5173`). Keep backend services running. The frontend should call the API Gateway rather than individual services.

## 8. Verification status

Checks reported during earlier iterations:
- Maven POM XML parsing passed.
- Application YAML parsing passed.
- Frontend JavaScript syntax checks passed.
- ZIP integrity checks passed.
- Eureka previously showed all four application services registered as UP.

Not conclusively verified end-to-end:
- Complete Maven build of all five services.
- Runtime integration with local MySQL.
- Missing/invalid/expired JWT rejection.
- Role-based authorization for every protected endpoint.
- Frontend checkout decrementing the database stock.
- Backend rejection of expired medicines.
- Multi-item checkout compensation after partial failure.
- Receipt image persistence after service restart.
- Receipt comparison and administrator decision workflow.
- Review/complaint persistence and notification visibility to all admins.
- Complete customer-to-admin browser journey.

Do not mark these as passed until executed and recorded.

## 9. Acceptance-test checklist

### Authentication and authorization
- [ ] Customer can register and log in.
- [ ] ADMIN account is provisioned securely.
- [ ] Missing, invalid and expired JWTs are rejected.
- [ ] USER cannot call ADMIN-only endpoints.
- [ ] Customer cannot read another customer's orders or complaints.

### Medicines and expiry
- [ ] Admin creates and edits a medicine.
- [ ] Changes persist after browser refresh and service restart.
- [ ] Expiry date is stored and displayed correctly.
- [ ] Expired medicine is unavailable for checkout.
- [ ] Soon-to-expire medicine is flagged.
- [ ] Stock cannot become negative.

### Cart and checkout
- [ ] Customer adds multiple medicines.
- [ ] Customer edits quantities and removes items.
- [ ] Checkout calculates the correct total.
- [ ] Backend rechecks stock and expiry at checkout.
- [ ] Successful checkout updates MySQL stock.
- [ ] Failed checkout does not leave stock incorrectly reduced.

### Delivery receipt
- [ ] Shipped order appears in customer's awaiting-receipt list.
- [ ] Customer confirms receipt and uploads a photograph.
- [ ] Photograph remains available after reload/service restart.
- [ ] Backend compares received medicine IDs and quantities.
- [ ] Admin inspects evidence and approves/rejects with a reason.
- [ ] Customer sees the decision and can follow the permitted resubmission path.

### Reviews and complaints
- [ ] Customer submits a review for an eligible order.
- [ ] Review persists and is visible to administrators.
- [ ] Customer files a complaint against an order.
- [ ] Complaint persists and appears in the admin queue.
- [ ] Admin responds and resolves/rejects the complaint.
- [ ] Customer sees complaint status and response.
- [ ] Notifications persist and are visible to authorized administrators.

## 10. Git guidance

Do not commit local secrets, database dumps, customer photographs, build output or `node_modules`.

Suggested `.gitignore` additions:

```gitignore
**/target/
**/node_modules/
**/dist/
**/secrets.properties
.env
.env.*
!.env.example
**/uploads/
*.log
.DS_Store
.classpath
.project
.settings/
```

Check that ignore rules do not exclude source files or safe example configuration.

Suggested commit message:

```text
docs: document Apothecary Express architecture and workflow progress
```

## 11. Immediate next priorities

1. Verify all five backend projects build cleanly in Eclipse/Maven.
2. Verify that a frontend order changes `apothecary_medicine_db.medicines.stock`.
3. Verify expiry enforcement through the backend API.
4. Test receipt-photo submission and administrator decision workflow.
5. Test complaint filing, administrator response and persistent notifications.
6. Run the full customer-to-admin acceptance journey before calling the project complete.

**Project status:** The microservice foundation and frontend workflow have been developed across multiple iterations. The next milestone is reliable end-to-end verification of inventory persistence, expiry enforcement, delivery receipt verification, reviews and complaints.
