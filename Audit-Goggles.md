# 👓 Audit Goggles

**Audit Goggles** is an [XrmToolBox](https://www.xrmtoolbox.com) tool designed to make it easier to **review and analyze audit history** in Microsoft Power Platform **Dataverse** environments.

It provides an intuitive user interface for loading, filtering, and exploring **audit records** and **entity changes**, helping you quickly understand what changed, when, and by whom.

---

## ⚙️ Overview

Audit Goggles allows you to:

- Add **Audit Records** for entities you want to review.  
- Load **Entity Audits** for those records.  
- Sort, filter, and customize displayed audit data.  
- Integrate with **FetchXML Builder** for advanced record selection.

---

## 🧩 Entity Audit Behavior

Depending on the entity’s audit configuration in Dataverse, Audit Goggles will show different levels of detail:

### 🟢 Audit-Enabled Entities
- Audit data is displayed for all **Audit-Enabled attributes** (fields).  
- You can see a full history of changes, including **who** made them and **when**.

### ⚪ Non–Audit-Enabled Entities
- Only basic audit events are available:
  - A **Create** operation on the record’s **Created On** date.  
  - An **Update** operation on the record’s **Modified On** date.  
- No field-level change details will be shown.

---

## 🚀 Getting Started

1. Add Audit Records using the [**Adding Audit Records**](Audit-Goggles-Adding-Audit-Records) feature.  
2. Load the corresponding audit data using [**Loading Entity Audits**](Audit-Goggles-Loading-Entity-Audits).  
3. Use filters, sorting, and column selection to refine your view.

---

## 🧠 Tip

If you’re not seeing detailed audit history, verify that:
- The **entity** is enabled for auditing.  
- The specific **attributes** you want to track are also audit-enabled in Dataverse.
