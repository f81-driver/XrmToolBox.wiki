# 📝 Adding Audit Records

> **Important:** There is a limit of **100 Audit Records** that can be active at any time.

**Adding Audit Records** allows you to specify which records you want to review audit history for.  
You can add records using several convenient methods.

---

## From the Entity List or Click the Add button

1. In the **Entity List** on the left panel(1), locate the entity you want to review.  Or click the Add button(2).  
![Add from Entity List](https://raw.githubusercontent.com/f81-driver/XrmToolBox/main/docs/images/overview.jpg)  

2. A dialog will appear allowing you to enter one or more **record IDs (GUIDs)**.  
One GUID per line.  
![Input guids, one per line](https://raw.githubusercontent.com/f81-driver/XrmToolBox/main/docs/images/AddAuditRecord.png)  
3. Click **OK** to confirm and load those records for audit review.



---

## Using FetchXML Builder

If you have the **FetchXML Builder** tool installed:

1. Build your FetchXML query in **FetchXML Builder**.  

2. Send the results back to **Audit Goggles** to add the Audit Records from the query result.  
![FetchXML Builder Integration](https://raw.githubusercontent.com/f81-driver/XrmToolBox/main/docs/images/FetchXMLBuilder.png)  

---

## ⚠️ Notes

- A maximum of **100 records** can be added at once.  
- Each record must have a valid **primary key (GUID)**.  
