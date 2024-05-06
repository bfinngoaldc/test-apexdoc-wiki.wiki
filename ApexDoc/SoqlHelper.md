

**Author** barne


**Version** 1.0.0

## Fields

### `private FALSE_VALUE` → `String`

`TESTVISIBLE` 

### `private NULL_VALUE` → `String`

`TESTVISIBLE` 

### `private TRUE_VALUE` → `String`

`TESTVISIBLE` 

---
## Methods
### `public static String FormatForSoql(Schema field, Object value)`

Formats an Object value into a SOQL ready value based on data type of the given Field

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field this value is being matched to|
|`value`|Object              The value to be formatted|

#### Returns

|Type|Description|
|---|---|
|`String`|String  The converted value|

### `public static Set<String> GetValues(Schema field, List<SObject> records)`

Retrieve specific Field values from a list of SObject records as String

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to retrieve values for|
|`records`|List<SObject>       The records to retrieve the field values from|

#### Returns

|Type|Description|
|---|---|
|`Set<String>`|Set<String> The unique retrieved values|

### `public static Set<Id> GetIds(Schema field, List<SObject> records)`

Retrieve specific Field values from a list of SObject records as Id

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to retrieve values for|
|`records`|List<SObject>       The records to retrieve the field values from|

#### Returns

|Type|Description|
|---|---|
|`Set<Id>`|Set<Id> The unique retrieved values|

### `public static Set<Id> GetIdsFor(Schema targetType, Schema field, List<SObject> records)`

Retrieve specific Field values from a list of SObject records as Id when for a specific SObjectType

#### Parameters

|Param|Description|
|---|---|
|`targetType`|Schema.SObjectType  The Type of Id values desired|
|`field`|Schema.SObjectField The field to retrieve values for|
|`records`|List<SObject>       The records to retrieve the field values from|

#### Returns

|Type|Description|
|---|---|
|`Set<Id>`|Set<Id> The unique retrieved values|

### `public static String AddLeadingZeros(Integer numDigitsAfterPad, Integer numberToPad)`

Pads the left side of a number with 0's as a String

#### Parameters

|Param|Description|
|---|---|
|`numDigitsAfterPad`|Integer The total length the String should be|
|`numberToPad`|Integer The number to pad left|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static String FormatStringForSoql(String source)`

Wraps a string in single quotes for use in SOQL

#### Parameters

|Param|Description|
|---|---|
|`source`|String  The string to wrap|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static String FormatDatetimeForSoql(DateTime source)`

Formats DateTime value to be used in SOQL

#### Parameters

|Param|Description|
|---|---|
|`source`|DateTime    The DateTime value to format|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static String FormatDateForSoql(Date source)`

Formats Date value to be used in SOQL

#### Parameters

|Param|Description|
|---|---|
|`source`|Date    The Date value to format|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static String FormatBooleanForSoql(Boolean source)`

Formats Boolean value to be used in SOQL

#### Parameters

|Param|Description|
|---|---|
|`source`|Boolean The Boolean value to format|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static String FormatListForMatching(Schema field, List<Object> values)`

Formats a List&lt;Object&gt; to be used in SOQL

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field data type|
|`values`|List<Object>        The values to format|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static String FormattedValue(Object value)`

Formats an Object value based upon its underlying type

#### Parameters

|Param|Description|
|---|---|
|`value`|Object  The value to re-format|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

---
