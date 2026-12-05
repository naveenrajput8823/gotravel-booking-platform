# GoTravel — All-in-One Travel Booking Portal

A responsive, front-end travel booking platform where users can search and book **flights, hotels, buses and holiday packages** from a single interface. Built with vanilla HTML, CSS and JavaScript — no frameworks, no build step.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

## Features

- **Multi-module search** — flights, hotels, buses and holiday packages in tabbed search panels
- **Filtering & sorting** — by price, airline, stops, departure time and more
- **User authentication** — register / login with form validation (demo, client-side)
- **Booking flow** — passenger details, promo codes, booking confirmation
- **Manage bookings** — view, edit travel date, and cancel bookings
- **Wallet system** — balance, transaction history, automatic fee/refund handling
- **INR pricing** with Indian number formatting
- **Responsive design** — desktop, tablet and mobile
- **Offline-friendly data layer** — JSON datasets with built-in fallback data

## Tech Stack

| Layer      | Technology                              |
| ---------- | --------------------------------------- |
| Markup     | Semantic HTML5 (ARIA roles for tabs)    |
| Styling    | CSS3 (custom styles + responsive sheet) |
| Logic      | Vanilla JavaScript (ES6+)               |
| Data       | Static JSON files + `localStorage`      |
| Deployment | GitHub Pages via GitHub Actions         |

## Project Structure

```
GoTravel/
├── index.html            # Single-page entry point
├── css/
│   ├── style.css         # Main styles
│   └── responsive.css    # Media queries
├── js/
│   ├── data.js           # Data service + fallback datasets
│   ├── storage.js        # localStorage wrapper (users, bookings, wallet)
│   ├── date-utils.js     # Date helpers
│   ├── auth.js           # Login / registration
│   ├── flight.js         # Flight search & filters
│   ├── hotel.js          # Hotel search & filters
│   ├── bus-package.js    # Bus & package modules
│   ├── booking.js        # Booking, promo, edit/cancel
│   └── app.js            # App bootstrap
├── data/                 # flights / hotels / buses / packages JSON
└── .github/workflows/    # CI/CD (GitHub Pages)
```

## Getting Started

The app loads JSON with `fetch`, so serve it over HTTP instead of opening the file directly.

```bash
git clone https://github.com/naveenrajput8823/gotravel-booking-platform.git
cd gotravel-booking-platform

# Option 1: Python
python3 -m http.server 8000

# Option 2: Node
npx serve .
```

Open `http://localhost:8000`.

### Demo account

| Email              | Password      |
| ------------------ | ------------- |
| `alex@example.com` | `Password123` |

> **Note:** This is a front-end demo. Authentication and payments are simulated in the browser and are **not secure** — do not use real credentials or payment data.

## Deployment

Pushing to `main` automatically deploys to GitHub Pages through `.github/workflows/deploy.yml`.
Enable it once under **Settings → Pages → Source → GitHub Actions**.

## Roadmap

- [ ] Backend API (Node.js / Express) with real authentication
- [ ] Database integration (MongoDB / PostgreSQL)
- [ ] Payment gateway integration
- [ ] Unit tests and linting (ESLint + Prettier)
- [ ] Multi-city flight search and seat selection

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
