# roombook map

Study-room booking at the Kinneret library. Python CLI, data kept in JSON files.

## Layers
- `src/roombook/cli.py` - parses arguments and prints. No logic.
- `src/roombook/service.py` - `BookingService`: create / cancel / list / free_slots.
- `src/roombook/rules.py` - rules R1-R5 as pure functions (`opening_hours`, `overlaps`, `validate_booking`).
- `src/roombook/store.py` - `JsonStore` (data/*.json) and `MemoryStore` (tests).
- `src/roombook/models.py` - `Room`, `Booking`.
- `tests/` - pytest (`test_rules.py`, `test_service.py`).

## What happens on `roombook book`
1. `cli.py` main (line 51-71): parse args, build `BookingService(JsonStore("data"))`, call `create_booking`.
2. `service.py` create_booking (line 37-60): find the room, load existing bookings, build a `Booking`.
3. `rules.py` `validate_booking`: returns a list of error codes.
4. If the list is not empty: `BookingError`, nothing is saved.
5. Otherwise: `store.save_bookings(existing)` writes `data/bookings.json` (the only write to disk).

## Rules
- R1 open 08:00-22:00, closed Saturday
- R2 30-180 minutes, on :00 / :30
- R3 no overlap in the same room
- R4 at most 2 bookings per student per day
- R5 group size <= room capacity

## Known issue
- `overlaps` in `rules.py` uses `<=`, so back-to-back bookings are rejected (issue 001).
  The claim to verify: a booking that ends at 12:00 and one that starts at 12:00 in the same room are treated as overlapping.
