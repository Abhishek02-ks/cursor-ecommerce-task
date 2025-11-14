# Generate synthetic e-commerce dataset files
_Exported on 11/14/2025 at 13:27:57 GMT+5:30 from Cursor (2.0.77)_

---

**User**

Generate synthetic e-commerce dataset files in CSV format. 

Create 5 files:1. users.csv with user_id, name, email, location.

2. products.csv  with product_id, name, category, price.

3. orders.csv with order_id, user_id, order_date.

4. order_items.csv with item_id, order_id, product_id, quantity.

5. payments.csv with payment_id, order_id, amount, method.

Generate around 5 -10 rows in each file with realistic synthetic data.

Output the content and save as CSV files in the project folder.

---

**Cursor**

```csv
user_id,name,email,location
U1001,Emily Carter,emily.carter@example.com,"New York, NY"
U1002,Mateo Singh,mateo.singh@example.com,"Austin, TX"
U1003,Sofia Ramirez,sofia.ramirez@example.com,"Chicago, IL"
U1004,Liam Nguyen,liam.nguyen@example.com,"Seattle, WA"
U1005,Ava Johnson,ava.johnson@example.com,"Denver, CO"
U1006,Noah Patel,noah.patel@example.com,"San Diego, CA"
U1007,Chloe Bennett,chloe.bennett@example.com,"Miami, FL"

```

```csv
product_id,name,category,price
P2001,Wireless Earbuds,Electronics,79.99
P2002,Smart Fitness Watch,Electronics,129.00
P2003,Ceramic Coffee Mug,Home & Kitchen,18.50
P2004,Organic Cotton Sheets,Home & Kitchen,89.00
P2005,Leather Backpack,Accessories,145.00
P2006,Running Shoes,Sporting Goods,110.00
P2007,Portable Projector,Electronics,299.00

```

```csv
order_id,user_id,order_date
O3001,U1001,2025-10-15
O3002,U1003,2025-10-16
O3003,U1002,2025-10-18
O3004,U1006,2025-10-19
O3005,U1004,2025-10-21
O3006,U1007,2025-10-22
O3007,U1005,2025-10-23

```

```csv
item_id,order_id,product_id,quantity
I4001,O3001,P2001,1
I4002,O3001,P2003,2
I4003,O3002,P2005,1
I4004,O3003,P2002,1
I4005,O3003,P2006,1
I4006,O3004,P2004,1
I4007,O3005,P2007,1
I4008,O3006,P2003,4
I4009,O3007,P2005,1

```

```csv
payment_id,order_id,amount,method
PM5001,O3001,116.99,Visa
PM5002,O3002,145.00,PayPal
PM5003,O3003,239.00,Mastercard
PM5004,O3004,89.00,Amex
PM5005,O3005,299.00,Visa
PM5006,O3006,74.00,PayPal
PM5007,O3007,145.00,Mastercard

```

Created and saved five CSV datasets with 5–9 realistic rows each in `C:\Users\hp` (project root). Contents:

```
1:8:users.csv
user_id,name,email,location
U1001,Emily Carter,emily.carter@example.com,"New York, NY"
U1002,Mateo Singh,mateo.singh@example.com,"Austin, TX"
U1003,Sofia Ramirez,sofia.ramirez@example.com,"Chicago, IL"
U1004,Liam Nguyen,liam.nguyen@example.com,"Seattle, WA"
U1005,Ava Johnson,ava.johnson@example.com,"Denver, CO"
U1006,Noah Patel,noah.patel@example.com,"San Diego, CA"
U1007,Chloe Bennett,chloe.bennett@example.com,"Miami, FL"
```

```
1:8:products.csv
product_id,name,category,price
P2001,Wireless Earbuds,Electronics,79.99
P2002,Smart Fitness Watch,Electronics,129.00
P2003,Ceramic Coffee Mug,Home & Kitchen,18.50
P2004,Organic Cotton Sheets,Home & Kitchen,89.00
P2005,Leather Backpack,Accessories,145.00
P2006,Running Shoes,Sporting Goods,110.00
P2007,Portable Projector,Electronics,299.00
```

```
1:7:orders.csv
order_id,user_id,order_date
O3001,U1001,2025-10-15
O3002,U1003,2025-10-16
O3003,U1002,2025-10-18
O3004,U1006,2025-10-19
O3005,U1004,2025-10-21
O3006,U1007,2025-10-22
O3007,U1005,2025-10-23
```

```
1:9:order_items.csv
item_id,order_id,product_id,quantity
I4001,O3001,P2001,1
I4002,O3001,P2003,2
I4003,O3002,P2005,1
I4004,O3003,P2002,1
I4005,O3003,P2006,1
I4006,O3004,P2004,1
I4007,O3005,P2007,1
I4008,O3006,P2003,4
I4009,O3007,P2005,1
```

```
1:7:payments.csv
payment_id,order_id,amount,method
PM5001,O3001,116.99,Visa
PM5002,O3002,145.00,PayPal
PM5003,O3003,239.00,Mastercard
PM5004,O3004,89.00,Amex
PM5005,O3005,299.00,Visa
PM5006,O3006,74.00,PayPal
PM5007,O3007,145.00,Mastercard
```

Data is ready for downstream analysis; let me know if you need additional attributes or different volumes.

