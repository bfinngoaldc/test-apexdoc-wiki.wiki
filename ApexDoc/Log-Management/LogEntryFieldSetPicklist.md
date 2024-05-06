

**Inheritance**

LogEntryFieldSetPicklist


**Group** Log Management

## Methods
### `public override VisualEditor getDefaultValue()`

Returns a default value of null - admins must select a field set within App Builder

#### Returns

|Type|Description|
|---|---|
|`VisualEditor`|null (no default value)|

### `public override VisualEditor getValues()`

Returns the list of fields sets on `LogEntry__c`, allowing admins to specify any   field set for each instance of the `RelatedLogEntries` component

#### Returns

|Type|Description|
|---|---|
|`VisualEditor`|The list of field sets on the LogEntry__c object|

---
