
: Class used for mapping and parsing T2T data for several use cases, LWC, VDIF and T2T perpetuity


**Author** : Christian J. Gonzalez


**Group** : Team 2


**Last** modified on    : 08/01/2023 last modified by     : Christian J Gonzalez

## Constructors
### `public VCC_T2T_Adapter_Record2JSON(String value, String label, String fieldName, Boolean displayValue, Boolean displayField)`

`SUPPRESSWARNINGS`
---
## Fields

### `public displayField` → `Boolean`


### `public displayValue` → `Boolean`


### `public fieldName` → `String`


### `public label` → `String`


### `public value` → `String`


---
## Methods
### `public Object toJSON()`

`SUPPRESSWARNINGS`
### `public void fromJSON(Object json)`

`SUPPRESSWARNINGS`
### `public static String T2TData(String recordId)`

`SUPPRESSWARNINGS`
### `public static List<VCC_T2T_Adapter_Record2JSON> parse(String json)`

`SUPPRESSWARNINGS`
### `public static String convertToJson(List<VCC_T2T_Adapter_Record2JSON> records)`

`SUPPRESSWARNINGS`
### `public static List<String> previewT2TData(String recordId)`

`SUPPRESSWARNINGS`

`AURAENABLED`
### `public static String prepVDIFT2TData(String recordId)`

`SUPPRESSWARNINGS`
### `private static String sanitizeInput(String input)`
### `private static String replaceCharacter(String input)`
---
