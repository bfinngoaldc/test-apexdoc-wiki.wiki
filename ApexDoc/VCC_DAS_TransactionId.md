Initial introduction. This class creates a unique ID for each DAS HTTP trasaction.
The ID must be placed into a header on the HTTP request named 'x-conversationId'
and must be of the format 'endpointString;YYMMDD;HH:MM:SS:ms;recordId'. The
purpose of this ID is to assist with troubleshooting errors.
CCCM-28293
Bug fix. The endpoint format shown above has a bug in the 'YYMMDD' portion.
instead of 'D' (as in day of year) it should be 'd' (as in day of month).


**Author** Booz Allen Hamilton

## Constructors
### `private VCC_DAS_TransactionId()`

`TESTVISIBLE`

TestVisible empty constructor for testing purposes only.

### `public VCC_DAS_TransactionId(VCC_DAS dasEndpoint, Id recordId)`

Public constructor for normal use.

#### Parameters

|Param|Description|
|---|---|
|`dasEndpoint`|one of the enumerated das endpoints from VCC_DAS|
|`recordId`|the record id associated with the transaction - as of writing it should only be VCC_Progress_Note__c or VCC_Addendum__c|

---
## Fields

### `private BAD_ID_TYPE_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private ENDPOINT_TO_STRING_MAP` → `Map<VCC_DAS.Endpoint,String>`

`TESTVISIBLE` 

### `private HOUR_MINUTE_SECOND_MILLISECONDS_FORMAT` → `String`

`TESTVISIBLE` 

### `private NULL_INPUT_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private TRANSACTION_ID_TEMPLATE` → `String`

`TESTVISIBLE` 

### `private UNMAPPED_ENDPOINT_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private YEAR_MONTH_DAY_FORMAT` → `String`

`TESTVISIBLE` 

### `private currentDateAndTime` → `Datetime`

`TESTVISIBLE` 

### `private prefix` → `String`

`TESTVISIBLE` 

### `private recordId` → `Id`

`TESTVISIBLE` 

---
## Methods
### `private void validateConstructorInput(VCC_DAS dasEndpoint, Id recordId)`

`TESTVISIBLE`

Validates the constructor input

#### Parameters

|Param|Description|
|---|---|
|`dasEndpoint`|one of the enumerated das endpoints from VCC_DAS|
|`recordId`|the record id associated with the transaction - as of writing it should only be VCC_Progress_Note__c or VCC_Addendum__c|

#### Throws

|Exception|Description|
|---|---|
|``InstantiationException``|when input args are not valid|

### `public override String toString()`

Override of toString(), formats together the pieces of the x-conversationId string

#### Returns

|Type|Description|
|---|---|
|`String`|s x-conversationId `String`|

---
## Classes
### InstantiationException

custom exception that extends VCC_DAS_Exception, thrown exclusively from the validateConstructorInput method


**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
InstantiationException


---
