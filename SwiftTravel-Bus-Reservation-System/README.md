# 🚌 SwiftTravel — Bus Reservation System

Console app simulating a bus/rail booking service. Built to practise problem-solving and core data structures. See [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md) and [docs/RESULTS.md](docs/RESULTS.md).

## Features
- View routes, timings, fares and capacity
- **Date-aware seat maps:** every bus/date has its own seats
- **Booking window:** today + next 7 days only
- **Age-based fares:** under 12 → 50% off; 12–59 → full; 60+ → 30% off
- Unique booking IDs (`ST1001`, `ST1002`, …)
- **Cancellation** frees the seat immediately
- **FIFO waiting list:** the first waiting passenger is auto-booked when a seat frees up
- Search by partial name or exact booking ID
- **Persistence:** bookings and waiting list saved to CSV and reloaded
- Robust validation of name, age, journey ID, date and seat

## Concepts
Queues (FIFO) · dictionaries · date handling · CSV persistence · input validation · modular functions

## Run
```bash
pip install -r requirements.txt
python bus_reservation.py
```

## Screenshots
![Screenshot 1](docs/screenshots/ss1.png)
![Screenshot 2](docs/screenshots/ss2.png)
![Screenshot 3](docs/screenshots/ss3.png)
![Screenshot 4](docs/screenshots/ss4.png)

## Tools
Python · CSV · `datetime`
