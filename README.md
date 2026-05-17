<<<<<<< HEAD
# AI Trip Planner & Hotel Booking

A Django-based web application that helps users plan personalized trips using AI (Groq LLM) and book hotels with Razorpay payment integration.

---

## Features

- **AI Trip Planner** — Generates day-by-day itineraries using the Groq API (Meta LLaMA model)
- **Hotel Booking** — Browse hotels near tourist places and book with Razorpay
- **Interactive Maps** — Folium-powered maps for places, hotels, and transportation
- **User Accounts** — Registration, login, profile, and travel history
- **Weather Page** — Check weather for destinations
- **Saved Trips** — Authenticated users can save and view their AI-generated trips
- **Feedback System** — Users can submit feedback with photos

---

## Tech Stack

| Layer        | Technology                          |
|--------------|-------------------------------------|
| Backend      | Django 5.2                          |
| AI           | Groq API (Meta LLaMA 4 Scout)       |
| Payments     | Razorpay                            |
| Maps         | Folium                              |
| Database     | SQLite (dev) / PostgreSQL (prod)    |
| Frontend     | HTML, CSS, Bootstrap, JavaScript    |

---

## Project Structure

```
AI-trip-Planner-and-Hotel-booking/
├── TravelandHotelBooking/       # Django project settings & URLs
│   ├── settings.py              # Main config (API keys, DB, etc.)
│   ├── urls.py
│   └── wsgi.py
├── hotels/                      # Core app
│   ├── gemini_ai.py             # Groq AI trip generation logic
│   ├── models.py                # Place, Hotel, SavedTrip models
│   ├── views.py                 # All view logic
│   └── urls.py
├── accounts/                    # User auth app
│   ├── models.py                # UserProfile model
│   ├── views.py
│   └── forms.py
├── templates/                   # HTML templates
├── static/                      # CSS, JS, fonts
├── media/                       # Uploaded images
├── requirements.txt
└── manage.py
```

---

## Installation Guide

### Prerequisites

- Python 3.10+
- pip
- Git

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/AI-trip-Planner-and-Hotel-booking.git
cd AI-trip-Planner-and-Hotel-booking
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # On macOS/Linux
venv\Scripts\activate           # On Windows
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Configure API Keys

Open `TravelandHotelBooking/settings.py` and update the following:

```python
# Groq AI Configuration
GROQ_API_KEY = "your_groq_api_key_here"
GROQ_MODEL_NAME = "meta-llama/llama-4-scout-17b-16e-instruct"
GROQ_API_URL = "https://api.groq.com/openai/v1/chat/completions"

# Razorpay Payment Gateway
RAZORPAY_KEY_ID = "your_razorpay_key_id"
RAZORPAY_KEY_SECRET = "your_razorpay_key_secret"

# Email (for contact/notifications)
EMAIL_HOST_USER = "your_email@gmail.com"
EMAIL_HOST_PASSWORD = "your_app_password"
```

### Step 5 — Apply Database Migrations

```bash
python manage.py migrate
```

### Step 6 — Create a Superuser (Admin)

```bash
python manage.py createsuperuser
```

### Step 7 — Run the Development Server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` in your browser.

---

## How to Change the Groq API Key and Model

1. Open `TravelandHotelBooking/settings.py`
2. Find the Groq configuration block:

```python
# Groq API Configuration
GROQ_API_KEY = "gsk_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
GROQ_MODEL_NAME = "meta-llama/llama-4-scout-17b-16e-instruct"
GROQ_API_URL = "https://api.groq.com/openai/v1/chat/completions"
```

3. Replace `GROQ_API_KEY` with your new key from [https://console.groq.com](https://console.groq.com)
4. Replace `GROQ_MODEL_NAME` with the desired model ID (see available models below)
5. Save the file and restart the server

### Available Groq Models (as of 2026)

| Model ID                                       | Description               |
|------------------------------------------------|---------------------------|
| `meta-llama/llama-4-scout-17b-16e-instruct`    | LLaMA 4 Scout (default)   |
| `llama3-8b-8192`                               | LLaMA 3 8B                |
| `llama3-70b-8192`                              | LLaMA 3 70B               |
| `mixtral-8x7b-32768`                           | Mixtral 8x7B              |

Get your API key at: [https://console.groq.com/keys](https://console.groq.com/keys)

---

## How to Change the Razorpay API Keys

1. Open `TravelandHotelBooking/settings.py`
2. Update:

```python
RAZORPAY_KEY_ID = "rzp_test_your_key_id"
RAZORPAY_KEY_SECRET = "your_key_secret"
```

Get keys from: [https://dashboard.razorpay.com](https://dashboard.razorpay.com)

---

## Admin Panel

Access the Django admin at `http://127.0.0.1:8000/admin/` to:
- Add / edit Places and Hotels
- Manage user accounts
- View bookings and saved trips
- Moderate feedback

---

## Environment Variables (Recommended for Production)

Instead of hardcoding keys in `settings.py`, use environment variables:

```bash
export GROQ_API_KEY="your_key_here"
export RAZORPAY_KEY_ID="your_key_here"
export RAZORPAY_KEY_SECRET="your_secret_here"
```

Then in `settings.py`:

```python
import os
GROQ_API_KEY = os.environ.get("GROQ_API_KEY", "fallback_key")
```

---

## Common Issues

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` from Groq API | Invalid or expired API key | Update `GROQ_API_KEY` in settings.py |
| `ModuleNotFoundError` | Missing packages | Run `pip install -r requirements.txt` |
| `Razorpay order creation failed` | Wrong Razorpay keys | Update Razorpay credentials in settings.py |
| Static files not loading | `STATICFILES_DIRS` misconfigured | Run `python manage.py collectstatic` |

---

## License

This project is for educational purposes.
=======
# AI-trip-planner
AI-powered Trip Planner &amp; Hotel Booking System using Google Gemini API, Django, Python, HTML, CSS, JavaScript, and Bootstrap.
>>>>>>> 47452662831c595fb90b964c69e300617fbbd391
