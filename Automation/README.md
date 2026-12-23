# Make.com – Ticket Status Automation

## Overview

This document explains the basic ticket status automation workflow configured using Make.com and Google Sheets.

The purpose of this workflow is to identify newly detected ticket records that meet a specified status condition and automatically record them in an automation log.

## Tools Used

- Make.com
- Google Sheets

## Workflow Architecture

**Step 1 – Watch New Rows**

Google Sheets monitors the configured Tickets sheet for newly added rows.

**Step 2 – Filter**

The filter checks the ticket Status field.

Condition:

`Status = completed`

Only records matching this condition continue through the workflow.

**Step 3 – Add a Row**

Google Sheets adds a corresponding record to the Automation_Log sheet.

## Scenario Workflow

Google Sheets – Watch New Rows  
↓  
Filter – Status equals completed  
↓  
Google Sheets – Add a Row

## Scenario Screenshot

![Make.com Scenario Overview](../Images/make-scenario-overview.png)

## Filter Configuration

The workflow uses a filter to check whether the ticket status equals `completed`.

![Make.com Filter Configuration](../Images/make-scenario-filter.png)

## Automation Log

The destination sheet is named `Automation_Log`.

It records the qualifying ticket information and processing date.

## Public Scenario Link

[View Ticket Status Automation on Make.com](https://eu1.make.com/public/shared-scenario/gFzPcYjN9eR/ticket-status-automation)

## Testing

The configured scenario was opened and reviewed to verify its modules and filter configuration.

## Limitations

- The workflow uses a Watch New Rows trigger. It should not be described as automatically detecting status changes to existing rows.
- Only records matching the configured filter condition proceed to the logging step.
- The workflow depends on valid Google Sheets connections and field mappings.
- The automation is a beginner-level demonstration, not a complete production ticket management system.
