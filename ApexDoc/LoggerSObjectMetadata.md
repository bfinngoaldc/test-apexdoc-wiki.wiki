

**Group** Log Management

## Methods
### `public static SObjectSchema getLogEntryEventSchema()`

`AURAENABLED`

Provides schema details about the the platform event object `LogEntryEvent__e`

#### Returns

|Type|Description|
|---|---|
|`SObjectSchema`|An instance of `LoggerSObjectMetadata.SObjectSchema` for the platform event `LogEntryEvent__e`|

### `public static SObjectSchema getLoggerSettingsSchema()`

`AURAENABLED`

Provides schema details about the the custom settings object `LoggerSettings__c`

#### Returns

|Type|Description|
|---|---|
|`SObjectSchema`|An instance of `LoggerSObjectMetadata.SObjectSchema` for the platform event `LoggerSettings__c`|

### `private static SObjectSchema buildSObjectSchema(Schema describe)`
### `private static FieldSchema buildFieldSchema(Schema fieldDescribe)`
---
## Classes
### FieldSchema

Inner class for `SObjectField` details to LWCs, using `@AuraEnabled` properties

#### Fields

##### `public apiName` → `String`

`AURAENABLED` 

##### `public inlineHelpText` → `String`

`AURAENABLED` 

##### `public label` → `String`

`AURAENABLED` 

##### `public localApiName` → `String`

`AURAENABLED` 

##### `public type` → `String`

`AURAENABLED` 

---

### SObjectSchema

Inner class for `SObject` details to LWCs, using `@AuraEnabled` properties

#### Fields

##### `public apiName` → `String`

`AURAENABLED` 

##### `public fields` → `Map&lt;String,FieldSchema&gt;`

`AURAENABLED` 

##### `public label` → `String`

`AURAENABLED` 

##### `public labelPlural` → `String`

`AURAENABLED` 

##### `public localApiName` → `String`

`AURAENABLED` 

##### `public namespacePrefix` → `String`

`AURAENABLED` 

---

---
