# Osysharp.ClassBookings — changes

## 2.0.0
- `Booking.TeachesSession(session)` is `BookableSession.TeachesSession(session)`: the policy is about a session, and the
  register check (`MayTakeRegister`) now asks it rather than repeating its rule. A rule that names it writes
  `BookableSession.TeachesSession(…)`.
- A project moves when it bumps the kit: `use Osysharp.ClassBookings@2;`, then the call above.

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AcceptOffer(booking)` → `booking.AcceptOffer()`
  - `Announce(…)` → `Booking.Announce(…)`
  - `AssignResource(session, …)` → `session.AssignResource(…)`
  - `BookSeries(series, …)` → `series.Book(…)`
  - `BookSession(…)` → `Booking.BookSession(…)`
  - `CancelBooking(booking, …)` → `booking.Cancel(…)`
  - `CancelSession(session)` → `session.Cancel()`
  - `CancellingIsLate(booking)` → `booking.CancellingIsLate()`
  - `CheckIn(booking)` → `booking.CheckIn()`
  - `ClashFor(resource, …)` → `resource.ClashFor(…)`
  - `ClashSentence(resource, …)` → `resource.ClashSentence(…)`
  - `CloseOffer(booking)` → `booking.CloseOffer()`
  - `CloseRegister(session)` → `session.CloseRegister()`
  - `DeclineOffer(booking)` → `booking.DeclineOffer()`
  - `EndOf(session)` → `session.FinishesAt()`
  - `EndSeries(series, …)` → `series.End(…)`
  - `FillVacancies(session)` → `session.FillVacancies()`
  - `FindWalkIns(…)` → `Booking.FindWalkIns(…)`
  - `ForgetBookingsOf(…)` → `Booking.ForgetOf(…)`
  - `HeldBy(session)` → `session.HeldBy()`
  - `LowestFreeSeat(session)` → `session.LowestFreeSeat()`
  - `MarkNoShow(booking)` → `booking.MarkNoShow()`
  - `MayTakeRegister(session)` → `session.MayTakeRegister()`
  - `MoveSession(session, …)` → `session.Move(…)`
  - `MyBookings(…)` → `Booking.Mine(…)`
  - `NewWalkInPerson(…)` → `Booking.NewWalkInPerson(…)`
  - `NextTicket(session)` → `session.NextTicket()`
  - `OfferOf(booking)` → `booking.CurrentOffer()`
  - `PassOn(session)` → `session.PassOn()`
  - `PeopleIBookFor()` → `Booking.PeopleIBookFor()`
  - `PlacesLeft(session)` → `session.PlacesLeft()`
  - `PlanSeries(…)` → `BookableSession.PlanSeries(…)`
  - `QueuePosition(booking)` → `booking.QueuePosition()`
  - `RegisterOf(session)` → `BookableSession.RegisterOf(session)`
  - `RegistersToday()` → `BookableSession.RegistersToday()`
  - `ReleaseResource(…)` → `SessionAssignment.Release(…)`
  - `SeriesDays(series, …)` → `series.Days(…)`
  - `SessionsTaughtBy(…)` → `BookableSession.TaughtBy(…)`
  - `SetCapacity(session, …)` → `session.SetCapacity(…)`
  - `SmallestResourceCapacity(session)` → `session.SmallestResourceCapacity()`
  - `TakesAnyRegister()` → `SessionAssignment.TakesAnyRegister()`
  - `Timetable(…)` → `BookableSession.Timetable(…)`
  - `UndoCheckIn(booking)` → `booking.UndoCheckIn()`
  - `UntilRegisterCloses(session)` → `session.UntilRegisterCloses()`
  - `UntilReminder(session)` → `session.UntilReminder()`
  - `UpcomingOf(series)` → `series.Upcoming()`
  - `WaitingCount(session)` → `session.WaitingCount()`
  - `WalkIn(…)` → `Booking.WalkIn(…)`
  - `WhyNotBook(session, …)` → `session.WhyNotBook(…)`
- No longer public, so a project cannot call them: `CountsAreMineToSee()`, `LineFor(…)`, `Live(…)`, `MayAnswerFor(…)`, `ResourcesOf(…)`, `RosterOf(…)`, `Say(…)`, `WhenText(…)`. They are the package's own now.
- Kit-only, now `internal`: `SessionAssignment.TakesAnyRegister`, `resource.ClashFor`/`ClashSentence`, `session.FinishesAt`,
  `LowestFreeSeat`, `NextTicket`, `WhyNotBook`, `FillVacancies`, `PassOn`, `UntilReminder`, `UntilRegisterCloses`,
  `MayTakeRegister`, `Booking.Announce`, `booking.CloseOffer`, and those the move found called only inside their home
  (`Booking.Say`, `WhenText`, `BookableSession.CountsAreMineToSee`, `LineFor`, `booking.Live`, `MayAnswerFor`, `Resources`,
  `Roster`, `SessionClock.SendReminders`).
- `BookableSession.RegisterOf(session)` is static: a page hands it the app's own kind of session.
- `TeachesSession` is `Booking.TeachesSession`, the policy Booking's security reads.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.ClassBookings@1;`, then the calls above.
