# Cinema Ticket Booking Kotlin Program

A console-based Kotlin application that simulates a simple cinema ticket booking system. This program manages seat selection, ticket pricing, and statistical reporting for a cinema hall.

---

## Features

- Enter the number of rows and seats per row to set up the cinema.
- View the seating arrangement showing available (`S`) and booked (`B`) seats.
- Purchase tickets by specifying a row and seat number.
- Prevents booking of already purchased seats and invalid input.
- Calculates ticket prices based on cinema size and seating position:
  - $10 for all seats if total seats <= 60.
  - For larger cinemas, front half rows are $10, others $8.
- Displays statistics:
  - Number of tickets purchased.
  - Percentage of seats sold.
  - Current income from purchases.
  - Total potential income from all seats.


## Usage

- Input the cinema layout dimensions (rows, seats).
- From the menu:
  - Press `1` to display the seating chart.
  - Press `2` to buy a ticket (enter row and seat number).
  - Press `3` to view sales statistics.
  - Press `0` to exit the program.
- On buying a ticket, the program checks for valid input and seat availability.
- After each action, the menu is displayed again until you choose to exit.

---

## Code Details

- `main()`: Initializes the seating chart with all seats available (`S`).
- `helper()`: Displays the menu and routes commands.
- `helper2()`: Handles seat selection, availability checks, and price calculation.
- Uses a mutable list of mutable lists of characters to represent the seating layout.
- Tracks number of purchased tickets and current income in an integer array.


