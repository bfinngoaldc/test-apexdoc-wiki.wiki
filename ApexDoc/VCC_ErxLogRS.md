

**Inheritance**

[VCC_DivaResponse](./VCC_DivaResponse.md)
 &gt; 
VCC_ErxLogRS

## Fields

### `public log` → `List<ErxLog>`

`AURAENABLED` 

A list of ErxLog objects.

### `public message` → `String`

`AURAENABLED` 

A message associated with the operation.

### `public success` → `Boolean`

`AURAENABLED` 

A flag that determines whether the operation was successful.

---
## Methods
### `public static VCC_ErxLogRS parse(String responseBody)`

A method to parse the JSON response.

#### Parameters

|Param|Description|
|---|---|
|`responseBody`|The JSON response as a String.|

#### Returns

|Type|Description|
|---|---|
|`VCC_ErxLogRS`|VCC_ErxLogRS the deserialized response.|

---
## Classes
### ErxLog

: A class to provide more insight related to the ErxLog.

#### Fields

##### `public comment` → `String`

`AURAENABLED` 

Comments in the Activity Log.

##### `public erxLogDateTime` → `String`

`AURAENABLED` 

DateTime of the Activity log

##### `public initiatorOfActivity` → `String`

`AURAENABLED` 

The initiator of this specific activity.

##### `public reason` → `String`

`AURAENABLED` 

Reason associated with the Activity log.

##### `public rxReference` → `String`

`AURAENABLED` 

Rx Reference associated with the Activity log.

---

---
