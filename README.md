# YorkU Lab Equipment Reservation

Java desktop app for booking shared lab equipment. I built this for a software design course at York, so a lot of the work went into modeling the domain cleanly.

The problem: different people (students, faculty, researchers, guests, lab staff) need to reserve microscopes, printers, etc., pay different rates, show up on time, and not double-book the same slot. The interesting part is keeping all of that from turning into spaghetti once you add approvals, no-shows, extensions, and admin tools.

## What you can do

**Users**
- Register (password has to have upper/lower/digit/symbol, 8+ chars)
- University accounts (student / faculty / researcher) sit in a pending state until a manager or coordinator approves them. Guests go active immediately.
- Browse equipment, pick a date/time, pay a deposit, then modify or cancel before the slot starts
- Check in during a 20-minute arrival window. Miss it and the reservation is marked no-show and the deposit is gone.
- Extend a session that's already going, if the next slot is free (you pay the extra hours)
- See payment history / balance

**Staff (lab coordinator / manager)**
- Approve or reject pending accounts
- Add equipment, enable/disable it, mark it for maintenance
- Coordinator can generate a manager account with a random password and an onboarding notice to copy/email

There's a background timer that runs every minute: one job for the arrival window, one for completing reservations that have ended and charging the remaining fee (total minus the deposit you already paid).

Pricing is per user type:

| | hourly | deposit (1 hour) |
|---|---|---|
| Student | $10 | $10 |
| Faculty | $15 | $15 |
| Researcher | $20 | $20 |
| Guest | $30 | $30 |

Payment methods: credit, debit, institutional (students/faculty/researchers), research grants (researchers only). Nothing actually talks to a bank — the payment strategies just produce a transaction record.

## How it's put together

Swing UI talks to a `ReservationFacade`. The facade is the only thing the screens know about; it fans out to services for booking, registration, payments, equipment, arrival monitoring, etc.

Persistence is CSV files under `data/` (created on first run). Not a real database. Fine for a course project, wouldn't be my choice for anything that needs concurrent writes.

The bits I'd actually talk about in an interview:

**State machine for reservations.** A reservation is an object with a current `ReservationState`. Confirmed can be modified/cancelled/marked arrived or no-show, but you can't extend it until it's started. Arrived can be extended or completed. Cancelled and completed are terminal. Illegal transitions throw instead of silently doing the wrong thing. That's in `pattern/state/`.

**Strategy for pricing and payment.** Hourly rate and deposit depend on who you are, not on a switch in `BookingService`. Same idea for how a payment is processed. Adding a new user type or payment method is a new class + a factory case.

**Factory for users.** `UserFactory` is the only place that knows which subclass to new up. Students/faculty/researchers come in as university-affiliated and pending; guests are active.

**Observer for equipment sensors.** Equipment (and a `SensorSystem`) can notify observers when usage/status changes. That's the hook for usage tracking and "this machine just went into maintenance" style updates. The GUI doesn't drive that path much; it's there for the domain.

**Singleton for the coordinator.** Creating manager accounts is a single shared service (`LabCoordinatorService`) so there's one place that generates credentials.

Slot conflicts are interval overlap: two bookings collide if `start < other.end && end > other.start`, ignoring cancelled/no-show. The booking service can also suggest the next free 1-hour slots.

## Layout

```
src/com/yorku/lab/
  gui/          Swing screens (login, register, dashboard, browse, reservations, admin)
  model/        User hierarchy, Reservation, Equipment, Payment, ApprovalRequest
  service/      Booking, registration, payment, arrival monitor, equipment, balance
  repository/   CSV store + bootstrap of a coordinator account and a few machines
  pattern/      state, strategy, factory, facade, singleton, observer
  enums/
  gateway/
```

Entry point is `Main` → `LabReservationApp`. First launch seeds:

- Lab coordinator: `coordinator@yorku.ca` / `Admin123!`
- EQ-001 Microscope (Lab A), EQ-002 Oscilloscope (Lab A), EQ-003 3D Printer (Lab B)

## Run it

Needs a JDK with records and switch expressions (17+). No Maven/Gradle, just javac.

```bash
./build.sh
./run.sh
```

`run.sh` compiles first if `out/` is empty. Data files land in `data/` next to where you launched from. Delete that folder if you want a clean slate.

## Tests

Three suites live under `src/test/`. Jars are in `lib/` (JUnit 4, Hamcrest, Randoop 4.3.4).

- **`ManualJUnit/`**: 626 focused tests. The state tests check that illegal transitions throw `IllegalStateException`, and the arrival monitor tests cover the edges of the 20-minute window.
- **`AI_assistant/`**: more JUnit tests over the same packages, plus the GUI, written with AI assistance.
- **`Randoop/`**: regression tests generated by [Randoop](https://randoop.github.io/randoop/) over the model, state/strategy classes, repositories, and services.

Run the `ManualJUnit` suite from Git Bash on Windows (on Linux or macOS, use `:` instead of `;`). Keep `-ea`, because some tests use Java `assert`:

```bash
javac -d out -cp "lib/*" $(find src/com src/test/ManualJUnit -name "*.java")
java -ea -cp "out;lib/*" org.junit.runner.JUnitCore test.ManualJUnit.AllManualJUnitTests
```

Regenerate the Randoop tests:

```bash
python generate_randoop_tests.py
```

The generated suites live under `src/test/Randoop/`. They're regression tests that sit alongside the focused ones above, and they catch a lot of "I refactored a getter and something exploded" issues.

## If I kept going

CSV would get replaced with something that can actually lock a row. Passwords are stored as-is (the field is called `passwordHash` because that was the plan; hashing never got wired up). The arrival monitor is a `ScheduledExecutorService` inside the Swing process, which is fine for a demo and not how you'd run this for real.
