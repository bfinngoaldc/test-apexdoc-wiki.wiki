This Scheduled Batch class retrives all urgent cases via SOQL
and will create platform event(s) if those cases are assigned
to the queue for longer than 5 minutes. This class reschedules
itself upon completion


**Implemented types**

[Database.Batchable&lt;sObject&gt;](Database.Batchable&lt;sObject&gt;)
, 
[Database.AllowsCallouts](Database.AllowsCallouts)
, 
[Database.stateful](Database.stateful)

## Fields

### `private continueBatch` → `Boolean`

`TESTVISIBLE` 

### `private intervalInMinutes` → `Integer`

`TESTVISIBLE` 

---
## Methods
### `global Database start(Database BC)`
### `global void execute(Database BC, List<Case> cases)`
### `global void finish(Database BC)`
---
