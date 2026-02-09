# Automating Blank Row Insertion for Sheet using Python

This repository contains a **Python script** that downloads a **Google Sheet as CSV**, inserts **blank rows after each existing row**, and saves the result as an **Excel (.xlsx) file**.

This script is useful when you need extra space between rows for **manual entry, annotation, review, or printing**.

---

## 📌 Features

- Download a public Google Sheet as CSV (no authentication required)
- Load data using **pandas**
- Insert **20 blank rows after every original row**
- Export the result to:
  - `sheet_with_blank_rows.xlsx`
- Simple, linear, beginner-friendly script

---

## 🧠 How It Works

1. Build a Google Sheets CSV export URL  
2. Download the CSV using `requests`  
3. Load the data into a pandas DataFrame  
4. Insert blank rows after each row  
5. Save the expanded data as an Excel file  

---

## ⚙️ Requirements

- Python 3.8+
- Internet connection

### Python Libraries

```bash
pip install pandas requests openpyxl
```

---

## 🚀 Usage

### 1. Clone the repository

```bash
git clone https://github.com/atiqrazak/<your-repo-name>.git
cd <your-repo-name>
```

---

### 2. Update the Google Sheet ID

Edit the script:

```python
sheet_id = 'YOUR_GOOGLE_SHEET_ID'
```

> The Google Sheet must be **public (Viewer access)**.

---

### 3. Run the script

```bash
python google_sheet_to_excel.py
```
### Change number of blank rows (optional)

```python
for i in range(20):
```

---

### 4. Output

After running, the script will generate:

```text
sheet_with_blank_rows.xlsx
```
### Change output filename (optional)

```python
output_filename = 'sheet_with_blank_rows.xlsx'
```

Each original row will be followed by **20 blank rows**.


---

## ⚠️ Notes

- Large Google Sheets may use more memory due to row expansion
- Formatting from Google Sheets is **not preserved**
- Script assumes a **single-sheet CSV export**

