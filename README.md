# WhatNext Vision Motors - Salesforce CRM

WhatNext Vision Motors - Salesforce CRM implementation with custom objects, tabs, Lightning App, record-triggered flows, Apex trigger/handler, and a scheduled batch job.

## Data Model (6 Custom Objects & 30 Custom Fields)

- `Vehicle__c` — Vehicle inventory, specifications, pricing, and stock quantity (`Stock_Quantity__c`)
- `Vehicle_Dealer__c` — Authorized dealership records and location/region details
- `Vehicle_Customer__c` — Customer profiles and contact details
- `Vehicle_Order__c` — Customer vehicle orders linked to vehicles and status tracking (`Vehicle__c`, `Status__c`)
- `Vehicle_Test_Drive__c` — Scheduled customer test drives
- `Vehicle_Service_Request__c` — Post-sale service and maintenance requests

Across these 6 custom objects, 30 custom fields are configured to capture inventory, dealer assignments, customer records, orders, test drives, and service requests.

## User Interface

- **6 Custom Tabs** corresponding to the 6 custom objects
- **Lightning App:** `WhatNext Vision Motors` unifying all 6 custom object tabs for sales, dealer, and service operations

## Automation (2 Active Record-Triggered Flows)

1. **Auto Assign Dealer** — Record-Triggered Flow to automatically assign an appropriate dealer
2. **Test Drive Reminder** — Record-Triggered Flow to handle test drive reminder notifications

## Apex Classes & Trigger

- `force-app/main/default/triggers/VehicleOrderTrigger.trigger` — Trigger on `Vehicle_Order__c` (`before insert`, `before update`, `after insert`, `after update`)
- `force-app/main/default/classes/VehicleOrderTriggerHandler.cls` — Prevents orders when a vehicle is out of stock (`Stock_Quantity__c <= 0`) and decrements stock when confirmed orders are placed
- `force-app/main/default/classes/VehicleOrderBatch.cls` — Batchable Apex job querying `Pending` `Vehicle_Order__c` records, confirming eligible orders when stock is available, and decrementing `Vehicle__c.Stock_Quantity__c`
- `force-app/main/default/classes/VehicleOrderBatchScheduler.cls` — Schedulable Apex class executing `VehicleOrderBatch` with batch size `50`

### Daily Scheduled Job

- **Cron Expression:** `0 0 12 * * ?` (runs daily at 12:00 PM via `VehicleOrderBatchScheduler`)
