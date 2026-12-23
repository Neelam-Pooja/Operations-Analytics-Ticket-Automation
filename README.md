# Operations Analytics & Ticket Automation

## Project Overview

This is a beginner-level **Operations Analytics and Ticket Automation** portfolio project built using Microsoft Excel, Power BI, Google Sheets and Make.com.

The project analyzes a synthetic dataset containing 2,023 support ticket records to understand ticket volume, resolution performance, SLA compliance, agent productivity and operational backlog.

An interactive Power BI dashboard was developed to monitor operational KPIs and visualize trends. A basic Make.com workflow was also configured to log qualifying ticket records automatically in Google Sheets.

## Tools & Technologies

- Microsoft Excel
- Power BI Desktop
- Power Query
- DAX
- Google Sheets
- Make.com

## Dataset Overview

The project uses a synthetic support ticket dataset containing 2,023 records.

Key fields include:

- Ticket_ID
- Created_Date
- Resolved_Date
- Agent_ID
- Priority
- Status
- Category
- SLA_Target_Hours
- Resolution_Time_Hours
- Reopened
- SLA_Status
- Ticket_Age_Days

The dataset was prepared and checked before being used in Power BI.

## Dashboard Preview

![Operations Analytics Dashboard](Images/operations-dashboard.png)

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Tickets | 2,023 |
| Resolved Tickets | 1,555 |
| SLA Met | 810 |
| SLA Breached | 745 |
| SLA Compliance | 52.09% |
| Average Resolution Time | 45.48 Hours |
| Backlog | 468 |

## Dashboard Visualizations

### 1. Priority Distribution

![Priority Distribution](Images/priority-distribution.png)

Displays the distribution of tickets across High, Medium and Low priority categories.

### 2. SLA Status Analysis

![SLA Analysis](Images/sla-analysis.png)

Shows tickets classified as SLA Met, SLA Breached and Pending.

### 3. Agent Productivity

![Agent Productivity](Images/agent-productivity.png)

Compares the number of resolved tickets across support agents.

### 4. Monthly Ticket Trend

![Monthly Ticket Trend](Images/monthly-ticket-trend.png)

Displays monthly ticket volume to help understand changes in ticket activity over time.

## Key Findings

- The dataset contains 2,023 support tickets.
- 1,555 tickets are resolved, while 468 remain unresolved.
- SLA compliance is 52.09% among resolved tickets.
- There are 745 SLA-breached tickets.
- Average resolution time is 45.48 hours.

These findings are based on the synthetic practice dataset and are not actual company performance figures.

## Interactive Dashboard Features

- KPI cards for operational performance monitoring.
- Date slicer for time-based filtering.
- Priority, Status and Agent slicers.
- Interactive charts that respond to slicer selections.
- Dashboard-level operational performance analysis.

## Make.com Ticket Status Automation

A basic workflow automation was configured using Make.com and Google Sheets.

### Workflow

1. Google Sheets – Watch New Rows
2. Filter – Status equals `completed`
3. Google Sheets – Add a Row to the Automation_Log sheet

The workflow checks newly detected rows against the configured condition and logs qualifying records in the automation log sheet.

### Automation Screenshots

**Scenario Overview**

![Make Scenario Overview](Images/make-scenario-overview.png)

**Filter Configuration**

![Make Scenario Filter](Images/make-scenario-filter.png)

### View the Public Make.com Scenario

[View Ticket Status Automation](https://eu1.make.com/public/shared-scenario/gFzPcYjN9eR/ticket-status-automation)

The public scenario page provides a view of the shared workflow. Running or modifying the scenario requires an appropriate Make.com account and configuration.

## Project Files

| Folder | Contents |
|---|---|
| dataset | Excel dataset |
| powerbi | Power BI PBIX report |
| report | Exported PDF dashboard |
| images | Dashboard and automation screenshots |
| automation | Make.com workflow documentation |

## Repository Structure

```text
operations-analytics-and-ticket-automation/
│
├── README.md
├── Dataset/
│   └── Operations-Analytics.xlsx
├── PowerBI/
│   └── Operations-Analytics.pbix
├── Report/
│   └── Operations-Analytics.pdf
├── Images/
│   ├── operations-dashboard.png
│   ├── priority-distribution.png
│   ├── sla-analysis.png
│   ├── agent-productivity.png
│   ├── monthly-ticket-trend.png
│   ├── make-scenario-overview.png
│   └── make-scenario-filter.png
└── Automation/
    └── README.md
```

## Learning Outcomes

- Preparing and validating operational datasets.
- Using Excel PivotTables for data summarization.
- Creating interactive Power BI dashboards.
- Writing DAX measures for operational KPIs.
- Understanding SLA performance and backlog analysis.
- Building a basic workflow automation using Make.com.
- Integrating Google Sheets with an automation workflow.

## Limitations

- The dataset is synthetic and intended for learning and portfolio demonstration.
- The Make.com scenario is a basic workflow and does not automatically detect every update to an existing ticket.
- The PDF report is a static dashboard export; interactive filtering is available in the PBIX file.
