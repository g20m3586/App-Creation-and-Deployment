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

##  Features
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

2. **Lead Conversion Health**  
   - *Leads by Status* → Bar chart  
   - Tracks where leads are in the sales funnel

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


- App Manager setup
  
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1cba1082-d053-44b2-82e8-7ee0e97c073d" />
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/447fdfbd-e9d6-49a4-ba94-1749494009ce" />

  

- Navigation Menu configuration
  
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ffbdf876-cca4-4ab5-98cd-90ef0ae9d0a7" />

- Custom Home Page in Lightning App Builder
  
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/97d39a41-2386-476d-a2b9-5cb468004690" />
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/667ce326-2193-4f48-b6cc-321c9240a220" />



- Sales Dashboard view (Pipeline, KPIs, Leads, Win/Loss)
  
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9749cce7-2e0d-46d9-8e6c-2b1dfcca2b5a" />
 ---

##  Access & Permissions
- Dashboard and reports stored in a shared folder: **Sales Dashboard**  
- User permissions ensured via profile assignment (Leads, Opportunities, Accounts, and custom objects)  
- Component visibility rules applied where necessary  
