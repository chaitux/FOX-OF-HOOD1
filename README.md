# FOX-OF-HOOD

A Flask web app that simulates options trading. Users register, fund a virtual
wallet, look up option contracts for a ticker, and buy or sell them against
their wallet balance. Market data comes from the Alpha Vantage API.

## Features

- Registration with a server-generated CAPTCHA and a welcome email
- Passwords stored as salted hashes (Werkzeug)
- Login, logout, profile page, and password reset by email (sends a new
  temporary password)
- Virtual wallet: add funds, balance checked on every buy
- Options lookup by ticker (Alpha Vantage `HISTORICAL_OPTIONS`)
- Buy at the ask and sell at the bid from market data; sells close the oldest
  open buys first
- Transaction history per user
- Market report: top gainers, top losers, most actively traded
- Admin dashboard to list and delete users (and their wallet and trades)

## Tech stack

Python, Flask, SQLite, Flask-Mail, Alpha Vantage API.

## Project layout

| File | Purpose |
|------|---------|
| `application.py` | Flask routes: auth, wallet, trading, reports, admin |
| `database.py` | SQLite connection and table creation (`users`, `transactions`, `wallet`) |
| `requirements.txt` | Python dependencies |

## Setup

```bash
git clone https://github.com/chaitux/FOX-OF-HOOD1.git
cd FOX-OF-HOOD1
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Set these environment variables (email features need a Gmail app password):

```bash
export SECRET_KEY='any-long-random-string'
export MAIL_USERNAME='you@gmail.com'
export MAIL_PASSWORD='your-gmail-app-password'
export ADMIN_EMAIL='admin@example.com'
export ADMIN_PASSWORD='choose-an-admin-password'
export ALPHAVANTAGE_API_KEY='your-alpha-vantage-key'
```

The admin pages stay locked if `ADMIN_EMAIL` and `ADMIN_PASSWORD` are not set.

Run it:

```bash
python application.py
```

The app creates `database.db` on first start and serves on http://127.0.0.1:5000.

## Notes

- Without `ALPHAVANTAGE_API_KEY` the app uses the `demo` key, which only returns
  sample data for IBM. Get a free key at alphavantage.co.
- The HTML templates (`templates/*.html`) are not in this repository yet.
