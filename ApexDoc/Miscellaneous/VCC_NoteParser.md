and will remove all other non-ascii-printable characters not otherwise specified for replacement.

## Constructors
### `private VCC_NoteParser()`

`TESTVISIBLE`
### `public VCC_NoteParser(SObject noteSObject, Receiver receiver)`
---
## Properties

### `public fieldMap` → `Map<String,SObjectField>`


### `public inputSObject` → `SObject`


### `private receiver` → `Receiver`

`TESTVISIBLE` 

### `public sObjectMap` → `Map<String,Object>`


---
## Methods
### `public void parse(List<Metadata.LayoutSection> layoutSectionList, List<VCC_Progress_Note_Custom_Section__mdt> customSectionList)`
### `private void parseSectionOneColumn(Metadata section)`

`TESTVISIBLE`
### `private void parseSectionTwoColumnsTopToBottom(Metadata section)`

`TESTVISIBLE`
### `private void parseSectionTwoColumnsLeftToRight(Metadata section)`

`TESTVISIBLE`
### `public Object getValueFromSObject(DescribeFieldResult fieldDescribe)`
### `public void parseString(String unparsedString)`

Main parsing function that parses through each character.

#### Parameters

|Param|Description|
|---|---|
|`unparsedString`|`String` to parse.|

---
## Classes
### StringParsingContext
#### Constructors
##### `public StringParsingContext(String stringToParse)`

Constructor for `StringParsingContext`. It converts the provided `String` into character codes.

###### Parameters

|Param|Description|
|---|---|
|`stringToParse`|The string to be parsed.|

---
#### Properties

##### `public index` → `Integer`


Represents the current index.

##### `private stringToParse` → `String`

`TESTVISIBLE` 

---
#### Methods
##### `public Integer getLength()`
###### Returns

|Type|Description|
|---|---|
|`Integer`|Integer|

##### `public Integer getCurrentCharacterCode()`
###### Returns

|Type|Description|
|---|---|
|`Integer`|Integer|

##### `public Integer getReplacementCharacterCode()`
---

---
## Interfaces
### Receiver
#### Methods
##### `public void onCharacter(StringParsingContext stringParsingContext)`
##### `public void onSection(Object section)`
##### `public void onLayoutItem(Metadata layoutItem)`
---

