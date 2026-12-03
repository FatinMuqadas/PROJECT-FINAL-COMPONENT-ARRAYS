# PROJECT-FINAL-COMPONENT-ARRAYS
# Smart Travel Planner (Arrays, Functions & Linear Search)

A menu-driven, modular C++ console application built with functions, parallel 1D arrays, a 2D pricing matrix, and linear search. Users can explore destinations, look up destination-specific activity rates, plan customized trips, calculate itemized expenses, and evaluate total costs against their budget.

## Features
* **4-Option Interactive Menu:** Plan a complete trip, view all destination rates, search specific activity prices, or exit cleanly with input validation across all prompts.
* **Parallel Array Destination Catalog:** Stores base rates for **Murree**, **Hunza**, **Swat**, and **Naran** using parallel arrays for accommodation, round-trip transport, and daily meals.
* **2D Activity Pricing Matrix:** Uses a `4x5` two-dimensional array (`activityCost[DESTINATION][ACTIVITIES]`) so activity prices dynamically adjust based on the chosen destination.
* **Activity Cost Lookup (`linearSearch`):** Lets users search by destination name and activity name using linear search to check per-person rates before planning.
* **Duplicate-Free Activity Selection:** Tracks selected activities via a state array (`selected[5]`) to prevent selecting the same activity twice during a trip.
* **Automated Expense & Budget Analysis:** Calculates required rooms (`(travellers + 1) / 2`) and nights (`days - 1`), totals all expenses, and reports whether the trip is within or over budget in PKR.

## Destination & Activity Rates (PKR)

### Base Destination Rates
| Destination | Accommodation (per room/night) | Transport (per person, return) | Food (per person/day) |
| :--- | :---: | :---: | :---: |
| **Murree** | Rs. 9,000 | Rs. 4,000 | Rs. 3,000 |
| **Hunza** | Rs. 12,000 | Rs. 15,000 | Rs. 3,000 |
| **Swat** | Rs. 8,000 | Rs. 6,000 | Rs. 2,000 |
| **Naran** | Rs. 10,000 | Rs. 8,000 | Rs. 2,500 |

### Destination-Specific Activity Rates (per person)
| Destination | SightSeeing | Hiking | Boating | Museum | Adventure |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Murree** | Rs. 500 | Rs. 1,000 | Rs. 800 | Rs. 300 | Rs. 1,500 |
| **Hunza** | Rs. 700 | Rs. 1,200 | Rs. 1,500 | Rs. 400 | Rs. 2,000 |
| **Swat** | Rs. 400 | Rs. 900 | Rs. 1,000 | Rs. 350 | Rs. 1,800 |
| **Naran** | Rs. 600 | Rs. 1,500 | Rs. 1,200 | Rs. 300 | Rs. 2,200 |

## Program Architecture (Functions)
* `menuDisplay()` — Displays the 4-option main menu and validates user selection (`1–4`).
* `ViewDestination()` & `Destination()` — Displays parallel array destination rates and validates destination choice.
* `Travellers()` & `Days()` — Validates traveller count (`1–10`) and trip duration (`1–30` days).
* `Accommodation()`, `Food()`, `Transport()` — Computes individual expense categories from destination rate arrays.
* `Activities()` — Displays destination-specific activity prices from the 2D array, prevents duplicate picks, and scales cost by traveller count.
* `LookUpActivities()` & `linearSearch()` — Searches `destinationNames[]` and `activityNames[]` to retrieve exact activity rates from `activityCost[][]`.
* `budget()` & `TripSummary()` — Validates user budget, displays itemized expenses, and prints the remaining or exceeded PKR balance.

## How to Run
1. Save the source file as `SmartTravelPlanner.cpp` (rename from `final project.cpp.txt` if needed).
2. Open it in **Visual Studio** or compile using `g++`:
   ```bash
   g++ SmartTravelPlanner.cpp -o SmartTravelPlanner
   ./SmartTravelPlanner

