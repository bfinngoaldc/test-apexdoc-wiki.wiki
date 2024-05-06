Created Date 04/27/2022
Purpose: This modifies the original DeactivateUsers class written by Jaya Dabbara on 01/25/2017.  The Below code is for sending emails to
users who will be deactivated because they haven't logged in for 90 days or were created 90 days ago and never logged in.  It will also
send 'warning' emails to users at day 76 (2 weeks before deactivation).  The actual deactivation of the user account happens in the
DeactivateUsers2 class due to the DML error noted below when trying to do the email and user update in the same transaction.


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Database.Stateful](Database.Stateful)
, 
[Schedulable](Schedulable)

## Constructors
### `public DeactivateUsers1()`
---
## Fields

### `public USERCONFIG` → `User_Deactivation_Configuration__mdt`


### `public pastSeventyFiveDaysDate` → `Datetime`


### `public pastSeventyFiveDaysDateTime` → `Datetime`


### `private query` → `String`


### `private testEmailsSent` → `List<Messaging.SingleEmailMessage>`

`TESTVISIBLE` 

### `private userIdsToDeactivate` → `Set<Id>`


---
## Methods
### `public Database start(Database bc)`
### `public void execute(Database bc, List<User> scope)`
### `public void finish(Database bc)`
### `public void execute(SchedulableContext ctx)`
---
