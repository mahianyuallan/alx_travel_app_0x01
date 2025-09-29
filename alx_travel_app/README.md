# alx_travel_app_0x01

## API Endpoints for Listings and Bookings

This project provides REST API endpoints for managing travel listings and bookings.

### Endpoints

- **Listings**
  - `GET /api/listings/` → Retrieve all listings
  - `POST /api/listings/` → Create a new listing
  - `GET /api/listings/{id}/` → Retrieve a single listing
  - `PUT /api/listings/{id}/` → Update a listing
  - `DELETE /api/listings/{id}/` → Delete a listing

- **Bookings**
  - `GET /api/bookings/` → Retrieve all bookings
  - `POST /api/bookings/` → Create a new booking
  - `GET /api/bookings/{id}/` → Retrieve a single booking
  - `PUT /api/bookings/{id}/` → Update a booking
  - `DELETE /api/bookings/{id}/` → Delete a booking

### Swagger Documentation

Swagger/OpenAPI docs are available at:

- `/swagger/` (UI)
- `/redoc/` (alternative UI)

### Testing

Use Postman, Curl, or httpie to test endpoints.  
Example:

```bash
# Get all listings
curl http://127.0.0.1:8000/api/listings/

# Create a booking
curl -X POST http://127.0.0.1:8000/api/bookings/ \
  -H "Content-Type: application/json" \
  -d '{"listing": 1, "user": 1, "date": "2025-10-01"}'
