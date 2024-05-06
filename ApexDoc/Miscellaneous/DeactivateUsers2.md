Created Date 04/27/2022
Purpose: This modifies the original DeactivateUsers class written by Jaya Dabbara on 01/25/2017.  The Below code is for updating users
who haven't logged in for 90 days or were created 90 days ago and never logged in.  It is called by DeactivateUsers1.


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)

## Constructors
### `public DeactivateUsers2(Set<Id> userIdsToDeactivate)`
---
## Fields

### `private userIds` → `Set<Id>`


---
## Methods
### `public Database start(Database bc)`
### `public void execute(Database bc, List<User> scope)`
### `public void finish(Database bc)`
---
