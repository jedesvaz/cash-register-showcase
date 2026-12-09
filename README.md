# Point-of-Sale System for a Local Pet Store

Web-based point-of-sale system built for a pet store in Ciudad Juárez, Mexico ([Mascotas, Río Grande Mall](https://www.facebook.com/mascotasriograndemall)), to replace manual sales tracking.
The source code is private; this repository documents the project.

## Demo

### Making a sale
PIN login, product keys and department selection, payment amount, the change to hand back, and the receipt print dialog.

![Sales flow: PIN login, department keys, payment, change and receipt](docs/sales-flow.gif)

### Exchange rate and sale cancellation
Changing the exchange rate with a PIN, then keying in a sale and cancelling it on the spot.

![Manual exchange rate with PIN and sale cancellation](docs/exchange-rate-and-cancel.gif)

### Daily closing
Registering the cash and card totals counted in MXN and USD, comparing them against the system, printing the closing report and exporting it to CSV.

![Daily closing: counted totals, differences, print and CSV export](docs/daily-closing.gif)

### Statistics
Sales by department and by day.

![Sales statistics](docs/statistics.gif)

## Features
- Automatic sales recording with daily and monthly cash closings
- Sales reports by day, month and department
- Currency conversion at checkout with cached exchange rates (Frankfurter API) and a PIN-protected manual override
- Automatic receipt printing on a 58 mm thermal printer, and a printed closing report
- Sale cancellation during the current business day
- PIN login with expiring sessions
- CSV export of the daily closing

## Technical decisions
- Closed periods cannot be edited; corrections are recorded as post-closing adjustments
- Fixed time zone so closings stay consistent regardless of server location
- Each sale stores the exchange rate it was charged at, so changing the rate during the day never alters earlier sales or the closing
- Printing runs after the sale is saved, so a printer failure never loses a sale
- Layout and colors built to render on an older Chrome 109 machine (Windows 7) used at the register
- Separate databases for testing and production
- [Layered architecture, in process]

## Stack
React, Vite, Tailwind CSS, Node.js, Express, MongoDB (Atlas), JWT, Vitest, deployed on Vercel