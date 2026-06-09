# My-Dashboard

# Life Sciences GenAI Journey — Executive Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-v2.154-yellow)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Life Sciences](https://img.shields.io/badge/Domain-Life%20Sciences-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Overview

An advanced executive-level Power BI dashboard built for a 
Life Sciences pharma client at Accenture. The dashboard tracks 
18 GenAI ideas across 5 pharma value chain processes — from 
ideation to live deployment — enabling senior leadership to 
monitor pipeline health and make data-driven investment decisions.

---

## Dashboard Pages

### Page 1 — Main Executive Dashboard
- 5 KPI cards — Total Ideas, Live, Pilot/PoC, 
  Assessment, Submitted
- Custom hexagon Pharma Value Chain visual
- Process Detail matrix table with L1/L2 hierarchy
- Ideas by Value Chain donut chart
- AI Technology mix column chart
- 4 dynamic AI Insight cards
- Status slicer for pipeline filtering

### Page 2 — Process Detail (Drill Through)
- Dynamic title showing selected process name
- Full idea-level matrix table with all 18 fields
- L2 Sub-Process donut chart
- AI Technology column chart
- Business Value bar chart
- 4 process-specific AI insight cards
- One-click back navigation to Page 1

---

## Data Sources

| File | Description | Records |
|------|-------------|---------|
| GenAI_Ideas.xlsx | All 18 GenAI idea records | 18 rows |
| BPM_Processes.xlsx | Pharma process hierarchy | L0, L1, L2 levels |

---

## Data Model

Relationship: Many-to-one
Join key: L1_Code

---

## DAX Measures

### KPI Measures
```dax
Total Ideas = COUNTROWS(GenAI)

Ideas Live = 
CALCULATE(COUNTROWS(GenAI), GenAI[Status] = "Live")

Ideas Pilot = 
CALCULATE(COUNTROWS(GenAI), GenAI[Status] = "Pilot/PoC")

Ideas Assessment = 
CALCULATE(COUNTROWS(GenAI), GenAI[Status] = "Assessment")

Ideas Submitted = 
CALCULATE(COUNTROWS(GenAI), GenAI[Status] = "Submitted")

Deployment Rate = 
DIVIDE([Ideas Live], [Total Ideas], 0)

Pilot Conversion % = 
DIVIDE([Ideas Live], [Ideas Pilot], 0) * 100
```

### Dynamic Text Measures
```dax
Selected Process = 
"Process Detail — " & 
SELECTEDVALUE(BPM[L1_Name], "All Processes")

Active Filter Label = 
"Filter: Status = " & 
SELECTEDVALUE(GenAI[Status], "All statuses")
```

### Insight Measures
```dax
Insight RD = 
VAR rdCount = CALCULATE(
    COUNTROWS(GenAI),
    GenAI[L1_Name]="Research and Development",
    ALL(GenAI[Status]))
RETURN 
"R&D leads with " & rdCount & 
" ideas — prioritise for first Pilot approval."

Insight Gap = 
VAR stratCount = CALCULATE(
    COUNTROWS(GenAI),
    GenAI[L1_Name]="Plan and Manage Enterprise",
    ALL(GenAI[Status]))
RETURN 
IF(stratCount = 0,
"Strategy & Planning has 0 submissions. 
Schedule an ideation session.",
"Strategy & Planning has " & stratCount & 
" active ideas.")

Insight Tech = 
"LLM dominates " & 
FORMAT(
    DIVIDE(
        CALCULATE(
            COUNTROWS(GenAI),
            GenAI[AI_Technology]="LLM",
            ALL(GenAI[Status])),
        [Total Ideas], 0) * 100,
"0") & 
"% of ideas. Consider diversifying into NLP or ML."

Insight Pipeline = 
"Pipeline: " & [Ideas Assessment] & 
" in assessment, " & [Ideas Pilot] & 
" in pilot, " & [Ideas Live] & 
" live. Review Pilot to Live conversion bottleneck."
```

