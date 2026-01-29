# ParkingLotMAUI (.NET MAUI)

Mobile app (Android/Windows) version of **ParkingLotSystem**.

This project is directly related to the web app repo **ParkingLotSystem (Razor Pages)**.  
Both apps model the **same domain** and follow the same logic:
- ParkingLots
- SubscriptionPlans
- SubscriptionPlan ↔ ParkingLot (many-to-many)
- Subscriptions (with start/end, days left, status)

The difference is the stack:
- Web app uses **ASP.NET + EF Core + SQL Server**
- Mobile app uses **.NET MAUI + SQLite (sqlite-net-pcl)**

---

## Features
- Local database (SQLite) storing:
  - ParkingLot
  - SubscriptionPlan
  - PlanParkingLot (link table for many-to-many)
  - Subscription
- CRUD for Parking Lots and Subscription Plans
- Manage parking lots assigned to a plan (tap to add/remove)
- Subscriptions:
  - Create subscription (choose plan + start date → auto end date)
  - Tap subscription → Details page:
    - Plan, Start/End, Days left, Status
    - Button: **Extend** (adds plan duration days)
    - Toggle: Reminder (stored in DB; notifications can be added later)

---

## Tech Stack
- .NET MAUI
- C# + XAML
- SQLite local storage (`sqlite-net-pcl`)

---

## Requirements
- Visual Studio 2022 with **.NET MAUI** workload installed
- Android Emulator (for Android) or Windows Machine target
