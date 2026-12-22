# Warranty Claim Tracker (Salesforce Phase 1)

A lightweight Salesforce app for a small electronics retailer to log customer warranty claims, enforce data quality, calculate claim priority automatically, and track claim operations on a dashboard.

## What Was Built
- **Custom Object:** `Warranty_Claim__c` (Auto-Number: `WC-{0000}`)
  - `Customer__c` (Lookup to Account, Required)
  - `Product_Name__c` (Text, Required)
  - `Purchase_Date__c` (Date, Required)
  - `Claim_Amount__c` (Currency, Required)
  - `Status__c` (Picklist: New, Under Review, Approved, Rejected, Closed)
  - `Resolution_Notes__c` (Long Text Area)
  - `Days_Since_Purchase__c` (Formula Number: `TODAY() - Purchase_Date__c`)
  - `Priority__c` (Formula Text: `High` >= $500, `Medium` >= $100, `Low` < $100)
- **Validation Rules:**
  - `Purchase_Date_Cannot_Be_Future` — blocks future purchase dates
  - `Require_Notes_On_Rejection` — requires resolution notes when status is Rejected
- **Security:** `Warranty_Claim_Agent` Permission Set (Read, Create, Edit on `Warranty_Claim__c`, no Delete; Read on `Account`)
- **Analytics:** `Warranty Claims by Status` Summary Report + `Warranty Operations Overview` Dashboard (Chart + Total Metric)

## How to Deploy
```bash
sf project deploy start --source-dir force-app