### Process-Specific Insight Measures
```dax
Insight Process Status = 
VAR proc = SELECTEDVALUE(BPM[L1_Name], "This Process")
VAR total = CALCULATE(COUNTROWS(GenAI), ALL(GenAI[Status]))
VAR live = CALCULATE(COUNTROWS(GenAI), GenAI[Status]="Live")
VAR pilot = CALCULATE(COUNTROWS(GenAI), GenAI[Status]="Pilot/PoC")
VAR assess = CALCULATE(COUNTROWS(GenAI), GenAI[Status]="Assessment")
RETURN 
proc & " has " & total & 
" ideas — " & live & " live, " & 
pilot & " in pilot, " & 
assess & " in assessment."

Insight Process Tech = 
VAR llmcount = CALCULATE(
    COUNTROWS(GenAI),
    GenAI[AI_Technology]="LLM")
VAR total = CALCULATE(
    COUNTROWS(GenAI),
    ALL(GenAI[Status]))
VAR pct = FORMAT(
    DIVIDE(llmcount, total, 0)*100, "0")
RETURN 
"LLM dominates " & pct & 
"% of ideas in this process. 
Review tech diversity."

Insight Process BV = 
VAR highcount = CALCULATE(
    COUNTROWS(GenAI),
    GenAI[Business_Value]="High")
VAR total = CALCULATE(
    COUNTROWS(GenAI),
    ALL(GenAI[Status]))
VAR pct = FORMAT(
    DIVIDE(highcount, total, 0)*100, "0")
RETURN 
pct & 
"% of ideas are High business value — 
prioritise for fast track."

Insight Process L2 = 
VAR topL2 = TOPN(
    1,
    VALUES(BPM[L2_Name]),
    CALCULATE(COUNTROWS(GenAI)),
    DESC)
RETURN 
"Most active sub-process: " & 
CONCATENATEX(topL2, BPM[L2_Name]) & 
" — focus investment here."
```

### Calculated Column
```dax
Chain Order = 
SWITCH(BPM[L1_Name],
    "Plan and Manage Enterprise", 1,
    "Research and Development", 2,
    "Supply Chain Management", 3,
    "Market and Sell", 4,
    "Manage and Support Organization", 5,
    99)
```

---

## Color Palette

| Element | Color Code |
|---------|------------|
| Primary Green | #1D9E75 |
| R&D Green | #1D9E75 |
| Supply Chain Red | #E24B4A |
| Market & Sell Blue | #378ADD |
| Org Support Amber | #EF9F27 |
| Plan & Manage Grey | #888780 |
| LLM Purple | #7F77DD |
| Live Dark Green | #639922 |
| Background | #FFFFFF |
| Card Background | #F8F8F8 |

---

## Custom Theme JSON

```json
{
  "name": "GenAI Dashboard",
  "dataColors": [
    "#1D9E75",
    "#378ADD",
    "#EF9F27",
    "#E24B4A",
    "#888780",
    "#7F77DD"
  ],
  "background": "#FFFFFF",
  "foreground": "#3d3d3a",
  "tableAccent": "#1D9E75",
  "visualStyles": {
    "*": {
      "*": {
        "fontFamily": [{"value": "Segoe UI"}]
      }
    }
  }
}
```

---

## Visual Layout

### Page 1 Layout

### Page 2 Layout

---

## Conditional Formatting Rules

### Status Column
| Value | Background | Font |
|-------|------------|------|
| Live | #EAF3DE | #3B6D11 |
| Pilot/PoC | #E6F1FB | #185FA5 |
| Assessment | #FAEEDA | #854F0B |
| Submitted | #EEEDFE | #3C3489 |

### Business Value Column
| Value | Background | Font |
|-------|------------|------|
| High | #EAF3DE | #3B6D11 |
| Medium | #FAEEDA | #854F0B |
| Low | #FCEBEB | #A32D2D |

---

## Navigation Flow

---

## Canvas Settings

| Setting | Value |
|---------|-------|
| Width | 1280px |
| Height | 720px |
| Theme | GenAI Dashboard (custom) |
| Font | Segoe UI |
| Snap to grid | ON |
| Grid spacing | 8px |

---

## How to Use

1. Clone this repository
2. Open **Life Sciences GenAI Journey.pbix** 
   in Power BI Desktop v2.154 or later
