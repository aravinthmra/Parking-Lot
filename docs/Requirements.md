# Designing a Parking lot

---

## 1. Requirements

### Functional:
1. We have a Parking lot, with 3 floors, each floor has 10 spots each for Cars, Bikes and Heavy vehicle
2. We charge a minimum amount for each type of spot occupied
3. We charge additional amount per hour after the 1st hour
4. On a vehicle's exit, we collect the total amount and empty the spot occupied.
5. Our system can track at any point how many vehicles are occupied in total, per floor, per spot/vehicle type.

### Non-functional
1. In-memory DB/data structure of maintaining state, for the first iteration.
2. Multi-threaded app with reliable handling concurrency issues
3. Ticket has a status (ACTIVE / PAID / CLOSED)
4. Payment is part of a single exit(...) call
5. Time rounding: Ceil to nearest hour, i.e, 1 hour 5 minutes will cost same as 2 hours.

### Out-of-scope
- Spot fallback feature. i.e. a smaller is not allowed to park in a spot larger that the current vehicle's size
- No surcharge for extended stay (more than 24 hours)
- Persistence.
- REFUNDED on PaymentStatus to require a separate refund flow

---

## 2. Core Entities & Relationships

- root: ParkingLot
  - floors {Floor (1 → 3)}, occupancyTracker
- Vehicle
  - id,  number, VehicleType
- Floor
  - id
- ParkingSpot 
  - id,  SpotType, SpotState, activeTicketId, ◆–Floor
- Payment
  - id, amount, PaymentStatus
- Ticket
  - id, entryTime, exitTime, TicketStatus, paymentId, vehicleId, spotId
- PaymentStatus
  - [`INPROGRESS, PAID, UNPAID, REFUNDED`]
- TicketStatus
  - [`ACTIVE, CLOSED`]
- VehicleType
  - [`LIGHT, MEDIUM, HEAVY`]
- SpotType
  - [`LIGHT, MEDIUM, HEAVY`]
- SpotState
  - [`AVAILABLE, OCCUPIED`]
- OccupancyTracker
  - totalOccupancy, perFloorOccupancy, perFloorSpotOccupancy
  - Methods:
    - totalOccupied()
    - occupiedOnFloor(floorId)
    - occupiedByType(spotType)
    - occupiedByFloorAndType(floorId, spotType)
- FloorSpotKey {immutable record(floorId, SpotType)}

## 3: State & Invariants

* PaymentStatus: `UNPAID` → `INPROGRESS` → `PAID` → `REFUNDED`
* TicketStatus: `ACTIVE` → `CLOSED`
* SpotState: `AVAILABLE` → `OCCUPIED`


### Invariants
- `availableSpotByType` = `totalCapacityForType` - `occupiedByType`
- `entry() flow`
  - only if `availableSpotByType > 0`
  - allocate `ParkingSpot`
  - provide `Ticket`
- `exit() flow`
  - `entryTime`.isBefore(`exitTime`) = **True**
  - ticketStatus.isEquals(`ACTIVE`) = **True**; otherwise throw `InvalidTicketException`
  - `PaymentStatus`=`PAID`
  - reset`ParkingSpot`
  - reset`TicketStatus`
  - reset`OccupancyTracker`