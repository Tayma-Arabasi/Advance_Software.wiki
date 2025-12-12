**## * 1. Authentication**
POST /auth/register
### Request Body:

json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePass123",
  "role": "patient"
}
### Response:

json
{
  "message": "User registered successfully",
  "userId": 101
}

* **## 2. Users**
GET /users/me

Description: Get profile of the authenticated user.

Authorization: Bearer token required.

### Response:

json
{
  "id": 101,
  "name": "John Doe",
  "role": "patient",
  "email": "john@example.com"
}

* **## 3. Appointments**
POST /appointments
Description: Book an appointment with a doctor.

### Request Body:

json
{
  "doctorId": 5,
  "date": "2025-12-20T14:00:00Z"
}
### Response:

json
{
  "message": "Appointment booked successfully",
  "appointmentId": 2001
}

*** ## 4. Donations**
POST /donations
Description: Create a donation for a patient.

### Request Body:
json
{
  "patientId": 101,
  "amount": 500,
  "currency": "USD"
}
### Response:
json
{
  "message": "Donation recorded",
  "donationId": 3001
}