

**Author** Liberty IT: VAHC


**Since** 9/2/2021


**Group** API - Bridg - Meds

## Methods
### `public static String generateBRIDG(String recordId, String service, String currentObject, Boolean initialCallout)`

From LWC, we need to provide sObjectName and record Id

#### Parameters

|Param|Description|
|---|---|
|`record`|HDR service to generate request body for.|
|`numRecords`|If applicable: number of records to return from API call.|
|`recordId`|Id of current Salesforce record.|
|`sfObject`|Salesforce object to query ICN against.|

#### Returns

|Type|Description|
|---|---|
|`String`|HDR request body|

### `public static String generateBRIDG(String recordId, String service, String currentObject, Boolean initialCallout, String startDate, String stopDate)`

created a request to HDR

---
