# 🔍 Scanning Metadata

Don't know which table a column lives on? **Scan** searches the whole environment at once.

---

## ▶️ Running a Scan

1. Type at least two characters in the **Scan** box in the toolbar.
2. Press **Enter** or click **Scan**.

A scan looks in:

- The **display name**, **logical name**, **schema name** and **description** of every table and column.
- The labels of all **choice values**. Typing a number also finds choice values with that value.

Helper columns (the name and yomi columns that mirror a lookup, choice or owner column) are left out.

---

## ⏱️ First Scan

The first scan loads the columns of **all** tables, which can take a while on large environments.
After that the metadata is cached, so later scans are instant until you press **Refresh**.

---

## 📑 Scan Results

Each result shows the table, the kind of match (**table**, **column** or **choice value**), its names and type, and **what matched**.

- Pick a kind in the dropdown to show only tables, columns or choice values.
- **Double-click** a result, or select it and press **Enter**, to open it. A column result opens its table on the **Columns** tab with that column selected.
- **Back to scan results** in the table overview takes you back to the list.
- **Export** writes the visible results to a CSV file.
- **Right-click** a result to copy its logical name, its table's logical name or the matched text.

---

## ⚠️ Notes

- A scan shows at most **5000 results**. Refine the search if you hit the limit.
- The search is not case sensitive and matches any part of a name, for example `vat` finds `nrq_vatnumber`.
