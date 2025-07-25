# 🎒 Backpack Item Inventory Scope

## 📌 Why are we building this application?
(Especially since we have the working CHEFS form)

---

## 🔄 Current vs Future State

**Current:**  
Individual team inventory Excel workbooks are uploaded to a SharePoint – these documents are used minimally and inconsistently.

**Future:**  
A mobile and tablet friendly solution where staff can easily update inventory counts. The solution will easily be able to get a provincial view of inventory, a team view, an office view, and a view by product. The qualified receiver can add incoming items from the centralized purchasing team, and CISB staff will update the inventory when they add or remove items.

---

## 💻 Target Devices

- Mobile  
- Laptop  
- Surface Pro (tablet)  

---

## 👥 End Users

- All CISB staff (~250 staff)  
- Designated CISB Backend team (< 20 staff)  

---

## 👓 Different Views

The system should allow users to see inventory broken down in multiple ways:

- **Provincial View** → Totals for all of B.C.  
- **Team View** → Totals for a specific CISB team  
- **Office View** → What’s available at a specific physical office  
- **Product View** → Totals by item (e.g., socks, Ensure bottles, sleeping bags)  

*Designated CISB staff have access to the back end of the tool for reporting purposes (< 20 staff).*

---

## 📊 Data Fields

### 📥 Data Captured from CI Specialists

1. **Date Received / Date Removed**  
2. **Received By (IDIR) / Removed By (IDIR)**  
3. **Product**  
4. **Quantity Received / Quantity Removed**  
5. **Office Number**  
6. **Area of Focus**  
   - The focus of work will be listed when staff remove items (e.g., Friendship Centre, encampment response, complex care housing, street outreach)  
   - *Include a multi-select option*

---

### 🔍 Audit Log Fields

1. **Date**  
   Represents the date on which the inventory tracking was done by the CI Specialist user  
   *May only be part of the audit log*

2. **Reconciled By (IDIR)**  
   *May only be part of the audit log*

3. **Notes**  
   *May only be part of the audit log*

---

## ⚙️ Functionality

The application should have the ability to:

- Track inventory received from OSB  
- Track inventory removed by staff  
- Track inventory returned by staff  
- Produce reports and export data in an Excel book or similar (not PDF reports)

---

## 🔧 Permissions

### Regular CISB Staff Should Be Able To:
- Update inventory count

### Designated Staff Should Be Able To:
- Access the backend of the tool (for purposes like reporting, etc.)  
- Filter inventory data by product, category, province, team, office, and IDIR