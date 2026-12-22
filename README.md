# Java Project — Parking Reservation

Contains `Reservation.java`, a class modeling a parking spot reservation.

## Overview

`Reservation` tracks a reservation ID, `Owner`, `Vehicle`, `Spot`, list of reserved `Slot` objects, and reservation date.

| Method | Purpose |
| --- | --- |
| `makeReservation(...)` | Validates vehicle/spot compatibility (`bike` → `bike spot`, `car` → `normal spot`, `4x4` → `large spot`) and rejects empty slot lists before creating a booking |
| `updateReservation(newSlots)` | Frees existing slots, reserves the new ones, and updates the list |
| `cancelReservation(penalty)` | Frees all reserved slots and prints the cancellation notice with the penalty amount |
| `displayAvailableSlots(...)` | Prints unreserved slots matching the requested type |
| `displayReservation()` | Prints summary details for the current reservation |

## Notes

- Only `Reservation.java` is uploaded here; the referenced `Owner`, `Vehicle`, `Spot`, and `Slot` classes are not in this repository.
- Two small typos in `makeReservation` need fixing before compiling: `SpotCompatible` → `isSpotCompatible`, and `System.currentTimeMillis()` → `String.valueOf(System.currentTimeMillis())`.
