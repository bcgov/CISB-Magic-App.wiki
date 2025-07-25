# 🎒 Backpack Item Inventory Scope

## 📌 Why are we building this application?
(Especially since we have the working CHEFS form)

---

## 🔄 Current vs Future State

**Current:**  
Individual team inventory Excel workbooks are uploaded to a SharePoint – these documents are used minimally and inconsistently.

📎 [Backpack and Health Items Tracker](Backpack.and.Health.Items.Tracker.xlsx)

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

## 🔐 Roles and Access

### CISB Users

#### Community Integration Specialists
- Can receive an order  
- Can remove items from storage  
- Can return items to storage  
- Can redistribute to another office  
- Can complete an inventory count  

#### Admin and Asset Administrators (AAA – 3 staff)
- All permissions of CI Specialists  
- Can remove and return inventory on behalf of someone else (e.g., CI Specialist or Supervisor)  

#### Supervisors and Assistant Supervisors
- All permissions of AAA  
- Can override the inventory count in the event of a discrepancy  

#### Managers of Service Delivery
- All permissions of Supervisors  
- Can override the inventory count in the event of a discrepancy  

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

2. **Reconciled By (IDIR)**  

3. **Notes**  

---

## ⚙️ Functionality

The application should have the ability to:

- Track by case or box and individual quantities of items (e.g. 1 case of ensure may have 24 bottles – staff remove individual items)
- Track inventory received from OSB  
- Track inventory removed by staff  
- Track inventory returned by staff  
- Produce reports and export data in an Excel book or similar (not PDF reports)
- Support Role based access (CI Specialists, Managers, AAA, etc)

---

### Regular CISB Staff Should Be Able To:
- Update inventory count  
- Attach a form (e.g. packing slip from order received)  

### Designated Staff Should Be Able To:
- Access the backend of the tool (for purposes like reporting, etc.)  
- Filter inventory data by product, category, province, team, office, and IDIR  
- Enter an estimated price  

### Leadership Should Be Able To:
- Access an audit log