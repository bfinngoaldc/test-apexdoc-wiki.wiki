## Methods
### `public static Map<Id,List<ShiftStatus>> getNext7DaysShifts(String startDay, Id pcServiceId)`

`AURAENABLED`
### `public static List<PC_Time_Slot__c> getSpecialistAvailability(Id serviceTeamMemberId)`

`AURAENABLED`
### `public static Map<Id,List<ShiftStatus>> insertShift(Id pcServiceId, Id pcServiceMemberId, String startTime, String endTime, Date shiftDate, String startDay)`

`SUPPRESSWARNINGS`

`AURAENABLED`
### `public static Map<Id,List<ShiftStatus>> updateShift(Id pcShiftId, String startTime, String endTime, Date shiftDate, String startDay, Id pcServiceId)`

`AURAENABLED`
### `public static Map<Id,List<ShiftStatus>> deleteShift(Id pcShiftId, String startDay, Id pcServiceId)`

`AURAENABLED`
### `public static Map<Id,String> getSpecialities(List<String> serviceResourceIds)`

`AURAENABLED`
### `private static Time convertStringtoTime(String strTime)`
---
## Classes
### ShiftStatus
#### Fields

##### `public serviceDate` → `Date`

`AURAENABLED` 

##### `public serviceDateString` → `String`

`AURAENABLED` 

##### `public serviceResourceId` → `Id`

`AURAENABLED` 

##### `public serviceResourceName` → `String`

`AURAENABLED` 

##### `public serviceTeamMemberId` → `Id`

`AURAENABLED` 

##### `public shifts` → `List&lt;PC_Shift__c&gt;`

`AURAENABLED` 

---

---
