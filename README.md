# Foundations of Data Engineering – Assignment 3 & 4

## Project Overview

This project demonstrates web scraping, data extraction, data handling, and loading datasets into a Supabase PostgreSQL database using Python and Google Colab.

- **Assignment 3:** Web scraping and dataset creation for 8 different tasks.
- **Assignment 4:** Loading all 8 extracted datasets into Supabase, creating tables using Python, inserting records, and verifying the data.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Requests
- BeautifulSoup
- Pandas
- NumPy
- Matplotlib
- PostgreSQL
- Supabase
- Psycopg2

## Assignment 3 – Web Scraping Tasks

The following 8 datasets were extracted:

| No. | Task | Dataset |
|---:|---|---|
| 1 | Used Cars – CarDekho | Task1_CarDekho.csv |
| 2 | Men's Watches | JustWatches_Men_Under_20000.csv |
| 3 | Flipkart Televisions | Flipkart_Televisions.csv |
| 4 | OYO Chennai Hotels | OYO_Chennai_Hotels.csv |
| 5 | Bike Hire Chennai | Bike_Hire_Chennai_Dataset.csv |
| 6 | Flipkart 5G Mobiles | Flipkart_5G_Mobiles_Dataset.csv |
| 7 | Furniture – Secondhand Bazaar | Furniture_Dataset.csv |
| 8 | Best-Selling Books – Flipkart | Best_Selling_Books_Dataset.csv |

The extracted datasets were saved as CSV files for further processing.

## Assignment 4 – Loading Data into Supabase

### Objectives

1. Connect Python to the Supabase PostgreSQL database.
2. Read all 8 CSV datasets using Pandas.
3. Create the required database tables through Python code.
4. Insert the extracted records into their respective tables.
5. Verify the inserted records by comparing CSV and Supabase record counts.

### Supabase Tables Created

| No. | Supabase Table |
|---:|---|
| 1 | best_selling_books |
| 2 | bike_hire_chennai |
| 3 | flipkart_5g_mobiles |
| 4 | flipkart_televisions |
| 5 | furniture |
| 6 | justwatches |
| 7 | oyo_chennai_hotels |
| 8 | cardekho_used_cars |

### Data Verification Results

All 8 tables were successfully created, populated, and verified.

| Table | Records |
|---|---:|
| best_selling_books | 5 |
| bike_hire_chennai | 60 |
| flipkart_5g_mobiles | 24 |
| flipkart_televisions | 22 |
| furniture | 17 |
| justwatches | 16 |
| oyo_chennai_hotels | 20 |
| cardekho_used_cars | 29 |
| **Total** | **193** |

**Verification Status: PASS – All eight tables have the expected number of records.**

## How to Run the Project

1. Open the project notebook in Google Colab.
2. Install the required Python libraries.
3. Run the Assignment 3 web-scraping cells to generate the datasets, if needed.
4. Ensure all 8 CSV files are available.
5. Create a Supabase project.
6. Enter the Supabase database connection details in the notebook.
7. Run the Python cells to create all eight tables.
8. Insert the CSV records into the corresponding tables.
9. Run the verification cell to compare the CSV and Supabase record counts.
10. Check the tables using the Supabase Table Editor.

## Project Outcome

- Successfully completed 8 web-scraping tasks.
- Generated 8 CSV datasets.
- Connected Python to Supabase.
- Created 8 PostgreSQL tables using Python.
- Inserted 193 records into Supabase.
- Verified all 8 tables with PASS status.

## Conclusion

This project demonstrates the complete data engineering workflow, starting from web scraping and data extraction to storing datasets in a Supabase PostgreSQL database. All eight datasets were successfully loaded and verified.

---

**Project:** Foundations of Data Engineering  
**Assignments:** Assignment 3 – Web Scraping | Assignment 4 – Loading Data into Supabase  
**Status:** Completed
