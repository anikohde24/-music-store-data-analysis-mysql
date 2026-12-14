# 🎵 Music Store Data Analysis (SQL)

## 📌 Project Overview
This project explores and analyzes a digital music store database (`music_database`) using **MySQL**. Using a dataset of 11 core relational tables, the objective is to answer key business questions—ranging from basic data retrieval to complex multi-table joins, Common Table Expressions (CTEs), and window functions—to uncover insights into customer purchasing behavior, top-performing artists, popular genres, and revenue trends across different regions.

---

## 🗂️ Database Schema & ER Diagram
The database schema consists of **11 interconnected tables**: `employee`, `customer`, `invoice`, `invoice_line`, `track`, `album`, `artist`, `genre`, `media_type`, `playlist`, and `playlist_track`.

![Database ER Diagram](music%20store%20data/schema_diagram.png)

---

## 📁 Repository Structure
```text
├── README.md                        # Project documentation
├── music_store_schema.mwb           # MySQL Workbench database model file
├── music_store_queries.sql          # Core business analysis queries (Basic, Moderate, Advanced)
└── music store data/                # Raw CSV datasets & Schema Diagram
    ├── schema_diagram.png           # Entity-Relationship Diagram
    ├── album.csv                    # Album records
    ├── album2.csv                   # Secondary album dataset
    ├── artist.csv                   # Artist records
    ├── customer.csv                 # Customer profiles and locations
    ├── employee.csv                 # Employee hierarchy and details
    ├── genre.csv                    # Music genre classifications
    ├── invoice.csv                  # Customer invoice headers
    ├── invoice_line.csv             # Itemized invoice purchases
    ├── media_type.csv               # Audio file format types
    ├── playlist.csv                 # Playlist metadata
    ├── playlist_track.csv           # Bridge table linking playlists and tracks
    └── track.csv                    # Song details (duration, size, price)
```

---

## 🔍 Business Questions & Analysis Covered

### 🟢 Basic Analysis
* **Senior-Most Employee:** Identified the highest-ranking employee based on job title levels.
* **Invoice Distribution by Country:** Determined which countries generate the highest volume of invoices.
* **Top Invoice Values:** Extracted the top 3 highest invoice totals.
* **Top Revenue City:** Calculated total invoice revenue per city to identify the best location for hosting a promotional music festival.
* **Best Customer:** Found the single highest-spending customer across the entire database.

### 🟡 Moderate Analysis
* **Rock Music Listeners:** Extracted contact details (`first_name`, `last_name`, `email`) of all customers who listen to Rock music, ordered alphabetically by email.
* **Top 10 Rock Bands:** Ranked the top 10 artists based on the total number of Rock tracks produced.
* **Above-Average Track Lengths:** Filtered tracks whose duration (in milliseconds) exceeds the database average.

### 🔴 Advanced Analysis
* **Customer Spending on Top Artist:** Used a Common Table Expression (CTE) to identify the highest-earning artist and calculated how much each customer spent on that specific artist.
* **Most Popular Genre by Country:** Applied `ROW_NUMBER()` window functions partitioned by country to identify the top-selling music genre in every region.
* **Top Customer per Country:** Used recursive CTEs to determine the highest-spending customer(s) in each country, including ties.

---

## 🛠️ Tools & SQL Concepts Used
* **Database Engine:** MySQL
* **Modeling & IDE:** MySQL Workbench (`.mwb` schema design & querying)
* **SQL Techniques:**
  * Data Filtering & Sorting (`WHERE`, `ORDER BY`, `LIMIT`, `LIKE`)
  * Aggregations & Grouping (`COUNT`, `SUM`, `AVG`, `GROUP BY`)
  * Multi-Table Joins (`INNER JOIN` across up to 5 tables)
  * Subqueries & Common Table Expressions (`WITH`, `WITH RECURSIVE`)
  * Window Functions (`ROW_NUMBER() OVER(PARTITION BY ...)`)

---

## 🚀 How to Run This Project
1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   ```
2. **Create the Database & Import Data:**
   * Open **MySQL Workbench** and create a new schema named `music_database`.
   * Open `music_store_schema.mwb` to view the schema relationships, and use the **Table Data Import Wizard** to import the CSV files located inside the `music store data/` folder.
3. **Execute the Queries:**
   * Open `music_store_queries.sql` in MySQL Workbench and run the queries sequentially.