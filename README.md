# Order-Management-API-Database-Validation-Data-Integrity-Testing
This project focuses on validating the accuracy and integrity of backend database records using SQL along with API response comparison. The goal is to ensure that data served to the application/UI is consistent with values stored in the database, a critical requirement in financial, e-commerce, and product-based systems.

**Project Objectives**
| Goal                             | Description                                                           |
| -------------------------------- | --------------------------------------------------------------------- |
| ✔ Verify Functional Responses    | Validate CRUD API responses — product creation, update, fetch, delete |
| ✔ Ensure Data Integrity          | Cross-check API response values with database entries                 |
| ✔ Identify Sync Mismatches       | Track failures where API output ≠ DB data                             |
| ✔ Automate & Standardize Testing | Use Postman scripts for assertion-based validation                    |

**🔧 Tools & Technologies**
| Category        | Tools                                                     |
| --------------- | --------------------------------------------------------- |
| API Testing     | **Postman (Primary), REST Client, Swagger Documentation** |
| Database        | **MySQL / PostgreSQL / MSSQL** (any one)                  |
| Scripting       | JavaScript (used inside Postman tests)                    |
| Version Control | GitHub (for repository & documentation)                   |

🔐 What This Project Covers
1. CRUD API Validation
-> Create Order (POST)
->Get Order Details (GET)
->Update Order (PUT/PATCH)
->Delete Order (DELETE)

2. Database Level Verification

->Query orders table
->Extract values such as orderId, price, status, quantity
->Compare with API response fields
