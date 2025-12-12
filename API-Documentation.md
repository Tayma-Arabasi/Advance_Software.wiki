**## * 5. Medications & Equipment**
POST /medications
Description: Request urgent medication.

### Request Body:

* json
{
  "name": "Insulin",
  "quantity": 2,
  "urgency": "high"
}
* **## * 6. Mental Health**
POST /support-groups
Description: Create a support group (admin/moderator only).

### Request Body:
json
{
  "name": "Trauma Recovery Group",
  "moderatorId": 12
}

## *** 7. Notifications**
GET /notifications
Description: Get all notifications for the authenticated user.
* **## 8. Error Handling**
Standard Error Response:
json
{
  "error": "Invalid token",
  "status": 401
}
## *** 9. Testing & Documentation**
1. Swagger UI: Provides interactive API documentation.

2. Postman Collection: Includes all endpoints with sample requests/responses.

3. Testing: Unit tests for controllers, integration tests for routes.