3. Update data source paths:
   - Home → Transform data → Data source settings
   - Point to your local GenAI_Ideas.xlsx 
     and BPM_Processes.xlsx
4. Click **Refresh**
5. Dashboard loads with your data

---

## File Structure

---

## Author

**Ajinkya Mangeshrao Deshmukh**
Accenture
June 2026

---

## License
This project is for portfolio purposes only.
Data has been anonymized for sharing.

Initial commit — Life Sciences GenAI Journey Power BI Dashboard

- Added main dashboard page with KPI cards, hexagon value chain,
  process matrix, donut chart, AI tech chart, and insight cards
- Added Process Detail drill-through page with idea-level table,
  L2 donut, AI tech chart, business value chart, and insight cards
- Added 15+ DAX measures for KPIs, dynamic text, and insights
- Added custom JSON theme with green-led color palette
- Added Excel data sources — GenAI_Ideas and BPM_Processes
- Added README with full documentation




!!!!!!!!!  Reconcillation Tracker  !!!!!!!!!

 Employee Leave Management System

An end-to-end Leave Management solution built on the Microsoft Power Platform — enabling employees to submit leave requests through a custom Power App, routed through intelligent approval workflows, and visualized via real-time Power BI dashboards.


📌 Table of Contents

Overview
Tech Stack
Features
System Architecture
Dashboard Preview
Repository Structure
Getting Started
Author


📖 Overview
Managing employee leave manually is time-consuming and error-prone. This project automates the entire leave request lifecycle — from submission to approval to reporting — using Microsoft Power Platform tools.
Employees submit requests via a custom Power App form, which triggers an AI-driven Power Automate workflow that routes approvals to the right People Lead or Manager. All data is stored in SharePoint and visualized through a Power BI dashboard for HR teams to monitor leave trends and availability in real time.

🛠️ Tech Stack
ToolPurposePower AppsCustom employee-facing leave request formSharePointBackend data storage for all leave recordsPower AutomateMulti-step automated approval workflowPower BIReal-time HR reporting & leave analyticsMicrosoft 365Platform & identity management

✨ Features
📱 Power App Form

Custom-built leave request form replacing traditional SharePoint forms entirely
Clean, user-friendly interface accessible from desktop and mobile
Dropdown selections for leave type (Sick, Casual, Annual, etc.)
Date pickers with automatic duration calculation
Connected directly to SharePoint as the backend data source

⚙️ Power Automate Workflow

Multi-step approval workflow triggered automatically on form submission
AI-driven routing to the correct People Lead or Manager based on employee data
Conditional logic handling both approval and rejection scenarios
Automated email notifications sent to employees and managers at every stage
Status updates reflected back to SharePoint in real time

📊 Power BI Dashboard

Real-time HR reporting dashboard connected to SharePoint data
Visual analytics for leave trends, patterns, and usage by department
Headcount availability tracking for team planning
Approval status monitoring (Pending / Approved / Rejected)
Filter by date range, department, leave type, and employee

!!! System Architecture !!!

Employee
   │
   ▼
[Power App Form]
   │  Submits leave request
   ▼
[SharePoint List]
   │  Triggers workflow
   ▼
[Power Automate Flow]
   │
   ├──► AI Routing → People Lead / Manager
   │
   ├──► Approved ──► Email Notification → Employee
   │                       │
   │               SharePoint Updated (Approved)
   │
   └──► Rejected ──► Email Notification → Employee
                           │
                   SharePoint Updated (Rejected)
                           │
                           ▼
                    [Power BI Dashboard]
                  Real-time HR Analytics & Reporting

!!! Repository Structure !!!
employee-leave-management/
│
├── README.md                          ← Project documentation
│
├── PowerApp/
│   └── LeaveRequestApp.msapp          ← Exported Power App file
│
├── PowerAutomate/
│   └── LeaveApprovalFlow.zip          ← Exported Power Automate flow
│
├── PowerBI/
│   └── LeaveDashboard.pbix            ← Power BI dashboard file
│
└── Screenshots/
    ├── powerapp-form.png
    ├── approval-workflow.png
    └── powerbi-dashboard.png

   


