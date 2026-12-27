# EventHub — Events, Demo UPI Payments & Verified QR Passes

A neo-brutalist, multi-language event management web application with separate **Paid** and **Free** event sections, simulated online UPI QR checkout, and printable verified QR entry passes.

## Features
- **Welcome Screen → Home Dashboard:** Clean landing screen with one-click launch into the main app.
- **4-Language Support (with RTL):** Switch seamlessly between **English**, **हिन्दी**, **اردو (RTL)**, and **తెలుగు**.
- **Separate Paid & Free Sections:** Distinct sections and filters for Paid vs. Free events and registered members.
- **Demo Online Payment QR Checkout:** Simulated UPI QR checkout with auto-generated payment ID (`PAY-...`) and UTR reference *(demo only — no real money charged)*.
- **Verified Digital QR Pass:** Printable entry pass showing payment status, Pass ID, Payment ID, and copyable join proof text.
- **Full Event Management:** Create, edit, delete events, duplicate-email validation, seat capacity tracking, check-in toggle, dark/light mode, and CSV export.
- **Local Persistence:** Stores state locally using browser `localStorage`.

## Run Locally
Open `index.html` in any modern browser — no installation or backend required.

## Tech Stack
- HTML5
- CSS3 (Grid, Flexbox, CSS Custom Properties, Dark/Light & RTL theming)
- Vanilla JavaScript (ES6+, `<dialog>` modals, `localStorage`, CSV Blob export)

## Disclaimer
The payment QR and checkout flow are **for demonstration purposes only**. Do not send real money.
