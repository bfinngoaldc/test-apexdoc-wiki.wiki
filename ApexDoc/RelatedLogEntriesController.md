
Controller class for the lightning web component `related-log-entries`


**Group** Log Management

## Fields

### `private DEFAULT_SORT_DIRECTION` → `String`


### `private DEFAULT_SORT_FIELD_NAME` → `String`


### `private LOG_ENTRY_SOBJECT_TYPE` → `SObjectType`


### `private LOG_SOBJECT_TYPE` → `SObjectType`


---
## Methods
### `public static LogEntryQueryResult getQueryResult(Id recordId, String fieldSetName, Integer rowLimit, Integer rowOffset, String sortByFieldName, String sortDirection, String search)`

`SUPPRESSWARNINGS`

`AURAENABLED`

Used by the component relatedLogEntries to get log entries for a particular record (based on record ID)

#### Parameters

|Param|Description|
|---|---|
|`recordId`|Used to filter LogEntry__c records where RecordId__c == recordId|
|`fieldSetName`|The API/developer name of the field set|
|`rowLimit`|The max number of rows to query|
|`rowOffset`|Reserved for future use|
|`sortByFieldName`|The field to sort by|
|`sortDirection`|The direction to sort by (asc or desc))|
|`search`|An optional search term to filter by|

#### Returns

|Type|Description|
|---|---|
|`LogEntryQueryResult`|The instance of LogEntryQueryResult, containing matching records and metadata|

### `private static List<LogEntry__c> search(Id recordId, String searchTerm, String fieldsClause, String orderByClause, Integer rowLimit)`

`SUPPRESSWARNINGS`
### `private static List<LogEntry__c> query(Id recordId, String fieldsClause, String orderByClause, Integer rowLimit)`

`SUPPRESSWARNINGS`
### `private static String getFieldsClause(List<FieldMetadata> fields)`
### `private static String getOrderByClause(String sortByFieldName, String sortDirection)`

`SUPPRESSWARNINGS`
### `private static String getDisplayFieldApiName(Schema lookupFieldDescribe)`
### `private static String getTabIcon(Schema sobjectType)`

`SUPPRESSWARNINGS`
---
## Classes
### FieldMetadata

An inner, wrapper class containing metadata information about an individual field.

#### Constructors
##### `private FieldMetadata(FieldSetMember fieldSetMember)`
---
#### Properties

##### `public fieldName` → `String`

`AURAENABLED` 

A string containing the API name of the field, in particular the field path as it relates to the parent field set.

##### `public isNameField` → `Boolean`

`AURAENABLED` 

Boolean that returns true if this field is the standard Name field for its parent object.

##### `public label` → `String`

`AURAENABLED` 

A string containing the label of the field.

##### `public lookupDisplayFieldName` → `String`

`AURAENABLED` 

A string used for lookup fields to indicate the display name of the lookup / relationship.

##### `public relationshipName` → `String`

`AURAENABLED` 

If the field is a lookup or master detail relationship, this string will return the relationship API name.  For instance: Lookup__r instead of Lookup__c.

##### `public sortable` → `Boolean`

`AURAENABLED` 

Boolean that returns true if this field is sortable.

##### `public type` → `String`

`AURAENABLED` 

Returns the type of the field, matching the Schema.DisplayType ENUM values, but in all lowercase letters.

---

### FieldSetMetadata

Inner, wrapper class, containing metadata around the list of fields used in the related log entry query.

#### Constructors
##### `private FieldSetMetadata(SObjectType sobjectType, String fieldSetName)`
---
#### Properties

##### `public fields` → `List&lt;FieldMetadata&gt;`

`AURAENABLED` 

A list of field related metadata

##### `public label` → `String`

`AURAENABLED` 

Contains the label of the desired field set, fetched using a describe call on the field set.

##### `public name` → `String`

`AURAENABLED` 

A string containing the API name of the field set, including the namespace prefix, if applicable.

---

### LogEntryQueryResult

Inner, wrapper class that contains query result information after querying related log entries.

#### Constructors
##### `private LogEntryQueryResult(FieldSetMetadata fieldSetMetadata, List&lt;LogEntry__c&gt; records, Integer totalLogEntriesCount)`
---
#### Properties

##### `public fieldSet` → `FieldSetMetadata`

`AURAENABLED` 

Contains the fieldSet associated with this query.

##### `public isAccessible` → `Boolean`

`AURAENABLED` 

Contains the result of the CRUD check, determining if the log entry is "accessible" for the current user.

##### `public label` → `String`

`AURAENABLED` 

Contains the label of the log entry sObject, fetched using a describe call in the constructor.

##### `public labelPlural` → `String`

`AURAENABLED` 

Contains the plural label of the log entry sObject, fetched using a describe call in the constructor.

##### `public records` → `List&lt;LogEntry__c&gt;`

`AURAENABLED` 

contains the log entry results from the query.

##### `public tabIcon` → `String`

`AURAENABLED` 

contains the tab icon of the log entry, fetched using describe a call on the log entry sObject.

##### `public totalLogEntriesCount` → `Integer`

`AURAENABLED` 

Contains the number of records returned via the log entries query.

---

---
