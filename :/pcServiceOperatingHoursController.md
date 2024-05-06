
: controller for Service's Operating Hours component


**Author** : BAH


**Group** :


**Last** modified on  : 09-07-2023


**Last** modified by  : BAH

## Methods
### `public static DataTableResponse getOperatingHours(String serviceId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`String`|serviceId|

#### Returns

|Type|Description|
|---|---|
|`DataTableResponse`|DataTableResponse|


**Author** BAH | 09-07-2023

---
## Classes
### DataTableResponse

: DataTable Response wrapper


**Author** : BAH

#### Properties

##### `public Exceptions` → `List&lt;ExceptionTableWrapper&gt;`

`AURAENABLED` 

##### `public Id` → `String`

`AURAENABLED` 

##### `public TimeSlots` → `List&lt;HourTableWrapper&gt;`

`AURAENABLED` 

##### `public Timezone` → `String`

`AURAENABLED` 

##### `public opHoursId` → `String`

`AURAENABLED` 

---

### ExceptionTableWrapper

: ExceptionTable wrapper


**Implemented types**

[Comparable](Comparable)


**Author** : BAH

#### Properties

##### `public DateHold` → `Date`

`AURAENABLED` 

##### `public DateOf` → `String`

`AURAENABLED` 

##### `public DayOfWeek` → `String`

`AURAENABLED` 

##### `public EndTime` → `String`

`AURAENABLED` 

##### `public Id` → `String`

`AURAENABLED` 

##### `public Name` → `String`

`AURAENABLED` 

##### `public StartTime` → `String`

`AURAENABLED` 

---
#### Methods
##### `public Integer compareTo(Object compareTo)`
###### Parameters

|Param|Description|
|---|---|
|`Object`|compareTo|

###### Returns

|Type|Description|
|---|---|
|`Integer`|Integer|


**Author** BAH | 09-07-2023

---

### HourTableWrapper

: HourTable wrapper


**Implemented types**

[Comparable](Comparable)


**Author** : BAH

#### Fields

##### `private dayOrder` → `List&lt;String&gt;`


---
#### Properties

##### `public DayOfWeek` → `String`

`AURAENABLED` 

##### `public Id` → `String`

`AURAENABLED` 

##### `public Timeslot` → `String`

`AURAENABLED` 

---
#### Methods
##### `public Integer compareTo(Object compareTo)`
###### Parameters

|Param|Description|
|---|---|
|`Object`|compareTo|

###### Returns

|Type|Description|
|---|---|
|`Integer`|Integer|


**Author** BAH | 09-07-2023

---

---
