# 📝 Adding Audit Records

> **Important:** There is a limit of **100 Audit Records** that can be active at any time.

The **Add Audit Records** feature allows you to specify which records you want to review audit history for.  
You can add records using several convenient methods.

---

## From the Entity List or Click the Add button

1. In the **Entity List** on the left panel(1-, locate the entity you want to review.  Or click the Add button(2).
2. A dialog will appear allowing you to enter one or more **record IDs (GUIDs)**.  
One GUID per line. 
3. Click **OK** to confirm and load those records for audit review.

![Add from Entity List](https://2.gravatar.com/userimage/273497248/8dcdfb97fcf8bc4ab87162fee85e59a1?size=800)

---

## 2 ➕ Using the Add Button

1. Click the **Add** button on the toolbar.  
2. Select the **entity** you want to add audit records for.  
3. Enter one or more **record GUIDs** in the dialog.  
4. Click **OK** to add them to the list.

![Add Button Dialog](images/add-dialog.png)

---

## 3 🔍 Using FetchXML Builder

If you have the **FetchXML Builder** tool installed:

1. Build your FetchXML query in **FetchXML Builder**.  
2. Use the **Audit Goggles integration** to import the query results.  
3. Select the records you want to review and add them directly to the Audit Goggles record list.

![FetchXML Builder Integration](images/fetchxml-integration.png)

---

## ⚠️ Notes

- A maximum of **100 records** can be added at once.  
- Each record must have a valid **primary key (GUID)**.  
- The audit data will be loaded once records are added successfully.

---

✅ *Tip:* Combine this feature with **filters** and **sorting** to streamline your audit review workflow.
