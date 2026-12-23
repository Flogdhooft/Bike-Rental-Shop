# Bike-Rental-Shop

Interactive Bash script managing bike rentals, returns, and customer records against the `bikes` PostgreSQL database, built for the **Build a Bike Rental Shop** module from the freeCodeCamp Relational Databases curriculum.

## Repository Contents

| File | Description |
| :--- | :--- |
| `bike-shop.sh` | Interactive CLI script (`MAIN_MENU`, `RENT_MENU`, `RETURN_MENU`, `EXIT`) executing `SELECT`, `INSERT`, and `UPDATE` queries via `psql`. |
| `bikes.sql` | PostgreSQL dump generated with `pg_dump` containing the schema (`bikes`, `customers`, `rentals`) and seed data for the `bikes` database. |
| `.gitattributes` | Enforces `LF` line endings for `.sh` scripts across platforms. |

## Database Structure Example

```
bikes=> \d bikes
                                      Table "public.bikes"
  Column   |         Type          | Collation | Nullable |                Default
-----------+-----------------------+-----------+----------+----------------------------------------
 bike_id   | integer               |           | not null | nextval('bikes_bike_id_seq'::regclass)
 type      | character varying(50) |           | not null |
 size      | integer               |           | not null |
 available | boolean               |           | not null | true
Indexes:
    "bikes_pkey" PRIMARY KEY, btree (bike_id)
Referenced by:
    TABLE "rentals" CONSTRAINT "rentals_bike_id_fkey" FOREIGN KEY (bike_id) REFERENCES bikes(bike_id)
```

## Prerequisites

- **PostgreSQL** (`psql` and `pg_dump`) installed and running.
- A **Bash** environment (Linux, macOS, WSL, or Git Bash on Windows).
- **Git** installed to clone the repository.

## Installation & Usage

1. Clone the repository and enter the project directory:
   ```bash
   git clone https://github.com/Flogdhooft/Bike-Rental-Shop.git
   cd Bike-Rental-Shop
   ```

2. Restore the `bikes` database from the SQL dump (make sure the `freecodecamp` role exists in PostgreSQL):

   ```bash
   psql -U postgres < bikes.sql
   ```

3. Make `bike-shop.sh` executable and run it:

   ```bash
   chmod +x bike-shop.sh
   ./bike-shop.sh
   ```
