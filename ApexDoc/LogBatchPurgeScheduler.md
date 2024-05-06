
Schedulable class used to schedule the batch job `LogBatchPurger`


**Implemented types**

[System.Schedulable](System.Schedulable)


**Group** Log Management


**See** [LogBatchPurger](./LogBatchPurger.md)

## Constructors
### `global LogBatchPurgeScheduler()`

Default constructor.  Sets initial batch size to 200.

### `global LogBatchPurgeScheduler(Integer batchSize)`

Construct that accepts the batch size as a parameter.

#### Parameters

|Param|Description|
|---|---|
|`batchSize`|- The size of the records per batch job / instance.  Max is 5000. Minium is 1.|

---
## Fields

### `private batchSize` → `Integer`


---
## Methods
### `global void execute(SchedulableContext schedulableContext)`

Required by the Database.Schedulable interface, this method kicks off the LogBatchPurger batch class on a scheduled basis.

#### Parameters

|Param|Description|
|---|---|
|`schedulableContext`|Required for the Schedulable interface, this method contains contextual information about when this instance is/was scheduled.|

---
