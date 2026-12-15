# EcoRide and NexVault

EcoRide is a C++ console project that simulates electric vehicle rentals. Riders use a linked NexVault bank account to fund their wallet, rent a vehicle and pay for a trip. Administrators manage the fleet, upgrade riders and investigate overdue rentals.

[View the C++ source](Ecoride.cpp) · [Open the offline presentation](presentation/EcoRide.html)

## Run on Windows

Open PowerShell in the **Eco Ride App** folder and run the included executable.

```powershell
.\Ecoride.exe
```

To build from source, install a C++ compiler such as MinGW-w64 and make sure `g++` is on your PATH. The code uses the C++ standard library.

```powershell
g++ -std=c++17 Ecoride.cpp -o Ecoride.exe
.\Ecoride.exe
```

Run the application from the project folder because it reads and writes data in the current working directory. Choose **1** for EcoRide, **2** for NexVault or **0** to exit.

For the presentation, double-click `presentation/EcoRide.html` in File Explorer. Use the arrow keys or the navigation dots to move between slides. The HTML file works independently of the C++ program.

## Try a ride

1. **Set up a bank account.** In NexVault, use an existing customer account or have a bank administrator create one. Sign in as the customer to deposit funds if needed.
2. **Register a rider.** In EcoRide, choose **Create account**. Enter a one-word name, a four-digit EcoRide PIN, your bank ID and the bank PIN. Each bank account can link to one rider. Record the new EcoRide ID for login.
3. **Fund the wallet.** Log in to EcoRide and select **Wallet → Add money from bank**. A top-up accepts Rs. 100 to Rs. 20,000. A ride requires an unfrozen wallet with at least Rs. 50. The final fare can exceed that minimum.
4. **Start a ride.** Select **Start ride**, then enter a vehicle ID or use **0** to cancel. An Available vehicle needs at least 15% battery. A Charging vehicle can be rented at 100%.
5. **Simulate travel.** Choose **Drive** and enter 1–120 minutes. This advances the shared simulation clock. You can repeat the step for a longer trip.
6. **End the ride.** Choose a landmark and parking method. Enter the remaining battery from zero up to the pickup percentage. Review the receipt for elapsed time, battery, discounts and the wallet charge.

## Fleet and fares

| Vehicle | Rate per minute | Full range | Eco-Drop discount |
| --- | ---: | ---: | ---: |
| Scooter | Rs. 6 | 50 km | 15% |
| Car | Rs. 15 | 250 km | 10% |
| Luxury car | Rs. 30 | 350 km | 5% |

The program calculates range as `full range × battery percentage / 100`, rounded down to whole kilometres. A car at 60% has an estimated range of 150 km.

**Example receipt** — A 20-minute car ride costs Rs. 300. Docking saves Rs. 30, leaving Rs. 270. A premium rider saves another 10% of that amount, or Rs. 27, and pays **Rs. 243**. The program uses integer arithmetic for each discount.

### Returning a vehicle

| Landmark | Charging slots |
| --- | ---: |
| 1. University Hub | 4 |
| 2. Market Hub | 3 |
| 3. Station Hub | 3 |
| 4. Hospital | 4 |
| 5. Central Park | 0 |

- **Charging station** — An open slot earns Eco-Drop. The vehicle occupies a slot, charges immediately to 100% and displays Charging. The receipt distinguishes the reported battery from the charge after docking.
- **Street** — The selected landmark identifies the nearest location. Street parking uses no slot and earns no Eco-Drop discount. The vehicle keeps its reported battery. Below 15%, it enters Maintenance.

## Accounts and administration

- **NexVault customers** can check balances, deposit and withdraw. Bank-to-bank transfers require current accounts for both the sender and receiver. Riders can also send unused wallet funds back to their linked bank.
- **NexVault administrators** create bank accounts and view account records.
- **EcoRide administrators** can inspect vehicles and riders, add vehicles, recharge a vehicle, upgrade a rider to premium, advance the clock and run a security sweep.

### Overdue rides

A security sweep checks active rides, including at program startup. At 24 hours or more, it marks the vehicle Missing, blacklists the rider, freezes the wallet and blocks access to the linked NexVault account. It also creates a local report named `police_report_<rider ID>.txt`.

To demonstrate this safely, use a separate copy of the project data. Start a ride, log out, sign in as an EcoRide administrator, advance the clock by 24 hours and run **Security sweep**. The shared clock affects all active rides.

## How the code is organized

All application code lives in [Ecoride.cpp](Ecoride.cpp).

| OOP concept | Example in the program |
| --- | --- |
| Inheritance | Scooter and Car inherit from Vehicle. LuxuryCar inherits from Car. Rider and Admin inherit from User. |
| Polymorphism | The ride code calls overridden methods through a Vehicle pointer to get the correct price, range and discount. |
| Encapsulation | Wallet methods manage the balance and frozen state. Account checks a private PIN through checkPin(). |
| Composition | Each Rider contains a Wallet object. |
| Friend class | AccountSaver can read the private account PIN when saving a bank record. |

## Saved data

| File | Contents |
| --- | --- |
| `vehicles.txt` | Fleet records, battery levels, locations and statuses |
| `riders.txt` | Rider profiles, linked bank IDs, wallets and active rides |
| `accounts.txt` | NexVault accounts, account types and balances |
| `admins.txt` | Administrator login records |
| `clock.txt` | Time added to the simulation clock |

If the program cannot open `vehicles.txt` at startup, it generates and saves demo data. Keep the five files together when moving or backing up a session. The project stores PINs in plain text, so use fictional credentials for demonstrations.

## Team

| Member | Student ID |
| --- | --- |
| Ashan Ahmed Nauman | 70189107 |
| Muhammad Usman Afandi | 70188870 |
| Hasan Ahmed Ansari | 70188886 |
| Huma Gul | 70189380 |
| Mahnoor Sahi | 70189376 |
