# App-Creation-and-Deployment
This project had us design and deploy an app that centralizes this information for easy access by managers

#  Sales Dashboard App

##  Overview
The **Sales Dashboard App** is a custom Salesforce Lightning app built for **BrightTech Solutions**.  
Its purpose is to centralise sales insights for managers, enabling them to:

- Monitor **sales performance** in real time
- Track **leads and opportunities**
- Identify **underperforming areas** at a glance
- Access key records quickly through a unified dashboard

This project was designed using **Lightning App Builder**, **Reports**, and **Dashboards**, and deployed in **Lightning Experience** with role-based access.

---

## 🛠 Features
- **Custom Lightning App**: Named *Sales Dashboard*, with standard and custom tabs  
- **Tabs Included**:
  - Leads  
  - Opportunities  
  - Accounts  
  - Custom objects from Section 2 (e.g., `Sales_Targets`, `Regional_Performance`)  
- **Custom Home Page**:
  - Dashboard component embedding a Sales Performance Dashboard
  - Key report charts (pipeline, win/loss, lead status)
  - Recent records and quick KPIs
  - Assistant & activity tracking
- **Navigation Menu**: Intuitive order for easy access  
- **Access Control**: Shared with a test user profile for validation  

---

##  Dashboard Components
The central dashboard is built from custom reports and provides actionable insights:

1. **Pipeline Health**  
   - *Opportunities by Stage* → Funnel chart  
   - Visualises overall sales pipeline

2. **Win Rate**  
   - *Closed Won vs Closed Lost* → Donut chart  
   - Highlights success ratio and underperforming deals

3. **Lead Conversion Health**  
   - *Leads by Status* → Bar chart  
   - Tracks where leads are in the sales funnel

4. **Target Progress**  
   - *Target vs Actual* → Gauge chart  
   - Monitors progress toward quarterly/annual goals

5. **Team/Regional Performance**  
   - *Opportunities by Owner/Region* → Bar chart  
   - Identifies top performers and regions that need attention  

---

##  Page Layout
The custom Home Page was designed with a **two-column layout** for balance:

- **Top Row**: KPI metrics (Gauge + Donut chart)  
- **Middle Row**: Pipeline funnel chart  
- **Bottom Row**: Leads by Status & Top Performers bar charts  
- **Side Components**: Recent Records, Assistant, Activity Timeline  

---

##  Deployment Steps
1. Created a **Lightning App**: *Sales Dashboard*  
2. Added navigation tabs: Leads, Opportunities, Accounts, and custom objects  
3. Built **reports** and **dashboard components** for KPIs and insights  
4. Designed a **custom home page** in Lightning App Builder with charts, dashboards, and recent records  
5. Configured **App Navigation Menu** for quick access  
6. Activated the page and deployed in **Lightning Experience**  
7. Shared the app with a **test user profile** to confirm visibility & access  

---

##  Screenshots
> _(Replace placeholders with actual screenshots once captured)_

- App Manager setup  
  ![App Manager Setup](./screenshots/app-manager.png)  

- Navigation Menu configuration  
  ![Navigation Menu](./screenshots/navigation-menu.png)  

- Custom Home Page in Lightning App Builder  
  ![Home Page Builder](./screenshots/home-page-builder.png)  

- Sales Dashboard view (Pipeline, KPIs, Leads, Win/Loss)  
  ![Sales Dashboard](./screenshots/sales-dashboard.png)  

- Test user access verification  
  ![Test User Access](./screenshots/test-user.png)  

---

##  Access & Permissions
- Dashboard and reports stored in a shared folder: **Sales Dashboard**  
- User permissions ensured via profile assignment (Leads, Opportunities, Accounts, and custom objects)  
- Component visibility rules applied where necessary  

---

##  Repository Structure
```bash
sales-dashboard-app/
├── README.md
├── screenshots/
│   ├── app-manager.png
│   ├── navigation-menu.png
│   ├── home-page-builder.png
│   ├── sales-dashboard.png
│   └── test-user.png
