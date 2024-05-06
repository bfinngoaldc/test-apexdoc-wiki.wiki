Originally this class was created for CCCM-29080 which called for generating a unique 128-bit hexadecimal string. Two
Long's (64-bit numbers) made the most sense when generated via Crypto.getRandomLong() - That's why there are two constructors
for `Long`'s. Added the String constructor because it was low hanging fruit.


**Author** Patrick Skamarak


**Since** 02/20/2024

## Constructors
### `private VCC_Hexadecimal()`

`TESTVISIBLE`

Empty constructor for testing

### `public VCC_Hexadecimal(String stringForHexConversion)`

Construct a VCC_Hexadecimal for a String

#### Parameters

|Param|Description|
|---|---|
|`stringForHexConversion`||

### `public VCC_Hexadecimal(Long longForHexConversion)`

Construct a VCC_Hexadecimal for a Long

#### Parameters

|Param|Description|
|---|---|
|`longForHexConversion`||

### `public VCC_Hexadecimal(List<Long> longsForHexConversion)`

Construct a VCC_Hexadecimal for a List&lt;Long&gt;

#### Parameters

|Param|Description|
|---|---|
|`longsForHexConversion`||

---
## Fields

### `private HEX_CHARS` → `List<String>`

`TESTVISIBLE` 

### `private NULL_INPUT_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private hexString` → `string`

`TESTVISIBLE` 

---
## Methods
### `private String toHex(List<Long> longsForHexConversion)`

`TESTVISIBLE`

Converts a List&lt;Long&gt; to a hexadecimal string

#### Parameters

|Param|Description|
|---|---|
|`longsForHexConversion`||

#### Returns

|Type|Description|
|---|---|
|`String`|`String` hexadecimal value for given List<Long>|

### `private String toHex(Long longForHexConversion)`

`TESTVISIBLE`

Converts a Long to a hexadecimal string

#### Parameters

|Param|Description|
|---|---|
|`longForHexConversion`||

#### Returns

|Type|Description|
|---|---|
|`String`|`String` hexadecimal value for given Long|

### `public override String toString()`

overridden toString

#### Returns

|Type|Description|
|---|---|
|`String`|Returns the hex-converted value|

### `private void raiseNullInputException()`

throws `NullInputException`

---
## Classes
### NullInputException

`SUPPRESSWARNINGS`

Exception thrown when a null is provided to this classes constructors


**Inheritance**

NullInputException


---
