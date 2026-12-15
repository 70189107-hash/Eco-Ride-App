# EcoRide + NexVault

A console program written in C++ that simulates an electric scooter and car sharing service (**EcoRide**) together with a small bank (**NexVault**). Riders need a NexVault bank account to register, and they move money from the bank into an EcoRide wallet to pay for rides.

Everything is in one source file, `Ecoride.cpp`. The code is heavily commented and written to be read by beginners.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Build and run](#build-and-run)
- [Demo logins](#demo-logins)
- [A five-minute tour](#a-five-minute-tour)
- [Rules and prices](#rules-and-prices)
- [Menus](#menus)
- [Saved files](#saved-files)
- [How the code is organised](#how-the-code-is-organised)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Authors](#authors)

## Features

**EcoRide (riders)**
- Create an account (checked against a real NexVault bank account) and log in with an ID and a 4-digit PIN.
- Browse vehicles with battery, range, price and status, and see the free slots in every hub.
- Start a ride, drive, end the ride, and get an ASCII receipt.
- Eco-Drop: a discount for parking at a charging station. Premium riders get an extra 10% off.
- A wallet that is topped up from, and refunded to, the rider's bank account.

**EcoRide (admins)**
- Fleet report: counts by type and status, plus every detail of every vehicle.
- Rider report: counts, plus every detail of every rider.
- Add a vehicle, charge a vehicle to 100%, upgrade a rider to premium.
- Move the program's clock forward to test the 24-hour theft rule, and run a security sweep.

**Anti-theft**
- A ride that lasts 24 hours or more is treated as a theft: the wallet is frozen, the rider is blacklisted, the vehicle is marked MISSING, the linked bank account is frozen, and a police report text file is written.

**NexVault (bank)**
- Customers check their balance, deposit, withdraw and transfer money.
- Bank admins create accounts and list all accounts.
- Savings accounts cannot transfer money. Current accounts can.

**Other**
- Coloured screen output (can be turned off).
- Every change is saved to text files, so the program continues where it stopped.
- Wrong input (letters, numbers out of range) is rejected and asked again.

## Requirements

- A C++ compiler that supports C++11 or newer (`g++` is used below).
- A terminal. Colours need a terminal that understands ANSI colour codes (Windows Terminal, the VS Code terminal, Linux and macOS terminals all do).

## Build and run

**Linux / macOS**

```
g++ -std=c++11 -Wall -Wextra Ecoride.cpp -o ecoride
./ecoride
```

**Windows (MSYS2 / MinGW `g++`)**

```
g++ -std=c++11 -Wall -Wextra Ecoride.cpp -o ecoride.exe
.\ecoride.exe
```

**VS Code on Windows**

Build with the terminal command above and run `.\ecoride.exe` in the **integrated terminal**. If you start the program with the debugger, its output may go to the Debug Console, which does not understand colours and shows symbols such as `←[36m`. Use **Run Without Debugging (Ctrl+F5)** with the integrated terminal, or run the `.exe` directly.

**Turning colours off**

Near the top of `Ecoride.cpp` (PART 0) find this line and change `true` to `false`:

```cpp
const bool USE_COLORS = true;
```

The first time the program runs it creates demo data and the save files in the folder you start it from. Always start it from the same folder to keep your data.

## Demo logins

These accounts are created automatically on the first run.

| Who | App | ID | PIN / password | Notes |
|---|---|---|---|---|
| Bilal | EcoRide rider | 2001 | 1111 | bank ID 1000, bank PIN 4321, current account, Rs.12000 |
| Ayesha | EcoRide admin | 2002 | 0000 | |
| Hina | EcoRide rider (premium) | 2003 | 2222 | bank ID 1002, bank PIN 5678, savings account, Rs.12000 |
| Sara | bank customer only | bank ID 1001 | 5555 | current account, Rs.8000, not linked to a rider, use her to test registration |
| Bank admin | NexVault admin | 70189107 | 3456 | three more admin IDs exist: 70188870, 70188882, 70189103 |

## A five-minute tour

1. Start the program, choose **1. EcoRide**, then **1. Login** as Bilal (2001 / 1111).
2. Choose **5. Wallet**, then **1. Add money from bank**: add `2000` with bank PIN `4321`.
3. Go back, choose **2. Start ride** and pick a vehicle (for example `3`, the Nissan Leaf).
4. Choose **3. Drive** and type `40` minutes.
5. Choose **4. End ride**, pick a hub, choose to **drop at charging station**, and type the remaining battery. Read the receipt: the Eco-Drop discount is applied.
6. Log out, then log in as the admin (2002 / 0000) and look at **Show fleet** and **Show riders**.
7. Log in as Bilal again, start another ride on any available vehicle, and log out without ending it. Then log in as the admin, use **Move the clock forward** by 25 hours, and run a **Security sweep**. You will see the theft alert and the police report file appear in the program's folder.
8. Go back to the app list and open **NexVault bank** to see that Bilal's bank account is now frozen.

## Rules and prices

### Vehicles

| Type | Price | Range on a full battery | Eco-Drop discount |
|---|---|---|---|
| Scooter | Rs.6 per minute | 50 km | 15% |
| Car | Rs.15 per minute | 250 km | 10% |
| LuxuryCar | Rs.30 per minute | 350 km | 5% |

The range shown on screen is the full range multiplied by the current battery percentage.

### Hubs (parking and charging stations)

| ID | Name | Parking spots |
|---|---|---|
| 1 | University-Hub | 4 |
| 2 | Market-Hub | 3 |
| 3 | Station-Hub | 3 |
| 4 | Hospital | 4 |
| 5 | Central-Park | 0 (street parking only) |

### Vehicle status

| Status | Meaning |
|---|---|
| AVAILABLE | parked, battery 15% or more, can be rented |
| CHARGING | docked at a hub with a full battery (100%), can be rented |
| IN-USE | someone is riding it |
| MAINTENANCE | parked with under 15% battery, cannot be rented until an admin charges it |
| MISSING | not returned within 24 hours |

### Riding

- A rider needs at least **Rs.50** in the wallet, an unfrozen wallet, and no ride already in progress.
- **Drive** only makes time pass (1 to 120 minutes per use). The battery is not reduced while driving. When the ride ends, the rider types the remaining battery, which cannot be higher than at the start.
- When ending a ride, the rider chooses a hub and then either **drops the vehicle at the charging station** (needs a free spot) or **leaves it on the street**.
- Docking recharges the vehicle to 100%. Leaving it on the street keeps the battery the rider reported, and a battery under 15% sets the status to MAINTENANCE.

### Billing

```
base fare  = minutes x price per minute      (at least 1 minute)
Eco-Drop   = base fare x discount%           (only when docked at a charging station)
Premium    = 10% of what is left             (premium riders only)
total      = base fare - Eco-Drop - Premium
```

Example: a premium rider, a Car, 40 minutes, docked at a hub: 40 x 15 = 600, minus 10% Eco-Drop = 540, minus 10% premium = **Rs.486**. All money is whole rupees.

A finished ride is always charged, even if that makes the wallet negative.

### Wallet and bank

- Add money from the bank: **Rs.100 to Rs.20000** per time. The bank PIN is asked every time, and the bank account must have enough money.
- Send money back to the bank: any amount that is in the wallet. The bank PIN is asked every time.
- A frozen wallet can neither receive nor send money.

### Accounts and security

- A PIN is exactly 4 digits. Three wrong PINs in a row lock an EcoRide account.
- One bank account can be linked to only one rider.
- **Anti-theft:** when a ride has lasted 24 hours or more, the wallet and the linked NexVault account are frozen, the rider is blacklisted and cannot use the app, the vehicle becomes MISSING, and `police_report_<riderID>.txt` is written. The check runs at program start, every time a rider's menu is shown, after driving, and when an admin runs **Security sweep**.
- The program uses its own clock (real time plus an offset). Admins can move it forward to test time-based rules, and the offset is saved.

### NexVault

- Savings accounts cannot send or receive transfers. Both accounts of a transfer must be current accounts, and neither may be frozen.
- Amounts for deposit, withdraw and transfer are whole rupees from 1 to 1,000,000.
- An account linked to a blacklisted rider is frozen, and the admin list marks it as FROZEN.

## Menus

```
CHOOSE AN APP
  1. EcoRide
  2. NexVault bank
  0. Exit

ECORIDE                         RIDER MENU                  ADMIN MENU
  1. Login                        1. Show vehicles            1. Show vehicles
  2. Create account               2. Start ride               2. Show fleet (all vehicle data)
  0. Back                         3. Drive                    3. Add vehicle
                                  4. End ride                 4. Move the clock forward (hours)
                                  5. Wallet                   5. Security sweep
                                  0. Log out                  6. Charge a vehicle to 100%
                                                              7. Show riders (all rider data)
NEXVAULT BANK                                                 8. Upgrade rider to premium
  1. Customer login                                           0. Log out
  2. Admin login
  0. Back                       CUSTOMER MENU              BANK ADMIN MENU
                                  1. Check balance           1. Create account
                                  2. Deposit                 2. Show all accounts
                                  3. Withdraw                0. Log out
                                  4. Transfer
                                  0. Log out
```

Colours on screen: cyan for titles and questions, green for success and AVAILABLE, yellow for menu numbers, money and IN-USE, red for errors and problems, magenta for premium.

## Saved files

The program creates these plain text files in its folder. Values are separated by spaces, so names and models must be one word.

| File | One line per | Fields |
|---|---|---|
| `vehicles.txt` | vehicle | type, id, model, battery, status, hubId |
| `accounts.txt` | bank account | type, id, name, PIN, balance |
| `riders.txt` | rider | id, name, PIN, bankId, wallet balance, frozen, blacklisted, premium, active vehicle id, ride start, failed PIN tries |
| `admins.txt` | admin | id, name, PIN, failed PIN tries |
| `clock.txt` | (single line) | the clock offset in seconds |
| `police_report_<id>.txt` | theft | written when a theft is detected |

In `vehicles.txt` the `hubId` is a positive number for a vehicle docked at that hub, a negative number for a vehicle left on the street near that hub, and `0` for a vehicle that is not at any hub (a vehicle on a ride, a missing vehicle, or one an admin just added).

**To start again from the demo data**, close the program and delete the `.txt` files (all of them, together). They are created again on the next run.

## How the code is organised

`Ecoride.cpp` is split into parts, in this order:

| Part | Content |
|---|---|
| 0 | colours and small display helpers |
| 1 | the classes |
| 2 | the global lists that hold all data |
| 3 | small tools (read a number, find a vehicle, ...) |
| 4 | saving to files and loading from files, demo data |
| 5 | the rules (security sweep, rides, bills, wallet) |
| 6 | the menus |
| 7 | `main()` |

A C++ program starts in `main()`, so read that first (at the bottom of the file), then follow the functions it calls.

**Object-oriented concepts and where they appear**

| Concept | Where |
|---|---|
| Classes, constructors | every class |
| Inheritance | `Scooter`, `Car` from `Vehicle`; `LuxuryCar` from `Car` (multilevel); `Rider`, `Admin` from `User`; `SavingsAccount`, `CurrentAccount` from `Account` |
| Abstract classes, virtual functions, polymorphism | `Vehicle` (type name, price, range, discount) and `Account` (type name, `canTransfer`) |
| Composition | a `Rider` has a `Wallet` |
| Encapsulation | `Wallet` balance and frozen flag are private; the bank PIN in `Account` is private and checked only with `checkPin()` |
| Friend class | `AccountSaver` is the only class allowed to read the private bank PIN (to write `accounts.txt`) |
| Vectors | `fleet`, `accounts`, `riders`, `admins`, `hubs` |
| Pointers | `vector<Vehicle*>` and `vector<Account*>` so one list can hold different child types |
| File handling | `saveAll()` and `loadAll()` |

## Known limitations

- Names and models must be one word (no spaces) because the save files are space-separated.
- Driving only moves the clock. The rider enters the remaining battery when ending the ride.
- PINs are stored in plain text in the save files, and the admin's **Show riders** screen displays rider PINs. This is acceptable for a course project but not for a real system.
- There is no menu to create admins, unlock a locked account, or lift a blacklist. For testing, edit the save files or delete them to restore the demo data.
- All data lives in global variables, which keeps the code short but is not how larger programs are written.

## Troubleshooting

| Problem | What to do |
|---|---|
| Symbols like `←[36m` appear instead of colours | Run the `.exe` in the terminal instead of the debugger, or set `USE_COLORS` to `false` |
| "Account locked after 3 wrong PINs" | Open `riders.txt` (or `admins.txt`) and set the last number on that user's line to `0`, or delete the `.txt` files to restart |
| A rider was blacklisted during testing | Delete the `.txt` files to restart from the demo data |
| The program asks a question again and again | The answer must be a whole number in the range shown; letters and spaces are rejected |
| Changes to the demo data have no effect | Demo data is only created when no save files exist. Delete the `.txt` files and run again |
| `override` / `nullptr` compile errors | Use a compiler mode of C++11 or newer: add `-std=c++11` |

## Authors

Add your team members' names here.
