# 📋 Browsing Tables

Pick a table in the list on the left to see its details on the right.

---

## 🗂️ Table List

- **Filter** on display name, logical name, schema name or type code.
- **Category**: all tables, custom, system, activity, audit enabled or intersect tables.
- **Sort** on display name or logical name.
- **Favorites**: hover a table and click the ☆ star to pin it to the top of the list.
- **Right-click** a table to copy its logical, schema or display name.

The count below the list shows how many tables match.

---

## 🪪 Table Overview

The top of the details shows the key facts of the table:

- **Badges**: custom or system, managed or unmanaged, activity, intersect, and whether auditing is enabled.
- **Facts**: type code, logical name, schema name, entity set name, primary id, primary name and ownership.
  Click the copy icon next to a value to copy it.
- **Buttons**:
  - **Open in maker portal** opens the table in Power Apps.
  - **Open records** opens the records of the table in the browser.
  - **Back to scan results** returns to your last scan, see [**Scanning Metadata**](Meta-Scanner-Scanning-Metadata).

---

## 🧩 Columns

All columns of the table, with friendly **types** (Text, Lookup, Choice, Yes/No, ...) and **details** such as max length, lookup targets, number of choices and precision. The primary id and primary name columns are shown in bold.

- **Filter** on name or details, pick a **type**, or show **custom only**.
- **Show helper columns** also lists the name and yomi columns that only mirror a lookup, choice or owner column. They are hidden by default.
- Click a column header to **sort**.
- **Export** writes the visible columns to a CSV file.
- **Right-click** a column to copy its logical, schema or display name.

Select a column to see its **details** on the right: description, **choice values** (with their colors) and **all properties**.

---

## 🔗 Relationships

One-to-many, many-to-one and many-to-many relationships, with the related table, lookup column, intersect table and behavior (parental, referential, ...).

- **Filter** on name, related table or column, or pick a relationship type.
- **Double-click** a relationship to open the related table.

---

## 🔑 Keys, 🛡️ Privileges and 🧾 Properties

- **Keys**: the alternate keys of the table, with their columns and status.
- **Privileges**: each privilege and the access levels it supports (user, business unit, parent: child business unit, organization).
- **Properties**: every property of the table, with a filter. Right-click to copy a value.
