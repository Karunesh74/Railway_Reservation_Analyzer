# Railway Reservation Analyzer (PS 76)

## Student Details
- **Name:** Karunesh Baghwar
- **Class/Section:** SA16 section-M
- **ERP:** RU-26-00283

A Python program that reads railway booking data from a CSV file and shows how many bookings each train has and how much revenue each train earns. It also shows how much revenue each travel class earns. The results are also shown as bar charts.

## What the program does

- Reads `bookings.csv` using Pandas
- Shows the number of valid records analysed
- Skips rows that have an invalid fare and prints a warning for them
- Shows **bookings per train** with a bar chart
- Shows **revenue per train** (only Confirmed tickets) with a bar chart
- Shows a **status summary** (Confirmed, Waiting and Cancelled tickets)
- Shows **class-wise revenue** (only Confirmed tickets) with a bar chart (future scope implemented)
- Shows an error message instead of crashing if the file is missing, empty or not a proper CSV file, or if a required column is missing

## Future scope implemented

**Class-wise revenue analysis:** the program groups the Confirmed tickets by travel class (SL, 3A, 2A, CC, EC and so on) and shows the revenue and the number of confirmed tickets for each class, along with a bar chart. This shows which class earns the most revenue.

## Technologies used

- Python 3
- Pandas
- Matplotlib

## Project files

| File | Description |
|---|---|
| `one.py` | Main program |
| `bookings.csv` | Sample data (10 rows) |
| `one.csv` | Test data: `bookings.csv` with only one data row (Test Case 2) |
| `extra.csv` | Test data: `bookings.csv` plus one row with an invalid fare (Test Case 3b) |
| `Summary.md` | Project summary with test case screenshots |

## Input file format

The CSV file must have these 5 columns:

```
PNR,Train,Class,Fare,Status
1001,Shatabdi,CC,950,Confirmed
1002,Shatabdi,CC,950,Confirmed
1003,Shatabdi,EC,1800,Waiting
```

`Status` can be Confirmed, Waiting or Cancelled.
The program uses the columns `PNR`, `Train`, `Fare` and `Status`. If one of these is missing, it shows an error message. The `Class` column is needed only for the class-wise revenue option.

## How to run

1. Install Python 3 from python.org
2. Install the required libraries:
   ```
   pip install pandas matplotlib
   ```
3. Keep `one.py` and `bookings.csv` in the same folder
4. Run the program:
   ```
   python one.py
   ```
   On Windows you can also use `py one.py`.
5. When it asks for the file name, press Enter to use `bookings.csv`, or type another file name.
6. Choose an option from the menu. You can type the number or the name of the option.

## Menu

```
1. Bookings per train
2. Revenue per train
3. Status summary
4. Class-wise revenue
5. Exit
```

After a bar chart opens, close the chart window to come back to the menu.

## Sample output

**Bookings per train**

```
Gondwana : 4
Rajdhani : 3
Shatabdi : 3
Total bookings: 10
```

**Revenue per train (Confirmed tickets only)**

```
Rajdhani : Rs. 4100
Gondwana : Rs. 2540
Shatabdi : Rs. 1900
Total confirmed revenue: Rs. 8540
```

**Class-wise revenue (Confirmed tickets only)**

```
3A : Rs. 3200 (2 confirmed tickets)
2A : Rs. 2400 (1 confirmed tickets)
CC : Rs. 1900 (2 confirmed tickets)
SL : Rs. 1040 (2 confirmed tickets)
Total confirmed revenue: Rs. 8540
```

## Test cases

| Test case | Input | Expected result |
|---|---|---|
| 1. Normal input | `bookings.csv`, Bookings per train | Gondwana 4, Rajdhani 3, Shatabdi 3, total 10, bar chart with 3 bars |
| 2. Minimum input | `bookings.csv` with only one data row, Revenue per train | Shatabdi Rs. 950, total Rs. 950, bar chart with 1 bar |
| 3a. Missing file | `missing.csv` | `Error: File 'missing.csv' not found.` |
| 3b. Invalid fare | `bookings.csv` with the sample rows plus the extra row `1011,Gondwana,SL,abc,Confirmed` | `Warning: Row with PNR 1011 skipped - invalid fare.` and `Valid records analysed: 10` |
| 4. Different valid scenario | `bookings.csv`, Revenue per train | Rajdhani Rs. 4100, Gondwana Rs. 2540, Shatabdi Rs. 1900, total Rs. 8540 |
| 5. Future scope | `bookings.csv`, Class-wise revenue | 3A Rs. 3200, 2A Rs. 2400, CC Rs. 1900, SL Rs. 1040, total Rs. 8540, bar chart with 4 bars |

### Additional checks (error handling)

| Input | Result |
|---|---|
| Empty file | `Error: File 'empty.csv' is empty.` |
| File that is not a proper CSV | `Error: File 'bin.csv' is not a proper CSV file.` |
| File without the `Fare` column | `Error: Missing column(s) in file: Fare` |
| File without the `Class` column, option 4 | `Error: Missing column(s) in file: Class` |

## Concepts used

Functions, loops, conditional statements, file handling, error handling (`os.path.exists`, `try/except`), Pandas (CSV reading, filtering, `groupby`), and Matplotlib bar charts.
