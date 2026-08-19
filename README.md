# Camelot Maintenance Tracker

A simple, self-contained web app for tracking maintenance on a 2003 Monaco Camelot (Class A diesel pusher) — or really any RV. No backend, no build step, no dependencies. Open `camelot-maintenance.html` in a browser and go.

## Features

- Maintenance items grouped by system/area: Engine & Drivetrain, Brakes & Running Gear, Generator, Electrical & Batteries, Propane (LP) System, Plumbing & Water Systems, Roof/Seals & Exterior, Slide-outs & Awnings, Appliances & HVAC, and Safety Equipment.
- Seeded with ~50 suggested maintenance items and intervals typical for a Class A diesel pusher of this era — fully editable.
- Tracks both time-based and mileage-based intervals; flags each item as **On track**, **Due soon** (within 30 days / 500 miles), **Overdue**, or **Not logged yet**.
- Safety-critical items (brakes, tires, LP leaks, detectors, fridge cooling unit, roof seals, water heater relief valve, etc.) are flagged.
- Log service history (date, odometer, notes), add/edit/delete custom items, filter and search, print a checklist, and export/import a JSON backup.
- Data is stored locally in your browser (`localStorage`) — nothing is sent anywhere. Use **Export backup** regularly to keep a portable copy of your log.

## Usage

Just download `camelot-maintenance.html` and open it in any modern browser (Chrome, Safari, Firefox, Edge). It works fully offline.

```
git clone https://github.com/VeloceTrader/camelot-maintenance-tracker.git
cd camelot-maintenance-tracker
open camelot-maintenance.html   # or just double-click it
```

## Disclaimer

Suggested maintenance intervals are general guidelines for a 2003 Class A diesel pusher and are **not** a substitute for your coach's actual owner's manuals (chassis, engine, transmission, generator). Always verify against the manufacturer documentation for your specific coach.

## License

MIT
