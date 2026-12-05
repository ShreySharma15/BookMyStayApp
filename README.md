![BookMyStay — Java use-case exercises from room modeling to state recovery](docs/assets/banner.svg)

# BookMyStay

![Java](docs/assets/badges/java.svg)

A Java learning series exploring room inventory, booking data structures and persistence across twelve use-case branches.

**Current entry point: UC12 — data persistence and system recovery.** It loads room counts, prints availability and saves `inventory.txt`. The retained booking classes demonstrate earlier exercises; the current `main` is not an interactive hotel booking service.

## Run the current example

Use a JDK with `javac` and `java` on PATH. No database, dependency manager or external library is required.

```sh
javac -encoding UTF-8 -d build BookMyStay/src/*.java
java -cp build src.BookMyStayApp
```

Run from the repository root so `inventory.txt` stays in its ignored location. On a fresh run, the program starts with Single 5, Double 3 and Suite 2. Subsequent runs restore saved counts. The commands use the source's actual `package src;` declaration.

![The UC12 main creates inventory, restores a local file if present, prints counts and saves the map](docs/assets/persistence-flow.svg)

<details>
<summary>Genuine console output from the earlier synthetic recovery check</summary>

```text
System Recovery
Inventory restored from file.

Current Inventory:
Single: 5
Double: 3
Suite: 2
Inventory saved successfully.
```

*Recorded in Phase 2 with JDK 23.0.2; reused output, not a new execution.*

</details>

## Learning progression

Each branch preserves a separate exercise snapshot. Switching branches changes the demonstration; the table does not imply every flow is invoked by the current entry point.

| Branch | Focus |
|---|---|
| `UC1` | Application entry and welcome message |
| `UC2` | Basic room types and static availability |
| `UC3` | Centralized room inventory |
| `UC4` | Room search and availability checks |
| `UC5` | FIFO booking requests |
| `UC6` | Reservation confirmation and allocation |
| `UC7` | Add-on service selection |
| `UC8` | Booking history and reporting |
| `UC9` | Error handling and validation |
| `UC10` | Cancellation and inventory rollback |
| `UC11` | Concurrent booking simulation |
| `UC12` | File persistence and recovery (also the current `main`) |

## Class responsibilities

| Source in `BookMyStay/src/` | Responsibility |
|---|---|
| `BookMyStayApp` | Current console entry point |
| `RoomInventory` | Room-type availability map and default counts |
| `FilePersistenceService` | Read/write `roomType=count` lines |
| `Room`, `SingleRoom`, `DoubleRoom`, `SuiteRoom` | Room abstraction and concrete types |
| `Reservation`, `BookingRequestQueue`, `RoomAllocationService` | Booking requests and allocation exercise |
| `AddOnService`, `AddOnServiceManager` | Optional service exercise |
| `BookingHistory`, `BookingReportService` | Retained history/reporting examples |
| `ReservationValidator`, `InvalidBookingException` | Validation exercise |
| `CancellationService`, `ConcurrentBookingProcessor` | Rollback and concurrency demonstrations |

## Persistence boundaries

The text file is relative to the working directory and is overwritten on save. `loadInventory` handles missing files and I/O errors; malformed integer values can still raise an unchecked parsing error. This is a learning example, without a database, authentication or a transaction-safe persistence layer. Other exercise classes are retained without claiming their end-to-end production behavior.

## Verification and authorship

Phase 2 compiled all 19 Java source files with JDK 23.0.2 and verified a synthetic save/reload outside tracked source. No new Java runtime test was needed for this documentation-only refresh. The diagram reflects the actual UC12 call sequence; there is no graphical application screenshot because the current entry point is console-based.

Source Javadoc credits **Shrey Sharma**. All existing use-case branches and source paths are preserved. No repository licence file was identified; this update adds no licence.


[Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md).
