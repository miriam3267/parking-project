# parking-project
# Smart Parking 🅿️

A full-stack system for running a multi-level parking garage. Drivers sign in, get a free spot when they enter, find their car on a live map of the garage, and pay when they leave, in one payment or in monthly installments. Managers get a dashboard with occupancy, drivers and payment reports.

The app is written in **Hebrew** (right-to-left UI).

| Part | Repository | Stack |
|---|---|---|
| Client | [the_end_client](https://github.com/miriam3267/the_end_client) | React 18, Redux Toolkit, React Router 7, Material UI 6 |
| Server | [the_end_server](https://github.com/miriam3267/the_end_server) | C# / .NET 7, Entity Framework Core 7, SQL Server |

---

## Features

### For drivers
- **Sign in / sign up**: a new user name goes straight to the registration screen. A personal 5-character code is generated on sign-up and used as the password.
- **Enter the garage**: type a license plate. The system checks that the car isn't already parked inside, assigns the first free spot and records the entry time.
- **Live garage map**: a grid of all spots (rows × columns per level) showing free and taken spots in real time.
- **Find my car**: highlights the spots of all your cars and animates a route from the entrance to the spot.
- **Pay on exit**: the price is worked out from the time parked. Pay by credit card (saved cards can be reused) and split the sum into monthly installments. Paying frees the spot.

### For managers
- **Dashboard**: occupancy rate, free / taken spots, number of drivers, income, and alerts.
- **Payment reports**: every payment with its installment plan.
- **Driver reports**: list of drivers with search, filters and details.

---

## Pricing

Prices live in `Dal/Json/globalDetails.json` and can be changed without touching code:

| Setting | Default | Meaning |
|---|---|---|
| `minimumPrice` | 50 | Charge for less than one hour |
| `hourPrice` | 50 | Charge per full hour |
| `dailyRate` | 850 | Charge per full 24 hours |
| `numParkingFloors` | 3 | Number of levels |

Each level is described in `FloorNum1.json` … `FloorNum3.json` (120 spots: 6 rows × 24 columns).

---

## Architecture

```
React client  ──HTTP/JSON──►  ASP.NET Core Web API  ──►  BL (business logic)  ──►  Dal (EF Core)  ──►  SQL Server
 (Redux thunks)                (https://localhost:7164)
```

The server is split into layers, each behind interfaces:

- **Dal**: EF Core entities, `dbcontext`, and data services behind `IDal` (`DalManager`).
- **BL**: business models (`Bl*`) and services behind `IBL` (`BLManager`), wired with `Microsoft.Extensions.DependencyInjection`. Pricing, spot assignment, installments and driver codes are worked out here.

### Data model

| Table | Holds |
|---|---|
| `Driver` | Code (PK, 5 chars), name, phone, user name |
| `Vehicles` | License plate (PK), driver |
| `Car_Parking` | Spot code, row, column, level, taken flag |
| `Routine` | One parking visit: plate, spot, date, entry/exit time, total |
| `Payment` | Payment for a visit: credit card, sum, date |
| `PaymentsDetails` | Monthly installments of a payment |
| `CreditCards` | Saved cards per driver |
| `Manager` | Manager user name and password |

### API endpoints used by the client

| Method | Route | What it does |
|---|---|---|
| GET | `/api/Driver/GetDriverVehicles/{userName}/{code}` | Sign in, returns the driver's cars and where they're parked |
| POST | `/api/Driver/AddDriver` | Sign up, returns the new driver code |
| GET | `/api/Driver/getAll` | All drivers (manager) |
| GET | `/api/CPManager/isManager/{userName}/{password}` | Check manager credentials |
| GET | `/api/Parking/GetAllParkingPlaces/{level}` | All spots on a level |
| GET | `/api/Routine/GetCarExists/{plate}` | Can this car enter (not already inside)? |
| POST | `/api/Routine/AddRoutine/{driverCode}` | Enter the garage |
| GET | `/api/Routine/FindMyCar/{plate}` | Spot of a parked car |
| GET | `/api/Routine/GetPrice/{plate}` | Close the visit and get the price |
| POST | `/api/Payment/AddPayment/{plate}/{installments}` | Pay and free the spot |
| GET | `/api/Payment/GetPayments` | All payments (manager) |
| GET | `/api/CreditCards/get/{driverCode}` | Saved cards of a driver |
| POST | `/api/CreditCards/addCreditCard` | Save a card |

---

## Getting started

### Requirements
- .NET 7 SDK
- SQL Server LocalDB (comes with Visual Studio)
- Node.js 18+

### Server
1. Clone [the_end_server](https://github.com/miriam3267/the_end_server).
2. Create the database (tables above) and update the connection string in `Dal/Models/dbcontext.cs`.
3. Update the path to `globalDetails.json` in `BL/Services/BlRoutineService.cs` to match your machine.
4. Run the Web API. It should listen on `https://localhost:7164`.

### Client
```bash
git clone https://github.com/miriam3267/the_end_client.git
cd the_end_client
npm install
npm start
```
Open http://localhost:3000.

---

## Screens

| Route | Screen |
|---|---|
| `/` , `/login` | Sign in |
| `/logon` | Sign up |
| `/parking` | Garage map: enter, find car, exit |
| `/paying` | Payment |
| `/manager` | Manager dashboard |
| `/manager/payments` | Payment reports |
| `/manager/users` | Driver reports |