```plaintext
1:8:users.csv
user_id,name,email,location
U1001,Emily Carter,emily.carter@example.com,"New York, NY"
U1002,Mateo Singh,mateo.singh@example.com,"Austin, TX"
U1003,Sofia Ramirez,sofia.ramirez@example.com,"Chicago, IL"
U1004,Liam Nguyen,liam.nguyen@example.com,"Seattle, WA"
U1005,Ava Johnson,ava.johnson@example.com,"Denver, CO"
U1006,Noah Patel,noah.patel@example.com,"San Diego, CA"
U1007,Chloe Bennett,chloe.bennett@example.com,"Miami, FL"
```

```plaintext
1:8:products.csv
product_id,name,category,price
P2001,Wireless Earbuds,Electronics,79.99
P2002,Smart Fitness Watch,Electronics,129.00
P2003,Ceramic Coffee Mug,Home & Kitchen,18.50
P2004,Organic Cotton Sheets,Home & Kitchen,89.00
P2005,Leather Backpack,Accessories,145.00
P2006,Running Shoes,Sporting Goods,110.00
P2007,Portable Projector,Electronics,299.00
```

```plaintext
1:7:orders.csv
order_id,user_id,order_date
O3001,U1001,2025-10-15
O3002,U1003,2025-10-16
O3003,U1002,2025-10-18
O3004,U1006,2025-10-19
O3005,U1004,2025-10-21
O3006,U1007,2025-10-22
O3007,U1005,2025-10-23
```

```plaintext
1:9:order_items.csv
item_id,order_id,product_id,quantity
I4001,O3001,P2001,1
I4002,O3001,P2003,2
I4003,O3002,P2005,1
I4004,O3003,P2002,1
I4005,O3003,P2006,1
I4006,O3004,P2004,1
I4007,O3005,P2007,1
I4008,O3006,P2003,4
I4009,O3007,P2005,1
```

```plaintext
1:7:payments.csv
payment_id,order_id,amount,method
PM5001,O3001,116.99,Visa
PM5002,O3002,145.00,PayPal
PM5003,O3003,239.00,Mastercard
PM5004,O3004,89.00,Amex
PM5005,O3005,299.00,Visa
PM5006,O3006,74.00,PayPal
PM5007,O3007,145.00,Mastercard
```

---

**User**

Write a Python script named load_to_sqlite.py that:

1. Creates a SQLite database file ecom.db

2. Reads the 5 CSV files (users, products, orders, order_items, payments)

3. Creates tables with matching schema

4. Inserts all rows into the database

Use pandas for reading CSV and sqlite3 for inserting.

---

**Cursor**

```python
import sqlite3
from pathlib import Path

import pandas as pd


BASE_DIR = Path(__file__).resolve().parent
DB_PATH = BASE_DIR / "ecom.db"

CSV_TABLE_MAP = {
    "users": "users.csv",
    "products": "products.csv",
    "orders": "orders.csv",
    "order_items": "order_items.csv",
    "payments": "payments.csv",
}


def load_csv_to_sqlite() -> None:
    missing = [name for name in CSV_TABLE_MAP.values() if not (BASE_DIR / name).exists()]
    if missing:
        raise FileNotFoundError(f"Missing CSV files: {', '.join(missing)}")

    with sqlite3.connect(DB_PATH) as conn:
        for table, filename in CSV_TABLE_MAP.items():
            csv_path = BASE_DIR / filename
            df = pd.read_csv(csv_path)
            df.to_sql(table, conn, if_exists="replace", index=False)
            print(f"Loaded {len(df)} rows into '{table}' table.")

    print(f"SQLite database created at: {DB_PATH}")


if __name__ == "__main__":
    load_csv_to_sqlite()

```

Added `load_to_sqlite.py` to automate loading the five CSVs into a new SQLite database.

- Script checks the CSVs exist, reads each via pandas, and writes them to `ecom.db` with matching table names (`users`, `products`, `orders`, `order_items`, `payments`) using sqlite3.
- Running `python load_to_sqlite.py` from `C:\Users\hp` will recreate `ecom.db` and print row counts for each table.

No lint issues detected. Let me know if you want schema tweaks or automated tests.

---

**User**

Write an SQL query that joins the users, orders, order_items, and products tables to generate a report showing:

user_name, order_id, product_name, quantity, price, total_amount

Return the result using Python or a standalone .sql file

---

**Cursor**

```sql
SELECT
    u.name AS user_name,
    o.order_id,
    p.name AS product_name,
    oi.quantity,
    p.price,
    oi.quantity * p.price AS total_amount
FROM orders AS o
JOIN users AS u ON o.user_id = u.user_id
JOIN order_items AS oi ON oi.order_id = o.order_id
JOIN products AS p ON oi.product_id = p.product_id
ORDER BY u.name, o.order_id, p.name;

```

Saved the joined report query in `order_report.sql`. It returns `user_name`, `order_id`, `product_name`, `quantity`, `price`, and `total_amount` (quantity × price) by joining `users`, `orders`, `order_items`, and `products`, ordered by user and order.

To run it against `ecom.db`:

```python
import sqlite3, pandas as pd
with sqlite3.connect("ecom.db") as conn:
    df = pd.read_sql_query(open("order_report.sql").read(), conn)
print(df)
```

Let me know if you’d prefer the query embedded in a Python script or need filters added.

```python
import sqlite3, pandas as pd
with sqlite3.connect("ecom.db") as conn:
    df = pd.read_sql_query(open("order_report.sql").read(), conn)
print(df)
```

