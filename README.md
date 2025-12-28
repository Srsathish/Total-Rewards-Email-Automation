# Total Rewards Email Automation

## 📌 Project Overview
Total Rewards Email Automation is an automated HR workflow designed to distribute **personalized Total Rewards statements** to employees.  
The solution leverages **Power Automate** to integrate with HR data sources, generate PDF reward statements, and send customized emails securely and efficiently.

This automation eliminates manual effort, reduces errors, and improves compliance during compensation and rewards cycles.

---

## 🧩 Business Problem
- Manual creation and distribution of Total Rewards emails
- High risk of incorrect compensation communication
- Time-consuming HR processes during reward cycles
- No automated approval or audit tracking

---

## ⚙️ Solution Summary
An end-to-end automated workflow was implemented using **Power Automate** to:
- Fetch employee compensation data
- Generate personalized Total Rewards PDFs
- Send customized emails to employees
- Support manager approvals and audit logging


## 🔄 Workflow Automation Steps
1. **Trigger**
   - Scheduled or manual trigger during reward cycles

2. **Data Integration**
   - Fetch employee compensation data from:
     - SharePoint
     - CSV files
     - HR systems (UKG via API)

3. **Data Processing**
   - Filter employee-specific records
   - Validate compensation details

4. **Document Generation**
   - Generate **personalized PDF Total Rewards statements**

5. **Approval Workflow (Optional)**
   - Send statements to managers for approval
   - Proceed only after approval

6. **Email Automation**
   - Send customized emails with:
     - Personalized greeting
     - Compensation breakdown
     - PDF attachment

7. **Audit & Logging**
   - Log email status and delivery confirmation

---

## 🛠️ Technologies Used
- Power Automate  
- SharePoint  
- HR Systems (UKG)  
- CSV / API Integrations  
- Outlook
  
---

## 🎯 Key Learnings
- Power Automate can handle complex HR workflows
- Dynamic PDF generation improves personalization
- Automation enhances compliance and audit readiness
