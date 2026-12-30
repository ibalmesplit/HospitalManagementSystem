# HospitalManagementSystem

Java console application for OOP Assignment 2.

## Run

Open the project in IntelliJ IDEA and run `src/Main.java`. Menu options: `1` patients, `2` doctors, `3` departments, `4` appointments, `5` find by ID, `6` add charge, `7` pay bill, `8` change specialization, `0` exit.

UML diagram: `docs/uml.png`.

## Tests

| Scenario | Input | Expected | Actual |
| --- | --- | --- | --- |
| Initialize records | Start `Main` | Unique sequential IDs | IDs 1–6 assigned |
| Default constructors | `patient3`, `doctor3` | Default values applied | `Unknown`, age `0`, balance/salary `0.0` |
| Add charge (Patient 1) | `6`, ID `1`, `1500` | Balance becomes `9000.0` | `9000.0` |
| Pay bill (Patient 2) | `7`, ID `2`, `2500` | Balance becomes `7000.0` | `7000.0` |
| Overpay bill (Patient 2) | `7`, ID `2`, `8000` | Payment rejected | Rejected, balance remains `7000.0` |
| Negative/zero charge | `6`, ID `1`, `-50` or `0` | Charge rejected | Rejected, balance unchanged |
| Update specialization | `8`, ID `5`, `Immunology` -> `2` | Shows `Immunology` | Updated to `Immunology` |
| Blank specialization | `8`, ID `4`, `""` | Error message shown | Error, specialization unchanged |
| View departments & appointments | `3`, `4` | Displays linked objects | Linked doctors, patients, and details shown |
| Non-existent ID lookup | `5`, `42` | Not found error | `Error: Person with ID 42 not found.` |
| Non-numeric menu input | `xyz` | Input error, no crash | `Error: Please enter a valid menu number.` |
| Exit program | `0` | Application terminates | Exited cleanly |