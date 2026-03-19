# Cafe & WiFi API

A RESTful API built with Flask that lets you discover and manage cafes with amenities like WiFi, power sockets, and more.

## Features

- Get a random cafe or list all cafes
- Search cafes by location
- Add new cafes
- Update a cafe's coffee price
- Delete a cafe (protected by API key)

## Tech Stack

- Python / Flask
- SQLAlchemy + SQLite
- python-dotenv

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/cafe-wifi-api.git
cd cafe-wifi-api
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

```bash
cp .env.example .env
```

Edit `.env` and set your own `API_KEY`.

### 4. Run the app

```bash
python main.py
```

The API will be available at `http://127.0.0.1:5000`.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Home page |
| GET | `/random` | Get a random cafe |
| GET | `/all` | Get all cafes |
| GET | `/search?loc=<location>` | Search cafes by location |
| POST | `/add` | Add a new cafe |
| PATCH | `/update-price/<cafe_id>?new_price=<price>` | Update coffee price |
| DELETE | `/report-closed/<cafe_id>?api-key=<key>` | Delete a cafe |

### Example: Add a Cafe (POST `/add`)

Send as `form-data`:

| Field | Type | Required |
|-------|------|----------|
| name | string | yes |
| map_url | string | yes |
| img_url | string | yes |
| location | string | yes |
| seats | string | yes |
| has_toilet | int (0 or 1) | yes |
| has_wifi | int (0 or 1) | yes |
| has_sockets | int (0 or 1) | yes |
| can_take_calls | int (0 or 1) | yes |
| coffee_price | string | no |

### Example Response

```json
{
  "cafe": {
    "id": 1,
    "name": "Pret A Manger",
    "location": "London",
    "seats": "20-30",
    "has_wifi": true,
    "has_sockets": true,
    "has_toilet": true,
    "can_take_calls": false,
    "coffee_price": "£2.50",
    "map_url": "https://...",
    "img_url": "https://..."
  }
}
```

---

