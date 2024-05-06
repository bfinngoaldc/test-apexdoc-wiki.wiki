

**Implemented types**

[iSObjectDomain](./iSObjectDomain.md)


**Author** barne


**Version** 1.0.0

## Constructors
### `public SObjectDomain(TriggerRequest triggerRequest)`
---
## Fields

### `private disableTrigger` → `Boolean`


### `private request` → `TriggerRequest`


### `private triggerProcess` → `TriggerProcess`


---
## Methods
### `private Boolean TriggersDisabled()`
### `public void ExecuteTriggerActions()`

Queries Domain_Action_Binding__mdt to find all DomainAction implementations Then executes them in sequence, passing in the Trigger's state & data

---
